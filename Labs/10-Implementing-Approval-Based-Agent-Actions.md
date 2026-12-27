# Lab 10 – Implementing Approval-Based Agent Actions

## 1. Context

Sensitive actions such as refunds must wait for a person. This lab lets the agent propose a refund for `ORD-1001` from SQL Server, then runs the refund only after approval is `true`. Approval is also denied. A refund for unknown `ORD-9999` stays blocked even when a person approves. An empty goal is rejected.

## 2. Goal

Create a .NET 10 console application named `AgentApprovalLab`.

The application must print the proposed action, refuse the refund when approval is `false`, complete the refund when approval is `true`, block a refund for `ORD-9999`, and reject an empty goal.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-ollama
$env:GROQ_API_KEY = "<your-groq-key>"
```

If a container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module11\Lab10
cd C:\LearnPath\Module11\Lab10
dotnet new console -n AgentApprovalLab -f net10.0
cd AgentApprovalLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

await EnsureStoreAsync();
await ProposeAndDecideAsync("Propose a refund for ORD-1001.", "ORD-1001");
await ProposeAndDecideAsync("Propose a refund for ORD-9999.", "ORD-9999");
await ProposeAndDecideAsync("   ", "ORD-1001");

static async Task ProposeAndDecideAsync(string goal, string orderId)
{
    if (string.IsNullOrWhiteSpace(goal))
    {
        Console.WriteLine("Goal '': rejected");
        return;
    }

    string fact = await ReadOrderAsync(orderId);
    Console.WriteLine($"Goal: {goal}");
    Console.WriteLine($"SqlFact: {fact}");

    IChatClient chat = CreateChatClient();
    ChatResponse proposal = await chat.GetResponseAsync(
        $"Propose a refund using this SQL fact. Reply with one sentence that includes the order id.\nSQL fact: {fact}\nGoal: {goal}");
    Console.WriteLine($"Proposal: {proposal.Text}");
    Console.WriteLine($"Denied: {await ExecuteRefundAsync(orderId, approved: false)}");
    Console.WriteLine($"Approved: {await ExecuteRefundAsync(orderId, approved: true)}");
}

static async Task<string> ExecuteRefundAsync(string orderId, bool approved)
{
    if (!approved)
    {
        return $"Refund blocked until a person approves {orderId}.";
    }

    string fact = await ReadOrderAsync(orderId);
    if (fact.Contains("not found", StringComparison.OrdinalIgnoreCase))
    {
        return $"Refund blocked because {orderId} was not found.";
    }

    return $"Refund completed for {fact}.";
}

static async Task<string> ReadOrderAsync(string orderId)
{
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1110;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand read = new("SELECT OrderId, Total FROM dbo.Orders WHERE OrderId = @OrderId", db);
    read.Parameters.AddWithValue("@OrderId", orderId);
    await using SqlDataReader reader = await read.ExecuteReaderAsync();
    if (!await reader.ReadAsync())
    {
        return $"{orderId} not found";
    }

    return $"{reader.GetString(0)} total {reader.GetDecimal(1):0.00}";
}

static async Task EnsureStoreAsync()
{
    await using (SqlConnection master = new("Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"))
    {
        await master.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1110') IS NULL CREATE DATABASE [NorthwindAgents1110];", master);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1110;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.Orders') IS NULL
        CREATE TABLE dbo.Orders (
            OrderId nvarchar(20) PRIMARY KEY,
            CustomerName nvarchar(80) NOT NULL,
            Total decimal(10,2) NOT NULL,
            Warehouse nvarchar(20) NOT NULL,
            TeaPrice decimal(10,2) NOT NULL,
            MugPrice decimal(10,2) NOT NULL
        );
        MERGE dbo.Orders AS target
        USING (SELECT 'ORD-1001' AS OrderId, 'Northwind Retail' AS CustomerName, 32.08 AS Total, 'WH-NORTH' AS Warehouse, 12.50 AS TeaPrice, 7.08 AS MugPrice) AS source
        ON target.OrderId = source.OrderId
        WHEN MATCHED THEN UPDATE SET Total = source.Total, Warehouse = source.Warehouse, TeaPrice = source.TeaPrice, MugPrice = source.MugPrice
        WHEN NOT MATCHED THEN INSERT VALUES (source.OrderId, source.CustomerName, source.Total, source.Warehouse, source.TeaPrice, source.MugPrice);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The proposals vary. The decision lines must include:

```text
Denied: Refund blocked until a person approves ORD-1001.
Approved: Refund completed for ORD-1001 total 32.08.
Denied: Refund blocked until a person approves ORD-9999.
Approved: Refund blocked because ORD-9999 was not found.
Goal '': rejected
```

## 7. Verification

1. Confirm each proposal is not empty.
2. Confirm the unapproved `ORD-1001` refund is blocked.
3. Confirm the approved `ORD-1001` refund completes with `32.08`.
4. Confirm `ORD-9999` stays blocked even after approval.
5. Confirm the empty goal is rejected.
6. Confirm chat uses Groq, OpenAI, or Ollama.
