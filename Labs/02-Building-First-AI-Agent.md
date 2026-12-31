# Lab 02 – Building Your First AI Agent

## 1. Context

Libraries hide the agent loop behind one line. That is practical, but if something goes wrong, you must know what happens inside. In this lab you build the loop **by hand**. It is less code than you expect.

> **Concept – chef and kitchen helper.** The chef (model) never touches the fridge. They say: "Bring me the milk." The helper (your C# code) goes, brings it, and reports: "There is no milk left." The chef then decides again. The model gives orders, and your code does the work and reports back.

The conversation has four kinds of messages:

| Message | From | Content |
|---|---|---|
| System | You | Rules |
| User | User | Goal |
| Assistant | Model | Text **or** a request: "call tool X with Y" |
| Tool | Your C# code | The result of the tool |

## 2. Goal

- See that a tool request is only data, and nothing has happened yet.
- Write the loop: ask, run, report, ask again.
- Add a step limit.
- Print a protocol of each step.
- Replace your loop with the built-in one, and know what it does.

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
mkdir C:\LearnPath\Module11\Lab02
cd C:\LearnPath\Module11\Lab02
dotnet new console -n FirstAgent -f net10.0
cd FirstAgent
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

**Create:** `Tools.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class Tools
{
    [Description("Returns how many pieces of a product are in stock.")]
    public static int GetStock([Description("tea, mug or kettle")] string product) => product.ToLowerInvariant() switch { "tea" => 40, "mug" => 3, _ => 0 };

    [Description("Returns the price of one piece of a product.")]
    public static decimal GetPrice([Description("tea, mug or kettle")] string product) => product.ToLowerInvariant() switch { "tea" => 12.50m, "mug" => 7.08m, _ => 49.90m };

    public static readonly AIFunction[] All = [AIFunctionFactory.Create(GetStock), AIFunctionFactory.Create(GetPrice)];
}
```

### Step 2 – A tool request is only data

> **Concept.** We give the model the tool **descriptions**, but no automatic execution. The model cannot call C#. It returns a `FunctionCallContent`: the name of the tool and the arguments. If you do nothing with it, nothing happens.

**Create:** `OnlyRequest.cs`

```csharp
using System.Text.Json;
using Microsoft.Extensions.AI;

public static class OnlyRequest
{
    public static async Task RunAsync()
    {
        ChatOptions options = Ai.Options();
        options.Tools = [.. Tools.All];
        ChatResponse r = await Ai.Chat.GetResponseAsync("How many mugs are in stock?", options);

        Console.WriteLine($"text   : '{r.Text}'");
        foreach (FunctionCallContent call in r.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>())
            Console.WriteLine($"request: {call.Name} {JsonSerializer.Serialize(call.Arguments)}");
        Console.WriteLine($"finish : {r.FinishReason}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await OnlyRequest.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
text   : ''
request: GetStock {"product":"mug"}
finish : tool_calls
```

The text is empty, and the finish reason says `tool_calls`: "I am waiting for a result." Your code now has all the power. It can run the tool, refuse it, or ask a person first.

### Step 3 – The loop

> **Concept.** Four steps, repeated: (1) ask the model, (2) no request means finished, (3) run each requested tool, (4) add the results to the messages. The model sees the **whole list** each time, so it knows what it has already found out.

**Create:** `Agent.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Agent
{
    public static async Task<string> RunAsync(string goal, AIFunction[] tools, int maxSteps = 5, IChatClient? model = null)
    {
        List<ChatMessage> messages =
        [
            new(ChatRole.System, "You help in a shop. Use the tools for prices and stock. Never guess a number. Answer in one short sentence."),
            new(ChatRole.User, goal)
        ];
        ChatOptions options = Ai.Options();
        options.Tools = [.. tools];

        for (int step = 1; step <= maxSteps; step++)
        {
            ChatResponse response = await (model ?? Ai.Chat).GetResponseAsync(messages, options);   // 1. ask
            messages.AddRange(response.Messages);
            var calls = response.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>().ToList();
            if (calls.Count == 0) return response.Text.Trim();                                       // 2. finished

            foreach (FunctionCallContent call in calls)                                              // 3. run
            {
                AIFunction? tool = tools.FirstOrDefault(t => t.Name == call.Name);
                object? result = tool is null ? $"Unknown tool {call.Name}" : await tool.InvokeAsync(new(call.Arguments));
                Console.WriteLine($"   step {step}: {call.Name}({string.Join(", ", call.Arguments?.Values ?? [])}) = {result}");
                messages.Add(new(ChatRole.Tool, [new FunctionResultContent(call.CallId, result)]));  // 4. report
            }
        }
        return $"STOPPED after {maxSteps} steps without an answer.";
    }

    public static async Task RunAsync()
    {
        foreach (string goal in new[] { "How many mugs are in stock?", "What is the price of a mug, and how many are in stock?", "Hello!" })
        {
            Console.WriteLine($"goal: {goal}");
            Console.WriteLine($"   {await RunAsync(goal, Tools.All)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Agent.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
goal: How many mugs are in stock?
   step 1: GetStock(mug) = 3
   There are 3 mugs in stock.
goal: What is the price of a mug, and how many are in stock?
   step 1: GetPrice(mug) = 7.08
   step 1: GetStock(mug) = 3
   The price of a mug is $7.08 and there are 3 mugs in stock.
goal: Hello!
   Could you please specify what you would like to know or buy? I can help with checking prices, stock availability, or other product-related information.
```

**Read the output.** One goal needs one tool, another needs two, and a greeting needs none. The code is the same. Each result has the `CallId` of its request, so that the model can connect them.

### Step 4 – Why a limit is necessary

> **Concept.** What if a tool never gives a useful result? The model may try again, and again. Each round costs money. The step limit is your emergency brake. Here a tool always says "please call again". Many models give up after one or two attempts, but you cannot rely on that. So we test the limit with a **stubborn fake model**: a small class that always asks for the tool again. A fake like this is free, fast and always the same, which makes it perfect for tests.

**Create:** `StepLimit.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

// Not a real model: it answers every request with the same tool call.
public sealed class StubbornModel : IChatClient
{
    private int _n;
    public Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default) =>
        Task.FromResult(new ChatResponse(new ChatMessage(ChatRole.Assistant, [new FunctionCallContent($"call-{++_n}", options!.Tools![0].Name)])));
    public IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default) => throw new NotSupportedException();
    public object? GetService(Type serviceType, object? serviceKey = null) => null;
    public void Dispose() { }
}

public static class StepLimit
{
    [Description("Returns the current delivery time. If the result is 'busy', call this tool again.")]
    private static string GetDeliveryTime() => "busy, please call again";

    public static async Task RunAsync()
    {
        Console.WriteLine("goal: How long does delivery take?");
        Console.WriteLine($"   {await Agent.RunAsync("How long does delivery take?", [AIFunctionFactory.Create(GetDeliveryTime)], maxSteps: 4, model: new StubbornModel())}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await StepLimit.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
goal: How long does delivery take?
   step 1: GetDeliveryTime() = busy, please call again
   step 2: GetDeliveryTime() = busy, please call again
   step 3: GetDeliveryTime() = busy, please call again
   step 4: GetDeliveryTime() = busy, please call again
   STOPPED after 4 steps without an answer.
```

Without the limit, this program could run all night. A good limit is a little higher than the longest normal task needs.

### Step 5 – The built-in loop

> **Concept.** `UseFunctionInvocation()` contains the same loop, plus details such as parallel calls and error handling. Now you know what it does. You can also set its limit.

**Create:** `BuiltIn.cs`

```csharp
using Microsoft.Extensions.AI;

public static class BuiltIn
{
    public static async Task RunAsync()
    {
        IChatClient agent = Ai.Chat.AsBuilder()
            .UseFunctionInvocation(configure: c => c.MaximumIterationsPerRequest = 5)
            .Build();
        ChatOptions options = Ai.Options();
        options.Tools = [.. Tools.All];

        ChatResponse r = await agent.GetResponseAsync("What is the price of a mug, and how many are in stock? One short sentence.", options);
        foreach (ChatMessage m in r.Messages)
            Console.WriteLine($"{m.Role,-9} {string.Join(" + ", m.Contents.Select(c => c switch
            {
                FunctionCallContent f => $"request {f.Name}",
                FunctionResultContent f => $"result {f.Result}",
                TextContent t => $"text \"{t.Text.Trim()}\"",
                _ => c.GetType().Name
            }))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await BuiltIn.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
assistant text "" + request GetPrice + request GetStock
tool      result 7.08 + result 3
assistant text "The price of a mug is $7.08 and there are 3 mugs in stock."
```

`r.Messages` contains the whole way, not only the answer. Print it whenever an agent behaves strangely.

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

if (only is "all" or "1") await OnlyRequest.RunAsync();
if (only is "all" or "2") await Agent.RunAsync();
if (only is "all" or "3") await StepLimit.RunAsync();
if (only is "all" or "4") await BuiltIn.RunAsync();
```

## 6. Expected Output

The order of the tools and the wording depend on the model. The numbers must be 3 pieces and 7.08.

| Your own loop | Built-in loop |
|---|---|
| You see and control each step | Less code |
| Good for learning and special rules | Good for most projects |

**Common mistakes**

| Mistake | What happens |
|---|---|
| Not adding the assistant message with the request | The service rejects the tool result |
| Wrong `CallId` | The model cannot connect the result |
| No step limit | Endless loop, high cost |

## 7. Verification

1. Part 1: the text is empty, and nothing was executed.
2. Part 2: compare the number of steps for the three goals.
3. Part 3: the agent stops after 4 steps.
4. **Try it.** Remove the line `messages.AddRange(response.Messages)`. What does the service say?
5. **Try it.** Add a tool `GetDiscount(string product)` and ask for the reduced price. Who should calculate it? (A tool, not the model.)

6. **Think.** Why does the program and not the model stop after 4 steps? (A confused model would never stop itself. A limit in C# always works.)

**Key takeaways**

- A tool call is a request from the model. Your code decides.
- The loop: ask, run, report, repeat.
- Every loop needs a limit.

Next: [Lab 03 – Implementing Agent Instructions and Goals](03-Implementing-Agent-Instructions-And-Goals.md)
