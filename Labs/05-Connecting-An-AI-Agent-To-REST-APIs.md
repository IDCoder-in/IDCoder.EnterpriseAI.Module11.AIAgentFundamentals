# Lab 05 – Connecting an AI Agent to REST APIs

## 1. Context

Enterprise agents rarely own the order store. They call REST APIs. This lab hosts an order API on `http://localhost:5805`, reads `ORD-1001` from SQL Server, then lets the agent look up `ORD-1001` and unknown `ORD-9999` over HTTP. An empty question is rejected.

## 2. Goal

Create a .NET 10 Web API named `OrderApi` and a console application named `OrderAgent`.

When the API is running, `GET /api/orders/ORD-1001` must return total `32.08`. `GET /api/orders/ORD-9999` must return HTTP 404. The agent must print those REST results and reject an empty question.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe`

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

This lab is self-contained. Use HTTP only.

## 4. Step-by-Step Practice

### Step 1 – Create the Web API project

```powershell
mkdir C:\LearnPath\Module11\Lab05
cd C:\LearnPath\Module11\Lab05
dotnet new webapi -n OrderApi -f net10.0 --use-controllers
cd OrderApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderApi.http
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs in OrderApi

```csharp
using Microsoft.Data.SqlClient;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
await EnsureStoreAsync();
app.MapControllers();
app.MapGet("/health", () => Results.Ok(new { status = "ready" }));
app.Run();

static async Task EnsureStoreAsync()
{
    await using (SqlConnection master = new("Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True"))
    {
        await master.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1105') IS NULL CREATE DATABASE [NorthwindAgents1105];", master);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1105;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
```

### Step 3 – Create OrdersController

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Data.SqlClient;

namespace OrderApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public async Task<IActionResult> Get(string orderId)
    {
        OrderDto? order = await ReadOrderAsync(orderId);
        return order is null ? NotFound(new { orderId, status = "not found" }) : Ok(order);
    }

    [HttpPost("lookup")]
    public async Task<IActionResult> Lookup(LookupRequest request)
    {
        if (string.IsNullOrWhiteSpace(request.OrderId))
        {
            return BadRequest(new { status = "rejected", reason = "empty orderId" });
        }

        OrderDto? order = await ReadOrderAsync(request.OrderId);
        return order is null ? NotFound(new { orderId = request.OrderId, status = "not found" }) : Ok(order);
    }

    private static async Task<OrderDto?> ReadOrderAsync(string orderId)
    {
        await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1105;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
        await db.OpenAsync();
        await using SqlCommand read = new("SELECT OrderId, CustomerName, Total, Warehouse FROM dbo.Orders WHERE OrderId = @OrderId", db);
        read.Parameters.AddWithValue("@OrderId", orderId);
        await using SqlDataReader reader = await read.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
        {
            return null;
        }

        return new OrderDto(reader.GetString(0), reader.GetString(1), reader.GetDecimal(2), reader.GetString(3));
    }
}

public sealed record OrderDto(string OrderId, string Customer, decimal Total, string Warehouse);
public sealed record LookupRequest(string OrderId);
```

### Step 4 – Create the agent project

```powershell
cd C:\LearnPath\Module11\Lab05
dotnet new console -n OrderAgent -f net10.0
cd OrderAgent
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 5 – Replace Program.cs in OrderAgent

