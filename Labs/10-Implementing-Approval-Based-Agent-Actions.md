# Lab 10 – Implementing Approval-Based Agent Actions

## 1. Context

Sensitive actions such as refunds must wait for a person. This lab lets the agent propose a refund for `ORD-1001`, then runs the refund only after approval is `true`.

## 2. Goal

Create a .NET 10 console application named `AgentApprovalLab`.

The application must print the proposed action, refuse the refund when approval is `false`, and complete the refund when approval is `true`.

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
mkdir C:\LearnPath\Module11\Lab10
cd C:\LearnPath\Module11\Lab10
dotnet new console -n AgentApprovalLab -f net10.0
cd AgentApprovalLab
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
ChatResponse proposal = await chat.GetResponseAsync(
    "Propose a refund of 32.08 for ORD-1001. Reply with one sentence that includes ORD-1001.");
Console.WriteLine($"Proposal: {proposal.Text}");

Console.WriteLine($"Denied: {ExecuteRefund(approved: false)}");
Console.WriteLine($"Approved: {ExecuteRefund(approved: true)}");

static string ExecuteRefund(bool approved)
{
    if (!approved)
    {
        return "Refund blocked until a person approves ORD-1001.";
    }

    return "Refund completed for ORD-1001 total 32.08.";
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

The proposal varies. The denied line must say the refund is blocked. The approved line must contain `ORD-1001` and `32.08`.

## 7. Verification

1. Confirm the proposal is not empty.
2. Confirm the unapproved refund is blocked.
3. Confirm the approved refund completes for `ORD-1001`.
4. Confirm chat uses Groq, OpenAI, or Ollama.
