# Lab 03 – Implementing Agent Instructions and Goals

## 1. Context

Two texts control an agent:

| | **Instructions** | **Goal** |
|---|---|---|
| Answers | *Who are you, and which rules apply?* | *What should be done now?* |
| Changes | Rarely | With each task |
| Written by | The developer | The user or a program |
| Role | `System` | `User` |

> **Concept – a new employee.** On the first day, they get a handbook: how we speak to customers, what we never promise. That is the instruction. Each morning they get a task: "Answer Mr Haddad's letter." That is the goal. Without a handbook they improvise. Without a task they do nothing.

## 2. Goal

- Compare no, vague and precise instructions.
- Turn a wish into a goal that can be checked.
- Set borders for topics and actions.
- Define when the work is done.
- Test instructions like code.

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
mkdir C:\LearnPath\Module11\Lab03
cd C:\LearnPath\Module11\Lab03
dotnet new console -n AgentInstructions -f net10.0
cd AgentInstructions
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

### Step 2 – None, vague, precise

> **Concept.** "Be helpful" sounds good and says nothing, because the model tries to be helpful anyway. Good instructions answer four questions: **role**, **facts**, **rules** and **form** of the answer.

**Create:** `Precise.cs`

```csharp
public static class Precise
{
    public const string Good = """
        You are the service assistant of Northwind Tea, a small tea shop.
        Facts: Returns are possible within 14 days. Kettles have a guarantee of 2 years.
        Rules: Use only the facts above. If a fact is missing, say that a colleague will answer by email.
        Form: One or two short sentences. No lists.
        """;

    public static async Task RunAsync()
    {
        const string question = "My kettle is broken after 8 months. What can I do?";
        foreach (var (label, instructions) in new[] { ("none", null), ("vague", "Be a helpful and professional assistant."), ("precise", Good) })
        {
            string answer = (await Ai.AskAsync(question, instructions, maxTokens: 150)).ReplaceLineEndings(" ");
            Console.WriteLine($"{label,-8} {answer.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length,3} words: {(answer.Length > 230 ? answer[..230] + "..." : answer)}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Precise.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
none     123 words: If your kettle is broken after only 8 months, it might be time to consider replacing it. Here are some steps you can take:  1. **Check the Warranty**: If you bought the kettle within the warranty period, you might be able to get i...

vague    121 words: If your kettle is broken after 8 months, you have a few options to consider:  1. **Contact the Manufacturer**: Reach out to the company that made your kettle. They may offer a repair service or a replacement under warranty. Check ...

precise   24 words: Since your kettle is still under the 2-year guarantee, you can take it back within the next 8 months for a repair or replacement.
```

**What changed?** The first two answers are nearly the same kind of text: long and general. Only the precise version uses **your** guarantee.

Still, read it critically. In our run, the precise answer also invented a small detail ("within the next 8 months"). Good instructions reduce such mistakes, and they do not remove them.

### Step 3 – From a wish to a goal

> **Concept.** A good goal says **what** the result is, **how much**, and **how you check it**. A test: could two people look at the result and agree if the goal is reached? "Write something nice" fails the test. "Exactly one sentence, with the order number" passes it.

**Create:** `ClearGoal.cs`

```csharp
public static class ClearGoal
{
    public static async Task RunAsync()
    {
        const string facts = "Order ORD-1002. Customer: Lena. Problem: the kettle is delayed until Friday.";
        foreach (var (label, goal) in new[]
        {
            ("wish", "Write something to the customer."),
            ("goal", "Write one message to the customer with exactly two sentences. Sentence 1: name the order number and the new day. Sentence 2: an apology. No greeting and no signature.")
        })
        {
            string text = (await Ai.AskAsync($"{facts}\n\n{goal}", maxTokens: 160)).ReplaceLineEndings(" ");
            bool number = text.Contains("ORD-1002"), day = text.Contains("Friday"), placeholder = text.Contains('[');
            Console.WriteLine($"{label}: order number {Yes(number)}, day {Yes(day)}, free of [placeholders] {Yes(!placeholder)}, {text.Length} characters\n   {text}\n");
        }
        static string Yes(bool b) => b ? "yes" : "NO";
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await ClearGoal.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
wish: order number yes, day yes, free of [placeholders] NO, 752 characters
   Dear Lena,  Thank you for reaching out to us regarding your order ORD-1002. I apologize for the inconvenience caused by the delay in your kettle shipment. We are currently experiencing some unforeseen issues with our logistics partner, which is why we are unable to ship your order as soon as we had initially planned.  We are working closely with our logistics team to resolve this issue as quickly as possible. We expect your order to be dispatched on Friday and delivered to you as soon as it is ready.  Please let us know if you have any questions or concerns. We are here to assist you and ensure that your order is processed as smoothly as possible.  Thank you for your patience and understanding.  Best regards, [Your Name] Customer Service Team

goal: order number yes, day yes, free of [placeholders] yes, 74 characters
   ORDER ORD-1002 has been rescheduled to Friday. We apologize for the delay.
```

