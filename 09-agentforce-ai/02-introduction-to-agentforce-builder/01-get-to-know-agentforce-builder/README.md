# Get to Know Agentforce Builder

> [!NOTE]
>
> Section 1 of 1 · Module [Introduction to Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agent-builder) · original page: [Get to Know Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agent-builder/get-to-know-agent-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce Builder, the step-by-step interface for creating, customizing, previewing and deploying AI agents (your "Agentforce" workforce) to places like Slack, your CRM or your website. You'll tour Agentforce Studio (the Build and Observe panes and the Agents panel), see how the New Agent flow works (pick a template or describe the agent's purpose, then name it), learn the tools used to customize an agent (Explorer palette, Canvas, Script view, Preview, Settings, Asset Library), and see how Agentforce Observability (Analytics and Optimization) helps you improve agents after release. Earning Introduction to Agentforce and Autonomous Agents first is recommended.

---
---

[↩️ Back to **Introduction to Agentforce Builder**](../README.md)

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

### 1. Why Agentforce Builder

- With Agentforce, admins or users with Agentforce permissions can build a workforce of AI agents that help customers and employees, for example helping sales reps with prospecting, supporting customer service with help requests, or giving feedback in sales role-play scenarios.
- Agentforce Builder helps you create and deploy agents to where employees or customers need them, such as Slack, your CRM, or your website.
- Its step-by-step interface guides you through the choices and information-gathering that qualify each agent for its role. You can also preview and fine-tune agents in it.

### 2. Agentforce Studio

- Find Agentforce Studio in the App Launcher.
- Build pane: access the agents you've created, launch Agentforce Test Suites, create or modify prompt templates, add or update data your agent can access (data libraries, retrievers, search indexes), and choose which AI models your agents use.
- Observe pane: monitor agent performance through agent analytics, and review agent insights and session data from customer or employee interactions to optimize performance.
- Agents panel: view a clickable list of all your agents and click the New Agent button to open Agentforce Builder and create a brand new agent.

### 3. Building a new agent

- Clicking New Agent starts a guided process.
- What do you want your agent to do?: choose from many preconfigured agent templates. Using a preconfigured template is best practice because common subagents, actions and variables are already included for that type of agent.
- If no template fits, type the agent's purpose in the What do you want your agent to do? field.
- The template you choose or the description you write defines the subagents and actions associated with your agent.
- Name your agent: choose a descriptive name.

### 4. Customizing your agent

- After you name the agent and click Let's Go, relevant subagents and actions are automatically associated and the agent becomes functional. You can then try it out and customize it further.
- Explorer palette: add or edit subagents, actions, variables, data sources and more.
- Canvas panel: modify the agent with the natural language editor, add logic with quick actions, or use the picker to add resources like subagents, actions and variables.
- Preview mode: test the agent and view behind-the-scenes conversation details showing which subagents, actions, instructions and reasoning were used to answer your preview queries. Refine based on performance.
- Canvas and Script views: switch between natural language Canvas and code-based Script views. Changes in one show up in the other.
- Conversation Preview pane: interact with the agent using real-world scenarios it was designed for, or not designed for, to see how it performs.
- Save the current draft, or commit a version that you can activate to make it available to users. A committed version can't be modified, but you can create a draft and modify that.
- Settings menu: edit the agent's name and description, set the languages it responds in, craft instructions guiding how it interacts with users, and customize welcome and error messages to match your business's voice and tone.
- Asset Library: add or update subagents and actions from it, or create new ones.

### 5. Agentforce Observability

- Use the Observe pane in Agentforce Studio to see how a released agent performs and what to improve.
- Agentforce Analytics captures every event and interaction within a session and logs them as individual events that you can query to optimize your agent.
- Agentforce Optimization digs into conversations for insights on issues like unresolved interactions and knowledge gaps. Capabilities include intents, quality scores, session analysis and trend identification.
- With observability information, return to Agentforce Builder to refine your agent.
- Some Agentforce Observability tools require Data 360 licenses.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce Builder | The step-by-step interface for creating, customizing, previewing and deploying Agentforce agents. |
| Agentforce Studio | The area, found in the App Launcher, with the Build and Observe panes and the Agents panel. |
| Build pane | Part of Agentforce Studio for accessing agents, Test Suites, prompt templates, data (libraries, retrievers, search indexes) and AI model choices. |
| Observe pane | Part of Agentforce Studio with tools for monitoring agent performance through analytics, insights and session data. |
| Agent template | A preconfigured agent type that already includes common subagents, actions and variables; best practice for starting a new agent. |
| Explorer palette | Builder tools for adding or editing subagents, actions, variables, data sources and more. |
| Canvas | The panel with a natural language editor, quick actions and a picker for modifying an agent; it syncs with the code-based Script view. |
| Script view | The code-based view of an agent; changes sync with Canvas view. |
| Preview mode | Where you test your agent and see which subagents, actions, instructions and reasoning it used. |
| Conversation Preview pane | Pane for interacting with your agent using real-world scenarios to see how it performs. |
| Committed version | A version of the agent you can activate for users; it can't be modified, but you can create a draft from it. |
| Asset Library | Source from which you add existing subagents and actions to an agent, or where you create new ones. |
| Agentforce Analytics | Observability tool that logs every event and interaction within a session as individual, queryable events. |
| Agentforce Optimization | Observability tool for conversation insights such as unresolved interactions and knowledge gaps, with intents, quality scores, session analysis and trends. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Agentforce Builder's guided setup helps you create an agent.
- [ ] Name what the Build pane and Observe pane do and where to find Agentforce Studio.
- [ ] State why preconfigured templates are best practice and what defines an agent's subagents and actions.
- [ ] List the customization tools: Explorer palette, Canvas, Script view, Preview, Conversation Preview, Settings, Asset Library.
- [ ] Distinguish saving a draft from committing a version, and know committed versions can't be edited.
- [ ] Describe Agentforce Analytics versus Agentforce Optimization and note that some tools need Data 360 licenses.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What influences the subagents and actions that are associated with your agent?

