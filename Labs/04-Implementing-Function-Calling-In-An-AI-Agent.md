# Lab 04 – Implementing Function Calling in an AI Agent

## 1. Context

An agent becomes useful when it can call C# **tools**. This lab registers `GetOrderTotal` and `GetWarehouse`. Each tool reads SQL Server. The agent looks up `ORD-1001`, looks up unknown `ORD-9999`, and rejects an empty goal.

## 2. Goal

Create a .NET 10 console application named `AgentFunctionCallingLab`.

The application must print a tool result of `32.08` for `ORD-1001`, print `ORD-9999 not found`, and reject an empty goal.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b` and tool calling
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
mkdir C:\LearnPath\Module11\Lab04
cd C:\LearnPath\Module11\Lab04
dotnet new console -n AgentFunctionCallingLab -f net10.0
cd AgentFunctionCallingLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.ComponentModel;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

await EnsureStoreAsync();
Console.WriteLine($"DirectLookup ORD-1001: {await GetOrderTotal("ORD-1001")}");
Console.WriteLine($"DirectLookup ORD-9999: {await GetOrderTotal("ORD-9999")}");

await RunGoalAsync("Use GetOrderTotal for ORD-1001 and reply with the total.");
await RunGoalAsync("Use GetOrderTotal for ORD-9999 and reply with the tool result.");
await RunGoalAsync("   ");

static async Task RunGoalAsync(string goal)
{
    if (string.IsNullOrWhiteSpace(goal))
    {
        Console.WriteLine("Goal '': rejected");
        return;
    }

    Console.WriteLine($"Goal: {goal}");
    IChatClient chat = new ChatClientBuilder(CreateChatClient())
        .UseFunctionInvocation()
        .Build();

    ChatResponse response = await chat.GetResponseAsync(
        goal,
        new ChatOptions
        {
            Tools =
            [
                AIFunctionFactory.Create(GetOrderTotal),
                AIFunctionFactory.Create(GetWarehouse)
            ]
        });
    Console.WriteLine($"Answer: {response.Text}");
}

[Description("Returns the total for a Northwind Retail order from SQL Server.")]
static async Task<string> GetOrderTotal([Description("The order identifier.")] string orderId)
{
    string? row = await ReadOrderAsync(orderId);
    string result = row is null ? $"{orderId} not found" : row.Split('|')[0];
    Console.WriteLine($"Tool GetOrderTotal returned {result}");
    return result;
}

[Description("Returns the warehouse for a Northwind Retail order from SQL Server.")]
static async Task<string> GetWarehouse([Description("The order identifier.")] string orderId)
{
    string? row = await ReadOrderAsync(orderId);
    string result = row is null ? $"{orderId} not found" : row.Split('|')[1];
    Console.WriteLine($"Tool GetWarehouse returned {result}");
    return result;
}

static async Task<string?> ReadOrderAsync(string orderId)
{
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1104;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand read = new("SELECT Total, Warehouse FROM dbo.Orders WHERE OrderId = @OrderId", db);
    read.Parameters.AddWithValue("@OrderId", orderId);
    await using SqlDataReader reader = await read.ExecuteReaderAsync();
    if (!await reader.ReadAsync())
    {
        return null;
    }

    return $"{reader.GetDecimal(0):0.00}|{reader.GetString(1)}";
}

static async Task EnsureStoreAsync()
{
    await using (SqlConnection master = new("Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"))
    {
        await master.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1104') IS NULL CREATE DATABASE [NorthwindAgents1104];", master);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1104;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

The answers vary. Direct lookups and tool lines must include:

```text
DirectLookup ORD-1001: 32.08
DirectLookup ORD-9999: ORD-9999 not found
Goal '': rejected
```

When the model calls the tool, a `Tool GetOrderTotal returned 32.08` line must appear for `ORD-1001`. When it calls the tool for `ORD-9999`, the tool must return `ORD-9999 not found`.

## 7. Verification

1. Confirm the direct `ORD-1001` lookup is `32.08`.
2. Confirm the direct `ORD-9999` lookup is `not found`.
3. Confirm the agent goals print non-empty answers.
4. Confirm the empty goal is rejected.
5. Confirm chat uses Groq, OpenAI, or Ollama.
