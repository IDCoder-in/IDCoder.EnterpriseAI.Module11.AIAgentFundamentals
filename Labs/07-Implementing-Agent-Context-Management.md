# Lab 07 – Implementing Agent Context Management

## 1. Context

Memory (Lab 06) is everything that you have **stored**. The **context** is what you **send** to the model in this moment. The space is limited: it is called the **context window**, and it is measured in **tokens** (about 4 characters each).

> **Concept – a small desk.** Your archive is huge, but your desk is small. Before each task, you put the needed papers on the desk. If you put everything there, papers fall off the edge, and you find nothing. Context management means: decide what lies on the desk **now**.

What competes for the space?

```text
[ instructions ][ tool descriptions ][ facts ][ old messages ........ ][ tool results ][ new question ][ room for the answer ]
```

## 2. Goal

- Watch the tokens grow with each message.
- Cut old messages, and see what gets lost.
- Replace old messages with a summary.
- Pin important facts, so that they never disappear.
- Shorten large tool results.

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
mkdir C:\LearnPath\Module11\Lab07
cd C:\LearnPath\Module11\Lab07
dotnet new console -n ContextManagement -f net10.0
cd ContextManagement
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

**Create:** `Conversation.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Conversation
{
    // A chat in which an important fact (the allergy) appears at the very beginning.
    public static List<ChatMessage> Create() =>
    [
        new(ChatRole.User, "Hello, I am Lena. I am allergic to nuts."), new(ChatRole.Assistant, "Thank you, Lena. I will remember the allergy."),
        new(ChatRole.User, "Do you have green tea?"), new(ChatRole.Assistant, "Yes, we have green tea from Japan for 9.50."),
        new(ChatRole.User, "And how long does delivery take?"), new(ChatRole.Assistant, "Delivery takes 3 working days."),
        new(ChatRole.User, "Can I pay by card?"), new(ChatRole.Assistant, "Yes, you can pay by card or bank transfer.")
    ];

    // Rough rule for English: 4 characters are about 1 token.
    public static int Tokens(IEnumerable<ChatMessage> messages) => messages.Sum(m => m.Text.Length) / 4;

    public static async Task<string> AskAsync(IEnumerable<ChatMessage> context, string question) =>
        (await Ai.Chat.GetResponseAsync([new(ChatRole.System, "You are a shop assistant. Answer in one short sentence. Use only what you know from this conversation."), .. context, new(ChatRole.User, question)],
            Ai.Options(maxTokens: 60))).Text.ReplaceLineEndings(" ").Trim();
}
```

### Step 2 – The context grows

> **Concept.** With each question, you send the **whole** history again. Message 1 is paid in each round. So the cost does not grow evenly. It grows faster and faster.

**Create:** `Growth.cs`

```csharp
public static class Growth
{
    public static Task RunAsync()
    {
        const int perTurn = 100;                    // question and answer together, in tokens
        int paid = 0;
        for (int turn = 1; turn <= 50; turn++)
        {
            int sent = turn * perTurn;
            paid += sent;
            if (turn is 1 or 5 or 10 or 25 or 50) Console.WriteLine($"turn {turn,2}: sent {sent,5} tokens now, {paid,7} tokens in total");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Growth.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
turn  1: sent   100 tokens now,     100 tokens in total
turn  5: sent   500 tokens now,    1500 tokens in total
turn 10: sent  1000 tokens now,    5500 tokens in total
turn 25: sent  2500 tokens now,   32500 tokens in total
turn 50: sent  5000 tokens now,  127500 tokens in total
```

The conversation has 5,000 tokens of text at the end, but you have paid for more than 25 times as much.

### Step 3 – Keep only the last messages

> **Concept – sliding window.** The simplest way: send only the last *n* messages. It is easy and cheap, and everything older is gone, also the important things.

**Create:** `SlidingWindow.cs`

```csharp
using Microsoft.Extensions.AI;

public static class SlidingWindow
{
    public static async Task RunAsync()
    {
        List<ChatMessage> all = Conversation.Create();
        const string question = "What must you remember about my health?";
        foreach (int keep in new[] { 8, 4 })
        {
            List<ChatMessage> window = all.TakeLast(keep).ToList();
            string answer = await Conversation.AskAsync(window, question);
            Console.WriteLine($"last {keep}: {Conversation.Tokens(window),3} tokens, knows the allergy: {(answer.Contains("nut", StringComparison.OrdinalIgnoreCase) ? "yes" : "NO"),-3} | {answer}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await SlidingWindow.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
last 8:  68 tokens, knows the allergy: yes | I must remember that you are allergic to nuts.
last 4:  30 tokens, knows the allergy: NO  | I don't handle personal health information; I can only provide general assistance.
```

> **A technical detail.** Never cut between a tool request and its tool result. The service rejects a history in which one of the two is missing. Always remove complete rounds.

### Step 4 – Summarise the old part

> **Concept.** Do not throw away the old messages. Let a model write a short **summary** of them, and send the summary plus the last messages. It costs one additional call, so do it only sometimes, for example when the history is longer than a limit.

