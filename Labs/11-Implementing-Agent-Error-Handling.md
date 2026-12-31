# Lab 11 – Implementing Agent Error Handling

## 1. Context

Something always fails: a database is slow, an order does not exist, a model calls a tool with a wrong value. A normal program stops with an exception. An agent can do more: it can **read** the error and choose another way. But only if you give it the error in the right form.

> **Concept – a travel guide.** The museum is closed. A bad guide goes home. Another bad guide knocks on the door for three hours. A good one says: "It is closed today. Shall we visit the castle?" So a good agent needs two abilities: **find another way** and **know when to stop**.

| Error | Example | Right reaction |
|---|---|---|
| **Temporary** | Timeout, service busy | Try again, a few times |
| **Permanent** | Order does not exist | Do not repeat. Ask or explain |
| **Wrong use** | Wrong argument | Tell the model how it is right |
| **Unknown** | Bug | Log, stop, inform a person |

## 2. Goal

- Compare a crash with an error that the agent can read.
- Repeat only errors that can disappear.
- Use a second source if the first one fails.
- Stop an agent that repeats itself.
- Give an honest answer at the end.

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
mkdir C:\LearnPath\Module11\Lab11
cd C:\LearnPath\Module11\Lab11
dotnet new console -n AgentErrors -f net10.0
cd AgentErrors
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

### Step 2 – Crash or readable error

> **Concept.** A tool throws an exception. If nobody catches it, the user sees nothing. If you return the complete exception text, the user may see internal secrets. The third way: write the details into the **log**, and return a short, safe sentence to the model.

**Create:** `ReadableError.cs`

```csharp
using Microsoft.Extensions.AI;

public static class ReadableError
{
    private static string Database(string orderId) => throw new InvalidOperationException("Login failed for user 'sa' on server SQL-07");

    private static string Safe(string orderId)
    {
        try { return Database(orderId); }
        catch (Exception ex)
        {
            Console.WriteLine($"   log  : {ex.GetType().Name}: {ex.Message}");                      // for the developer
            return "error: the order system is not available. Tell the customer to try again later."; // for the model
        }
    }

    public static async Task RunAsync()
    {
        try { Database("ORD-1001"); }
        catch (Exception ex) { Console.WriteLine($"without: the program stops with {ex.GetType().Name}"); }

        Console.WriteLine("with:");
        IChatClient agent = Ai.Chat.AsBuilder().UseFunctionInvocation().Build();
        ChatOptions options = Ai.Options(maxTokens: 80);
        options.Tools = [AIFunctionFactory.Create(Safe, "get_order", "Returns the state of an order.")];
        ChatResponse r = await agent.GetResponseAsync([new(ChatRole.System, "Answer in one short sentence."), new(ChatRole.User, "Where is my order ORD-1001?")], options);
        Console.WriteLine($"   agent: {r.Text.Trim()}\n   contains 'SQL-07': {r.Text.Contains("SQL-07")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await ReadableError.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
without: the program stops with InvalidOperationException
with:
   log  : InvalidOperationException: Login failed for user 'sa' on server SQL-07
   agent: It seems that the order system is not available at the moment. I recommend trying again later.
   contains 'SQL-07': False
```

> The built-in loop also catches exceptions and returns only a general error to the model. That is safe, but the model learns nothing from it. Your own sentence is better.

### Step 3 – Try again, but not always

> **Concept – retry with a growing pause.** A timeout can be gone in a second, so wait a little and try again: 100 ms, 200 ms, 400 ms. An order that does not exist will not exist in a second either, so repeating is useless. And be careful with **actions**: if a refund answers with a timeout, it may have worked. Repeat it only if the action has a unique key that prevents a double execution.

**Create:** `Retry.cs`

```csharp
public static class Retry
{
    public static async Task<string> RunAsync(Func<int, string> action, int attempts = 3)
    {
        for (int i = 1; ; i++)
        {
            try { return action(i); }
            catch (TimeoutException) when (i < attempts)
            {
                int pause = 100 * (1 << (i - 1));                              // 100, 200, 400 ...
                Console.WriteLine($"   attempt {i}: timeout, wait {pause} ms");
                await Task.Delay(pause);
            }
            catch (TimeoutException) { return "error: the service is not available"; }
            catch (KeyNotFoundException ex) { return $"error: {ex.Message}"; }  // permanent: no second attempt
        }
    }

    public static async Task RunAsync()
    {
        foreach (var (label, action) in new (string, Func<int, string>)[]
        {
            ("works at the 3rd attempt", i => i < 3 ? throw new TimeoutException() : "delivered on Monday"),
            ("never works", _ => throw new TimeoutException()),
            ("order does not exist", _ => throw new KeyNotFoundException("there is no order ORD-9999"))
        })
        {
            Console.WriteLine(label);
            Console.WriteLine($"   result: {await RunAsync(action)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Retry.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
works at the 3rd attempt
   attempt 1: timeout, wait 100 ms
   attempt 2: timeout, wait 200 ms
   result: delivered on Monday
never works
   attempt 1: timeout, wait 100 ms
   attempt 2: timeout, wait 200 ms
   result: error: the service is not available
order does not exist
   result: error: there is no order ORD-9999
```

The model notices nothing of the repetition. Technical problems belong into C#, where they are cheap to solve.

### Step 4 – Another way

> **Concept – fallback.** If the best source is not available, a weaker one may be good enough: yesterday's copy, another service, a fixed text. Always say that it is the weaker one. Old data without a note is a hidden error.

**Create:** `Fallback.cs`

