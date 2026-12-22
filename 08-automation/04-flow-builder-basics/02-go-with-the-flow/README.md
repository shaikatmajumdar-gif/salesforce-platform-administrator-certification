# Go with the Flow

> [!NOTE]
>
> Section 2 of 4 · Module [Flow Builder Basics](https://trailhead.salesforce.com/content/learn/modules/flow-basics) · original page: [Go with the Flow](https://trailhead.salesforce.com/content/learn/modules/flow-basics/go-with-the-flow-th)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the vocabulary and mindset of Salesforce Flow. It explains how Salesforce Flow, Flow Builder, and flows relate, why flows are a declarative (clicks, not code) automation tool, and how to decide between flows and code. It closes with an example in which an admin, Flo Smith, chooses a flow over a Quick Action or a Lightning component to stop duplicate and accountless contacts.

---
---

[↩️ Back to **Flow Builder Basics**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Business Process Automation**](../01-get-started-with-business-process-automation/README.md) · [↪️ Next **3️⃣ Meet Flow Builder**](../03-meet-flow-builder/README.md)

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

### 1. Flowcabulary: key terms

- Salesforce Flow is the blanket term for everything in Salesforce that lets you create, manage, and run automation with clicks, not code. It also includes separate products such as Flow Orchestration and Flow Integration powered by MuleSoft.
- A flow is an automation configuration saved in Salesforce with the structure of a flowchart. It automates a business process by collecting data and using that data to make things happen. It can affect your Salesforce org and external systems.
- Flow Builder is the primary tool for creating flows.
- A Flownatic is someone who enjoys creating flows.
- In short: Salesforce Flow includes multiple tools. One of them, Flow Builder, helps you create flows.

### 2. Flows are friends

- Flows look like flowcharts, made of boxes and connecting arrows showing the ordered details of a process. Unlike a flowchart, which only shows a process, a flow can actually perform the steps.
- You can think of flows as visual coding. You build them with clicks, not code, but you need to understand some programming concepts and logic.
- Flows aren't the only automation tool. Others include formulas, validation rules, quick actions, Apex, and tools for specific situations such as escalation and auto-response rules.
- Flows can automate a very broad range of processes. Examples: guide a site member through a credit card request, reassign a case when a tech clicks Escalate, update an account's contacts when the account is updated, send a custom message to an external system when an opportunity stage changes, create a task when a platform event occurs, create a renewal opportunity when an opportunity closes, show and apply discounts on open opportunities, and update a lead after a certain time passes or at a specified time.
- Custom code often needs an Apex developer and is complicated and expensive to build and maintain.
- Declarative means it doesn't require software programming skills. Flow Builder is a declarative tool.

### 3. Know when to flow

- Admins already use declarative tools, such as creating custom fields and designing Lightning pages. Understanding objects and fields puts you halfway toward understanding flows.
- In general, consider declarative options before custom code. Declarative automation is usually easier to create and support, and coders are harder to find and more expensive.
- Don't avoid code entirely. Some use cases are better solved with code because of requirements and limitations, and code can do things flows can't. Most common automation scenarios can be built in flows.
- Example: generating a PDF isn't something flows do naturally, so code is needed. If several user-facing forms need PDF generation, a developer can create a PDF-generating Apex plugin that users run from the flows you build.
- There's no simple, definitive rule for flow versus code. Experimenting in a flow first and moving to code if it doesn't work out is perfectly fine.

### 4. Example: Pyroclastic, Inc.

- Problem: sales reps ignore many fields when logging contacts, creating accountless contacts, and they create duplicates instead of searching first.
- Use case: capture only the required fields (First Name and Last Name) and the associated account. If a matching contact exists, update it. If not, create one. Then confirm what happened by posting on Chatter, and confirm to the user that the process is complete.
- Chatter is used rather than email because more users can see it than a closed channel.
- The solution needs a form to capture information, plus conditional logic and actions.
- Options compared: a Quick Action has a form but no conditional logic and actions, and requires no code. A flow has a form and conditional logic and actions, and requires no code. A Lightning component can do both but requires code.
- Quick Actions are ruled out because the use case needs conditional logic and actions. Lightning components can only be written with code. Flo has little coding experience and wants a solution she can support herself, so she starts with the simplest option that fits: a flow.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Salesforce Flow | The blanket term for everything in Salesforce that lets you create, manage, and run automation with clicks, not code, including Flow Orchestration and Flow Integration powered by MuleSoft. |
| Flow | An automation configuration saved in Salesforce with the structure of a flowchart that collects data and uses it to make things happen in Salesforce or external systems. |
| Flow Builder | The primary declarative tool for creating flows. |
| Flownatic | A person who enjoys creating flows. |
| Declarative | Not requiring software programming skills; built with clicks, not code. |
| Quick Action | A declarative tool that can provide a form but can't do conditional logic and actions. |
| Lightning component | A UI building block that can provide a form and conditional logic and actions, but can only be written with code. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how Salesforce Flow, Flow Builder, and flows relate.
- [ ] I can define Flownatic and declarative.
- [ ] I can explain how a flow differs from a flowchart.
- [ ] I can list other automation tools besides flows.
- [ ] I can give examples of what flows can automate.
- [ ] I can explain why declarative options are generally considered before code.
- [ ] I can describe when code is a better fit, such as PDF generation.
- [ ] I can explain why the Pyroclastic example uses a flow rather than a Quick Action or Lightning component.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does Flow Builder relate to Salesforce Flow?

- [x] **A. Flow Builder is a part of Salesforce Flow.** ✅
- [ ] B. Salesforce Flow is a part of Flow Builder.
- [ ] C. Salesforce Flow is the fastest version of Flow Builder.
- [ ] D. Flow Builder is an alternative to Salesforce Flow.

**Answer:** A

> [!TIP]
>
> **Why:** Salesforce Flow is the umbrella term for all flow automation tools and products. Flow Builder is one of those tools, the primary one for creating flows. The other options reverse or misstate the relationship.

### Question 2

When should you build a flow?

- [ ] A. Every time you need to automate something
- [x] **B. When you want to automate without writing code** ✅
- [ ] C. When you need to replace an assignment rule
- [ ] D. When you want to code

**Answer:** B

> [!TIP]
>
> **Why:** Flows are declarative, so they suit automation without code. They aren't right for every case, because some requirements are better met with code. They aren't about replacing assignment rules, and they aren't for when you want to code.

### Question 3

What is a flow?

- [ ] A. A report that charts pipeline stages
- [x] **B. An automation configuration saved in Salesforce with the structure of a flowchart** ✅
- [ ] C. A type of custom field
- [ ] D. A Chatter group for admins

**Answer:** B

> [!TIP]
>
> **Why:** A flow is a saved automation with a flowchart structure that collects data and acts on it. The other options describe different Salesforce features.

### Question 4

What is the main difference between a flowchart and a flow?

- [ ] A. Flowcharts use arrows and flows do not
- [x] **B. A flowchart only shows a process, while a flow can actually perform the steps** ✅
- [ ] C. Flows can only be built with Apex
- [ ] D. Flowcharts can update records

**Answer:** B

> [!TIP]
>
> **Why:** Both look like boxes and arrows, but a flow actually carries out the steps of the process.

### Question 5

What does declarative mean in Salesforce?

- [ ] A. It requires software programming skills
- [x] **B. It doesn't require software programming skills** ✅
- [ ] C. It only applies to Apex
- [ ] D. It only applies to external systems

**Answer:** B

> [!TIP]
>
> **Why:** Declarative tools like Flow Builder are configured with clicks, not code.

### Question 6

Which are examples of Salesforce automation tools other than flows? Select all that apply.

- [x] **A. Validation rules** ✅
- [x] **B. Apex** ✅
- [x] **C. Quick actions** ✅
- [ ] D. Flownatics

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Formulas, validation rules, quick actions, and Apex are all automation tools. A Flownatic is a person who loves creating flows.

### Question 7

Why were Quick Actions ruled out in the Pyroclastic contact example?

- [ ] A. They require code
- [ ] B. They can't provide a form
- [x] **C. The use case needs conditional logic and actions, which Quick Actions don't provide** ✅
- [ ] D. They can't be used on contacts

**Answer:** C

> [!TIP]
>
> **Why:** Quick Actions provide a form and need no code, but they lack conditional logic and actions, which the match-or-create logic needs.

### Question 8

Why did Flo choose a flow over a Lightning component?

- [ ] A. Lightning components can't use forms
- [x] **B. Lightning components can only be written with code, and Flo wants to support the solution without coding help** ✅
- [ ] C. Flows are always faster
- [ ] D. Lightning components can't use conditional logic

**Answer:** B

> [!TIP]
>
> **Why:** A Lightning component could meet the requirements, but it requires code. Flo prefers declarative options she can support herself.

### Question 9

A process requires generating a PDF, which flows can't do naturally, and several flows need it. What approach does the unit suggest?

- [ ] A. Avoid automation altogether
- [x] **B. Have a developer create a PDF-generating Apex plugin that users run from your flows** ✅
- [ ] C. Rebuild every process in code
- [ ] D. Use email instead

**Answer:** B

> [!TIP]
>
> **Why:** Flows and code can work together: a developer builds the Apex plugin, and admins call it from flows.

### Question 10

Why does the Pyroclastic flow post confirmation on Chatter rather than send an email?

- [ ] A. Chatter is required by Flow
- [x] **B. More users can access that information than through a closed channel such as email** ✅
- [ ] C. Email can't be sent from flows
- [ ] D. Chatter posts are free of limits

**Answer:** B

> [!TIP]
>
> **Why:** Posting on Chatter makes the information visible to more users than a closed channel such as email.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, B, C |
| 7 | C |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Go with the Flow](https://trailhead.salesforce.com/content/learn/modules/flow-basics/go-with-the-flow-th)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Flow Builder Basics**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Business Process Automation**](../01-get-started-with-business-process-automation/README.md) · [↪️ Next **3️⃣ Meet Flow Builder**](../03-meet-flow-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
