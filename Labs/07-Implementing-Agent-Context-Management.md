# Lab 07 – Implementing Agent Context Management

## 1. Context

Unbounded history wastes tokens. Context management keeps the system instruction and the latest turns, then drops older messages.

This lab stores five messages, trims to the last three plus the system instruction, and prints the kept count.

## 2. Goal

Create a .NET 10 console application named `AgentContextLab`.

The application must print the original count and a trimmed count of `4`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module11\Lab07
cd C:\LearnPath\Module11\Lab07
dotnet new console -n AgentContextLab -f net10.0
cd AgentContextLab
dotnet add package Microsoft.Extensions.AI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using Microsoft.Extensions.AI;

List<ChatMessage> history =
[
    new ChatMessage(ChatRole.System, "You are a Northwind order agent."),
    new ChatMessage(ChatRole.User, "Hello"),
    new ChatMessage(ChatRole.Assistant, "How can I help?"),
    new ChatMessage(ChatRole.User, "What is the total of ORD-1001?"),
    new ChatMessage(ChatRole.Assistant, "The total is 32.08."),
    new ChatMessage(ChatRole.User, "Which warehouse packed it?")
];

Console.WriteLine($"OriginalCount: {history.Count}");
List<ChatMessage> trimmed = TrimHistory(history, keepLatest: 3);
Console.WriteLine($"TrimmedCount: {trimmed.Count}");
foreach (ChatMessage message in trimmed)
{
    Console.WriteLine($"{message.Role}: {message.Text}");
}

static List<ChatMessage> TrimHistory(List<ChatMessage> history, int keepLatest)
{
    ChatMessage system = history.First(message => message.Role == ChatRole.System);
    IEnumerable<ChatMessage> latest = history.Where(message => message.Role != ChatRole.System).TakeLast(keepLatest);
    return [system, .. latest];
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

```text
OriginalCount: 6
TrimmedCount: 4
system: You are a Northwind order agent.
user: What is the total of ORD-1001?
assistant: The total is 32.08.
user: Which warehouse packed it?
```

## 7. Verification

1. Confirm the original count is `6`.
2. Confirm the trimmed count is `4`.
3. Confirm the system instruction is kept.
4. Confirm the latest user question is kept.
