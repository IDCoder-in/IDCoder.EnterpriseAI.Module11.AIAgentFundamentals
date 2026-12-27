# Lab 07 – Implementing Agent Context Management

## 1. Context

Unbounded history overflows the **context window**. Context management keeps the system instruction and the latest turns, then drops older messages. This lab is deterministic so the trim rule is visible without a model call. An agent would apply the same rule before every model request.

This lab stores a Northwind conversation, trims with three keep limits, and shows the overflow case.

## 2. Goal

Create a .NET 10 console application named `AgentContextLab`.

The application must print the original count, trimmed counts for keep limits `3`, `1`, and `10`, and keep the system instruction in every result.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained. It does not call a chat model.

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
    new ChatMessage(ChatRole.User, "Which warehouse packed it?"),
    new ChatMessage(ChatRole.Assistant, "WH-NORTH packed ORD-1001."),
    new ChatMessage(ChatRole.User, "What is the SKU-TEA price?")
];

Console.WriteLine($"OriginalCount: {history.Count}");
PrintTrim(history, keepLatest: 3);
PrintTrim(history, keepLatest: 1);
PrintTrim(history, keepLatest: 10);
PrintTrim(
[
    new ChatMessage(ChatRole.System, "You are a Northwind order agent.")
], keepLatest: 3);

static void PrintTrim(List<ChatMessage> history, int keepLatest)
{
    List<ChatMessage> trimmed = TrimHistory(history, keepLatest);
    Console.WriteLine($"KeepLatest: {keepLatest}");
    Console.WriteLine($"TrimmedCount: {trimmed.Count}");
    foreach (ChatMessage message in trimmed)
    {
        Console.WriteLine($"{message.Role}: {message.Text}");
    }
}

static List<ChatMessage> TrimHistory(List<ChatMessage> history, int keepLatest)
{
    ChatMessage? system = history.FirstOrDefault(message => message.Role == ChatRole.System);
    List<ChatMessage> latest = history.Where(message => message.Role != ChatRole.System).TakeLast(keepLatest).ToList();
    if (system is null)
    {
        return latest;
    }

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
OriginalCount: 8
KeepLatest: 3
TrimmedCount: 4
system: You are a Northwind order agent.
user: Which warehouse packed it?
assistant: WH-NORTH packed ORD-1001.
user: What is the SKU-TEA price?
KeepLatest: 1
TrimmedCount: 2
system: You are a Northwind order agent.
user: What is the SKU-TEA price?
KeepLatest: 10
TrimmedCount: 8
system: You are a Northwind order agent.
user: Hello
assistant: How can I help?
user: What is the total of ORD-1001?
assistant: The total is 32.08.
user: Which warehouse packed it?
assistant: WH-NORTH packed ORD-1001.
user: What is the SKU-TEA price?
KeepLatest: 3
TrimmedCount: 1
system: You are a Northwind order agent.
```

`KeepLatest: 3` is the overflow case: older turns are dropped. `KeepLatest: 10` does not overflow, so every message is kept. The system-only history stays at count `1`.

## 7. Verification

1. Confirm the original count is `8`.
2. Confirm keep `3` prints trimmed count `4` and keeps the latest user question.
3. Confirm keep `1` prints trimmed count `2`.
4. Confirm keep `10` prints trimmed count `8`.
5. Confirm the system-only history prints trimmed count `1`.
6. Confirm the system instruction is kept in every trim.
