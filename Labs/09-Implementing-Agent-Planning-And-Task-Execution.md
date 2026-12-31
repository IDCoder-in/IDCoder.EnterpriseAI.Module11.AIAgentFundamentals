# Lab 09 – Implementing Agent Planning and Task Execution

## 1. Context

So far, the agent decided step by step. For larger goals, it helps to think **first**: which steps are needed, and in which order? This is **planning**.

> **Concept – a shopping list.** Without a list, you run through the supermarket five times. With a list, you see before you start what is missing, what it will cost, and somebody can say: "We do not need that." A plan is the list of the agent. The greatest advantage is: you can **check it before anything happens**.

| | Step by step (Labs 02–08) | Plan first |
|---|---|---|
| Good for | Short, unclear tasks | Longer tasks with several actions |
| You can check | Each step alone | The whole way in advance |
| If something changes | Reacts at once | Needs a new plan |

## 2. Goal

- Get a plan as data and not as text.
- Check a plan in C# before the execution.
- Execute it, and pass results from step to step.
- Make a new plan when a step fails.
- Know when a plan is unnecessary.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module11\Lab09
cd C:\LearnPath\Module11\Lab09
dotnet new console -n AgentPlanning -f net10.0
cd AgentPlanning
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.AskAsync(prompt)`, which sends one prompt and returns the text. Temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

### Step 2 – A plan as text or as data

> **Concept.** Ask a model for a plan, and you get a nice text. A program can do nothing with it. With a typed response and an `enum` for the actions, you get a list that C# can check and execute.

**Create:** `Planner.cs`

```csharp
using System.ComponentModel;
using System.Text.Json.Serialization;
using Microsoft.Extensions.AI;

[JsonConverter(typeof(JsonStringEnumConverter<Act>))]
public enum Act { CheckStock, CalculatePrice, ReserveItems, WriteMessage }

public sealed record PlanStep([property: Description("The action")] Act Action, [property: Description("Why this step is needed, in a few words")] string Reason);
public sealed record Plan([property: Description("The steps in the order of execution")] PlanStep[] Steps);

public static class Planner
{
    public static async Task<Plan?> CreateAsync(string goal, string extra = "")
    {
        ChatResponse<Plan> r = await Ai.Chat.GetResponseAsync<Plan>($"""
            Goal: {goal}

            Available actions:
            CheckStock = look if the products are available
            CalculatePrice = calculate the total price
            ReserveItems = reserve products for the customer. Only possible after CheckStock
            WriteMessage = write the answer to the customer. Always the last step

            Make a plan with only the actions that this goal needs. {extra}
            """, Ai.Options(maxTokens: 250));
        return r.TryGetResult(out Plan? plan) ? plan : null;
    }

