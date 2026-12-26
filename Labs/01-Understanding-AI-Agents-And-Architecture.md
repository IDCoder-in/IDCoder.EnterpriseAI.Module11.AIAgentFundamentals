# Lab 01 – Understanding AI Agents and Their Architecture

## 1. Context

A chat completion answers one prompt. An agent keeps a goal, follows instructions, can call tools, and repeats until the goal is met.

This lab prints the agent architecture for a Northwind order assistant, then runs one agent turn for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `AgentArchitectureLab`.

The application must print the architecture stages and a non-empty agent answer about `ORD-1001`.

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
mkdir C:\LearnPath\Module11\Lab01
cd C:\LearnPath\Module11\Lab01
dotnet new console -n AgentArchitectureLab -f net10.0
cd AgentArchitectureLab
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

Console.WriteLine("Architecture: Goal");
Console.WriteLine("Architecture: Instructions");
Console.WriteLine("Architecture: Tools");
Console.WriteLine("Architecture: Memory");
Console.WriteLine("Architecture: Loop");

IChatClient chat = CreateChatClient();
ChatResponse response = await chat.GetResponseAsync(
[
    new ChatMessage(ChatRole.System, "You are a Northwind order agent. Answer from the known order ORD-1001 total 32.08."),
    new ChatMessage(ChatRole.User, "What is the total of ORD-1001?")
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

The architecture lines must include `Goal`, `Instructions`, `Tools`, `Memory`, and `Loop`. The answer varies and must be non-empty.

## 7. Verification

1. Confirm the five architecture stages are printed.
2. Confirm the answer is not empty.
3. Confirm chat uses Groq, OpenAI, or Ollama.
