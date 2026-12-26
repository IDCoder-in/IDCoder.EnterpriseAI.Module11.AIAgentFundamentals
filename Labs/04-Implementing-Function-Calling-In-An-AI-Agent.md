# Lab 04 – Implementing Function Calling in an AI Agent

## 1. Context

An agent becomes useful when it can call C# functions. This lab registers `GetOrderTotal` and lets the model request the total for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `AgentFunctionCallingLab`.

The application must print a tool result of `32.08` and a non-empty answer.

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
mkdir C:\LearnPath\Module11\Lab04
cd C:\LearnPath\Module11\Lab04
dotnet new console -n AgentFunctionCallingLab -f net10.0
cd AgentFunctionCallingLab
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

decimal toolTotal = 0m;

[Description("Returns the total for a Northwind Retail order.")]
decimal GetOrderTotal([Description("The order identifier.")] string orderId)
{
    toolTotal = string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? 32.08m : 0m;
    Console.WriteLine($"Tool GetOrderTotal returned {toolTotal}");
    return toolTotal;
}

IChatClient chat = new ChatClientBuilder(CreateChatClient())
    .UseFunctionInvocation()
    .Build();

ChatResponse response = await chat.GetResponseAsync(
    "Use GetOrderTotal for ORD-1001 and reply with the total.",
    new ChatOptions { Tools = [AIFunctionFactory.Create(GetOrderTotal)] });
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

The answer varies. The tool line must contain `32.08`. The answer must be non-empty.

## 7. Verification

1. Confirm `GetOrderTotal` returned `32.08`.
2. Confirm the answer is not empty.
3. Confirm chat uses Groq, OpenAI, or Ollama.
