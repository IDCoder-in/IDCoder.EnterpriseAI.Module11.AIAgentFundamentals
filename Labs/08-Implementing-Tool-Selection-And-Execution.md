# Lab 08 – Implementing Tool Selection and Execution

## 1. Context

With one tool, there is nothing to choose. Real agents have ten, twenty or more. Then two new questions appear:

1. **Selection** (the model): which tool fits this goal?
2. **Execution** (your code): may this call really run, and with these values?

> **Concept – a workshop.** A good workshop has few, clearly labelled tools on the wall. If 80 tools lie in one box, you take the wrong one. And the master checks before an apprentice switches on the saw. The **label** helps to choose, and the **master** makes it safe.

## 2. Goal

- Watch the model choose between several tools.
- See how similar tools confuse it.
- Offer only the tools that fit the topic.
- Force or forbid tool use.
- Check each call in C# before it runs.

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
mkdir C:\LearnPath\Module11\Lab08
cd C:\LearnPath\Module11\Lab08
dotnet new console -n ToolSelection -f net10.0
cd ToolSelection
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

**Create:** `Chooser.cs`

```csharp
using System.Text.Json;
using Microsoft.Extensions.AI;

public static class Chooser
{
    // Asks the model for ONE decision and does not run anything.
    public static async Task<List<FunctionCallContent>> ChooseAsync(string goal, IEnumerable<AITool> tools, ChatToolMode? mode = null)
    {
        ChatOptions options = Ai.Options(maxTokens: 120);
        options.Tools = [.. tools];
        options.ToolMode = mode;
        ChatResponse r = await Ai.Chat.GetResponseAsync([new(ChatRole.System, "You help in a shop. Choose the tool that fits the request."), new(ChatRole.User, goal)], options);
        return r.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>().ToList();
    }

    public static string Show(List<FunctionCallContent> calls) =>
        calls.Count == 0 ? "(no tool)" : string.Join(" + ", calls.Select(c => $"{c.Name} {JsonSerializer.Serialize(c.Arguments)}"));

    public static AIFunction Tool(string name, string description) => AIFunctionFactory.Create((string value) => "ok", name, description);
}
```

### Step 2 – Choose from several tools

> **Concept.** The model compares the goal with all descriptions and chooses the nearest one. It can choose none, one or several. We only look at the **choice** here.

**Create:** `Choose.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Choose
{
    public static readonly AIFunction[] Tools =
    [
        Chooser.Tool("get_order_state", "Returns where an order is. value = order number"),
        Chooser.Tool("get_price", "Returns the price of a product. value = product name"),
        Chooser.Tool("get_opening_hours", "Returns the opening hours of the shop. value = day of the week"),
        Chooser.Tool("create_return", "Starts a return for an order. value = order number")
    ];

    public static async Task RunAsync()
    {
        foreach (string goal in new[] { "Where is ORD-1002?", "What does a mug cost?", "Can I come by on Saturday?", "I want to send ORD-1001 back.", "Thank you, bye!" })
            Console.WriteLine($"{goal,-32} -> {Chooser.Show(await Chooser.ChooseAsync(goal, Tools))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Choose.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Where is ORD-1002?               -> get_order_state {"order number":"ORD-1002"}
What does a mug cost?            -> get_price {"value":"mug"}
Can I come by on Saturday?       -> get_opening_hours {"day_of_week":"Saturday"}
I want to send ORD-1001 back.    -> create_return {"value":"ORD-1001"}
Thank you, bye!                  -> get_opening_hours {"value":"Monday"}
```

Check each line yourself. The first four **choices** are right. But the small model also made two typical mistakes:

- Some **parameter names** are wrong: `day_of_week` or `order number` instead of `value`. Such a call would fail.
- "Thank you, bye!" needs **no** tool, and the model chose one anyway.

Both mistakes are the reason for Step 6: never execute a call without checking it. (Larger models make these mistakes less often, but not never.)

### Step 3 – Similar tools

> **Concept.** If two descriptions sound alike, the choice becomes a lottery. The names say what makes the difference in **your** company, and the model does not know this. Write the difference into the description: "use this for X, **not** for Y".

**Create:** `SimilarTools.cs`

