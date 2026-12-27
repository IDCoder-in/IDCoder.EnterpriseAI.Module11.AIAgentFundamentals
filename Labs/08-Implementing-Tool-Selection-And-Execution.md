# Lab 08 – Implementing Tool Selection and Execution

## 1. Context

An agent with several **tools** must choose the right one. This lab registers `GetOrderTotal`, `GetWarehouse`, and `GetSkuPrice`. Each tool reads SQL Server. A total question should select the total tool. A warehouse question should select the warehouse tool. The unused tool should stay idle. Unknown `ORD-9999` returns not found. An empty goal is rejected.

## 2. Goal

Create a .NET 10 console application named `ToolSelectionLab`.

The application must execute `GetOrderTotal` for the total goal, execute `GetWarehouse` for the warehouse goal, print `32.08` and `WH-NORTH`, print `ORD-9999 not found`, and reject an empty goal.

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
mkdir C:\LearnPath\Module11\Lab08
cd C:\LearnPath\Module11\Lab08
dotnet new console -n ToolSelectionLab -f net10.0
cd ToolSelectionLab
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
await RunGoalAsync("Use only the total tool for ORD-1001. Do not look up the warehouse or SKU prices. Reply with the total.");
await RunGoalAsync("Use only the warehouse tool for ORD-1001. Do not look up the total or SKU prices. Reply with the warehouse.");
await RunGoalAsync("Use only the total tool for ORD-9999. Reply with the tool result.");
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
                AIFunctionFactory.Create(GetWarehouse),
                AIFunctionFactory.Create(GetSkuPrice)
            ]
        });
    Console.WriteLine($"Answer: {response.Text}");
}

[Description("Returns the total for a Northwind Retail order from SQL Server.")]
static async Task<string> GetOrderTotal([Description("The order identifier.")] string orderId)
{
    string result = await ReadFieldAsync(orderId, "Total");
    Console.WriteLine($"SelectedTool: GetOrderTotal {result}");
    return result;
}

[Description("Returns the warehouse for a Northwind Retail order from SQL Server.")]
static async Task<string> GetWarehouse([Description("The order identifier.")] string orderId)
{
    string result = await ReadFieldAsync(orderId, "Warehouse");
    Console.WriteLine($"SelectedTool: GetWarehouse {result}");
    return result;
}

[Description("Returns the SKU-TEA and SKU-MUG prices for a Northwind Retail order from SQL Server.")]
static async Task<string> GetSkuPrice([Description("The order identifier.")] string orderId)
{
    string result = await ReadFieldAsync(orderId, "Sku");
    Console.WriteLine($"SelectedTool: GetSkuPrice {result}");
    return result;
}

static async Task<string> ReadFieldAsync(string orderId, string field)
{
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1108;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand read = new("SELECT Total, Warehouse, TeaPrice, MugPrice FROM dbo.Orders WHERE OrderId = @OrderId", db);
    read.Parameters.AddWithValue("@OrderId", orderId);
    await using SqlDataReader reader = await read.ExecuteReaderAsync();
    if (!await reader.ReadAsync())
    {
        return $"{orderId} not found";
    }

    return field switch
    {
        "Total" => reader.GetDecimal(0).ToString("0.00"),
        "Warehouse" => reader.GetString(1),
        _ => $"SKU-TEA {reader.GetDecimal(2):0.00} SKU-MUG {reader.GetDecimal(3):0.00}"
    };
}

static async Task EnsureStoreAsync()
{
    await using (SqlConnection master = new("Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"))
    {
        await master.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1108') IS NULL CREATE DATABASE [NorthwindAgents1108];", master);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1108;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

The answers vary. The total goal must print a `SelectedTool: GetOrderTotal` line that contains `32.08`. The warehouse goal must print a `SelectedTool: GetWarehouse` line that contains `WH-NORTH`. The unknown order must print `ORD-9999 not found`. The empty goal must print:

```text
Goal '': rejected
```

For the total-only goal, `GetWarehouse` and `GetSkuPrice` should stay unused. For the warehouse-only goal, `GetOrderTotal` and `GetSkuPrice` should stay unused.

## 7. Verification

1. Confirm `GetOrderTotal` ran for the total goal and returned `32.08`.
2. Confirm `GetWarehouse` ran for the warehouse goal and returned `WH-NORTH`.
3. Confirm the unused tools were not selected for those goals.
4. Confirm `ORD-9999` returns not found.
5. Confirm the empty goal is rejected.
6. Confirm chat uses Groq, OpenAI, or Ollama.
