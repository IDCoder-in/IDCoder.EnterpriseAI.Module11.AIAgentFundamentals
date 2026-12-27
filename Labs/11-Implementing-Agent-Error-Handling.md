# Lab 11 – Implementing Agent Error Handling

## 1. Context

Tools fail. An agent must catch the failure, report it, and continue with a fallback. This lab is deterministic so the recovery rule is visible without a model call. An agent would catch the same tool error, print it, and recover with `ORD-1001`.

This lab calls `ORD-MISSING` and `ORD-9999`, rejects an empty order id, succeeds for `ORD-1001`, and falls back after each failure.

## 2. Goal

Create a .NET 10 console application named `AgentErrorLab`.

The application must print each tool error, a fallback total of `32.08`, a successful `ORD-1001` lookup, and an empty-id rejection.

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
mkdir C:\LearnPath\Module11\Lab11
cd C:\LearnPath\Module11\Lab11
dotnet new console -n AgentErrorLab -f net10.0
cd AgentErrorLab
```

### Step 2 – Replace Program.cs

```csharp
Lookup("ORD-1001");
Lookup("ORD-MISSING");
Lookup("ORD-9999");
Lookup("   ");

static void Lookup(string orderId)
{
    Console.WriteLine($"Request: '{orderId}'");
    try
    {
        Console.WriteLine($"Total: {GetOrderTotal(orderId)}");
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine($"Error: {ex.Message}");
        Console.WriteLine($"Fallback: {GetOrderTotal("ORD-1001")}");
    }
}

static decimal GetOrderTotal(string orderId)
{
    if (string.IsNullOrWhiteSpace(orderId))
    {
        throw new InvalidOperationException("Order id was empty.");
    }

    if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
    {
        throw new InvalidOperationException($"Order {orderId} was not found.");
    }

    return 32.08m;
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
Request: 'ORD-1001'
Total: 32.08
Request: 'ORD-MISSING'
Error: Order ORD-MISSING was not found.
Fallback: 32.08
Request: 'ORD-9999'
Error: Order ORD-9999 was not found.
Fallback: 32.08
Request: '   '
Error: Order id was empty.
Fallback: 32.08
```

An agent would use the same rule: catch the tool error, keep the conversation alive, and recover with a known order.

## 7. Verification

1. Confirm `ORD-1001` prints total `32.08` with no error.
2. Confirm `ORD-MISSING` throws a handled error and falls back to `32.08`.
3. Confirm `ORD-9999` throws a handled error and falls back to `32.08`.
4. Confirm the empty order id is rejected and still falls back.
5. Confirm the application exits successfully.
