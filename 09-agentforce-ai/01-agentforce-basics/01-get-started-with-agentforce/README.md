# Get Started with Agentforce

> [!NOTE]
>
> Section 1 of 3 · Module [Agentforce Basics](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics) · original page: [Get Started with Agentforce](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/get-started-with-einstein-copilot)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Agentforce, the Salesforce platform for building and deploying AI agents. You follow Linda Rosenberg, a Salesforce admin at Cloud Kicks, who wants to automate repetitive work and give customers faster, more personalized help. The unit explains what Agentforce is, its out-of-the-box actions, and its three main characteristics: Trusted, Contextual and Accurate, and Predictable. It also shows how a customer conversation improves with an AI agent.

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [↪️ Next **2️⃣ Explore Agentforce**](../02-explore-agentforce/README.md)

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

### 1. What Agentforce is

- Agentforce is a complete, extensible, and open platform for building and deploying AI agents using your existing workflows, data, and integrations.
- AI agents are goal-oriented AI applications that perform tasks and business interactions.
- Agentforce can initiate and complete a sequence of tasks, handle natural language conversations, and securely provide relevant answers drawn from business data.
- It works on desktop and mobile, across a wide range of workflows and interactions.
- You don't need to write code to set up an agent. You enable Agentforce and then create an agent.

### 2. Out-of-the-box agent actions and extensibility

- Summarize Salesforce records such as opportunities, accounts, and cases.
- Draft or revise emails.
- Find and update Salesforce records.
- Aggregate Salesforce data.
- Answer questions with information from your knowledge base.
- You can extend an agent with your existing Salesforce Platform. For example, an existing flow that makes product recommendations can be added to an agent with a few clicks.

### 3. Trusted

- Trust is Salesforce's #1 value, and Agentforce is built with Trust at the core.
- Agents respect Salesforce standard access controls, so they act securely.
- Agentforce integrates with the Einstein Trust Layer, a secure AI architecture built into the Salesforce Platform.
- Data grounding: the Trust Layer grounds and enriches generative prompts with trusted company data.
- Zero-data retention: your data is never retained by third-party LLM providers.
- AI monitoring: AI interactions are logged, giving visibility into each user interaction.
- You can also configure guardrails that guide agent behavior and help it comply with business policies and industry regulations. The Trust Layer doesn't replace guardrails.

### 4. Contextual and Accurate

- Without context, AI models tend to give inaccurate, generic, or unhelpful responses.
- Data 360 gives agents dynamic access to the data they need. It connects structured and unstructured data (CRM data, Slack data, knowledge articles, external data lakes) without copying data from existing warehouses.
- Metadata gives agents the context of your business and the actions available to them. Every field, label, entry, and automation is tagged with metadata that Agentforce can read. This tells the agent how to use a flow or what data to pull in.
- Using real-time data keeps agent interactions with employees and customers accurate.

### 5. Predictable

- LLMs are probabilistic, so their output can't be predicted with 100% certainty.
- Businesses often need agents to follow business rules the same way every time.
- Agentforce gives explicit control over agent behavior.
- Agent Script is the language for building agents in Agentforce. It combines the flexibility of natural language with the reliability of programmatic expressions, so agents can follow a defined, predictable path when needed.

### 6. Cloud Kicks use case

- Without Agentforce, customer Alex waits on hold and gets delayed, incomplete answers about delivery, store locations, and running trails.
- With Agentforce, the AI agent joins immediately, greets the customer, and answers each question with specific details and no pauses.
- Linda's goals are to boost employee productivity by automating repetitive tasks and to give customers more personalized responses.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Agentforce | A complete, extensible, and open platform for building and deploying AI agents using your existing workflows, data, and integrations. |
| AI agent | A goal-oriented AI application that performs tasks and business interactions. |
| Einstein Trust Layer | A secure AI architecture built into the Salesforce Platform that provides data grounding, zero-data retention, and AI monitoring. |
| Data grounding | Enriching generative prompts with trusted company data. |
| Zero-data retention | Third-party LLM providers do not retain your data. |
| Guardrails | Configurable controls that guide agent behavior and help ensure compliance with business policies and industry regulations. |
| Data 360 | Gives agents dynamic access to structured and unstructured data without copying it from existing warehouses. |
| Metadata | Tags on every field, label, entry, and automation that let agents understand business context and available actions. |
| Agent Script | The language for building agents in Agentforce, combining natural language flexibility with programmatic reliability. |
| Probabilistic system | A system, such as an LLM, whose output can't be predicted with 100% certainty. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define Agentforce and AI agents.
- [ ] I can list out-of-the-box agent actions.
- [ ] I can name the three Trust Layer features: data grounding, zero-data retention, and AI monitoring.
- [ ] I know guardrails are configured separately from the Trust Layer.
- [ ] I can explain how Data 360 and metadata make agents contextual and accurate.
- [ ] I can explain why LLMs are unpredictable and how Agent Script helps.
- [ ] I can describe how Agentforce improves the Cloud Kicks customer interaction.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is Agentforce?

