# Lab 03 – Implementing Agent Instructions and Goals

## 1. Context

Instructions tell the agent how to behave. The goal tells it what to finish. This lab gives the agent a system instruction to report Northwind totals, then sets the goal `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `AgentInstructionsLab`.

The application must print the goal and a non-empty answer that mentions `32.08`.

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
mkdir C:\LearnPath\Module11\Lab03
cd C:\LearnPath\Module11\Lab03
dotnet new console -n AgentInstructionsLab -f net10.0
cd AgentInstructionsLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using ChatMessage = Microsoft.Extensions.AI.ChatMessage;

string goal = "Report the total of ORD-1001.";
Console.WriteLine($"Goal: {goal}");

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
[
    new ChatMessage(ChatRole.System, "You are a Northwind Retail agent. Always include the order total 32.08 for ORD-1001."),
    new ChatMessage(ChatRole.User, goal)
]);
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

The answer varies. The goal line must be printed. The answer must mention `32.08`.

## 7. Verification

1. Confirm the goal is printed.
2. Confirm the answer mentions `32.08`.
3. Confirm chat uses Groq, OpenAI, or Ollama.
