# Lab 09 – Implementing Agent Planning and Task Execution

## 1. Context

A multi-step **goal** needs a **plan**. This lab asks the agent to plan how to confirm `ORD-1001`, then executes each planned step by looking up SQL Server facts. A second plan reports SKU prices. Unknown `ORD-9999` returns not found. An empty goal is rejected.

## 2. Goal

Create a .NET 10 console application named `AgentPlanningLab`.

The application must print a non-empty plan, execute steps that print `32.08` and `WH-NORTH`, print SKU prices `12.50` and `7.08`, print `ORD-9999 not found`, and reject an empty goal.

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
mkdir C:\LearnPath\Module11\Lab09
cd C:\LearnPath\Module11\Lab09
dotnet new console -n AgentPlanningLab -f net10.0
cd AgentPlanningLab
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
await RunPlanAsync(
    "Confirm ORD-1001.",
    "Create a two-step plan to confirm ORD-1001. Step 1: look up the total. Step 2: look up the warehouse. Reply with the two steps only.",
    "ORD-1001",
    lookupTotal: true,
    lookupWarehouse: true,
    lookupSku: false);

await RunPlanAsync(
    "Report SKU prices for ORD-1001.",
    "Create a one-step plan to report SKU-TEA and SKU-MUG prices for ORD-1001. Reply with the step only.",
    "ORD-1001",
    lookupTotal: false,
    lookupWarehouse: false,
    lookupSku: true);

await RunPlanAsync(
    "Confirm ORD-9999.",
    "Create a two-step plan to confirm ORD-9999. Step 1: look up the total. Step 2: look up the warehouse. Reply with the two steps only.",
    "ORD-9999",
    lookupTotal: true,
    lookupWarehouse: true,
    lookupSku: false);

await RunPlanAsync("   ", "unused", "ORD-1001", true, true, false);

static async Task RunPlanAsync(
    string goal,
    string planPrompt,
    string orderId,
    bool lookupTotal,
    bool lookupWarehouse,
    bool lookupSku)
{
    if (string.IsNullOrWhiteSpace(goal))
    {
        Console.WriteLine("Goal '': rejected");
        return;
    }

    Console.WriteLine($"Goal: {goal}");
    IChatClient chat = CreateChatClient();
    ChatResponse planResponse = await chat.GetResponseAsync(planPrompt);
    Console.WriteLine($"Plan: {planResponse.Text}");

    if (lookupTotal)
    {
        Console.WriteLine($"Execute: total {await GetOrderTotal(orderId)}");
    }

    if (lookupWarehouse)
    {
        Console.WriteLine($"Execute: warehouse {await GetWarehouse(orderId)}");
    }

    if (lookupSku)
    {
        Console.WriteLine($"Execute: sku {await GetSkuPrices(orderId)}");
    }
}

static async Task<string> GetOrderTotal(string orderId) => await ReadFieldAsync(orderId, "Total");
static async Task<string> GetWarehouse(string orderId) => await ReadFieldAsync(orderId, "Warehouse");
static async Task<string> GetSkuPrices(string orderId) => await ReadFieldAsync(orderId, "Sku");

static async Task<string> ReadFieldAsync(string orderId, string field)
{
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1109;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
        await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1109') IS NULL CREATE DATABASE [NorthwindAgents1109];", master);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1109;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

The plans vary and must be non-empty. The execute lines must include:

```text
Execute: total 32.08
Execute: warehouse WH-NORTH
Execute: sku SKU-TEA 12.50 SKU-MUG 7.08
Execute: total ORD-9999 not found
Execute: warehouse ORD-9999 not found
Goal '': rejected
```

## 7. Verification

1. Confirm each plan is not empty.
2. Confirm the `ORD-1001` total step prints `32.08`.
3. Confirm the warehouse step prints `WH-NORTH`.
4. Confirm the SKU step prints `12.50` and `7.08`.
5. Confirm `ORD-9999` returns not found.
6. Confirm the empty goal is rejected.
7. Confirm chat uses Groq, OpenAI, or Ollama.
