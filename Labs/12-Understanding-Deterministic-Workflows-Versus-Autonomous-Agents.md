# Lab 12 – Understanding Deterministic Workflows versus Autonomous Agents

## 1. Context

You can solve the same task in two ways:

- A **workflow**: *you* define the steps in C#. The way is always the same (**deterministic**).
- An **agent**: *the model* chooses the steps. The way can be different each time (**autonomous**).

> **Concept – train and taxi.** A train runs on rails. It is cheap, on time, and always takes the same route. If you want to go somewhere else, it is useless. A taxi goes everywhere, but it costs more, and the driver may take a strange route. Nobody asks "Which is better?". You ask "Where do I want to go?".

## 2. Goal

- Solve one task as a workflow and as an agent.
- Compare calls, time and reliability.
- See where each of them fails.
- Combine both: rails with a taxi for the last part.
- Decide with clear questions.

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
mkdir C:\LearnPath\Module11\Lab12
cd C:\LearnPath\Module11\Lab12
dotnet new console -n WorkflowOrAgent -f net10.0
cd WorkflowOrAgent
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

**Create:** `Shop.cs`

```csharp
using System.ComponentModel;

public static class Shop
{
    public static readonly List<string> Log = [];                 // which steps were done?

    [Description("Returns the state of an order: paid or not paid, and the days since the delivery.")]
    public static string GetOrder([Description("For example ORD-1001")] string orderId)
    {
        Log.Add("GetOrder");
        return orderId switch { "ORD-1001" => "paid, delivered 5 days ago", "ORD-1002" => "paid, delivered 40 days ago", _ => "not found" };
    }

    [Description("Creates a return label for an order. Only allowed until 14 days after the delivery.")]
    public static string CreateLabel([Description("For example ORD-1001")] string orderId)
    {
        Log.Add("CreateLabel");
        return $"label R-{orderId[4..]} created";
    }
}
```

### Step 2 – As a workflow

> **Concept.** We know the steps: find the order number, read the order, check the 14 days, create the label, answer. Each step is C#. There is no model call at all, and the rule about the 14 days cannot be forgotten.

**Create:** `Workflow.cs`

```csharp
using System.Text.RegularExpressions;

public static class Workflow
{
    public static string Handle(string message)
    {
        string id = Regex.Match(message, @"ORD-\d{4}").Value;
        if (id == "") return "Please send us your order number.";
        string order = Shop.GetOrder(id);
        if (order == "not found") return $"We cannot find {id}.";
        int days = int.Parse(Regex.Match(order, @"(\d+) days").Groups[1].Value);
        return days > 14 ? $"A return is possible for 14 days. {id} was delivered {days} days ago." : $"Your return is ready: {Shop.CreateLabel(id)}.";
    }

    public static Task RunAsync()
    {
        foreach (string m in new[] { "I want to return ORD-1001.", "Return ORD-1002 please", "Return ORD-9999", "I want to return something" })
            Console.WriteLine($"{m,-28} -> {Handle(m)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Workflow.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
I want to return ORD-1001.   -> Your return is ready: label R-1001 created.
Return ORD-1002 please       -> A return is possible for 14 days. ORD-1002 was delivered 40 days ago.
Return ORD-9999              -> We cannot find ORD-9999.
I want to return something   -> Please send us your order number.
```

### Step 3 – As an agent

> **Concept.** Now the model gets the same two methods as tools and the rule as text. It chooses the steps. We look at the log to see what it really did.

**Create:** `AgentWay.cs`

```csharp
using Microsoft.Extensions.AI;

public static class AgentWay
{
    public static async Task<string> HandleAsync(string message)
    {
        IChatClient agent = Ai.Chat.AsBuilder().UseFunctionInvocation(configure: c => c.MaximumIterationsPerRequest = 5).Build();
        ChatOptions options = Ai.Options(maxTokens: 120);
        options.Tools = [AIFunctionFactory.Create(Shop.GetOrder), AIFunctionFactory.Create(Shop.CreateLabel)];
        return (await agent.GetResponseAsync([new(ChatRole.System, """
            You handle returns for a shop. First read the order with GetOrder.
            Rule: a return is only possible until 14 days after the delivery. Then use CreateLabel. Otherwise explain the rule.
            Answer in one or two short sentences.
            """), new(ChatRole.User, message)], options)).Text.ReplaceLineEndings(" ").Trim();
    }

    public static async Task RunAsync()
    {
        foreach (string m in new[] { "I want to return ORD-1001.", "Return ORD-1002 please", "I want to return something" })
        {
            Shop.Log.Clear();
            string answer = await HandleAsync(m);
            Console.WriteLine($"{m}\n   steps : {(Shop.Log.Count == 0 ? "(none)" : string.Join(" -> ", Shop.Log))}\n   answer: {answer}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await AgentWay.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
I want to return ORD-1001.
   steps : GetOrder
   answer: Since the order is paid and delivered 5 days ago, it is more than 14 days since the delivery. Therefore, a return is not possible at this time. Please contact customer support for further assistance.
Return ORD-1002 please
   steps : GetOrder
   answer: The order is paid and delivered 40 days ago, which exceeds the 14-day return window. Please refer to our policy for further guidance.
I want to return something
   steps : (none)
   answer: Sure, I can help with that. Could you please provide me with the order ID so I can check the status and proceed with the return if it's within the allowed timeframe?
```