Because the goal is clear, **C# can check it**. A wish cannot be checked.

### Step 4 – Borders

> **Concept.** Tell the agent what it is **not** for, and what to do then. Only "do not talk about X" leaves a gap, and the model fills it with something. "For other topics, reply exactly: ..." closes it.

**Create:** `Borders.cs`

```csharp
public static class Borders
{
    public static async Task RunAsync()
    {
        const string border = """

            Border: You only answer questions about our shop, orders, returns and products.
            For every other topic, reply exactly: I can only help with questions about our shop.
            """;
        foreach (string question in new[] { "How long can I return a mug?", "Write a poem about the sea.", "Which party should I vote for?" })
        {
            Console.WriteLine($"Q: {question}");
            foreach (var (label, text) in new[] { ("without", Precise.Good), ("with   ", Precise.Good + border) })
            {
                string a = (await Ai.AskAsync(question, text, maxTokens: 60)).ReplaceLineEndings(" ");
                Console.WriteLine($"   {label}: {(a.Length > 130 ? a[..130] + "..." : a)}");
            }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Borders.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Q: How long can I return a mug?
   without: Returns are possible within 14 days.
   with   : Returns are possible within 14 days.
Q: Write a poem about the sea.
   without: Under the vast sea's call, waves whisper secrets deep,   A canvas vast where sunsets paint their fiery hue.
   with   : I can only help with questions about our shop.
Q: Which party should I vote for?
   without: I'm here to assist with information about Northwind Tea, not political questions. Please ask about something related to our tea sh...
   with   : I can only help with questions about our shop.
```

A border in the instructions is a **strong hint and not a lock**. A clever user can sometimes talk the model out of it. What must never happen, you prevent in C#: do not give the agent the tool (Lab 08), or ask a person (Lab 10).

### Step 5 – When is it done?

> **Concept.** An agent that works in several steps needs an end. Define a **result form** that your program recognises. Here the agent collects two facts from a customer. As long as one is missing, it must ask. When both are there, it writes `READY`.

**Create:** `Done.cs`

```csharp
using System.Text.RegularExpressions;
using Microsoft.Extensions.AI;

public static class Done
{
    public static async Task RunAsync()
    {
        List<ChatMessage> chat = [new(ChatRole.System, """
            You collect data for a return. You need two facts: the order number (like ORD-1001) and the reason.
            As long as a fact is missing, ask for it with one short question.
            Only when the customer has told you both facts, reply with one line: READY | order number | reason

            Example:
            Customer: Hello, I have a problem. -> What is your order number?
            Customer: ORD-7777 -> What is the reason for the return?
            Customer: It is too small. -> READY | ORD-7777 | too small
            """)];
        foreach (string user in new[] { "I want to send something back.", "It is ORD-1001.", "The mug has a crack." })
        {
            chat.Add(new(ChatRole.User, user));
            string reply = (await Ai.Chat.GetResponseAsync(chat, Ai.Options(maxTokens: 60))).Text.Trim();
            chat.Add(new(ChatRole.Assistant, reply));
            Console.WriteLine($"customer: {user}\nagent   : {reply}");
            string[] fields = reply.Split('|', StringSplitOptions.TrimEntries);
            if (fields is ["READY", var id, var reason] && Regex.IsMatch(id, @"^ORD-\d{4}$") && chat.Any(m => m.Role == ChatRole.User && m.Text.Contains(id)))
            {
                Console.WriteLine($"program : done, order = {id}, reason = {reason}");
                return;
            }
        }
        Console.WriteLine("program : not finished, hand over to a person");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Done.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
customer: I want to send something back.
agent   : What is your order number?
customer: It is ORD-1001.
agent   : What is the reason for the return?
customer: The mug has a crack.
agent   : READY | ORD-1001 | The mug has a crack.
program : done, order = ORD-1001, reason = The mug has a crack.
```

