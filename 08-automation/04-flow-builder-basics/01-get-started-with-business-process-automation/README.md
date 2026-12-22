# Get Started with Business Process Automation

> [!NOTE]
>
> Section 1 of 4 · Module [Flow Builder Basics](https://trailhead.salesforce.com/content/learn/modules/flow-basics) · original page: [Get Started with Business Process Automation](https://trailhead.salesforce.com/content/learn/modules/flow-basics/get-started-with-flows)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces business process automation in Salesforce. It explains why automation is valuable (saving users' time, making sure required tasks get done, and improving data quality). It then sorts the ways an admin can automate into two categories: interactive experiences, which need user input, and behind-the-scenes automation, which starts and runs on its own. Most of the options are types of flows built in Flow Builder. The next unit explains what flows are.

---
---

[↩️ Back to **Flow Builder Basics**](../README.md) · [↪️ Next **2️⃣ Go with the Flow**](../02-go-with-the-flow/README.md)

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

### 1. Learning objectives

- Explain the value of automation in Salesforce.
- Describe the main ways to automate tasks in Salesforce.

### 2. The power of automation

- A business process is how an organization decides to meet its tasks and requirements. Processes are often unique to each organization, so an off-the-shelf solution rarely fits exactly.
- Trimming a few minutes off a task that users repeat often can save hundreds of person-hours over a year.
- A principle of good user experience: if the user can only do one thing, do it for them. Examples are creating a work order automatically after a deal closes, showing a call script in the UI, or creating three records from one form.
- Benefits: it saves users' time, makes sure required tasks are done, and improves data quality.
- Admins' use cases generally fall into two categories: interactive experiences and behind-the-scenes automation. You choose based on the requirements of the business process.

### 3. Interactive experiences

- Use these when the business process requires input from a user.
- Screen Flows: built in Flow Builder; present info and ask users questions.
- Autolaunched Flows: built in Flow Builder; run when a button is clicked, and can also be run by other automations.
- Approval Processes: a series of steps with assigned approvers. Steps can automate tasks such as locking and updating records. They can run manually, when a button is clicked, or automatically when launched by another automation.
- Lightning Components: use HTML and JavaScript to build an interactive component that you can embed in a page or app.
- Visualforce Pages: use HTML and Apex code to build an interactive page.

### 4. Behind-the-scenes automation

- Use these when the process should start automatically and run in the background, such as when a record changes.
- Record-Triggered Flows: run when a record is created, edited, or deleted.
- Schedule-Triggered Flows: run at a time and frequency you specify.
- Platform Event-Triggered Flows: run when a platform event message is received.
- Data Cloud-Triggered Flow: runs when a change is made to data in Data 360. Data Cloud was rebranded to Data 360 as of October 14, 2025, and the functionality is unchanged.
- Apex: code that writes reusable blocks of automation, and can be triggered in a variety of ways.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Business process | How an organization decides to meet its tasks and requirements. |
| Screen flow | A flow built in Flow Builder that presents information and asks users questions. |
| Autolaunched flow | A flow that runs when a button is clicked or when another automation launches it. |
| Approval process | A series of steps with assigned approvers that can lock and update records. |
| Record-triggered flow | A flow that runs when a record is created, edited, or deleted. |
| Schedule-triggered flow | A flow that runs at a time and frequency you specify. |
| Platform event-triggered flow | A flow that runs when a platform event message is received. |
| Data Cloud-triggered flow | A flow that runs when data changes in Data 360 (formerly Data Cloud). |
| Apex | Code used to write reusable blocks of automation that can be triggered in various ways. |
| Visualforce page | An interactive page built with HTML and Apex code. |
| Lightning component | An interactive component built with HTML and JavaScript that can be embedded in a page or app. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why automation saves time and improves data quality.
- [ ] I can name the two categories of automation use cases.
- [ ] I can list the five interactive options: screen flows, autolaunched flows, approval processes, Lightning components, and Visualforce pages.
- [ ] I can list the five behind-the-scenes options: record-triggered, schedule-triggered, platform event-triggered, Data Cloud-triggered flows, and Apex.
- [ ] I can match each automation type to what starts it.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

True or false: One benefit of automation is that it can improve data quality and consistency.

- [x] **A. True** ✅
- [ ] B. False

**Answer:** A

> [!TIP]
>
> **Why:** The unit says automation saves users' time, makes sure required tasks are done, and improves the quality of your data.

### Question 2

Which type of automation runs at a specific date and time?

- [ ] A. Autolaunched flow
- [ ] B. Screen flow
- [ ] C. Record-triggered flow
- [x] **D. Schedule-triggered flow** ✅

**Answer:** D

> [!TIP]
>
> **Why:** A schedule-triggered flow runs at a time and frequency you specify. Autolaunched flows run from a button or another automation, screen flows need user interaction, and record-triggered flows run when a record is created, edited, or deleted.

### Question 3

Which two categories do admin automation use cases generally fall into?

- [x] **A. Interactive experiences and behind-the-scenes automation** ✅
- [ ] B. Declarative and programmatic automation
- [ ] C. Sales and service automation
- [ ] D. Manual and approval automation

**Answer:** A

> [!TIP]
>
> **Why:** The unit groups use cases as interactive experiences (user input needed) and behind-the-scenes automation (runs automatically).

### Question 4

Which options are interactive experiences that require user input?

- [x] **A. Screen flows** ✅
- [ ] B. Record-triggered flows
- [x] **C. Visualforce pages** ✅
- [ ] D. Schedule-triggered flows
- [x] **E. Lightning components** ✅

**Answer:** A, C, E

> [!TIP]
>
> **Why:** Screen flows, Visualforce pages, Lightning components, autolaunched flows, and approval processes are listed as interactive. Record-triggered and schedule-triggered flows run behind the scenes.

### Question 5

A flow must run automatically whenever a record is created, edited, or deleted. Which type fits?

- [ ] A. Screen flow
- [x] **B. Record-triggered flow** ✅
- [ ] C. Visualforce page
- [ ] D. Lightning component

**Answer:** B

> [!TIP]
>
> **Why:** Record-triggered flows run on record create, edit, or delete. The other options are interactive.

### Question 6

Which automation uses a series of steps with assigned approvers and can lock and update records?

- [x] **A. Approval process** ✅
- [ ] B. Platform event-triggered flow
- [ ] C. Apex
- [ ] D. Screen flow

**Answer:** A

> [!TIP]
>
> **Why:** Approval processes define steps with assigned approvers, and those steps can automate tasks such as locking and updating records.

### Question 7

What starts a platform event-triggered flow?

- [ ] A. A user clicking a button
- [x] **B. A platform event message being received** ✅
- [ ] C. A scheduled time
- [ ] D. A record being deleted

**Answer:** B

> [!TIP]
>
> **Why:** Platform event-triggered flows run when a platform event message is received.

### Question 8

Which automation options are built using code?

- [x] **A. Apex** ✅
- [x] **B. Visualforce pages** ✅
- [ ] C. Screen flows
- [x] **D. Lightning components** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Apex is code. Visualforce uses HTML and Apex, and Lightning components use HTML and JavaScript. Screen flows are built in Flow Builder.

### Question 9

Which principle of user experience motivates automation in this unit?

- [x] **A. If the user can only do one thing, do it for them** ✅
- [ ] B. Always give users as many options as possible
- [ ] C. Require manual entry for every record
- [ ] D. Avoid automating repeated tasks

**Answer:** A

> [!TIP]
>
> **Why:** The unit cites this principle. For example, create the work order automatically after a deal closes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | D |
| 3 | A |
| 4 | A, C, E |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A, B, D |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Business Process Automation](https://trailhead.salesforce.com/content/learn/modules/flow-basics/get-started-with-flows)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Flow Builder Basics**](../README.md) · [↪️ Next **2️⃣ Go with the Flow**](../02-go-with-the-flow/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
