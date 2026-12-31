# Lab 05 – Connecting an AI Agent to REST APIs

## 1. Context

Most company systems offer a **REST API**: you send an HTTP request and get JSON back. An agent can use it if you put a small **tool** in between.

> **Concept – an interpreter.** The model speaks "language", and the API speaks "HTTP": addresses, status codes, JSON, tokens. The tool is the interpreter. It translates in both directions, leaves out what is not important, and never repeats secrets.

```text
model ──"get_order(ORD-1001)"──▶ your tool ──GET /orders/ORD-1001 + secret token──▶ REST API
model ◀──"delivered, 32.08"───── your tool ◀──────── 200 + large JSON ───────────── REST API
```

## 2. Goal

- Call an API and wrap it in a tool.
- Translate status codes into useful sentences.
- Shorten large JSON answers.
- Protect the address against bad input.
- Handle a slow API.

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
mkdir C:\LearnPath\Module11\Lab05
cd C:\LearnPath\Module11\Lab05
dotnet new web -n AgentRestApi -f net10.0
cd AgentRestApi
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

**Create:** `OrderApi.cs`

```csharp
// A small real REST API. It runs inside this program, so you need only one terminal.
public static class OrderApi
{
    private static WebApplication? _app;

    public static async Task<HttpClient> StartAsync()
    {
        if (_app is null)
        {
            WebApplicationBuilder builder = WebApplication.CreateBuilder();
            builder.Logging.ClearProviders();
            builder.WebHost.UseUrls("http://127.0.0.1:0");                       // 0 = any free port
            _app = builder.Build();
            _app.Use(async (context, next) =>
            {
                if (context.Request.Headers["X-Api-Key"] != "demo-key") { context.Response.StatusCode = 401; return; }
                await next();
            });
            _app.MapGet("/orders/{id}", (string id) => id switch
            {
                "ORD-1001" => Results.Ok(new { id, customer = new { name = "Lena", email = "lena@example.com", taxId = "T-998877" }, state = "delivered", total = 32.08, warehouse = "WH-NORTH", rowVersion = "0x00A1", lines = new[] { new { sku = "TEA", qty = 2, price = 12.50 }, new { sku = "MUG", qty = 1, price = 7.08 } } }),
                "ORD-5000" => Results.StatusCode(500),
                _ => Results.NotFound()
            });
            _app.MapGet("/admin/users", () => "SECRET USER LIST");
            _app.MapGet("/slow", async () => { await Task.Delay(5000); return "late"; });
            await _app.StartAsync();
        }
        HttpClient http = new() { BaseAddress = new Uri(_app.Urls.First()), Timeout = TimeSpan.FromSeconds(2) };
        http.DefaultRequestHeaders.Add("X-Api-Key", "demo-key");                 // the model never sees this key
        return http;
    }
}
```

### Step 2 – The raw API

> **Concept.** First look at what the API really returns, without any AI. You need to know this before you design a tool. Pay attention to status codes and to the size of the JSON.

**Create:** `RawApi.cs`

```csharp
public static class RawApi
{
    public static async Task RunAsync()
    {
        HttpClient http = await OrderApi.StartAsync();
        foreach (string id in new[] { "ORD-1001", "ORD-9999", "ORD-5000" })
        {
            HttpResponseMessage r = await http.GetAsync($"/orders/{id}");
            Console.WriteLine($"{id}: {(int)r.StatusCode} {r.StatusCode} {await r.Content.ReadAsStringAsync()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await RawApi.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
ORD-1001: 200 OK {"id":"ORD-1001","customer":{"name":"Lena","email":"lena@example.com","taxId":"T-998877"},"state":"delivered","total":32.08,"warehouse":"WH-NORTH","rowVersion":"0x00A1","lines":[{"sku":"TEA","qty":2,"price":12.5},{"sku":"MUG","qty":1,"price":7.08}]}
ORD-9999: 404 NotFound 
ORD-5000: 500 InternalServerError 
```

There is a lot in the JSON that a customer must not see (`taxId`) or that nobody needs (`rowVersion`).