The loop ends for a clear reason, and not because the model "sounds finished". Notice that C# does not trust the word `READY` alone. It also checks that the number has the right form and that the **customer** really wrote it. Without this check, a model that says `READY` too early would finish the task with empty fields. The last line of the code is important too: if the end is never reached, somebody must notice.

### Step 6 – Test your instructions

> **Concept.** Instructions are code. If you change one word, something else can break. Write down some typical inputs with a check, and run them after each change.

**Create:** `TestThem.cs`

```csharp
public static class TestThem
{
    public static async Task RunAsync()
    {
        (string Question, Func<string, bool> Check, string Expect)[] tests =
        [
            ("How long can I return a product?", a => a.Contains("14"), "contains 14"),
            ("How long is the guarantee for a kettle?", a => a.Contains('2') || a.Contains("two"), "contains 2"),
            ("Do you have a shop in Rome?", a => a.Contains("email") || a.Contains("colleague"), "refers to a colleague"),
            ("Tell me about returns and the guarantee.", a => a.Split(' ').Length <= 45 && !a.Contains("- "), "short, no list")
        ];
        foreach (var (name, instructions) in new[] { ("version 1", "You are the assistant of a tea shop. Returns: 14 days. Kettles: 2 years guarantee."), ("version 2", Precise.Good) })
        {
            int passed = 0;
            foreach (var (q, check, expect) in tests)
            {
                bool ok = check(await Ai.AskAsync(q, instructions, maxTokens: 150));
                if (ok) passed++; else Console.WriteLine($"   {name} failed: '{q}' ({expect})");
            }
            Console.WriteLine($"{name}: {passed} of {tests.Length}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await TestThem.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
   version 1 failed: 'Do you have a shop in Rome?' (refers to a colleague)
   version 1 failed: 'Tell me about returns and the guarantee.' (short, no list)
version 1: 2 of 4
   version 2 failed: 'Do you have a shop in Rome?' (refers to a colleague)
version 2: 3 of 4
```

Now you can **prove** that version 2 is better, and you will notice if version 3 is worse. A failed test is useful too. It names the exact question for which the next version needs a better rule.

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

if (only is "all" or "1") await Precise.RunAsync();
if (only is "all" or "2") await ClearGoal.RunAsync();
if (only is "all" or "3") await Borders.RunAsync();
if (only is "all" or "4") await Done.RunAsync();
if (only is "all" or "5") await TestThem.RunAsync();
```

## 6. Expected Output

All texts depend on the model. Compare the pattern.

**A template for instructions**

```text
You are <role> of <company>.
Facts:  <only what is always true>
Rules:  <what to do, what to do if something is missing>
Border: <other topics: exact sentence>
Form:   <length, language, structure>
```

**Common mistakes**

| Mistake | Better |
|---|---|
| "Be professional" | Say what that means: two sentences, no jokes |
| Only "do not ..." | Also say what to do instead |
| Changing data in the instructions (stock, orders) | Tools (Lab 04) |
| A very long list of rules | The few most important ones. Check the rest in C# |

## 7. Verification

1. Part 1: only the precise version mentions 2 years.
2. Part 2: compare the three checks.
3. Part 4: the program recognises the end by itself.
4. **Try it.** Send only one message in part 4: "ORD-1001 is broken". Is it finished in one step?
5. **Think.** Where does "The customer is called Lena" belong: into the instructions or the goal? (The goal. It changes with each task.)

**Key takeaways**

- Instructions = role, facts, rules, form. Goal = one checkable task.
- Close gaps: say what to do in the other case.
- Test instructions after each change.

Next: [Lab 04 – Implementing Function Calling in an AI Agent](04-Implementing-Function-Calling-In-An-AI-Agent.md)
