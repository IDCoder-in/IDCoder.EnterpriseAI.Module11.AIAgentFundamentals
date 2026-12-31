# Module 11 – AI Agent Fundamentals

A chat model only writes text. An **agent** can also **do** something: it gets a goal, uses tools, looks at the results, and decides on the next step.

In this module, you build the parts of an agent yourself, one topic in each lab: the loop, the instructions, the tools, the memory, the plan, the approval and the error handling. When you know what happens inside, a framework (Module 12) is no longer magic.

```text
goal ─▶ model decides ─▶ tool runs in C# ─▶ result ─┐
             ▲                                      │
             └──────── again, until finished ◀──────┘
```

## How each lab works

Each lab is an **independent lesson about one topic**. It is not a part of a larger project, and you do not need code from any other lab. You can start with the lab that interests you.

Every lab follows the same path:

1. **Context** explains the idea in simple words, with an everyday comparison.
2. Each step starts with a **Concept** box. You read *what* and *why* before you write code.
3. You add **one small file per idea** and run only this part, for example `dotnet run -- 2`.
4. You compare: **without and with** the concept, or several inputs with the same code.
5. **Read the output** explains what you see, including mistakes that models make.
6. **Verification** has checks, small experiments (**Try it**) and the key takeaways.

> **Your output will look different.** Models do not always write the same words. The printed outputs come from real runs with the local model named below. Compare the *pattern*, not each word. Labs or parts that do not call a model are marked, and there your output should match.

## Learning objectives

- Explain an agent, its loop and its parts in simple words.
- Write clear instructions and goals, and test them.
- Give an agent tools and REST APIs in a safe way.
- Manage memory and a limited context.
- Plan tasks with several steps.
- Ask a person before a dangerous action, and handle errors.
- Decide between a fixed workflow and an agent.

## Prerequisites

- C# with `async`/`await` and records.
- You can call a model with `IChatClient` (Module 06).
- Basic knowledge of tool calling (Module 07) helps, but Lab 04 explains it again.

## Setup

You need the **.NET 10 SDK** and a chat model. The labs choose a provider in this order:

| Provider | Setting | Chat model |
|---|---|---|
| Groq (hosted) | `GROQ_API_KEY` | `openai/gpt-oss-20b` |
| OpenAI (hosted) | `OPENAI_API_KEY` | `gpt-4.1-mini` |
| Ollama (local, free) | nothing | `qwen2.5:3b` |

For the local way, install Docker Desktop and run this once:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b        # chat
```

Later, `docker start learnpath-ollama` is enough.

> **Small models make mistakes.** `qwen2.5:3b` is free and runs on a normal computer, but it sometimes chooses a wrong tool or calculates wrongly. The labs show such mistakes on purpose and explain how your program protects itself. A larger model makes fewer mistakes, but never none.

Never write a real API key in a source file. Use environment variables or user secrets.

All example data is in memory. You do not need a database.

## Labs

| Lab | The question it answers | What you compare |
|---|---|---|
| 1. [Understanding AI Agents and Their Architecture](Labs/01-Understanding-AI-Agents-And-Architecture.md) | What makes a program an agent? | Chat, workflow and agent; with and without a tool |
| 2. [Building Your First AI Agent](Labs/02-Building-First-AI-Agent.md) | How does the loop work inside? | One step and a loop; without and with a limit |
| 3. [Implementing Agent Instructions and Goals](Labs/03-Implementing-Agent-Instructions-And-Goals.md) | How do I tell the agent what to do? | Vague and clear instructions; two versions with the same tests |
| 4. [Implementing Function Calling in an AI Agent](Labs/04-Implementing-Function-Calling-In-An-AI-Agent.md) | How does an agent use C# functions? | Without and with tools; bare and helpful descriptions |
| 5. [Connecting an AI Agent to REST APIs](Labs/05-Connecting-An-AI-Agent-To-REST-APIs.md) | How does an agent use a web API? | Raw and small results; good and bad answers of the API |
| 6. [Implementing Agent Memory](Labs/06-Implementing-Agent-Memory.md) | How does an agent remember? | Without and with memory; short and long memory |
| 7. [Implementing Agent Context Management](Labs/07-Implementing-Agent-Context-Management.md) | What if the conversation becomes too long? | Everything, a window and a summary |
| 8. [Implementing Tool Selection and Execution](Labs/08-Implementing-Tool-Selection-And-Execution.md) | How does the agent choose the right tool? | Few and many tools; good and bad names |
| 9. [Implementing Agent Planning and Task Execution](Labs/09-Implementing-Agent-Planning-And-Task-Execution.md) | How does an agent solve larger tasks? | Without and with a plan |
| 10. [Implementing Approval-Based Agent Actions](Labs/10-Implementing-Approval-Based-Agent-Actions.md) | How does a person stay in control? | Yes and no; safe and dangerous actions |
| 11. [Implementing Agent Error Handling](Labs/11-Implementing-Agent-Error-Handling.md) | What if a tool fails? | Raw and helpful errors; with and without a fallback |
| 12. [Understanding Deterministic Workflows versus Autonomous Agents](Labs/12-Understanding-Deterministic-Workflows-Versus-Autonomous-Agents.md) | Do I need an agent at all? | The same task as a workflow, an agent and a hybrid |

## Recommended learning sequence

Do Labs 01 to 04 first, in this order. They explain the loop and the tools. After that, you can choose freely. Read **Lab 10** before you give an agent any tool that changes something, and **Lab 12** before you start your own project. It may save you from building an agent that you do not need.
