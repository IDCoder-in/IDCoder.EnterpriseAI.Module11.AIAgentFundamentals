# Lab 04 – Implementing Function Calling in an AI Agent

## 1. Context

**Function calling** (also *tool calling*) connects a model with your code. You describe a C# method, and the model can ask for it.

> **Concept – a menu.** In a restaurant, you do not go into the kitchen. You read the menu and order by name: "Number 12, without onions." The menu must be clear, because it is all you see. For the model, the **menu** is the name, the description and the parameters of your functions. It never sees your code.

```text
your method ─▶ name + description + parameters (JSON schema) ─▶ model ─▶ "call this with ..."
```

So the quality of your descriptions decides if the agent works.

## 2. Goal

- See the difference between guessing and looking up.
- Read the schema that the model receives.
- Compare a bad and a good description.
- Limit parameters with an `enum`.
- Return results that help the model, also in case of an error.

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
mkdir C:\LearnPath\Module11\Lab04
cd C:\LearnPath\Module11\Lab04
dotnet new console -n FunctionCalling -f net10.0
cd FunctionCalling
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

**Create:** `Caller.cs`

```csharp
using System.Text.Json;
using Microsoft.Extensions.AI;

public static class Caller
{
    // Runs one question with some tools and prints which calls were made.
    public static async Task<string> AskAsync(string question, params AITool[] tools)
    {
        IChatClient agent = Ai.Chat.AsBuilder().UseFunctionInvocation().Build();
        ChatOptions options = Ai.Options(maxTokens: 120);
        options.Tools = tools;
        ChatResponse r = await agent.GetResponseAsync([new(ChatRole.System, "You help in a shop. Answer in one short sentence. If a tool returns an error that you can repair, call the tool again."), new(ChatRole.User, question)], options);
        foreach (FunctionCallContent c in r.Messages.SelectMany(m => m.Contents).OfType<FunctionCallContent>())
            Console.WriteLine($"   call: {c.Name} {JsonSerializer.Serialize(c.Arguments)}");
        return r.Text.ReplaceLineEndings(" ").Trim();
    }
}
```

### Step 2 – Guess or look up

> **Concept.** Models are weak at exact things: today's date, arithmetic with large numbers, your prices. A function gives the exact answer. The model only has to notice that it needs one.

**Create:** `GuessOrLookUp.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class GuessOrLookUp
{
    [Description("Multiplies two numbers exactly.")]
    private static decimal Multiply(decimal a, decimal b) => a * b;

    public static async Task RunAsync()
    {
        const string question = "What is 48739 * 6127?";
        Console.WriteLine($"correct : {48739L * 6127L}");
        Console.WriteLine($"without : {await Caller.AskAsync(question)}");
        Console.WriteLine("with    :");
        Console.WriteLine($"   {await Caller.AskAsync(question, AIFunctionFactory.Create(Multiply))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await GuessOrLookUp.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
correct : 298623853
without : The product of 48739 and 6127 is 296444813.
with    :
   call: Multiply {"b":6127,"a":48739}
   The product of 48739 and 6127 is 298623853.
```

A language model does not calculate. It writes digits that **look like** a result.

### Step 3 – What the model sees

> **Concept.** `AIFunctionFactory` reads your method and creates a **JSON schema**: the name, the description, and for each parameter a type. This text is sent with **each** request, so it costs tokens too.

**Create:** `WhatTheModelSees.cs`

```csharp
using System.ComponentModel;
using System.Text.Json;
using Microsoft.Extensions.AI;

public static class WhatTheModelSees
{
    [Description("Returns the delivery cost for a parcel.")]
    private static decimal GetDeliveryCost(
        [Description("Weight in kilograms")] double weight,
        [Description("true for delivery on the next day")] bool express = false) => (express ? 9.90m : 4.90m) + (weight > 5 ? 3m : 0m);

    public static Task RunAsync()
    {
        AIFunction f = AIFunctionFactory.Create(GetDeliveryCost);
        Console.WriteLine($"name       : {f.Name}\ndescription: {f.Description}");
        Console.WriteLine(JsonSerializer.Serialize(f.JsonSchema, new JsonSerializerOptions { WriteIndented = true }));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await WhatTheModelSees.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
name       : GetDeliveryCost
description: Returns the delivery cost for a parcel.
{
  "type": "object",
  "properties": {
    "weight": {
      "description": "Weight in kilograms",
      "type": "number"
    },
    "express": {
      "description": "true for delivery on the next day",
      "type": "boolean",
      "default": false
    }
  },
  "required": [
    "weight"
  ]
}
```

