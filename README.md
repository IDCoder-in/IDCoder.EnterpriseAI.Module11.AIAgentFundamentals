# Module 11 – AI Agent Fundamentals

This module teaches how an AI agent differs from a single chat completion. You will build an agent that follows instructions, selects tools, calls REST APIs, keeps memory, plans work, asks for approval, and recovers from errors. The last lab compares deterministic workflows with autonomous agents.

## Learning objectives

- Explain agent architecture, goals, tools, and memory.
- Build a first AI agent in C#.
- Give the agent instructions and connect it to functions and REST APIs.
- Manage memory and context across turns.
- Select and execute tools, then plan multi-step work.
- Require approval before sensitive actions.
- Handle tool and model failures.
- Choose a deterministic workflow or an autonomous agent for a business task.

## Prerequisites

- .NET AI application experience from Modules 06 and 07.
- Understanding of function calling and conversation history.

## Required software and technology

- .NET 10 SDK
- Git
- A chat model that supports tool calling
- ASP.NET Core, when a lab hosts a REST API for the agent to call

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

Follow the labs in the order listed above. Build the agent loop before you add memory, planning, and approval.
