# Lab 09 – Implementing Agent Planning and Task Execution

## 1. Context

A multi-step goal needs a plan. This lab asks the agent to plan how to confirm `ORD-1001`, then executes each planned step by looking up the total and warehouse.

## 2. Goal

Create a .NET 10 console application named `AgentPlanningLab`.

The application must print a non-empty plan and execute steps that print `32.08` and `WH-NORTH`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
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
mkdir C:\LearnPath\Module11\Lab09
cd C:\LearnPath\Module11\Lab09
dotnet new console -n AgentPlanningLab -f net10.0
cd AgentPlanningLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

IChatClient chat = CreateChatClient();
ChatResponse planResponse = await chat.GetResponseAsync(
    "Create a two-step plan to confirm ORD-1001. Step 1: look up the total. Step 2: look up the warehouse. Reply with the two steps only.");
Console.WriteLine($"Plan: {planResponse.Text}");

Console.WriteLine($"Execute: total {GetOrderTotal("ORD-1001")}");
Console.WriteLine($"Execute: warehouse {GetWarehouse("ORD-1001")}");

static decimal GetOrderTotal(string orderId) =>
    string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? 32.08m : 0m;

static string GetWarehouse(string orderId) =>
    string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? "WH-NORTH" : "UNKNOWN";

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

The plan varies and must be non-empty. The execute lines must contain `32.08` and `WH-NORTH`.

## 7. Verification

1. Confirm the plan is not empty.
2. Confirm the total step prints `32.08`.
3. Confirm the warehouse step prints `WH-NORTH`.
4. Confirm chat uses Groq, OpenAI, or Ollama.