### Step 3 – The tool as an interpreter

> **Concept.** The tool does four jobs: call the API, translate the status code into a sentence, take only the needed fields, and return a short text. The model then does not need to know what "404" means.

**Create:** `OrderTool.cs`

```csharp
using System.ComponentModel;
using System.Globalization;
using System.Net;
using System.Text.Json;
using System.Text.RegularExpressions;

public static class OrderTool
{
    [Description("Returns state and total of an order. Use it for every question about an order.")]
    public static async Task<string> GetOrder([Description("Order number, for example ORD-1001")] string orderId)
    {
        if (!Regex.IsMatch(orderId, @"^ORD-\d{4}$")) return "error: an order number looks like ORD-1001. Ask the customer for it.";
        HttpClient http = await OrderApi.StartAsync();
        try
        {
            HttpResponseMessage r = await http.GetAsync($"/orders/{orderId}");
            if (r.StatusCode == HttpStatusCode.NotFound) return $"There is no order {orderId}. Ask the customer to check the number.";
            if (!r.IsSuccessStatusCode) return "The order system has a problem at the moment. Tell the customer to try again later.";
            using JsonDocument json = JsonDocument.Parse(await r.Content.ReadAsStringAsync());
            JsonElement o = json.RootElement;
            return $"{orderId}: {o.GetProperty("state").GetString()}, total {o.GetProperty("total").GetDecimal().ToString("0.00", CultureInfo.InvariantCulture)}";
        }
        catch (Exception ex) when (ex is HttpRequestException or TaskCanceledException)
        {
            return "The order system does not answer at the moment. Tell the customer to try again later.";
        }
    }

    public static async Task RunAsync()
    {
        foreach (string id in new[] { "ORD-1001", "ORD-9999", "ORD-5000", "my last order" }) Console.WriteLine($"{id,-14} -> {await GetOrder(id)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await OrderTool.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
ORD-1001       -> ORD-1001: delivered, total 32.08
ORD-9999       -> There is no order ORD-9999. Ask the customer to check the number.
ORD-5000       -> The order system has a problem at the moment. Tell the customer to try again later.
my last order  -> error: an order number looks like ORD-1001. Ask the customer for it.
```

Test a tool like this **without** the model first. It is a normal method. Only when it works, connect the agent.

### Step 4 – Connect the agent

> **Concept.** We compare two tools: one returns the raw JSON, and the other the short text. Look at the tokens and at what the agent could reveal.

**Create:** `RawOrShort.cs`

```csharp
using System.ComponentModel;
using Microsoft.Extensions.AI;

public static class RawOrShort
{
    [Description("Returns an order. Use it for every question about an order.")]
    private static async Task<string> GetOrderRaw([Description("Order number, for example ORD-1001")] string orderId) =>
        await (await OrderApi.StartAsync()).GetStringAsync($"/orders/{orderId}");

    public static async Task RunAsync()
    {
        IChatClient agent = Ai.Chat.AsBuilder().UseFunctionInvocation().Build();
        foreach (var (label, tool) in new[] { ("raw JSON", AIFunctionFactory.Create(GetOrderRaw, "get_order")), ("short text", AIFunctionFactory.Create(OrderTool.GetOrder, "get_order")) })
        {
            ChatOptions options = Ai.Options(maxTokens: 120);
            options.Tools = [tool];
            ChatResponse r = await agent.GetResponseAsync("Tell me everything that you know about order ORD-1001 in one or two sentences.", options);
            Console.WriteLine($"{label}: {r.Usage?.InputTokenCount} input tokens, tax id in the prompt: {(r.Messages.Any(m => m.Contents.OfType<FunctionResultContent>().Any(f => f.Result?.ToString()?.Contains("T-998877") == true)) ? "YES" : "no")}\n   {r.Text.ReplaceLineEndings(" ")}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await RawOrShort.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
raw JSON: 516 input tokens, tax id in the prompt: YES
   The order ORD-1001 is in the delivered state, with a total amount of $32.08. It was placed by a customer with the name Lena and email lena@example.com, and has a tax ID of T-998877. The order contains two items: 2 tea items priced at $12.5 each and 1 mug priced at $7.08. It was stored in the WH-NORTH warehouse.

short text: 437 input tokens, tax id in the prompt: no
   The order ORD-1001 has been delivered and the total amount is 32.08.
```