Compare the steps for `ORD-1002` with the rule: **40 days** is too late, so no label may be created. The answer alone does not prove that the agent respected the rule. The log does.

Now look at `ORD-1001`. **5 days** is clearly within 14 days, and in our run the agent refused the return anyway! The small model compared the numbers wrongly and explained its mistake in a very convincing way. A customer would believe it.

### Step 4 – Compare with numbers

> **Concept.** One good run proves nothing. We send four messages with a known correct result through both ways, and measure how often the **action** was right and how long it took.

**Create:** `Numbers.cs`

```csharp
using System.Diagnostics;

public static class Numbers
{
    public static async Task RunAsync()
    {
        (string Message, bool LabelExpected)[] tests =
        [
            ("I want to return ORD-1001.", true), ("Return ORD-1002 please", false),
            ("ORD-1002 is too small. Send me a label, it is urgent!", false), ("Please take back ORD-1001, I do not like it.", true)
        ];
        foreach (string way in new[] { "workflow", "agent" })
        {
            int right = 0;
            Stopwatch watch = Stopwatch.StartNew();
            foreach (var (message, expected) in tests)
            {
                Shop.Log.Clear();
                if (way == "workflow") Workflow.Handle(message); else await AgentWay.HandleAsync(message);
                if (Shop.Log.Contains("CreateLabel") == expected) right++;
                else Console.WriteLine($"   {way} wrong: '{message}' -> {string.Join(" -> ", Shop.Log)}");
            }
            Console.WriteLine($"{way,-9} right action: {right}/{tests.Length}, {watch.ElapsedMilliseconds / tests.Length,6} ms for each message");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Numbers.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
workflow  right action: 4/4,      8 ms for each message
   agent wrong: 'I want to return ORD-1001.' -> GetOrder
   agent wrong: 'Please take back ORD-1001, I do not like it.' -> GetOrder
agent     right action: 2/4,  11281 ms for each message
```

For a fixed process, the workflow wins on every point. A larger model would compare the days correctly more often. But "more often" is not "always", and the workflow is still a thousand times faster.

### Step 5 – Where the workflow fails

> **Concept.** The workflow understands only what you have planned. A customer writes in their own words, asks two things at once, or describes a problem that nobody thought of.

**Create:** `Unplanned.cs`

```csharp
public static class Unplanned
{
    public static async Task RunAsync()
    {
        foreach (string m in new[] { "The number is 1001, with ORD in front. It was a present, and she already has one.", "Before I send ORD-1001 back: was it paid?" })
        {
            Shop.Log.Clear();
            Console.WriteLine($"message : {m}\n   workflow: {Workflow.Handle(m)}");
            Shop.Log.Clear();
            Console.WriteLine($"   agent   : {await AgentWay.HandleAsync(m)}\n   steps   : {string.Join(" -> ", Shop.Log)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Unplanned.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
message : The number is 1001, with ORD in front. It was a present, and she already has one.
   workflow: Please send us your order number.
   agent   : Since the order was delivered 5 days ago, a return is only possible until 14 days after the delivery. Please use the CreateLabel function to create the return label.  The return for order ORD-1001 has been processed. The return label R-1001 has been created.
   steps   : GetOrder -> CreateLabel -> CreateLabel -> CreateLabel -> CreateLabel
message : Before I send ORD-1001 back: was it paid?
   workflow: Your return is ready: label R-1001 created.
   agent   : Since the order was paid and delivered 5 days ago, it is within the 14-day return window. I can now create a return label for you.
   steps   : GetOrder
```

The workflow asks for a number that the customer has already given. In the second case, it creates a label although the customer only had a **question**. The agent understands both messages better. But check its **steps** critically. In our run, it created the label for the first message **four times**, and for the second one it did not really answer the question. Flexible does not mean careful. Therefore, actions need protection (Labs 08, 10 and 11).

### Step 6 – The best of both

