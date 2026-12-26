# Lab 02 – Building Your First AI Agent

## 1. Context

The first agent is a loop: receive a goal, call the model, and return the result. This lab builds that loop for a Northwind order question.

## 2. Goal

Create a .NET 10 console application named `FirstAgentLab`.

The application must print `Agent started` and a non-empty answer about `ORD-1001`.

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
mkdir C:\LearnPath\Module11\Lab02
cd C:\LearnPath\Module11\Lab02
dotnet new console -n FirstAgentLab -f net10.0
cd FirstAgentLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

Console.WriteLine("Agent started");
string answer = await RunAgentAsync("What is the total of ORD-1001? The total is 32.08.");
Console.WriteLine($"Answer: {answer}");

static async Task<string> RunAgentAsync(string goal)
{
    IChatClient chat = CreateChatClient();
    ChatResponse response = await chat.GetResponseAsync(goal);
    return response.Text;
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

The answer varies. The first line must be `Agent started`. The answer must be non-empty.

## 7. Verification

1. Confirm `Agent started` is printed.
2. Confirm the answer is not empty.
3. Confirm chat uses Groq, OpenAI, or Ollama.
