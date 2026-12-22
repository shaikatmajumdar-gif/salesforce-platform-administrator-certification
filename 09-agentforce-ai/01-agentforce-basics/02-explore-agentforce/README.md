# Explore Agentforce

> [!NOTE]
>
> Section 2 of 3 · Module [Agentforce Basics](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics) · original page: [Explore Agentforce](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/explore-einstein-copilot)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains what makes Agentforce work. Agentforce has four basic components: the agent, its subagents, its actions, and the reasoning engine. This unit covers the first three. Agents are goal-oriented and autonomous. Subagents define the jobs an agent can do, and actions are what the agent uses to do those jobs. Salesforce provides standard subagents and actions out of the box. You can also build custom ones for business-specific processes. The reasoning engine, which orchestrates everything behind the scenes, is introduced at the end as the final building block. The unit takes about 10 minutes. The scenario follows Linda at Cloud Kicks, who wants to understand Agentforce before she sets it up.

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce**](../01-get-started-with-agentforce/README.md) · [↪️ Next **3️⃣ Meet the Reasoning Engine**](../03-meet-the-reasoning-engine/README.md)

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

### 1. How Agentforce works

- Agentforce has four basic components: the agent, its subagents, its actions, and the reasoning engine.
- Learning objectives: define what subagents and actions are, and explain the difference between standard and custom subagents and actions.

### 2. The agent

- Agentforce helps you create, customize, and test AI agents that perform tasks and business interactions. You can currently build and launch agents for employees and customers.
- Agents are goal-oriented and autonomous. They perform business tasks and make data-driven decisions.
- Agentforce Employee Agent helps employees across workflows and tasks. It is built into the Salesforce interface.
- Agentforce Sales Coach gives sales reps personalized coaching for challenging conversations.
- Agentforce for Service resolves common customer inquiries autonomously and processes incoming cases.
- Agentforce SDR handles new or updated leads, sends customized intro emails, responds to replies, and connects qualified leads with sales reps.
- The Agent Types and Considerations documentation describes agent types and default templates for specific clouds and use cases.

### 3. Subagents and actions

- Agents are made up of subagents, which define the different jobs an agent can do.
- Subagents include instructions that tell the agent how to make decisions and what it should and shouldn't do. They set boundaries and context that control the agent's behavior.
- Subagents contain a set of actions that the agent uses to do its job. For example, an Order Management subagent might include Get Order by Order ID, Get Order by Email Address, Look Up Return Status, and Create Return Label.
- When a user makes a request, the agent picks the right subagent and launches the appropriate actions within it. This focuses the agent on the most relevant tasks and data.
- Actions also have instructions that tell the agent what the action does. An action's names, descriptions, inputs, and outputs determine when and how it is used. Better instructions make the action perform more predictably and make interactions more reliable.

### 4. Standard and custom subagents

- Standard subagents are predefined and come with commonly used actions for various business scenarios. They suit quick implementation.
- Examples of standard subagents: General CRM (handles requests about CRM data, such as identifying, summarizing, or updating records, drafting or refining emails, aggregating data, and finding objects), Close Deals (gives sellers recommendations based on past deals won, conversation signals, and customer sentiment, and answers pricing questions), and Marketing Campaigns (drafts branded briefs and campaigns in Marketing Cloud).
- Some subagents are designed for specific clouds or licenses and may need additional permissions or licenses.
- Custom subagents tailor an agent to specific business needs. You define the subagent, its actions, and its instructions.
- Example: Cloud Kicks' Shipping Management custom subagent guides the agent to check inventory, review shipping options, and confirm the delivery date. It could answer 'Do you have the blue sneakers in stock? And can I get them next week?'

### 5. Standard and custom actions

- Standard actions handle general use cases, from simple queries to complex operations. Some are available to all users with Agentforce access. Others need additional licenses for specific clouds or products.
- Some standard actions are system actions. They are critical and can't be removed.
- Query Records finds and retrieves records based on conditions, such as field values.
- Summarize Record summarizes a single CRM record.
- Draft or Revise Email creates an email draft or revises the latest generated version.
- Answer Questions with Knowledge answers questions from relevant knowledge articles. It requires a Knowledge license.
- Custom actions are for business-specific processes and workflows. They are built on existing platform features: invocable and REST Apex classes, autolaunched flows, prompt templates, and external services.
- Flows can connect to MuleSoft APIs. Apex and flows can connect to third-party APIs. Apex or flows can also access engagement, website, or third-party data through Data 360.
- The Quick Start: Agent Actions badge gives hands-on practice with agent actions.

### 6. The final building block

- The reasoning engine is the component that orchestrates everything behind the scenes. It is the final building block of Agentforce and is covered in the next unit.
- Resources: Salesforce Help articles on What Are Agents?, best practices for writing subagent instructions, best practices for agent action instructions, Agent Actions, and Create a Custom Subagent.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agent | A goal-oriented, autonomous AI assistant that performs business tasks and makes data-driven decisions. |
| Subagent | A definition of a job an agent can do. It has instructions that set boundaries and context, plus a set of actions. |
| Action | A task that the agent uses within a subagent to do its job. It has a name, description, inputs, outputs, and instructions. |
| Standard subagent | A predefined Salesforce subagent for common use cases, such as General CRM, Close Deals, or Marketing Campaigns. |
| Custom subagent | A subagent you define, with your own actions and instructions, for business-specific needs. |
| Standard action | A Salesforce-provided action for general use cases, such as Query Records or Summarize Record. |
| Custom action | An action you build on platform features such as Apex, flows, prompt templates, and external services. |
| System action | A critical standard action that can't be removed. |
| Reasoning engine | The component of Agentforce that orchestrates everything behind the scenes. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the four components of Agentforce.
- [ ] I can define a subagent and an action.
- [ ] I can explain how the agent picks a subagent and launches actions.
- [ ] I can give examples of standard subagents and standard actions.
- [ ] I know that some standard subagents and actions need additional licenses or permissions.
- [ ] I can list the platform features that custom actions are built on.
- [ ] I can explain why action instructions matter.
- [ ] I know that the reasoning engine orchestrates everything behind the scenes.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What’s the primary difference between standard and custom actions in Agentforce?