    public static async Task RunAsync()
    {
        const string goal = "A customer wants to reserve 3 mugs and know the total price.";
        string text = await Ai.AskAsync($"Make a plan for this goal: {goal}", maxTokens: 120);
        Console.WriteLine($"AS TEXT\n{(text.Length > 260 ? text[..260] + "..." : text)}\n\nAS DATA");
        foreach (PlanStep s in (await CreateAsync(goal))?.Steps ?? []) Console.WriteLine($"   {s.Action,-15} {s.Reason}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Planner.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
AS TEXT
To create a plan for the customer's request to reserve 3 mugs and know the total price, we need to follow these steps:

### Step 1: Determine the Pricing Structure
First, we need to know the pricing structure for the mugs. This could be based on the material, ...

AS DATA
   CheckStock      To ensure that the customer can reserve 3 mugs, we need to verify if the products are available.
   ReserveItems    After confirming the availability, we can proceed to reserve the 3 mugs for the customer.
   CalculatePrice  To provide the total price, we need to calculate the cost of the reserved items.
   WriteMessage    Finally, we need to inform the customer of the total price after the reservation is confirmed and the price is calculated.
```

The text may be reasonable, but it contains actions that our program does not have. The data contains only the four allowed ones.

### Step 3 – Check the plan

> **Concept.** A plan is a **proposal**. Before the first action, C# checks the rules of your business: not too many steps, no reservation without a stock check, and the message at the end. We check prepared plans, so that you see each rule.

**Create:** `PlanCheck.cs`

```csharp
public static class PlanCheck
{
    public static string? Problem(Act[] plan)
    {
        if (plan.Length == 0) return "the plan is empty";
        if (plan.Length > 6) return "too many steps";
        if (plan.Distinct().Count() != plan.Length) return "a step appears twice";
        int stock = Array.IndexOf(plan, Act.CheckStock), reserve = Array.IndexOf(plan, Act.ReserveItems);
        if (reserve >= 0 && (stock < 0 || stock > reserve)) return "ReserveItems needs CheckStock before it";
        return plan[^1] == Act.WriteMessage ? null : "the last step must be WriteMessage";
    }

    public static async Task RunAsync()
    {
        foreach (var (label, plan) in new (string, Act[])[]
        {
            ("good", [Act.CheckStock, Act.CalculatePrice, Act.ReserveItems, Act.WriteMessage]),
            ("reserve first", [Act.ReserveItems, Act.CheckStock, Act.WriteMessage]),
            ("no message", [Act.CheckStock]),
            ("double", [Act.CheckStock, Act.CheckStock, Act.WriteMessage]),
            ("from the model", (await Planner.CreateAsync("A customer wants to reserve 3 mugs and know the total price."))?.Steps.Select(s => s.Action).ToArray() ?? [])
        })
            Console.WriteLine($"{label,-15} [{string.Join(", ", plan)}]\n   -> {Problem(plan) ?? "OK, may be executed"}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await PlanCheck.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
good            [CheckStock, CalculatePrice, ReserveItems, WriteMessage]
   -> OK, may be executed
reserve first   [ReserveItems, CheckStock, WriteMessage]
   -> ReserveItems needs CheckStock before it
no message      [CheckStock]
   -> the last step must be WriteMessage
double          [CheckStock, CheckStock, WriteMessage]
   -> a step appears twice
from the model  [CheckStock, ReserveItems, CalculatePrice, WriteMessage]
   -> OK, may be executed
```

### Step 4 – Execute the plan

> **Concept.** The execution is normal C#: one method for each action. The steps share a small **state** object. So the price step can use the number from the stock step. The model only writes the text at the end, from exact facts.

**Create:** `Executor.cs`

```csharp
using System.Globalization;

public sealed class JobState
{
    public string Product { get; init; } = "mug";
    public int Quantity { get; init; } = 3;
    public int InStock { get; set; }
    public decimal Total { get; set; }
    public bool Reserved { get; set; }
    public string Message { get; set; } = "";
}

public static class Executor
{
    private static readonly Dictionary<string, (int Stock, decimal Price)> Shop = new() { ["mug"] = (5, 7.08m), ["kettle"] = (0, 49.90m) };

    // Returns null if everything is fine, otherwise the reason of the failure.
    public static async Task<string?> RunStepAsync(Act action, JobState s)
    {
        switch (action)
        {
            case Act.CheckStock:
                s.InStock = Shop[s.Product].Stock;
                return s.InStock >= s.Quantity ? null : $"only {s.InStock} of {s.Quantity} {s.Product}s in stock";
            case Act.CalculatePrice: s.Total = s.Quantity * Shop[s.Product].Price; return null;
            case Act.ReserveItems: s.Reserved = true; return null;
            default:
                string facts = $"product: {s.Quantity} x {s.Product}; reserved: {(s.Reserved ? "yes" : "no")}; in stock: {s.InStock}" + (s.Total > 0 ? $"; total price: {s.Total.ToString("0.00", CultureInfo.InvariantCulture)}" : "");
                s.Message = await Ai.AskAsync($"Facts: {facts}\n\nWrite one or two short sentences to the customer with these facts. No greeting, no other facts.", maxTokens: 80);
                return null;
        }
    }

    public static async Task RunAsync()
    {
        JobState state = new();
        foreach (Act step in new[] { Act.CheckStock, Act.CalculatePrice, Act.ReserveItems, Act.WriteMessage })
            Console.WriteLine($"{step,-15} {(await RunStepAsync(step, state) is string problem ? "FAILED: " + problem : "ok")}");
        Console.WriteLine($"message: {state.Message.ReplaceLineEndings(" ")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Executor.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
CheckStock      ok
CalculatePrice  ok
ReserveItems    ok
WriteMessage    ok
message: With your selection of 3 x mugs, there are 5 in stock, and the total price is 21.24, we have reserved this for you.
```

### Step 5 – When a step fails: a new plan

> **Concept.** The kettle is sold out. To continue with the old plan makes no sense, because you would reserve nothing. The agent gets the **reason** and makes a new plan for the rest. Allow this only a limited number of times.

**Create:** `Replan.cs`

```csharp
public static class Replan
{
    public static async Task RunAsync()
    {
        JobState state = new() { Product = "kettle", Quantity = 2 };
        string extra = "";
        for (int attempt = 1; attempt <= 2; attempt++)
        {
            Act[] plan = (await Planner.CreateAsync("A customer wants to reserve 2 kettles and know the total price.", extra))?.Steps.Select(s => s.Action).ToArray() ?? [];
            if (attempt == 2) plan = plan.Where(a => a is not (Act.CheckStock or Act.ReserveItems)).ToArray();        // C# makes sure: nothing is reserved
            if (PlanCheck.Problem(plan) is string wrong) { Console.WriteLine($"plan {attempt} rejected: {wrong}"); plan = [Act.WriteMessage]; }
            Console.WriteLine($"plan {attempt}: {string.Join(" -> ", plan)}");

            string? failure = null;
            foreach (Act step in plan)
                if ((failure = await Executor.RunStepAsync(step, state)) is not null) { Console.WriteLine($"   {step} failed: {failure}"); break; }
            if (failure is null) { Console.WriteLine($"message: {state.Message.ReplaceLineEndings(" ")}"); return; }
            extra = $"Important: {failure}. A reservation is not possible. Only inform the customer.";
        }
        Console.WriteLine("Two plans failed: hand over to a person.");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Replan.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
plan 1: CheckStock -> ReserveItems -> CalculatePrice -> WriteMessage
   CheckStock failed: only 0 of 2 kettles in stock
plan 2: WriteMessage
message: I'm sorry, but it seems that our product is out of stock. We don't have any kettles available at the moment.
```

Look at the line with the comment "C# makes sure". We **tell** the model that no reservation is possible, and we also **enforce** it. Never rely on only the first.

### Step 6 – When is a plan worth it?

> **Concept.** A plan is one more model call, and it can be wrong. For a goal with one or two steps, it only makes things slower.

**Create:** `WorthIt.cs`

```csharp
public static class WorthIt
{
    public static Task RunAsync()
    {
        foreach (var (task, steps, risky) in new[] { ("What does a mug cost?", 1, false), ("Cancel my order and refund it", 2, true), ("Organise a tea party for 30 guests", 7, false) })
            Console.WriteLine($"{(steps <= 2 && !risky ? "no plan, call the tool" : risky ? "plan, check, ask a person" : "plan and check"),-26} {task}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await WorthIt.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
no plan, call the tool     What does a mug cost?
plan, check, ask a person  Cancel my order and refund it
plan and check             Organise a tea party for 30 guests
```

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await Planner.RunAsync();
if (only is "all" or "2") await PlanCheck.RunAsync();
if (only is "all" or "3") await Executor.RunAsync();
if (only is "all" or "4") await Replan.RunAsync();
if (only is "all" or "5") await WorthIt.RunAsync();
```

## 6. Expected Output

The reasons and messages depend on the model. The checks in part 2 are exact for the first four plans.

**Common mistakes**

| Mistake | Better |
|---|---|
| Executing a plan without a check | Rules in C# |
| Free text as an action | An `enum` with the possible actions |
| Following the plan although a step failed | Stop, and plan again |
| Endless new plans | A maximum, then a person |

## 7. Verification

1. Part 2: three plans are rejected for three reasons.
2. Part 3: 3 x 7.08 = 21.24 is in the message.
3. Part 4: nothing is reserved.
4. **Try it.** Add the action `OfferAlternative` and allow it in the second plan.
5. **Think.** Your goals are always the same. Do you need a planner? (No. Write the steps in C#, see Lab 12.)

**Key takeaways**

- A plan as data can be checked before anything happens.
- The model proposes, and C# checks and executes.
- After a failure: new plan, limited, then a person.

Next: [Lab 10 – Implementing Approval-Based Agent Actions](10-Implementing-Approval-Based-Agent-Actions.md)