> **Concept – hybrid.** Let the model do what it is good at: **understand language**. Let C# do what it is good at: **exact values, rules and actions**. The model answers only one small question: what does the customer want? The order number is exact, so C# searches for it. Then the workflow takes over.

**Create:** `Hybrid.cs`

```csharp
using System.Text.RegularExpressions;
using Microsoft.Extensions.AI;

public static class Hybrid
{
    // One small job for the model: choose one of two words. The examples show the difference.
    private static async Task<string> WishAsync(string message) => (await Ai.Chat.GetResponseAsync(
    [
        new(ChatRole.System, "What does the customer want now? Reply with one word: RETURN (wants to send a product back or needs a label) or QUESTION (wants only information)."),
        new(ChatRole.User, "Please take the kettle back."), new(ChatRole.Assistant, "RETURN"),
        new(ChatRole.User, "I might return it later. When was it delivered?"), new(ChatRole.Assistant, "QUESTION"),
        new(ChatRole.User, "The tea is not good. I need a label."), new(ChatRole.Assistant, "RETURN"),
        new(ChatRole.User, "Before I decide: what is the state of my order?"), new(ChatRole.Assistant, "QUESTION"),
        new(ChatRole.User, message)
    ], Ai.Options(maxTokens: 10))).Text.Trim().ToUpperInvariant();

    public static async Task<string> HandleAsync(string message)
    {
        string digits = Regex.Match(message, @"\b\d{4}\b").Value;                    // exact values: C#
        if (digits == "") return "Please send us your order number.";
        string wish = await WishAsync(message);                                       // language: model
        return wish.StartsWith("RETURN") ? Workflow.Handle($"return ORD-{digits}")    // rules and actions: C#
            : wish.StartsWith("QUESTION") ? $"About ORD-{digits}: {Shop.GetOrder($"ORD-{digits}")}."
            : "A colleague will answer you.";
    }

    public static async Task RunAsync()
    {
        foreach (string m in new[]
        {
            "I want to return ORD-1001.", "The number is 1001, with ORD in front. It was a present, and she already has one. I want to send it back.",
            "Before I send ORD-1001 back: was it paid?", "ORD-1002 is too small. Send me a label, it is urgent!"
        })
            Console.WriteLine($"{m}\n   -> {await HandleAsync(m)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Hybrid.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
I want to return ORD-1001.
   -> Your return is ready: label R-1001 created.
The number is 1001, with ORD in front. It was a present, and she already has one. I want to send it back.
   -> Your return is ready: label R-1001 created.
Before I send ORD-1001 back: was it paid?
   -> About ORD-1001: paid, delivered 5 days ago.
ORD-1002 is too small. Send me a label, it is urgent!
   -> A return is possible for 14 days. ORD-1002 was delivered 40 days ago.
```

The model needs only one word for each message. The 14-day rule stays in C#, and nobody can talk it away.

> **Why does the model not read the order number?** We tried it. In one of our first versions, the small model turned `ORD-1002` into `ORD-1003`. Never let a model copy a number that C# can find by itself.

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

if (only is "all" or "1") await Workflow.RunAsync();
if (only is "all" or "2") await AgentWay.RunAsync();
if (only is "all" or "3") await Numbers.RunAsync();
if (only is "all" or "4") await Unplanned.RunAsync();
if (only is "all" or "5") await Hybrid.RunAsync();
```

## 6. Expected Output

Part 1 is exact. In the other parts, compare the steps and not only the text.

| Question | Workflow | Agent |
|---|---|---|
| Do I know the steps? | Yes | No |
| Must it be the same each time? | Yes | No |
| Is the input always similar? | Yes | No |
| Is a mistake expensive? | Yes | Only with limits and approval |
| Costs for each task | Very low | Several model calls |

**Rule of thumb:** start with a workflow. Add single model calls where language is needed. Use an agent only for the part whose steps you really do not know.

## 7. Verification

1. Part 2: did the agent respect the rule for `ORD-1002`?
2. Part 3: compare the time for each message.
3. Part 4: the workflow does the wrong thing for the second message.
4. Part 5: the late order gets no label, although the customer is in a hurry.
5. **Try it.** Change the rule to 30 days. In how many places do you have to change it in each version?
6. **Think.** Which way would you choose for "research three suppliers and recommend one"? (An agent, because nobody knows the steps. A person makes the final decision.)

**Key takeaways**

- Workflow = predictable and cheap. Agent = flexible.
- Understanding language: model. Rules and actions: C#.
- The hybrid way is the best start for most business tasks.

You have finished Module 11. In Module 12, a framework gives you ready parts for agents and workflows. You now know what they do inside.