- [x] **A. Standard actions are built by Salesforce, while custom actions are built by customers to meet specific business needs.** ✅
- [ ] B. Standard actions can only be used with internal agents, while custom actions are for customer-facing agents.
- [ ] C. Standard actions are more complex and require additional licenses, while custom actions are simpler, and do not.
- [ ] D. Standard actions are used for data retrieval, while custom actions are used for data manipulation.

**Answer:** A

> [!TIP]
>
> **Why:** Standard actions come from Salesforce's library. Custom actions are built by customers for their own processes. The other options are wrong. Both kinds can be used with employee or customer agents. Only some standard actions need extra licenses. Both kinds can retrieve or change data.

### Question 2

Which of these best describes the role of subagents in Agentforce?

- [ ] A. Subagents are predefined scripts that the agent follows without deviation.
- [x] **B. Subagents provide the agent with a set of actions and instructions to perform specific tasks.** ✅
- [ ] C. Subagents are used to store user data and preferences.
- [ ] D. Subagents are a new type of AI model.

**Answer:** B

> [!TIP]
>
> **Why:** A subagent defines a job. It includes instructions and a set of actions. It isn't a rigid script, a data store, or an AI model.

### Question 3

Which are the four basic components of Agentforce?

- [x] **A. The agent, subagents, actions, and the reasoning engine** ✅
- [ ] B. The agent, flows, Apex classes, and prompt templates
- [ ] C. Subagents, actions, Knowledge, and Data 360
- [ ] D. The agent, the user, the topic, and the record

**Answer:** A

> [!TIP]
>
> **Why:** The unit names the agent, its subagents and actions, and the reasoning engine as the four components.

### Question 4

What happens when a user makes a request to an agent?

- [ ] A. The agent runs every action it has, in order.
- [x] **B. The agent picks the right subagent and launches the appropriate actions within it.** ✅
- [ ] C. The request is sent to an administrator for approval.
- [ ] D. The agent only responds with a knowledge article.

**Answer:** B

> [!TIP]
>
> **Why:** The agent chooses the relevant subagent and then its actions. This focuses it on the most relevant tasks and data.

### Question 5

Which elements of an action determine when and how it is used?

- [x] **A. Its names, descriptions, inputs, and outputs** ✅
- [ ] B. Only its license
- [ ] C. Only the user's profile
- [ ] D. The color of the agent's icon

**Answer:** A

> [!TIP]
>
> **Why:** Action names, descriptions, inputs, and outputs act as instructions. Better instructions make the action perform more predictably.

### Question 6

Which platform features can custom actions be built on?

- [x] **A. Invocable and REST Apex classes** ✅
- [x] **B. Autolaunched flows** ✅
- [x] **C. Prompt templates** ✅
- [x] **D. External services** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are listed as foundations for custom actions.

### Question 7

Which standard action requires a Knowledge license?

- [ ] A. Query Records
- [ ] B. Summarize Record
- [ ] C. Draft or Revise Email
- [x] **D. Answer Questions with Knowledge** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Answer Questions with Knowledge answers questions from knowledge articles, so it requires a Knowledge license.

### Question 8

What is true of system actions?

- [x] **A. They are critical and can't be removed.** ✅
- [ ] B. They must always be custom-built.
- [ ] C. They only work with Agentforce SDR.
- [ ] D. They are optional and can be deleted at any time.

**Answer:** A

> [!TIP]
>
> **Why:** Some standard actions are system actions. They are critical and can't be removed.

### Question 9

Cloud Kicks wants an agent to check inventory, review shipping options, and confirm delivery dates. What fits best?

- [ ] A. The standard Marketing Campaigns subagent
- [x] **B. A custom Shipping Management subagent with assigned actions** ✅
- [ ] C. Only the Summarize Record action
- [ ] D. The reasoning engine alone

**Answer:** B

> [!TIP]
>
> **Why:** This is a business-specific need, so a custom subagent with its own actions and instructions fits. Marketing Campaigns drafts campaigns in Marketing Cloud.

### Question 10

Which standard subagent handles requests about Salesforce CRM data, such as summarizing or updating records and drafting emails?

- [ ] A. Close Deals
- [x] **B. General CRM** ✅
- [ ] C. Marketing Campaigns
- [ ] D. Shipping Management

**Answer:** B

> [!TIP]
>
> **Why:** General CRM covers CRM data requests. Close Deals helps sellers close deals. Marketing Campaigns drafts Marketing Cloud campaigns. Shipping Management is the custom example.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A, B, C, D |
| 7 | D |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Explore Agentforce](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/explore-einstein-copilot)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Agentforce**](../01-get-started-with-agentforce/README.md) · [↪️ Next **3️⃣ Meet the Reasoning Engine**](../03-meet-the-reasoning-engine/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
