# Lab 11 – Implementing Agent Error Handling

## 1. Context

Tools fail. An agent must catch the failure, report it, and continue with a fallback. This lab calls a missing order, catches the error, and falls back to `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `AgentErrorLab`.

The application must print the tool error and a fallback total of `32.08`.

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
mkdir C:\LearnPath\Module11\Lab11
cd C:\LearnPath\Module11\Lab11
dotnet new console -n AgentErrorLab -f net10.0
cd AgentErrorLab
```

### Step 2 – Replace Program.cs

```csharp
try
{
    Console.WriteLine($"Total: {GetOrderTotal("ORD-MISSING")}");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
    Console.WriteLine($"Fallback: {GetOrderTotal("ORD-1001")}");
}

static decimal GetOrderTotal(string orderId)
{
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
Error: Order ORD-MISSING was not found.
Fallback: 32.08
```

## 7. Verification

1. Confirm the missing order throws a handled error.
2. Confirm the fallback total is `32.08`.
3. Confirm the application exits successfully.