```csharp
using Microsoft.Extensions.AI;

public static class SimilarTools
{
    public static async Task RunAsync()
    {
        AIFunction[] unclear = [Chooser.Tool("get_data", "Gets order data."), Chooser.Tool("get_info", "Gets order information."), Chooser.Tool("lookup", "Looks up an order.")];
        AIFunction[] clear =
        [
            Chooser.Tool("get_order_state", "Returns where the parcel is now. Not for money questions. value = order number"),
            Chooser.Tool("get_order_invoice", "Returns the amount, the tax and the payment state. Not for delivery questions. value = order number"),
            Chooser.Tool("get_order_items", "Returns the list of products in an order. value = order number")
        ];
        foreach (string goal in new[] { "Did my payment for ORD-1001 arrive?", "Which products are in ORD-1001?", "Is ORD-1001 already on its way?" })
        {
            Console.WriteLine(goal);
            Console.WriteLine($"   unclear: {Chooser.Show(await Chooser.ChooseAsync(goal, unclear))}");
            Console.WriteLine($"   clear  : {Chooser.Show(await Chooser.ChooseAsync(goal, clear))}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await SimilarTools.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Did my payment for ORD-1001 arrive?
   unclear: lookup {"value":"ORD-1001"}
   clear  : get_order_invoice {"value":"ORD-1001"}
Which products are in ORD-1001?
   unclear: lookup {"value":"ORD-1001"}
   clear  : get_order_items {"value":"ORD-1001"}
Is ORD-1001 already on its way?
   unclear: lookup {"value":"ORD-1001"}
   clear  : get_order_state {"value":"ORD-1001"}
```

With the unclear tools, the model takes `lookup` for **every** question, also for the one about the payment. With the clear ones, it finds three different tools.

### Step 4 – Fewer tools for each request

> **Concept.** Each description costs tokens, and each additional tool is one more chance to be wrong. Group your tools by **topic**, and offer only the group that fits. Here a few key words decide. A small model call (Module 07, Lab 04) is possible too.

**Create:** `FewerTools.cs`

```csharp
using Microsoft.Extensions.AI;

public static class FewerTools
{
    private static readonly Dictionary<string, (string[] Words, AIFunction[] Tools)> Groups = new()
    {
        ["orders"] = (["order", "ORD-", "parcel"], [Chooser.Tool("get_order_state", "Returns where an order is."), Chooser.Tool("create_return", "Starts a return.")]),
        ["products"] = (["price", "cost", "stock"], [Chooser.Tool("get_price", "Returns a price."), Chooser.Tool("get_stock", "Returns the stock.")]),
        ["staff"] = (["holiday", "sick"], [Chooser.Tool("request_holiday", "Requests a holiday."), Chooser.Tool("report_sick", "Reports a sick day.")])
    };

    public static Task RunAsync()
    {
        AIFunction[] all = Groups.Values.SelectMany(g => g.Tools).ToArray();
        int Size(IEnumerable<AIFunction> tools) => tools.Sum(t => t.Name.Length + t.Description.Length + t.JsonSchema.GetRawText().Length) / 4;
        Console.WriteLine($"all tools: {all.Length}, about {Size(all)} tokens in every request");
        foreach (string goal in new[] { "Where is my parcel ORD-1002?", "What does a mug cost?" })
        {
            var picked = Groups.Where(g => g.Value.Words.Any(w => goal.Contains(w, StringComparison.OrdinalIgnoreCase))).SelectMany(g => g.Value.Tools).ToArray();
            Console.WriteLine($"{goal,-30} -> {string.Join(", ", picked.Select(t => t.Name))} (about {Size(picked)} tokens)");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await FewerTools.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
all tools: 6, about 165 tokens in every request
Where is my parcel ORD-1002?   -> get_order_state, create_return (about 57 tokens)
What does a mug cost?          -> get_price, get_stock (about 52 tokens)
```

A nice side effect: a customer can never reach the tools for the staff, because the agent does not even know them.

### Step 5 – Force or forbid

> **Concept – tool mode.** Normally the model decides (`Auto`). With `RequireAny` it **must** call a tool, and with `RequireSpecificFunction` a certain one. With `None` it may not call any, for example for the last answer.

**Create:** `ToolModes.cs`

```csharp
using Microsoft.Extensions.AI;

public static class ToolModes
{
    public static async Task RunAsync()
    {
        foreach (string goal in new[] { "Hello!", "What does a mug cost?" })
            foreach (var (name, mode) in new (string, ChatToolMode)[] { ("Auto", ChatToolMode.Auto), ("None", ChatToolMode.None), ("RequireAny", ChatToolMode.RequireAny) })
                Console.WriteLine($"{goal,-24} {name,-11} -> {Chooser.Show(await Chooser.ChooseAsync(goal, Choose.Tools, mode))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await ToolModes.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Hello!                   Auto        -> (no tool)
Hello!                   None        -> (no tool)
Hello!                   RequireAny  -> (no tool)
What does a mug cost?    Auto        -> get_price {"value":"mug"}
What does a mug cost?    None        -> get_price {"value":"mug"}
What does a mug cost?    RequireAny  -> get_price {"value":"mug"}
```

