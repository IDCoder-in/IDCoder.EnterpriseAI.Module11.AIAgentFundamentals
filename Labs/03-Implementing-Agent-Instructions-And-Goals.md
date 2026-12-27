# Lab 03 – Implementing Agent Instructions and Goals

## 1. Context

**Instructions** tell the agent how to behave. The **goal** tells it what to finish. This lab gives the agent a system instruction to report Northwind facts from SQL Server, then runs two goals for `ORD-1001` and rejects an empty goal.

## 2. Goal

Create a .NET 10 console application named `AgentInstructionsLab`.

The application must print both goals, answers that mention `32.08` and `WH-NORTH`, and reject an empty goal.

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
mkdir C:\LearnPath\Module11\Lab03
cd C:\LearnPath\Module11\Lab03
dotnet new console -n AgentInstructionsLab -f net10.0
cd AgentInstructionsLab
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
using ChatMessage = Microsoft.Extensions.AI.ChatMessage;

const string Instructions = "You are a Northwind Retail agent. Always include the SQL fact values. Never invent a total, warehouse, or SKU price.";
string fact = await ReadOrderAsync("ORD-1001");
Console.WriteLine($"Instructions: {Instructions}");
Console.WriteLine($"SqlFact: {fact}");

await RunGoalAsync("Report the total of ORD-1001.", fact);
await RunGoalAsync("Report the warehouse and SKU-TEA price for ORD-1001.", fact);
await RunGoalAsync("   ", fact);

static async Task RunGoalAsync(string goal, string fact)
{
    if (string.IsNullOrWhiteSpace(goal))
    {
        Console.WriteLine("Goal '': rejected");
        return;
    }

    Console.WriteLine($"Goal: {goal}");
    IChatClient chat = CreateChatClient();
    ChatResponse response = await chat.GetResponseAsync(
    [
        new ChatMessage(ChatRole.System, Instructions),
        new ChatMessage(ChatRole.User, $"SQL fact: {fact}\nGoal: {goal}")
    ]);
    Console.WriteLine($"Answer: {response.Text}");
}

static async Task<string> ReadOrderAsync(string orderId)
{
    await EnsureStoreAsync();
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1103;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand read = new("SELECT OrderId, CustomerName, Total, Warehouse, TeaPrice, MugPrice FROM dbo.Orders WHERE OrderId = @OrderId", db);
    read.Parameters.AddWithValue("@OrderId", orderId);
    await using SqlDataReader reader = await read.ExecuteReaderAsync();
    if (!await reader.ReadAsync())
    {
        return $"{orderId} not found";
    }

    return $"{reader.GetString(0)} {reader.GetString(1)} total {reader.GetDecimal(2):0.00} warehouse {reader.GetString(3)} SKU-TEA {reader.GetDecimal(4):0.00} SKU-MUG {reader.GetDecimal(5):0.00}";
}

static async Task EnsureStoreAsync()
{
    await using (SqlConnection master = new("Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"))
    {
        await master.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1103') IS NULL CREATE DATABASE [NorthwindAgents1103];", master);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1103;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

The answers vary. Both goal lines must be printed. The first answer must mention `32.08`. The second answer must mention `WH-NORTH` or `12.50`. The empty goal must print:

```text
Goal '': rejected
```

## 7. Verification

1. Confirm the instructions and SQL fact are printed.
2. Confirm both goals are printed.
3. Confirm the first answer mentions `32.08`.
4. Confirm the second answer mentions `WH-NORTH` or `12.50`.
5. Confirm the empty goal is rejected.
6. Confirm chat uses Groq, OpenAI, or Ollama.