```csharp
using System.ClientModel;
using System.ComponentModel;
using System.Net;
using System.Net.Http.Json;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

await RunQuestionAsync("Use GetOrderFromApi for ORD-1001 and reply with the total.");
await RunQuestionAsync("Use GetOrderFromApi for ORD-9999 and reply with the tool result.");
await RunQuestionAsync("   ");

static async Task RunQuestionAsync(string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    Console.WriteLine($"Question: {question}");
    string orderId = question.Contains("ORD-9999", StringComparison.OrdinalIgnoreCase) ? "ORD-9999" : "ORD-1001";
    Console.WriteLine($"ApiLookup: {await GetOrderFromApi(orderId)}");

    IChatClient chat = new ChatClientBuilder(CreateChatClient())
        .UseFunctionInvocation()
        .Build();
    ChatResponse response = await chat.GetResponseAsync(
        question,
        new ChatOptions { Tools = [AIFunctionFactory.Create(GetOrderFromApi)] });
    Console.WriteLine($"Answer: {response.Text}");
}

[Description("Looks up a Northwind order from the order REST API at http://localhost:5805.")]
static async Task<string> GetOrderFromApi([Description("The order identifier.")] string orderId)
{
    using HttpClient http = new() { BaseAddress = new Uri("http://localhost:5805") };
    using HttpResponseMessage response = await http.GetAsync($"/api/orders/{orderId}");
    if (response.StatusCode == HttpStatusCode.NotFound)
    {
        string missing = $"{orderId} not found";
        Console.WriteLine($"ApiTool: {missing}");
        return missing;
    }

    response.EnsureSuccessStatusCode();
    OrderDto? order = await response.Content.ReadFromJsonAsync<OrderDto>();
    string result = order is null ? $"{orderId} not found" : $"{order.OrderId} total {order.Total:0.00} warehouse {order.Warehouse}";
    Console.WriteLine($"ApiTool: {result}");
    return result;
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

sealed record OrderDto(string OrderId, string Customer, decimal Total, string Warehouse);
```

### Step 6 – Build both projects

```powershell
dotnet build C:\LearnPath\Module11\Lab05\OrderApi\OrderApi.csproj
dotnet build C:\LearnPath\Module11\Lab05\OrderAgent\OrderAgent.csproj
```

## 5. Execution

Start the API:

```powershell
cd C:\LearnPath\Module11\Lab05\OrderApi
dotnet run --urls http://localhost:5805
```

In a second terminal, verify the API with `curl.exe`:

```powershell
cd C:\LearnPath\Module11\Lab05
curl.exe -i http://localhost:5805/health
curl.exe -i http://localhost:5805/api/orders/ORD-1001
curl.exe -i http://localhost:5805/api/orders/ORD-9999
```

Create JSON files and post them:

```powershell
@'
{
  "orderId": "ORD-1001"
}
'@ | Set-Content -Encoding utf8 .\lookup-ord-1001.json

@'
{
  "orderId": "ORD-9999"
}
'@ | Set-Content -Encoding utf8 .\lookup-ord-9999.json

@'
{
  "orderId": ""
}
'@ | Set-Content -Encoding utf8 .\lookup-empty.json

curl.exe -i -X POST http://localhost:5805/api/orders/lookup -H "Content-Type: application/json" --data-binary "@lookup-ord-1001.json"
curl.exe -i -X POST http://localhost:5805/api/orders/lookup -H "Content-Type: application/json" --data-binary "@lookup-ord-9999.json"
curl.exe -i -X POST http://localhost:5805/api/orders/lookup -H "Content-Type: application/json" --data-binary "@lookup-empty.json"
```

Then run the agent:

```powershell
cd C:\LearnPath\Module11\Lab05\OrderAgent
dotnet run
```

## 6. Expected Output

`GET /health` returns HTTP 200. `GET /api/orders/ORD-1001` returns HTTP 200 and total `32.08`. `GET /api/orders/ORD-9999` returns HTTP 404. The empty lookup POST returns HTTP 400.

The agent answers vary. The agent must print:

```text
ApiLookup: ORD-1001 total 32.08 warehouse WH-NORTH
ApiLookup: ORD-9999 not found
Question '': rejected
```

## 7. Verification

1. Confirm `GET /api/orders/ORD-1001` returns total `32.08`.
2. Confirm `GET /api/orders/ORD-9999` returns HTTP 404.
3. Confirm the empty POST lookup is rejected.
4. Confirm the agent prints the REST result for `ORD-1001` and `ORD-9999`.
5. Confirm the empty question is rejected.
6. Confirm chat uses Groq, OpenAI, or Ollama.