**Read the output critically.** The mode makes no difference here! With `None`, the model still calls a tool, and with `RequireAny` it still calls none for "Hello!". The local server (Ollama) **ignores** this setting. OpenAI and Groq respect it.

This is an important lesson: a setting in your code does not prove that the service supports it. Test it with **your** provider. If it is ignored, decide in C#:

- No tool allowed? Do not send any tools.
- A tool is needed? Check if a call came back, and repeat the request or call the method yourself.

And with a provider that respects the mode, remember: if you force a tool for "Hello!", the model must invent something.

### Step 6 – Check before you execute

> **Concept.** The model has chosen. Now your code is the master of the workshop. Three questions before each execution: Is the tool **on the list**? Do the arguments have the right **form**? Is the value within a **limit**? The result of a rejected call goes back to the model as text, so that it can correct itself.

**Create:** `SafeExecution.cs`

```csharp
using System.Text.RegularExpressions;

public static class SafeExecution
{
    private static readonly Dictionary<string, (Func<Dictionary<string, string>, string?> Check, Func<Dictionary<string, string>, string> Run)> Allowed = new()
    {
        ["get_order_state"] = (a => Regex.IsMatch(a.GetValueOrDefault("orderId", ""), @"^ORD-\d{4}$") ? null : "orderId must look like ORD-1001",
                               a => $"{a["orderId"]} is on its way"),
        ["give_discount"] = (a => decimal.TryParse(a.GetValueOrDefault("percent"), out decimal p) && p is > 0 and <= 10 ? null : "percent must be between 1 and 10",
                             a => $"discount of {a["percent"]} % saved")
    };

    public static string Execute(string tool, Dictionary<string, string> arguments)
    {
        if (!Allowed.TryGetValue(tool, out var t)) return $"error: tool '{tool}' does not exist. Available: {string.Join(", ", Allowed.Keys)}";
        return t.Check(arguments) is string problem ? $"error: {problem}" : t.Run(arguments);
    }

    public static Task RunAsync()
    {
        foreach (var (tool, args) in new (string, Dictionary<string, string>)[]
        {
            ("get_order_state", new() { ["orderId"] = "ORD-1001" }), ("get_order_state", new() { ["orderId"] = "1001; DROP TABLE" }), ("get_order_state", []),
            ("give_discount", new() { ["percent"] = "5" }), ("give_discount", new() { ["percent"] = "90" }), ("delete_customer", [])
        })
            Console.WriteLine($"{tool}({string.Join(", ", args.Select(a => $"{a.Key}={a.Value}"))})\n   -> {Execute(tool, args)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await SafeExecution.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
get_order_state(orderId=ORD-1001)
   -> ORD-1001 is on its way
get_order_state(orderId=1001; DROP TABLE)
   -> error: orderId must look like ORD-1001
get_order_state()
   -> error: orderId must look like ORD-1001
give_discount(percent=5)
   -> discount of 5 % saved
give_discount(percent=90)
   -> error: percent must be between 1 and 10
delete_customer()
   -> error: tool 'delete_customer' does not exist. Available: get_order_state, give_discount
```

The 90 % discount is a perfectly valid call in the right form. Only your **business rule** knows that it is wrong.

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

if (only is "all" or "1") await Choose.RunAsync();
if (only is "all" or "2") await SimilarTools.RunAsync();
if (only is "all" or "3") await FewerTools.RunAsync();
if (only is "all" or "4") await ToolModes.RunAsync();
if (only is "all" or "5") await SafeExecution.RunAsync();
```

## 6. Expected Output

Parts 3 and 5 are exact. The choices of the model can differ.

| Problem | Solution |
|---|---|
| Wrong tool | Clearer descriptions with "not for ..." |
| Tool for small talk | Fewer tools, a clear instruction |
| Wrong values | Check in C#, helpful error |
| Too many tools | Groups by topic |

**Common mistakes**

| Mistake | Better |
|---|---|
| Two tools that do nearly the same | Merge them, or explain the difference |
| Checks only in the prompt | Checks in C# |
| All tools for all users | Tools by role |

## 7. Verification

1. Part 1: compare each choice with your own.
2. Part 2: the clear tools are different for the three questions.
3. Part 5: four calls are rejected, each for another reason.
4. **Try it.** Add a tool `cancel_order` in part 1. Is "I want to send ORD-1001 back" still a return?
5. **Think.** Your agent has 60 tools. What do you do first? (Look at which ones are really used, then group them.)

**Key takeaways**

- The model selects by description, and C# decides about execution.
- Fewer and clearer tools beat many tools.
- Check name, form and business rule of each call.

Next: [Lab 09 – Implementing Agent Planning and Task Execution](09-Implementing-Agent-Planning-And-Task-Execution.md)
