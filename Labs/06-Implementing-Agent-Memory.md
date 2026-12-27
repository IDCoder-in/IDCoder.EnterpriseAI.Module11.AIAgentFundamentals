# Lab 06 – Implementing Agent Memory

## 1. Context

An agent that forgets the previous turn cannot continue a support conversation. **Memory** stores earlier messages and sends them with the next request.

This lab asks about `ORD-1001` from SQL Server, then asks `What was that total?` using the stored history. A second conversation asks about the warehouse. An empty follow-up is rejected.

## 2. Goal

Create a .NET 10 console application named `AgentMemoryLab`.

The application must print a message count of at least `5`, a second answer that mentions `32.08` or `ORD-1001`, and reject an empty follow-up.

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
mkdir C:\LearnPath\Module11\Lab06
cd C:\LearnPath\Module11\Lab06
dotnet new console -n AgentMemoryLab -f net10.0
cd AgentMemoryLab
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

string fact = await ReadOrderAsync("ORD-1001");
Console.WriteLine($"SqlFact: {fact}");

await RunConversationAsync(
    "TotalConversation",
    $"The SQL fact is: {fact}",
    "What was that total?");

await RunConversationAsync(
    "WarehouseConversation",
    $"The SQL fact is: {fact}",
    "Which warehouse packed that order?");

await RunConversationAsync(
    "EmptyFollowUp",
    $"The SQL fact is: {fact}",
    "   ");

static async Task RunConversationAsync(string name, string firstTurn, string secondTurn)
{
    Console.WriteLine($"Conversation: {name}");
    List<ChatMessage> memory =
    [
        new ChatMessage(ChatRole.System, "You are a Northwind order agent. Remember earlier totals and warehouses.")
    ];

    IChatClient chat = CreateChatClient();
    memory.Add(new ChatMessage(ChatRole.User, firstTurn));
    ChatResponse first = await chat.GetResponseAsync(memory);
    memory.Add(new ChatMessage(ChatRole.Assistant, first.Text));
    Console.WriteLine($"First: {first.Text}");

    if (string.IsNullOrWhiteSpace(secondTurn))
    {
        Console.WriteLine("FollowUp '': rejected");
        Console.WriteLine($"MessageCount: {memory.Count}");
        return;
    }

    memory.Add(new ChatMessage(ChatRole.User, secondTurn));
    ChatResponse second = await chat.GetResponseAsync(memory);
    memory.Add(new ChatMessage(ChatRole.Assistant, second.Text));
    Console.WriteLine($"Second: {second.Text}");
    Console.WriteLine($"MessageCount: {memory.Count}");
}

static async Task<string> ReadOrderAsync(string orderId)
{
    await EnsureStoreAsync();
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1106;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
        await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1106') IS NULL CREATE DATABASE [NorthwindAgents1106];", master);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1106;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

The answers vary. `TotalConversation` must print `MessageCount: 5`. The second total answer must mention `32.08` or `ORD-1001`. `WarehouseConversation` must also print `MessageCount: 5`. The empty follow-up must print:

```text
FollowUp '': rejected
```

## 7. Verification

1. Confirm the SQL fact contains `32.08` and `WH-NORTH`.
2. Confirm both conversations print two non-empty answers.
3. Confirm each completed conversation has message count `5`.
4. Confirm the total follow-up mentions `32.08` or `ORD-1001`.
5. Confirm the empty follow-up is rejected.
6. Confirm chat uses Groq, OpenAI, or Ollama.