`weight` is in `required`. `express` is not, because it has a default value in C#. The body of the method (the prices) appears nowhere.

### Step 4 – A bad and a good description

> **Concept.** The model chooses by reading. Compare a tool with the name `Get1` and no description with the same code and a clear text. A good description says what it returns, **when** to use it, and what the parameters look like.

**Create:** `Descriptions.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class Descriptions
{
    private static string Answer(string x) => x.Contains("1002") ? "delayed until Friday" : "unknown id. Expected form: ORD-1002";

    public static async Task RunAsync()
    {
        const string question = "My number is 1002. When does my parcel come?";
        AIFunction bad = AIFunctionFactory.Create((string x) => Answer(x), "Get1", "Gets data.");
        AIFunction good = AIFunctionFactory.Create(
            ([Description("Order number in the form ORD-1002. Add ORD- if the customer gives only digits")] string orderId) => Answer(orderId),
            "get_order_state", "Returns the delivery state of a customer order. Use it for every question about where an order or parcel is.");

        Console.WriteLine("bad:");
        Console.WriteLine($"   {await Caller.AskAsync(question, bad)}");
        Console.WriteLine("good:");
        Console.WriteLine($"   {await Caller.AskAsync(question, good)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Descriptions.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
bad:
   I need more information to answer your question. Please provide your parcel details or contact information.
good:
   call: get_order_state {"orderId":"ORD-1002"}
   Your parcel is delayed until Friday.
```

With the bad description, the model did not even **try** the tool. It could not know that "Gets data" has something to do with a parcel. With the good one, it calls the tool at once.

Look at the argument too. We asked for the form `ORD-1002`, but the small model sent only `1002`. Our method accepts both, and this is wise: a description is a request and not a guarantee. Think of a new colleague: could they use the tool with only this text?

### Step 5 – Parameters with fixed values

> **Concept.** If a parameter is a `string`, the model can write anything: "big", "L", "large size". An **`enum`** puts the allowed values into the schema. You then need less checking, and the model makes fewer mistakes.

**Create:** `FixedValues.cs`

```csharp
using System.ComponentModel;
using System.Text.Json.Serialization;
using Microsoft.Extensions.AI;

public static class FixedValues
{
    [JsonConverter(typeof(JsonStringEnumConverter<Size>))]
    public enum Size { Small, Medium, Large }

    [Description("Returns the price of a T-shirt.")]
    private static string PriceText([Description("The size")] string size) => size switch { "Small" => "10.00", "Medium" => "12.00", "Large" => "14.00", _ => $"error: unknown size '{size}'" };

    [Description("Returns the price of a T-shirt.")]
    private static string PriceEnum([Description("The size")] Size size) => PriceText(size.ToString());

    public static async Task RunAsync()
    {
        foreach (string question in new[] { "How much is a T-shirt in XL?", "I am very tall and need a big T-shirt. Price?" })
        {
            Console.WriteLine($"Q: {question}\n string:");
            Console.WriteLine($"   {await Caller.AskAsync(question, AIFunctionFactory.Create(PriceText, "get_shirt_price"))}");
            Console.WriteLine(" enum:");
            Console.WriteLine($"   {await Caller.AskAsync(question, AIFunctionFactory.Create(PriceEnum, "get_shirt_price"))}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await FixedValues.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Q: How much is a T-shirt in XL?
 string:
   call: get_shirt_price {"size":"XL"}
   It seems there was an error with the size 'XL'. Could you please check the size or try another one?
 enum:
   call: get_shirt_price {"size":"XL"}
   It seems there was an issue retrieving the price for an XL T-shirt. Let's try again or check if the size is available.
Q: I am very tall and need a big T-shirt. Price?
 string:
   call: get_shirt_price {"size":"XL"}
   It seems there was an error. Let's try with a different size option. How about an XXL?
 enum:
   call: get_shirt_price {"size":"Large"}
   The price for a big T-shirt is $14.00.
```

