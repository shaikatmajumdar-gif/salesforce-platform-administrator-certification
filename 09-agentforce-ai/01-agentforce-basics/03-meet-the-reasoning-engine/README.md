# Meet the Reasoning Engine

> [!NOTE]
>
> Section 3 of 3 · Module [Agentforce Basics](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics) · original page: [Meet the Reasoning Engine](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/enable-customize-copilot)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the reasoning engine that powers Agentforce, called the Atlas reasoning engine. It explains what the engine does, walks through how a user message is processed step by step, and then introduces Agentforce Builder, the workspace in Agentforce Studio where agents are created, customized and tested. By the end you should be able to define the reasoning engine, explain how it works, navigate to Agentforce Builder, and describe its main features (Explorer, Canvas, Preview, Canvas/Script toggle and Agentforce Assistant).

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [⬅️ Previous **2️⃣ Explore Agentforce**](../02-explore-agentforce/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. What a reasoning engine is

- The reasoning engine is like the conductor of an orchestra. It orchestrates how subagents and actions handle a user's request.
- Subagents and actions are the building blocks of an agent. The reasoning engine decides when to launch them during a conversation.
- The reasoning engine behind Agentforce is the Atlas reasoning engine, which is graph-based. Think of it as a flowchart of nodes, variables and transitions, so agents can follow specific, predictable paths.
- Unlike strictly prompt-based reasoning engines, Atlas separates an agent's big-picture workflow from its conversational skills.
- Atlas uses Agent Script, the language for building agents, to combine programmatic expressions with natural language instructions.
- The result is hybrid reasoning. It gives the predictability and control that enterprises demand, plus the flexibility and creativity of large language models (LLMs).

### 2. How a user message flows through Atlas

- Step 1: A user enters a question or request.
- Step 2: The agent routes to the subagent defined as the starting subagent.
- Step 3: The agent resolves the subagent's reasoning instructions in the order they are written. This part is deterministic: programmatic expressions are resolved before the agent talks to the LLM. If the agent transitions to a different subagent, it redirects the conversation immediately.
- Step 4: Once reasoning is complete, the agent builds a prompt from the resulting instructions. The prompt includes agent-level instructions, the recent conversation history, the resolved instructions, and the actions available to the subagent.
- Step 5: The agent sends the prompt to the LLM, which analyzes the information and decides the next step. The LLM either responds to the user, which completes the reasoning loop, or calls an action. If it calls an action, the agent fires that action and any after-action logic tied to it.
- When the user replies with a follow-up or a new topic, that response restarts the journey behind the scenes.

### 3. Getting to Agentforce Builder

- Agentforce Studio is the central hub for creating and managing AI agents. It provides tools to build, customize, test and monitor them.
- To open it, click the App Launcher, search for and select Agentforce Studio, then click Agents if you don't see the All Agents page.
- To start an agent, click New Agent and describe in natural language what you want it to do. Agentforce then creates a new agent in the builder, which gives you a head start.
- The unit's example is Linda building an agent for Cloud Kicks, a custom sneaker retailer. The agent handles general questions, order management, shipping management, product recommendations, nearby store lookup, and trail recommendations for hikers and runners.

### 4. Main features of Agentforce Builder

- Explorer: view and navigate all of the agent's assets and components in one place. This includes agent settings, subagents and their actions, data sources and connections, and more.
- Canvas: a document-style editor for modifying the agent or viewing its details. You can build in natural language in Canvas view.
- Script view: toggle to it to see the scripting language with syntax highlighting and real-time validation.
- Canvas/Script switch: moves between the natural-language Canvas view and the code-based Script view.
- Preview: test the agent by entering utterances. For each message you can see a summary of the agent's reasoning and behavior.
- Agentforce Assistant: a built-in AI assistant that helps you build, debug and refine your agent.
- Further learning: the New Agentforce Builder: Quick Look badge, the Quick Start: Assemble Your First Agent with Agentforce badge, and the Agentforce implementation guides.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Reasoning engine | The component that orchestrates how subagents and actions handle a user's request, much like an orchestra conductor. |
| Atlas reasoning engine | The graph-based reasoning engine that powers Agentforce. It uses hybrid reasoning. |
| Hybrid reasoning | Combining programmatic expressions with natural language instructions. It gives predictability and control along with LLM flexibility. |
| Agent Script | The language for building agents. It combines programmatic expressions with natural language instructions. |
| Starting subagent | The subagent the agent routes to first when a user message arrives. |
| Deterministic | Describes the step where programmatic expressions in the reasoning instructions are resolved in order before the LLM is called. |
| Agentforce Studio | The central hub, opened from the App Launcher, for creating, customizing, testing and monitoring AI agents. |
| Agentforce Builder | The one-stop workspace for creating, customizing and testing agents. It has Explorer, Canvas, Script view, Preview and Agentforce Assistant. |
| Explorer | The builder panel for viewing and navigating all the agent's assets and components. |
| Canvas | A document-style editor for building and viewing an agent in natural language. |
| Script view | The code-based view with syntax highlighting and real-time validation. |
| Preview | The builder panel for testing the agent with utterances. It shows a summary of the agent's reasoning for each message. |
| Agentforce Assistant | The built-in AI assistant that helps build, debug and refine an agent. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the reasoning engine as the orchestra conductor of subagents and actions.
- [ ] I know Atlas is graph-based and uses hybrid reasoning through Agent Script.
- [ ] I can list the five steps a user message follows through Atlas.
- [ ] I can name the four things included in the prompt sent to the LLM.
- [ ] I know the instruction-resolution step is deterministic and happens before the LLM is called.
- [ ] I can explain that the LLM either responds or calls an action.
- [ ] I can navigate App Launcher > Agentforce Studio > Agents > New Agent.
- [ ] I can state what Explorer, Canvas, Script view, Preview and Agentforce Assistant do.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the primary role of the reasoning engine in Agentforce?

- [ ] A. To store user data
- [x] **B. To interpret user requests and select the right subagents and actions** ✅
- [ ] C. To design the user interface
- [ ] D. To manage the agent’s schedule

**Answer:** B

> [!TIP]
>
> **Why:** The reasoning engine is like an orchestra conductor. It orchestrates how subagents and actions handle a user's request. It doesn't store data, design the UI or manage schedules.

### Question 2

What does the Explorer in Agentforce Builder allow you to do?

- [ ] A. Test and debug your AI agent.
- [ ] B. Switch between Script View and Canvas View.
- [ ] C. Interact with an AI assistant that can help you build your AI agent.
- [x] **D. View and navigate all the assets of your AI agent.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Explorer shows all of the agent's assets and components in one place. Testing is Preview, switching views is the Canvas/Script toggle, and the AI helper is Agentforce Assistant.

### Question 3

What is the name of the reasoning engine that powers Agentforce?

- [x] **A. Atlas reasoning engine** ✅
- [ ] B. Einstein Trust Layer
- [ ] C. Data Cloud engine
- [ ] D. Flow Orchestrator

**Answer:** A

> [!TIP]
>
> **Why:** Agentforce is powered by the graph-based Atlas reasoning engine.

### Question 4

What does hybrid reasoning combine?

- [x] **A. Programmatic expressions and natural language instructions** ✅
- [ ] B. Two different LLMs
- [ ] C. Apex and SOQL
- [ ] D. Canvas and Preview

**Answer:** A

> [!TIP]
>
> **Why:** Atlas uses Agent Script to combine programmatic expressions with natural language instructions. This gives predictability plus LLM flexibility.

### Question 5

In the Atlas reasoning flow, what happens immediately after a user enters a request?

- [ ] A. The prompt is sent to the LLM
- [x] **B. The agent routes to the subagent defined as the starting subagent** ✅
- [ ] C. The action fires
- [ ] D. The agent deletes the conversation history

**Answer:** B

> [!TIP]
>
> **Why:** Step 2 routes the request to the starting subagent. Resolving instructions, building the prompt and calling the LLM come later.

### Question 6

Which items are included in the prompt the agent sends to the LLM?

- [x] **A. Agent-level instructions** ✅
- [x] **B. Recent conversation history** ✅
- [x] **C. Resolved instructions** ✅
- [x] **D. Actions available to the subagent** ✅
- [ ] E. The org's full database

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The prompt contains agent-level instructions, recent conversation history, resolved instructions and the subagent's available actions. It doesn't contain the whole database.

### Question 7

Why is the instruction-resolution step described as deterministic?

- [ ] A. The LLM generates the same text every time
- [x] **B. Programmatic expressions are resolved in order before the agent talks to the LLM** ✅
- [ ] C. Users can't change the subagent
- [ ] D. It happens after the response is sent

**Answer:** B

> [!TIP]
>
> **Why:** The agent resolves reasoning instructions in the order they are written, and it resolves programmatic expressions before involving the LLM.

### Question 8

After the LLM analyzes the prompt, what can it do?

- [ ] A. Only respond to the user
- [ ] B. Only call an action
- [x] **C. Either respond to the user or call an action** ✅
- [ ] D. Edit the Agent Script

**Answer:** C

> [!TIP]
>
> **Why:** The LLM can respond to the user, which completes the reasoning loop, or execute an action along with any after-action logic.

### Question 9

How do you reach Agentforce Builder?

- [ ] A. Setup > Users
- [x] **B. App Launcher > Agentforce Studio > Agents > New Agent, or open an existing agent** ✅
- [ ] C. Developer Console > File > New
- [ ] D. AppExchange > Install

**Answer:** B

> [!TIP]
>
> **Why:** Open the App Launcher, select Agentforce Studio, click Agents if the All Agents page isn't showing, and click New Agent or open an agent.

### Question 10

Which Agentforce Builder feature lets you test the agent with utterances and see a summary of its reasoning?

- [ ] A. Explorer
- [x] **B. Preview** ✅
- [ ] C. Script view
- [ ] D. Agentforce Assistant

**Answer:** B

> [!TIP]
>
> **Why:** Preview is for testing with utterances. It shows a summary of the agent's reasoning and behavior for each message.

### Question 11

Which statements about Canvas and Script views are true?

- [x] **A. Canvas is a document-style, natural-language editor** ✅
- [x] **B. Script view offers syntax highlighting and real-time validation** ✅
- [x] **C. You can toggle between them** ✅
- [ ] D. Script view is only available after deployment

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Canvas is natural language and Script is code-based with syntax highlighting and real-time validation. You can switch between them at any time.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A, B, C, D |
| 7 | B |
| 8 | C |
| 9 | B |
| 10 | B |
| 11 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Meet the Reasoning Engine](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/enable-customize-copilot)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [⬅️ Previous **2️⃣ Explore Agentforce**](../02-explore-agentforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
