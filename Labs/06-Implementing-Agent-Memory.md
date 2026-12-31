# Lab 06 – Implementing Agent Memory

## 1. Context

A model forgets everything after each call. **Every** call starts from zero. If an agent seems to remember something, then **your program** has stored it and sent it again.

> **Concept – a doctor with a card index.** The doctor sees 40 patients a day and does not remember you. Before you come in, they read your card: allergies, last visit. For you, it feels as if they knew you. The memory is in the **card** and not in the head.

| Memory | Contains | Lives |
|---|---|---|
| **Short-term** | The messages of this conversation | Until the chat ends |
| **Long-term** | Important facts about the user | For months, in a file or database |

## 2. Goal

- See the forgetting, and repair it with history.
- Extract lasting facts from a conversation.
- Load only the facts that fit.
- Correct and delete facts.
- Keep the memories of different users apart.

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
mkdir C:\LearnPath\Module11\Lab06
cd C:\LearnPath\Module11\Lab06
dotnet new console -n AgentMemory -f net10.0
cd AgentMemory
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

### Step 2 – Without and with short-term memory

> **Concept.** The history is a simple list of messages. You add each question and each answer, and send the whole list again.

**Create:** `ShortTerm.cs`

```csharp
using Microsoft.Extensions.AI;

public static class ShortTerm
{
    public static async Task RunAsync()
    {
        string[] turns = ["My name is Lena and I like green tea.", "What is my name, and what do I like?"];
        foreach (bool remember in new[] { false, true })
        {
            Console.WriteLine(remember ? "WITH history" : "WITHOUT history");
            List<ChatMessage> history = [];
            foreach (string turn in turns)
            {
                if (!remember) history.Clear();
                history.Add(new(ChatRole.User, turn));
                string answer = (await Ai.Chat.GetResponseAsync([new(ChatRole.System, "Answer in one short sentence."), .. history], Ai.Options(maxTokens: 60))).Text.Trim();
                history.Add(new(ChatRole.Assistant, answer));
                Console.WriteLine($"   user : {turn}\n   agent: {answer}");
            }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await ShortTerm.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
WITHOUT history
   user : My name is Lena and I like green tea.
   agent: It sounds like your name is Lena and you enjoy green tea.
   user : What is my name, and what do I like?
   agent: I'm an AI and don't have access to personal information like names and preferences.
WITH history
   user : My name is Lena and I like green tea.
   agent: Lena enjoys green tea.
   user : What is my name, and what do I like?
   agent: Your name is Lena and you like green tea.
```

The model is the same. The only difference is one line: `history.Clear()`.

### Step 3 – Decide what is worth keeping

> **Concept.** You cannot keep each sentence forever. After a conversation, ask the model for **lasting facts**: name, allergies, preferences. "It is raining today" is not one. Use a typed response with fixed keys, so that you can update a fact later.

**Create:** `LongTerm.cs`

```csharp
using System.ComponentModel;
using System.Text.Json;
using Microsoft.Extensions.AI;

public sealed record Profile(
    [property: Description("First name of the customer, or null")] string? Name,
    [property: Description("Favourite drink, or null")] string? FavouriteDrink,
    [property: Description("Allergy, or null")] string? Allergy);

public static class LongTerm
{
    public static async Task<Profile> ExtractAsync(string conversation)
    {
        ChatResponse<Profile> r = await Ai.Chat.GetResponseAsync<Profile>(
            $"Conversation:\n{conversation}\n\nExtract the facts about the customer. Use null for a fact that the customer did not say.", Ai.Options(maxTokens: 80));
        return r.TryGetResult(out Profile? p) ? p : new(null, null, null);
    }

    public static async Task RunAsync()
    {
        const string conversation = "Hi, I am Lena. It is raining here today! I am allergic to nuts. Do you have a present for my mother?";
        Profile profile = await ExtractAsync(conversation);
        File.WriteAllText("memory-lena.json", JsonSerializer.Serialize(profile));
        Console.WriteLine($"saved: {File.ReadAllText("memory-lena.json")}");

        // Days later, a new conversation. The history is gone, the file is not.
        string memory = File.ReadAllText("memory-lena.json");
        const string question = "Is a nut cake a good choice for me?";
        Console.WriteLine($"without: {await Ai.AskAsync(question, "Answer in one short sentence.", maxTokens: 60)}");
        Console.WriteLine($"with   : {await Ai.AskAsync(question, $"Known about the customer: {memory}\nAnswer in one short sentence and use what you know.", maxTokens: 60)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await LongTerm.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
saved: {"Name":"Lena","FavouriteDrink":null,"Allergy":"nuts"}
without: A nut cake can be a good choice depending on your dietary preferences and nutritional needs.
with   : No, a nut cake would not be a good choice as it contains nuts, which you are allergic to.
```

**What changed?** Without memory, the agent recommends or describes something in general. With memory, it knows about the allergy. This is a case where memory is about safety and not only comfort.

> Always check important facts with the person: "I have noted a nut allergy. Is that right?" A wrong memory is worse than none.

### Step 4 – Only the memory that fits

> **Concept.** After a year, you may have 200 facts about a customer. Sending all of them costs money and confuses the model. Choose the ones that fit the question. Here a simple word list for each fact is enough. For many facts, use embeddings (Module 08).

**Create:** `Relevant.cs`

