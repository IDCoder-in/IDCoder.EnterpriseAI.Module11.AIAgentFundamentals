# Lab 05 – Connecting an AI Agent to REST APIs

## 1. Context

Enterprise agents rarely own the order store. They call REST APIs. This lab hosts an order API, then lets the agent read `ORD-1001` over HTTP.

## 2. Goal

Create a .NET 10 Web API named `OrderApi` and a console application named `OrderAgent`.

When the API is running, the agent must print the API total `32.08` and a non-empty answer.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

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
```

### Step 2 – Replace Program.cs in OrderApi

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 3 – Create OrdersController

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult Get(string orderId)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            return NotFound();
        }

        return Ok(new { orderId = "ORD-1001", customer = "Northwind Retail", total = 32.08m });
    }
}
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
using System.Net.Http.Json;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

using HttpClient http = new() { BaseAddress = new Uri("http://localhost:5805") };
OrderDto? order = await http.GetFromJsonAsync<OrderDto>("/api/orders/ORD-1001");
Console.WriteLine($"ApiTotal: {order?.Total}");

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
    $"The order API returned ORD-1001 total {order?.Total}. Reply with that total.");
Console.WriteLine($"Answer: {response.Text}");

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

sealed record OrderDto(string OrderId, string Customer, decimal Total);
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

In a second terminal, run the agent:

```powershell
cd C:\LearnPath\Module11\Lab05\OrderAgent
dotnet run
```

## 6. Expected Output

The answer varies. The API total line must contain `32.08`. The answer must be non-empty.

## 7. Verification

1. Confirm `GET /api/orders/ORD-1001` returns total `32.08`.
2. Confirm the agent prints `ApiTotal: 32.08`.
3. Confirm the answer is not empty.
4. Confirm chat uses Groq, OpenAI, or Ollama.