- [ ] A. A large language model
- [x] **B. A complete, extensible, and open platform for building and deploying AI agents** ✅
- [ ] C. A suite of Einstein bots
- [ ] D. A Lightning web component

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce is a complete, extensible, and open platform for building and deploying AI agents. It is not an LLM, a bot suite, or a Lightning web component.

### Question 2

Which of these is a benefit of Agentforce being integrated with the Trust Layer?

- [x] **A. Third-party LLM providers never retain your data.** ✅
- [ ] B. A human must review every interaction that an AI agent has with an end user.
- [ ] C. AI interactions need to be manually entered in logs.
- [ ] D. You don’t have to set up guardrails for your agent.

**Answer:** A

> [!TIP]
>
> **Why:** The Trust Layer provides zero-data retention. Interactions are logged automatically, not manually. Human review isn't required for every interaction, and guardrails are still configured separately.

### Question 3

Which are out-of-the-box actions an AI agent can take?

- [x] **A. Summarize records such as cases** ✅
- [x] **B. Draft or revise emails** ✅
- [x] **C. Answer questions from your knowledge base** ✅
- [ ] D. Rewrite your org's Apex code automatically

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Summarizing records, drafting emails, and answering from knowledge are listed out-of-the-box actions. Rewriting Apex is not.

### Question 4

Do you need to write code to set up an AI agent in Salesforce?

- [ ] A. Yes, Apex is required
- [ ] B. Yes, Java is required
- [x] **C. No, you enable Agentforce and create an agent** ✅
- [ ] D. No, but you must first copy all data to a warehouse

**Answer:** C

> [!TIP]
>
> **Why:** The unit says you don't need code. You enable Agentforce and then create an agent.

### Question 5

Which Trust Layer capabilities are described in this unit?

- [x] **A. Data grounding** ✅
- [x] **B. Zero-data retention** ✅
- [x] **C. AI monitoring** ✅
- [ ] D. Automatic deletion of all CRM records

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Trust Layer provides data grounding, zero-data retention, and AI monitoring (logging). It does not delete CRM records.

### Question 6

What does Data 360 provide to agents?

- [x] **A. Dynamic access to structured and unstructured data without copying it from existing warehouses** ✅
- [ ] B. A replacement for the Trust Layer
- [ ] C. A way to avoid using metadata
- [ ] D. A tool for building Lightning pages

**Answer:** A

> [!TIP]
>
> **Why:** Data 360 gives agents dynamic access to the data they need, including CRM data, Slack data, knowledge articles, and external data lakes, without copying data.

### Question 7

Why does metadata matter for Agentforce?

- [ ] A. It encrypts prompts
- [x] **B. It lets agents understand business context and the actions available, such as how to use a flow** ✅
- [ ] C. It replaces access controls
- [ ] D. It stores LLM training data

**Answer:** B

> [!TIP]
>
> **Why:** Every field, label, entry, and automation is tagged with metadata that agents can read. This tells them how to use a flow and what data to pull in.

### Question 8

Why is predictability a challenge with generative AI, and how does Agentforce address it?

- [x] **A. LLMs are probabilistic; Agent Script provides defined, predictable paths** ✅
- [ ] B. LLMs are deterministic; Agent Script adds randomness
- [ ] C. Agents can't follow rules; you must use only prompts
- [ ] D. Agentforce can't be controlled

**Answer:** A

> [!TIP]
>
> **Why:** LLM output can't be predicted with 100% certainty. Agent Script combines natural language flexibility with programmatic expressions so agents can follow defined paths.

### Question 9

Which statement about access controls is true?

- [ ] A. Agents ignore standard access controls
- [x] **B. Agents respect Salesforce standard access controls** ✅
- [ ] C. Only admins' agents respect them
- [ ] D. Access controls apply only on mobile

**Answer:** B

> [!TIP]
>
> **Why:** Agents respect Salesforce standard access controls so they take action securely.

### Question 10

Linda already has a flow that recommends products. How can she use it with an agent?

- [ ] A. Rebuild it in Apex
- [x] **B. Add it to the agent with a few clicks** ✅
- [ ] C. It can't be reused
- [ ] D. Export it to a third-party LLM

**Answer:** B

> [!TIP]
>
> **Why:** Agentforce is extensible, so existing Salesforce Platform features such as flows can be added to an agent with a few clicks.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A, B, C |
| 4 | C |
| 5 | A, B, C |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Agentforce](https://trailhead.salesforce.com/content/learn/modules/einstein-copilot-basics/get-started-with-einstein-copilot)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce Basics**](../README.md) · [↪️ Next **2️⃣ Explore Agentforce**](../02-explore-agentforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