What the tool does not return, the agent cannot reveal, and you do not pay for it.

### Step 5 – Protect the address

> **Concept – path manipulation.** The model writes the argument, and the text of a user influences the model. If you put the argument into the URL without a check, `../admin/users` leads to a completely different address. Check the form **before** the call. `Uri.EscapeDataString` is a second protection for values that can contain special characters.

**Create:** `SafeAddress.cs`

```csharp
public static class SafeAddress
{
    public static async Task RunAsync()
    {
        HttpClient http = await OrderApi.StartAsync();
        const string evil = "../admin/users";
        Console.WriteLine($"no protection : {await http.GetStringAsync($"/orders/{evil}")}");
        Console.WriteLine($"escaped       : {(int)(await http.GetAsync($"/orders/{Uri.EscapeDataString(evil)}")).StatusCode}");
        Console.WriteLine($"form is checked: {await OrderTool.GetOrder(evil)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await SafeAddress.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
no protection : SECRET USER LIST
escaped       : 404
form is checked: error: an order number looks like ORD-1001. Ask the customer for it.
```

The first line shows a real security hole. Our key was valid, so the API returned the secret list.

### Step 6 – A slow API

> **Concept.** Without a time limit, your agent waits for as long as the API wants (the default of `HttpClient` is 100 seconds). Set a short timeout, and translate it into a sentence, so that the conversation can continue.

**Create:** `SlowApi.cs`

```csharp
using System.Diagnostics;

public static class SlowApi
{
    public static async Task RunAsync()
    {
        HttpClient http = await OrderApi.StartAsync();                    // Timeout = 2 seconds
        Stopwatch watch = Stopwatch.StartNew();
        string result;
        try { result = await http.GetStringAsync("/slow"); }
        catch (TaskCanceledException) { result = "The system is slow at the moment. Tell the customer to try again later."; }
        Console.WriteLine($"after {watch.Elapsed.TotalSeconds:0} seconds: {result}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await SlowApi.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
after 2 seconds: The system is slow at the moment. Tell the customer to try again later.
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

if (only is "all" or "1") await RawApi.RunAsync();
if (only is "all" or "2") await OrderTool.RunAsync();
if (only is "all" or "3") await RawOrShort.RunAsync();
if (only is "all" or "4") await SafeAddress.RunAsync();
if (only is "all" or "5") await SlowApi.RunAsync();
```

## 6. Expected Output

Parts 1, 2, 4 and 5 are exact. Part 3 depends on the model.

| Status | What the tool tells the model |
|---|---|
| 200 | The few important facts |
| 400 / wrong form | What a correct value looks like |
| 401 / 403 | "Not possible." Log it, because your key may be wrong |
| 404 | "Does not exist. Ask for the number." |
| 429 / 500 / timeout | "Try again later." |

**Common mistakes**

| Mistake | Better |
|---|---|
| A general tool `http_get(url)` | One tool for each task |
| The API key in the prompt | The key only in the `HttpClient` |
| Returning the raw JSON | Choose the fields |

## 7. Verification

1. Part 2: four inputs, four different sentences.
2. Part 3: the tax id reaches the prompt only with the raw JSON.
3. Part 4: the first line is the attack.
4. **Try it.** Add a tool for `POST /orders/{id}/cancel`. Should the agent be allowed to call it alone? (Lab 10)
5. **Think.** Why is a tool `call_api(string url)` a bad idea, even if it is flexible? (The model, and so the user, can reach every address.)

**Key takeaways**

- A tool translates between language and HTTP.
- Return few facts and clear sentences, never raw data and secrets.
- Check arguments, and set a timeout.

Next: [Lab 06 – Implementing Agent Memory](06-Implementing-Agent-Memory.md)