The second question shows the benefit. With `string`, the model guesses `XL`, which our shop does not have, and the tool fails. With the `enum`, it knows the three allowed values and translates "big" into `Large`.

The first question shows the limit. "XL" does not exist in our shop, and the small model sends it although it is not in the list. But C# cannot turn "XL" into a `Size`, so your method is **never called** with a wrong value.

### Step 6 – Results that help

> **Concept.** The model reads the result of your function. An exception text or `null` helps nobody. A good error result says **what** is wrong and **what to do next**. Then the agent can repair its own mistake.

**Create:** `HelpfulResults.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class HelpfulResults
{
    private static string GetPrice(string product, string version) => (product.ToLowerInvariant(), version) switch
    {
        ("mug", _) => "a mug costs 7.08",
        ("cup", "knows synonyms") => "a mug costs 7.08",
        (_, "bare") => "null",
        _ => "error: unknown product name. Our products are: tea, mug, kettle. A cup is called 'mug' here. Call get_price again with the right name."
    };

    public static async Task RunAsync()
    {
        foreach (string version in new[] { "bare", "helpful error", "knows synonyms" })
        {
            AIFunction tool = AIFunctionFactory.Create(([Description("Product name")] string product) => GetPrice(product, version), "get_price", "Returns the price of a product.");
            Console.WriteLine($"{version}:");
            Console.WriteLine($"   {await Caller.AskAsync("What does a cup cost?", tool)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await HelpfulResults.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
bare:
   call: get_price {"product":"cup"}
   I couldn't find the price for a cup. Please provide more details or check the product name.
helpful error:
   call: get_price {"product":"cup"}
   It seems there was a misunderstanding. A cup, or mug, costs. Let me check the price for you with the correct name.
knows synonyms:
   call: get_price {"product":"cup"}
   A cup costs 7.08. It seems like they meant a mug instead of a cup. Could you please clarify if you meant a cup or a mug?
```

**Read the output.**

- *bare*: the agent learns nothing, and so the customer learns nothing.
- *helpful error*: the agent now knows that a cup is called "mug". A strong model would call the tool a second time. The small local model understood the hint, but in our run it stopped there. Try it with a larger model.
- *knows synonyms*: the tool solves the problem itself. This works with **every** model.

The rule: make your tools tolerant first, and give helpful errors for the rest.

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

if (only is "all" or "1") await GuessOrLookUp.RunAsync();
if (only is "all" or "2") await WhatTheModelSees.RunAsync();
if (only is "all" or "3") await Descriptions.RunAsync();
if (only is "all" or "4") await FixedValues.RunAsync();
if (only is "all" or "5") await HelpfulResults.RunAsync();
```

## 6. Expected Output

Part 2 is exact. In the other parts, compare the calls.

**Checklist for a tool**

- [ ] The name is a verb with an object: `get_order_state`
- [ ] The description says when to use it
- [ ] Each parameter has a type, a description and an example
- [ ] Fixed values are an `enum`
- [ ] Errors say what to do next
- [ ] The result is short

**Common mistakes**

| Mistake | Better |
|---|---|
| One tool `DoEverything(string action)` | Several small tools |
| Returning a whole database row with 40 fields | Only the needed fields |
| Trusting the arguments | Check them in the method (Lab 08) |

## 7. Verification

1. Part 1: the version with the function is exact.
2. Part 2: find `required` in the schema.
3. Part 5: only the tolerant tool gives the price with a small model.
4. **Try it.** Remove the sentence "Add ORD- if ..." in part 3. Which argument does the model send?
5. **Think.** Why should a tool not return a password or an internal id? (The model could repeat it in its answer.)

**Key takeaways**

- The model sees only names, descriptions and types.
- Use an `enum` for fixed values.
- A good error result is an instruction for the next step.

Next: [Lab 05 – Connecting an AI Agent to REST APIs](05-Connecting-An-AI-Agent-To-REST-APIs.md)
