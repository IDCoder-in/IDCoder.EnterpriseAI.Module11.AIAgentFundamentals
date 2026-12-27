# Module 11 – AI Agent Fundamentals

This module builds a Northwind warehouse and support agent. A chat completion answers one prompt. An agent keeps a **goal**, follows **instructions**, calls **tools**, stores **memory**, stays inside a **context window**, **plans** multi-step work, waits for **approval** before sensitive actions, and recovers from **errors**. The last lab compares a deterministic **workflow** with an autonomous **agent**.

The shared scenario is `ORD-1001` for Northwind Retail. The order total is `32.08`. `SKU-TEA` is `12.50`. `SKU-MUG` is `7.08`. The packing warehouse is `WH-NORTH`. Unknown orders are `ORD-9999` and `ORD-MISSING`.

Labs look up live order facts from SQL Server when the agent needs business data. Chat uses Groq when `GROQ_API_KEY` is set, then OpenAI when `OPENAI_API_KEY` is set, otherwise Ollama `llama3.2:1b`. Each lab prints more than one goal or order and includes corner cases such as an empty goal, an unknown order, a denied approval, or a missing-order recovery.

## Learning objectives

- Explain agent architecture: goal, loop, tools, memory, context window, planning, approval, and errors.
- Build a first AI agent loop in C#.
- Give the agent instructions and connect it to functions and REST APIs.
- Manage memory and trim history when the context window overflows.
- Select and execute the correct tool, then plan multi-step work.
- Require approval before sensitive actions.
- Handle tool failures and recover from `ORD-MISSING`.
- Choose a deterministic workflow or an autonomous agent for a business task.

## Prerequisites

- .NET AI application experience from Modules 06 and 07.
- Understanding of function calling and conversation history.
- Docker Desktop running.

## Required software and technology

- .NET 10 SDK
- Git
- Docker Desktop
- SQL Server container `learnpath-sql` on `localhost,1433`
- Ollama container `learnpath-ollama` with `llama3.2:1b`
- A Groq API key, an OpenAI API key, or Ollama for chat
- ASP.NET Core and `curl.exe` for Lab 05

Start the local services before a lab that names them:

```powershell
docker start learnpath-sql
docker start learnpath-ollama
```

If a container does not exist yet:

```powershell
docker run -d --name learnpath-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=LearnPath!2026" -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull llama3.2:1b
```

SQL Server connection used by the labs:

```text
Server=localhost,1433;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True
```

Wait until SQL Server accepts connections. The first start can take about 20 seconds. Set a chat key only when you have one:

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
```

Never store a real API key in source files.

## Labs

1. [Understanding AI Agents and Their Architecture](Labs/01-Understanding-AI-Agents-And-Architecture.md)
2. [Building Your First AI Agent](Labs/02-Building-First-AI-Agent.md)
3. [Implementing Agent Instructions and Goals](Labs/03-Implementing-Agent-Instructions-And-Goals.md)
4. [Implementing Function Calling in an AI Agent](Labs/04-Implementing-Function-Calling-In-An-AI-Agent.md)
5. [Connecting an AI Agent to REST APIs](Labs/05-Connecting-An-AI-Agent-To-REST-APIs.md)
6. [Implementing Agent Memory](Labs/06-Implementing-Agent-Memory.md)
7. [Implementing Agent Context Management](Labs/07-Implementing-Agent-Context-Management.md)
8. [Implementing Tool Selection and Execution](Labs/08-Implementing-Tool-Selection-And-Execution.md)
9. [Implementing Agent Planning and Task Execution](Labs/09-Implementing-Agent-Planning-And-Task-Execution.md)
10. [Implementing Approval-Based Agent Actions](Labs/10-Implementing-Approval-Based-Agent-Actions.md)
11. [Implementing Agent Error Handling](Labs/11-Implementing-Agent-Error-Handling.md)
12. [Understanding Deterministic Workflows versus Autonomous Agents](Labs/12-Understanding-Deterministic-Workflows-Versus-Autonomous-Agents.md)

## Recommended learning sequence

Follow the labs in the order listed above. Build the agent loop before you add tools, memory, planning, and approval. Run each lab with the happy-path goal, then repeat the corner cases in the verification section: empty goals, unknown orders, memory follow-up turns, context trim overflow, the unused tool, denied and approved actions, `ORD-MISSING` recovery, and workflow versus agent on two tasks.