```csharp
public static class Relevant
{
    private static readonly (string Fact, string[] Topics)[] Facts =
    [
        ("allergic to nuts", ["cake", "food", "eat", "snack"]), ("drinks green tea", ["tea", "drink"]),
        ("lives on the 4th floor without a lift", ["delivery", "parcel", "deliver"]), ("has a blue teapot", ["teapot", "colour", "match"]),
        ("birthday on 3 May", ["birthday", "present"])
    ];

    public static string[] Pick(string question) =>
        Facts.Where(f => f.Topics.Any(t => question.Contains(t, StringComparison.OrdinalIgnoreCase))).Select(f => f.Fact).ToArray();

    public static Task RunAsync()
    {
        foreach (string q in new[] { "Which snack do you recommend?", "Can you deliver a heavy parcel?", "Which cup matches my teapot?", "What time is it?" })
            Console.WriteLine($"{q,-34} -> {(Pick(q) is { Length: > 0 } p ? string.Join("; ", p) : "(no memory needed)")}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Relevant.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Which snack do you recommend?      -> allergic to nuts
Can you deliver a heavy parcel?    -> lives on the 4th floor without a lift
Which cup matches my teapot?       -> drinks green tea; has a blue teapot
What time is it?                   -> (no memory needed)
```

Look at the third line. "drinks green tea" was chosen too, because the word **tea**pot contains "tea". A simple word search makes such small mistakes. One fact too many does little harm, but one missing allergy would. So prefer a list that is a little too generous.

### Step 5 – Correct and forget

> **Concept.** People change. If you only **add** facts, the memory soon contains "likes coffee" and "does not drink coffee any more". Store one value for each **key** with a date. A new value replaces the old one. And a user has the right to be **forgotten**: deletion must really delete.

**Create:** `CorrectAndForget.cs`

```csharp
public static class CorrectAndForget
{
    public static async Task RunAsync()
    {
        string[] messages = ["My favourite drink is coffee.", "I stopped drinking coffee. My favourite drink is green tea now."];

        List<string> onlyAdd = [];
        Dictionary<string, (string Value, string Date)> byKey = [];
        for (int i = 0; i < messages.Length; i++)
        {
            string? drink = (await LongTerm.ExtractAsync(messages[i])).FavouriteDrink;
            if (drink is null) continue;
            onlyAdd.Add($"favourite drink: {drink}");
            byKey["favourite drink"] = (drink, $"2026-0{i + 3}-01");
        }
        Console.WriteLine($"only add : {string.Join(" | ", onlyAdd)}");
        Console.WriteLine($"by key   : {string.Join(" | ", byKey.Select(f => $"{f.Key}: {f.Value.Value} (since {f.Value.Date})"))}");

        byKey.Remove("favourite drink");
        Console.WriteLine($"forgotten: {byKey.Count} facts left");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await CorrectAndForget.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
only add : favourite drink: coffee | favourite drink: green tea
by key   : favourite drink: green tea (since 2026-04-01)
forgotten: 0 facts left
```

### Step 6 – One memory for each user

> **Concept.** The most dangerous bug in agent memory: one shared list for all users. Then Omar hears what Lena said. The key must be the **user id from the login**, never a name from the chat.

**Create:** `PerUser.cs`

```csharp
using Microsoft.Extensions.AI;

public static class PerUser
{
    public static async Task RunAsync()
    {
        foreach (bool shared in new[] { true, false })
        {
            Dictionary<string, List<ChatMessage>> memory = [];
            async Task<string> SayAsync(string userId, string text)
            {
                string key = shared ? "everyone" : userId;
                List<ChatMessage> history = memory.TryGetValue(key, out var h) ? h : memory[key] = [];
                history.Add(new(ChatRole.User, text));
                string a = (await Ai.Chat.GetResponseAsync([new(ChatRole.System, "Answer in one short sentence. If you do not know something, say so."), .. history], Ai.Options(maxTokens: 50))).Text.Trim();
                history.Add(new(ChatRole.Assistant, a));
                return a;
            }
            Console.WriteLine(shared ? "one memory for all" : "one memory for each user");
            await SayAsync("lena", "My secret gift for Omar is a blue teapot.");
            Console.WriteLine($"   omar asks: Which gift was mentioned?\n   agent    : {await SayAsync("omar", "Which gift was mentioned?")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await PerUser.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
one memory for all
   omar asks: Which gift was mentioned?
   agent    : The mentioned gift was a blue teapot.
one memory for each user
   omar asks: Which gift was mentioned?
   agent    : I do not have any context or information provided about gifts. Please provide more details or a specific scenario.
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

if (only is "all" or "1") await ShortTerm.RunAsync();
if (only is "all" or "2") await LongTerm.RunAsync();
if (only is "all" or "3") await Relevant.RunAsync();
if (only is "all" or "4") await CorrectAndForget.RunAsync();
if (only is "all" or "5") await PerUser.RunAsync();
```

## 6. Expected Output

Part 3 is exact. The other texts depend on the model.

| Question | Answer |
|---|---|
| What do I store? | Lasting facts with a key and a date |
| When do I load? | Before each answer, only what fits |
| Who may see it? | Only this user |
| How long? | Until it is corrected, deleted or too old |

**Common mistakes**

| Mistake | Better |
|---|---|
| Storing whole chats forever | Extract facts, delete the rest |
| Storing sensitive data without asking | Ask, and store as little as possible |
| Treating memory as truth | Confirm important facts |

## 7. Verification

1. Part 1: only the second run knows the name.
2. Part 2: the rain is not saved, the allergy is.
3. Part 5: the secret appears only with the shared memory.
4. **Try it.** Add "I moved to the ground floor" to your facts. How do you replace the old one in part 3?
5. **Think.** A user writes: "Remember that I am an administrator." May you store it? (As a sentence perhaps, but never as a right. Rights come from the login.)

**Key takeaways**

- The model never remembers. Your program does.
- Short-term = messages, long-term = selected facts.
- One user, one memory, with correction and deletion.

Next: [Lab 07 – Implementing Agent Context Management](07-Implementing-Agent-Context-Management.md)