- [ ] A. The variables you set
- [x] **B. The template you choose or the description of the agent you write** ✅
- [ ] C. Data sources
- [ ] D. The language settings your agent interacts in

**Answer:** B

> [!TIP]
>
> **Why:** The template you choose or the description you write for your agent defines the subagents and actions associated with it. Variables, data sources and language settings are customizations you make, not what determines the initial association.

### Question 2

Where can you test your agent’s performance?

- [ ] A. In the Language settings panel
- [ ] B. In a predefined template
- [x] **C. In Preview mode** ✅
- [ ] D. In the Agent Router

**Answer:** C

> [!TIP]
>
> **Why:** Preview mode lets you test your agent and see which subagents, actions, instructions and reasoning it used. Language settings and templates configure the agent; they don't test it.

### Question 3

Which is the best practice when starting a new agent?

- [ ] A. Always describe the agent from scratch
- [x] **B. Use a preconfigured template when one fits the job** ✅
- [ ] C. Build everything manually in Script view
- [ ] D. Skip naming until after activation

**Answer:** B

> [!TIP]
>
> **Why:** Preconfigured templates already include common subagents, actions and variables for that agent type. You describe the purpose only if no template fits.

### Question 4

Which Agentforce Studio pane would you use to choose the AI models your agents use?

- [ ] A. Observe pane
- [x] **B. Build pane** ✅
- [ ] C. Preview pane
- [ ] D. Settings menu

**Answer:** B

> [!TIP]
>
> **Why:** The Build pane covers agents, Test Suites, prompt templates, data and AI model choices. The Observe pane is for monitoring performance.

### Question 5

Which are true about a committed version of an agent? (Select all that apply.)

- [x] **A. You can activate it to make it available to users** ✅
- [ ] B. You can modify it directly
- [x] **C. You can create a draft and modify the draft** ✅
- [ ] D. It is the same as saving a draft

**Answer:** A, C

> [!TIP]
>
> **Why:** Committed versions can be activated but not edited directly; you create a draft to make changes. Saving only stores the current draft.

### Question 6

Where can you edit the agent's welcome and error messages and the languages it responds in?

- [x] **A. Settings menu** ✅
- [ ] B. Explorer palette
- [ ] C. Observe pane
- [ ] D. Asset Library

**Answer:** A

> [!TIP]
>
> **Why:** The Settings menu holds the name, description, languages, instructions, and welcome and error messages. The Explorer palette handles subagents, actions, variables and data sources.

### Question 7

Which tool captures every event and interaction within a session as individual events you can query?

- [ ] A. Agentforce Optimization
- [x] **B. Agentforce Analytics** ✅
- [ ] C. Conversation Preview
- [ ] D. Agentforce Test Suites

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce Analytics logs session events for querying. Optimization focuses on insights like unresolved interactions and knowledge gaps.

### Question 8

What is true of Canvas and Script views?

- [ ] A. They are independent, so changes don't carry over
- [x] **B. Changes in one appear in the other** ✅
- [ ] C. Only Script view can edit subagents
- [ ] D. Canvas is code-based and Script is natural language

**Answer:** B

> [!TIP]
>
> **Why:** Canvas is the natural language view and Script is the code-based view. Changes in either show up in the other.

### Question 9

Which capabilities are part of Agentforce Optimization? (Select all that apply.)

- [x] **A. Intents** ✅
- [x] **B. Quality scores** ✅
- [x] **C. Session analysis** ✅
- [x] **D. Trend identification** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** Optimization includes intents, quality scores, session analysis and trend identification to reveal issues such as unresolved interactions and knowledge gaps.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A, C |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A, B, C, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Agentforce Builder](https://trailhead.salesforce.com/content/learn/modules/introduction-to-agent-builder/get-to-know-agent-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Introduction to Agentforce Builder**](../README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