```csharp
public static class Fallback
{
    private static string Live(bool works) => works ? "12 mugs (live)" : throw new TimeoutException();
    private static string Copy(bool works) => works ? "15 mugs yesterday evening. The live system is down, so the number may have changed a little" : throw new FileNotFoundException();

    private static string GetStock(bool live, bool copy)
    {
        try { return Live(live); } catch (TimeoutException) { }
        try { return Copy(copy); } catch (FileNotFoundException) { }
        return "error: the stock is unknown at the moment. Offer to send an email later.";
    }

    public static async Task RunAsync()
    {
        foreach (var (live, copy) in new[] { (true, true), (false, true), (false, false) })
        {
            string stock = GetStock(live, copy);
            string answer = await Ai.AskAsync($"Tool result: {stock}\n\nA customer asks: How many mugs do you have? Answer in one short sentence with everything that is in the tool result.", maxTokens: 60);
            Console.WriteLine($"{stock}\n   -> {answer.ReplaceLineEndings(" ")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Fallback.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
12 mugs (live)
   -> I have 12 mugs (live).
15 mugs yesterday evening. The live system is down, so the number may have changed a little
   -> The number of mugs I have is 15, which was the count from yesterday evening, though it might have changed slightly as the live system is currently down.
error: the stock is unknown at the moment. Offer to send an email later.
   -> The stock is unknown at the moment, and I suggest sending an email later to inquire about the stock.
```

### Step 5 – Recognise a circle

> **Concept.** A step limit (Lab 02) stops an agent late. You can notice a circle earlier: if the **same tool** is called with the **same arguments** again, the result will be the same too. Stop at the third time.

**Create:** `Circle.cs`

```csharp
public static class Circle
{
    public static Task RunAsync()
    {
        string[] calls = ["get_order(ORD-1)", "get_order(ORD-1001)", "get_price(mug)", "get_order(ORD-1)", "get_order(ORD-1)", "get_price(tea)"];
        Dictionary<string, int> seen = [];
        foreach (string call in calls)
        {
            int times = seen[call] = seen.GetValueOrDefault(call) + 1;
            if (times == 3) { Console.WriteLine($"{call,-22} STOP: the same call for the 3rd time"); break; }
            Console.WriteLine($"{call,-22} {(times == 2 ? "hint to the model: you already have this result" : "run")}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Circle.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
get_order(ORD-1)       run
get_order(ORD-1001)    run
get_price(mug)         run
get_order(ORD-1)       hint to the model: you already have this result
get_order(ORD-1)       STOP: the same call for the 3rd time
```

### Step 6 – The honest end

> **Concept.** If the agent could do only one half of the task, the user must know that. Models like to sound successful. So let **C#** count what worked, and give the model only this protocol. Then compare the answer with it.

**Create:** `HonestEnd.cs`

```csharp
public static class HonestEnd
{
    public static async Task RunAsync()
    {
        (string Step, bool Ok)[] protocol = [("order ORD-1001 cancelled", true), ("refund of 32.08", false)];
        const string task = "Tell the customer the result of the request 'Cancel my order and give me my money back' in two short sentences.";

        string without = await Ai.AskAsync(task, maxTokens: 80);
        string with = await Ai.AskAsync($"Protocol:\n{string.Join("\n", protocol.Select(p => $"- {p.Step}: {(p.Ok ? "DONE" : "FAILED, a colleague will do it today")}"))}\n\n{task} Say clearly what is done and what is not done yet.", maxTokens: 80);
        Console.WriteLine($"without protocol: {without.ReplaceLineEndings(" ")}\n");
        Console.WriteLine($"with protocol   : {with.ReplaceLineEndings(" ")}\n");
        Console.WriteLine($"for the team    : {protocol.Count(p => p.Ok)} of {protocol.Length} steps done, open: {string.Join(", ", protocol.Where(p => !p.Ok).Select(p => p.Step))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await HonestEnd.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
without protocol: I have processed your request to cancel your order and will refund your money as per your request.

with protocol   : The order ORD-1001 has been cancelled, but the refund of 32.08 has not been processed yet; a colleague will handle it today.

for the team    : 1 of 2 steps done, open: refund of 32.08
```

The first answer is a promise without any basis. The last line does not come from the model, so your team can rely on it.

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

if (only is "all" or "1") await ReadableError.RunAsync();
if (only is "all" or "2") await Retry.RunAsync();
if (only is "all" or "3") await Fallback.RunAsync();
if (only is "all" or "4") await Circle.RunAsync();
if (only is "all" or "5") await HonestEnd.RunAsync();
```

## 6. Expected Output

Parts 2 and 4 are exact. The sentences of the others depend on the model.

| Layer | Job |
|---|---|
| Tool | Retry, fallback, safe error sentence |
| Loop | Step limit, circle detection |
| Answer | Honest protocol |
| Log | Everything, for the developer |

**Common mistakes**

| Mistake | Better |
|---|---|
| Repeating a payment after a timeout | A unique key for the action, or a check first |
| `catch { }` without a log | Always log |
| Showing the exception text to the model | A short, safe sentence |

## 7. Verification

1. Part 1: the server name is in the log and not in the answer.
2. Part 2: only the timeouts are repeated.
3. Part 4: the third equal call is stopped.
4. **Try it.** Throw an `ArgumentException` in part 2. Which reaction is right?
5. **Think.** Why does the agent not decide about retries? (It costs a model call each time, and C# knows the kind of error.)

**Key takeaways**

- Temporary: repeat. Permanent: explain. Wrong use: correct. Unknown: stop.
- Errors for the model are short, safe and say what to do.
- The end must be honest.

Next: [Lab 12 – Understanding Deterministic Workflows versus Autonomous Agents](12-Understanding-Deterministic-Workflows-Versus-Autonomous-Agents.md)
