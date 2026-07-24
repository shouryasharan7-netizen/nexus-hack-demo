# AI On-Call Engineer 🤖

**Track:** Track A | Agentic AI  
**Hackathon:** NexusHacks 2026

## 🚀 The Problem & Real-World Impact
Software engineers waste countless hours triaging routine production bugs. When Sentry fires an alert, developers have to manually hunt down the file, reproduce the error, and write a patch. This delays feature work and increases mean-time-to-resolution (MTTR).

## 🧠 The Solution
The **AI On-Call Engineer** is an autonomous agent built with LangGraph. It acts as a first responder for production alerts:
1. Intercepts error stack traces.
2. Uses GitHub APIs to locate and read the offending code.
3. Uses Groq's blazing-fast Llama-3 model to reason through the root cause and generate a defensive patch.
4. Autonomously opens a Pull Request with the fix, ready for human review.

## 🏗️ System Architecture
The agent relies on a stateful graph to ensure robust execution:

- **Orchestrator Node:** Parses the alert and manages the state.
- **Investigation Node:** Connects to GitHub to fetch the file contents.
- **Reasoning Node:** Formulates the fix.
- **Execution Node:** Commits the code to a new branch and creates the PR.

## 🛠️ Tech Stack
- **LangGraph:** Agent state management and orchestration.
- **Groq (Llama-3.3-70b):** High-speed LLM reasoning.
- **PyGithub:** Direct repository manipulation.
- **Python:** Core scripting.
