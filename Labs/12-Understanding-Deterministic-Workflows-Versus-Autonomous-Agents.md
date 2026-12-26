# Lab 12 – Understanding Deterministic Workflows versus Autonomous Agents

## 1. Context

A deterministic workflow always runs the same steps. An autonomous agent chooses the next action. This lab runs both for `ORD-1001` and prints the path each one took.

## 2. Goal

Create a .NET 10 console application named `WorkflowVersusAgentLab`.

The application must print the deterministic steps and a non-empty agent answer.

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
mkdir C:\LearnPath\Module11\Lab12
cd C:\LearnPath\Module11\Lab12
dotnet new console -n WorkflowVersusAgentLab -f net10.0
cd WorkflowVersusAgentLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

Console.WriteLine("Workflow: lookup ORD-1001");
Console.WriteLine("Workflow: total 32.08");
Console.WriteLine("Workflow: warehouse WH-NORTH");

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
    "You are an autonomous Northwind agent. Decide what to report for ORD-1001. Include the total 32.08.");
Console.WriteLine($"Agent: {response.Text}");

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

The workflow lines are fixed and must include `32.08` and `WH-NORTH`. The agent answer varies and must be non-empty.

## 7. Verification

1. Confirm the deterministic workflow prints the same three steps.
2. Confirm the agent answer is not empty.
3. Confirm chat uses Groq, OpenAI, or Ollama.
