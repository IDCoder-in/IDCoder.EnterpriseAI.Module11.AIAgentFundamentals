# Lab 08 – Implementing Tool Selection and Execution

## 1. Context

An agent with several tools must choose the right one. This lab registers `GetOrderTotal` and `GetWarehouse`, then asks only for the order total.

## 2. Goal

Create a .NET 10 console application named `ToolSelectionLab`.

The application must execute `GetOrderTotal` and print `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b` and tool calling
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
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
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.ComponentModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

[Description("Returns the total for a Northwind Retail order.")]
static decimal GetOrderTotal(string orderId)
{
    decimal total = string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? 32.08m : 0m;
    Console.WriteLine($"SelectedTool: GetOrderTotal {total}");
    return total;
}

[Description("Returns the warehouse for a Northwind Retail order.")]
static string GetWarehouse(string orderId)
{
    Console.WriteLine("SelectedTool: GetWarehouse");
    return string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? "WH-NORTH" : "UNKNOWN";
}

IChatClient chat = new ChatClientBuilder(CreateChatClient())
    .UseFunctionInvocation()
    .Build();

ChatResponse response = await chat.GetResponseAsync(
    "Use the total tool for ORD-1001. Do not look up the warehouse. Reply with the total.",
    new ChatOptions
    {
        Tools =
        [
            AIFunctionFactory.Create(GetOrderTotal),
            AIFunctionFactory.Create(GetWarehouse)
        ]
    });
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

The answer varies. The selected tool line must contain `GetOrderTotal` and `32.08`.

## 7. Verification

1. Confirm `GetOrderTotal` ran.
2. Confirm the tool result is `32.08`.
3. Confirm the answer is not empty.
4. Confirm chat uses Groq, OpenAI, or Ollama.
