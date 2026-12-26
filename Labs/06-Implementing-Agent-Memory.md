# Lab 06 – Implementing Agent Memory

## 1. Context

An agent that forgets the previous turn cannot continue a support conversation. Memory stores earlier messages and sends them with the next request.

This lab asks about `ORD-1001`, then asks `What was that total?` using the stored history.

## 2. Goal

Create a .NET 10 console application named `AgentMemoryLab`.

The application must print a message count of at least `4` and a second answer that mentions `32.08` or `ORD-1001`.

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
mkdir C:\LearnPath\Module11\Lab06
cd C:\LearnPath\Module11\Lab06
dotnet new console -n AgentMemoryLab -f net10.0
cd AgentMemoryLab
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

List<ChatMessage> memory =
[
    new ChatMessage(ChatRole.System, "You are a Northwind order agent. Remember earlier totals.")
];

IChatClient chat = CreateChatClient();
memory.Add(new ChatMessage(ChatRole.User, "The total of ORD-1001 is 32.08."));
ChatResponse first = await chat.GetResponseAsync(memory);
memory.Add(new ChatMessage(ChatRole.Assistant, first.Text));
Console.WriteLine($"First: {first.Text}");

memory.Add(new ChatMessage(ChatRole.User, "What was that total?"));
ChatResponse second = await chat.GetResponseAsync(memory);
memory.Add(new ChatMessage(ChatRole.Assistant, second.Text));
Console.WriteLine($"Second: {second.Text}");
Console.WriteLine($"MessageCount: {memory.Count}");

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

The answers vary. `MessageCount` must be `5`. The second answer must mention `32.08` or `ORD-1001`.

## 7. Verification

1. Confirm both answers are not empty.
2. Confirm the message count is `5`.
3. Confirm the second answer mentions `32.08` or `ORD-1001`.
4. Confirm chat uses Groq, OpenAI, or Ollama.
