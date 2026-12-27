# Lab 12 – Understanding Deterministic Workflows versus Autonomous Agents

## 1. Context

A deterministic **workflow** always runs the same steps. An autonomous **agent** chooses the next action. This lab runs both for two Northwind tasks: report the `ORD-1001` total, then report the warehouse. Unknown `ORD-9999` is also compared. An empty goal is rejected.

## 2. Goal

Create a .NET 10 console application named `WorkflowVersusAgentLab`.

The application must print the deterministic workflow steps for two tasks, print non-empty agent answers, print `ORD-9999 not found` on the workflow path, and reject an empty goal.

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
mkdir C:\LearnPath\Module11\Lab12
cd C:\LearnPath\Module11\Lab12
dotnet new console -n WorkflowVersusAgentLab -f net10.0
cd WorkflowVersusAgentLab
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
await CompareAsync("Report the total of ORD-1001.", "ORD-1001", "total");
await CompareAsync("Report the warehouse of ORD-1001.", "ORD-1001", "warehouse");
await CompareAsync("Report the total of ORD-9999.", "ORD-9999", "total");
await CompareAsync("   ", "ORD-1001", "total");

static async Task CompareAsync(string goal, string orderId, string task)
{
    if (string.IsNullOrWhiteSpace(goal))
    {
        Console.WriteLine("Goal '': rejected");
        return;
    }

    Console.WriteLine($"Task: {goal}");
    Console.WriteLine($"Workflow: lookup {orderId}");
    if (task == "total")
    {
        Console.WriteLine($"Workflow: total {await GetOrderTotal(orderId)}");
    }
    else
    {
        Console.WriteLine($"Workflow: warehouse {await GetWarehouse(orderId)}");
    }

    string fact = $"{orderId} total {await GetOrderTotal(orderId)} warehouse {await GetWarehouse(orderId)}";
    IChatClient chat = CreateChatClient();
    ChatResponse response = await chat.GetResponseAsync(
        $"You are an autonomous Northwind agent. Decide what to report.\nSQL fact: {fact}\nGoal: {goal}");
    Console.WriteLine($"Agent: {response.Text}");
}

static async Task<string> GetOrderTotal(string orderId) => await ReadFieldAsync(orderId, "Total");
static async Task<string> GetWarehouse(string orderId) => await ReadFieldAsync(orderId, "Warehouse");

static async Task<string> ReadFieldAsync(string orderId, string field)
{
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1112;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand read = new("SELECT Total, Warehouse FROM dbo.Orders WHERE OrderId = @OrderId", db);
    read.Parameters.AddWithValue("@OrderId", orderId);
    await using SqlDataReader reader = await read.ExecuteReaderAsync();
    if (!await reader.ReadAsync())
    {
        return $"{orderId} not found";
    }

    return field == "Total" ? reader.GetDecimal(0).ToString("0.00") : reader.GetString(1);
}

static async Task EnsureStoreAsync()
{
    await using (SqlConnection master = new("Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"))
    {
        await master.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1112') IS NULL CREATE DATABASE [NorthwindAgents1112];", master);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1112;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

The workflow lines are fixed:

```text
Workflow: lookup ORD-1001
Workflow: total 32.08
Workflow: lookup ORD-1001
Workflow: warehouse WH-NORTH
Workflow: lookup ORD-9999
Workflow: total ORD-9999 not found
Goal '': rejected
```

Each agent answer varies and must be non-empty.

## 7. Verification

1. Confirm the total workflow always prints `32.08`.
2. Confirm the warehouse workflow always prints `WH-NORTH`.
3. Confirm `ORD-9999` prints not found on the workflow path.
4. Confirm each agent answer is not empty.
5. Confirm the empty goal is rejected.
6. Confirm chat uses Groq, OpenAI, or Ollama.