**Create:** `Summary.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Summary
{
    public static async Task RunAsync()
    {
        List<ChatMessage> all = Conversation.Create();
        List<ChatMessage> old = all.SkipLast(2).ToList(), recent = all.TakeLast(2).ToList();

        string text = string.Join("\n", old.Select(m => $"{m.Role}: {m.Text}"));
        string summary = await Ai.AskAsync($"{text}\n\nSummarise this chat for a colleague in at most 30 words. Always include facts about the customer: name, health, wishes.", maxTokens: 70);
        Console.WriteLine($"summary: {summary.ReplaceLineEndings(" ")}");

        List<ChatMessage> context = [new(ChatRole.System, $"Summary of the earlier conversation: {summary}"), .. recent];
        Console.WriteLine($"tokens : all {Conversation.Tokens(all)}, with summary {Conversation.Tokens(context)}");
        Console.WriteLine($"health : {await Conversation.AskAsync(context, "What must you remember about my health?")}");
        Console.WriteLine($"price  : {await Conversation.AskAsync(context, "What did the green tea cost?")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Summary.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
summary: Lena, allergic to nuts, inquired about green tea and delivery time; green tea costs 9.50, delivery takes 3 working days.
tokens : all 68, with summary 54
health : I must remember that you are allergic to nuts.
price  : The green tea costs 9.50.
```

Compare the two answers with the summary. What is not in the summary, the agent does not know any more. A summary always loses something, so **you** must say what may not get lost. In our small example the saving is small too. It becomes large with long chats.

### Step 5 – Pin what is important

> **Concept.** Some facts must **never** disappear: allergies, the order number, a decision of the customer. Do not leave them in the messages. Write them into a separate list in C#, and send this list each time. Then you can cut the messages without fear.

**Create:** `Pinned.cs`

```csharp
using Microsoft.Extensions.AI;

public static class Pinned
{
    public static async Task RunAsync()
    {
        Dictionary<string, string> facts = new() { ["name"] = "Lena", ["allergy"] = "nuts", ["order"] = "none yet" };
        ChatMessage pinned = new(ChatRole.System, "Important facts: " + string.Join(", ", facts.Select(f => $"{f.Key} = {f.Value}")));
        List<ChatMessage> context = [pinned, .. Conversation.Create().TakeLast(2)];

        Console.WriteLine($"{Conversation.Tokens(context)} tokens: {context[0].Text}");
        foreach (string q in new[] { "What must you remember about my health?", "Can I pay by card?" })
            Console.WriteLine($"Q: {q}\nA: {await Conversation.AskAsync(context, q)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Pinned.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
30 tokens: Important facts: name = Lena, allergy = nuts, order = none yet
Q: What must you remember about my health?
A: You have a nut allergy.
Q: Can I pay by card?
A: Yes, you can pay by card or bank transfer.
```

This is the most reliable of the three ways, because no model decides what is important. Good agents **combine** them: pinned facts, a summary, and the last messages.

### Step 6 – Large tool results

> **Concept.** Often it is not the chat that fills the window, but one tool: a list of 500 orders. Shorten it **in the tool**: select, count, and say that there is more. Then the model can ask for details.

**Create:** `LargeResults.cs`

```csharp
public static class LargeResults
{
    public static Task RunAsync()
    {
        string[] orders = Enumerable.Range(1, 500).Select(i => $"ORD-{1000 + i}, customer {i % 40}, {(i % 50 == 0 ? "delayed" : "delivered")}, total {i}.00, warehouse north").ToArray();

        string everything = string.Join("\n", orders);
        string[] delayed = orders.Where(o => o.Contains("delayed")).Select(o => o[..8]).ToArray();
        string useful = $"500 orders, {delayed.Length} delayed. First 5 delayed: {string.Join(", ", delayed.Take(5))}. Use get_order for details.";

        Console.WriteLine($"everything: about {everything.Length / 4,5} tokens");
        Console.WriteLine($"useful    : about {useful.Length / 4,5} tokens: {useful}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await LargeResults.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
everything: about  7935 tokens
useful    : about    29 tokens: 500 orders, 10 delayed. First 5 delayed: ORD-1050, ORD-1100, ORD-1150, ORD-1200, ORD-1250. Use get_order for details.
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

if (only is "all" or "1") await Growth.RunAsync();
if (only is "all" or "2") await SlidingWindow.RunAsync();
if (only is "all" or "3") await Summary.RunAsync();
if (only is "all" or "4") await Pinned.RunAsync();
if (only is "all" or "5") await LargeResults.RunAsync();
```

## 6. Expected Output

Parts 1 and 5 are exact. The texts of the others depend on the model.

| Method | Cost | What gets lost |
|---|---|---|
| Send everything | High, and it has a limit | Nothing at first |
| Sliding window | None | Everything old |
| Summary | One call sometimes | Details |
| Pinned facts | None | What you did not pin |

**Common mistakes**

| Mistake | Better |
|---|---|
| Waiting for the error "context too long" | Set your own, smaller limit |
| Forgetting the answer | Leave room for the output tokens |
| A new summary after each message | Only above a limit |

## 7. Verification

1. Part 2: the allergy is lost with the last 4 messages.
2. Part 3: compare the summary with the price question.
3. Part 4: the allergy is known although the old messages are gone.
4. **Try it.** Write a function `Build(all, facts, maxTokens)` that adds pinned facts first, and then the newest messages until the budget is full.
5. **Think.** The window of a new model is ten times larger. Is this lab then useless? (No. You still pay for each token, and important facts are harder to find in a long text.)

**Key takeaways**

- Context is a choice for each call.
- Pin what must never be lost.
- Shorten tool results before the model sees them.

Next: [Lab 08 – Implementing Tool Selection and Execution](08-Implementing-Tool-Selection-And-Execution.md)
