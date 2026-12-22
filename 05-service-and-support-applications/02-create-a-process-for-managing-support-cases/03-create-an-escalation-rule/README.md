# Create an Escalation Rule

> [!NOTE]
>
> Section 3 of 3 · Project [Create a Process for Managing Support Cases](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases) · original page: [Create an Escalation Rule](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases/create-an-escalation-rule)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you build an escalation rule for a support team. Noah Larkin, the VP of services, wants product support tier 2 agents to take ownership of cases that stay unresolved after 4 hours. He also wants to be notified automatically when that happens. You create two case queues (Product Support Tier 1 and Product Support Tier 2), build a standard case escalation rule called Case Escalation with a rule entry and an escalation action, and then test it by creating a Product Support case and checking the Case Escalations page for the Escalate At time.

---
---

[↩️ Back to **Create a Process for Managing Support Cases**](../README.md) · [⬅️ Previous **2️⃣ Create Record Types**](../02-create-record-types/README.md)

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

### 1. What an escalation rule does

- An escalation rule automatically reroutes a case, and can notify a user, if the case remains open after a certain period of time.
- You can escalate a case to a queue or to another user.
- You can configure the rule to notify a user automatically.
- Rule entries define the order, the criteria and the escalation actions.

### 2. Create case queues

- Queues are holding areas where Salesforce routes case records to wait for processing by a member of the support team.
- Create the queues before you set up the rule, because the rule reassigns cases to a queue.
- In Setup, enter Queues in Quick Find, select Queues, and click New.
- Label the first queue Product Support Tier 1. Move Case from Available Objects to Selected Objects. Select your own name and Noah Larkin as Selected Members (hold Control or Command to multi-select), then click Save.
- Repeat the steps to create a second queue called Product Support Tier 2.

### 3. Create the escalation rule

- In Setup, enter Escalation Rules in Quick Find and select Escalation Rules, then click New.
- Set Rule Name to Case Escalation, make sure Active is selected, and click Save.
- Open the Case Escalation link and click New under Rule Entries.

### 4. Rule entry settings

- Sort Order is 1.
- Under Run this rule if the, select criteria are met.
- The criteria are Field: Case: Case Record Type, Operator: equals, Value: Product Support.
- Select Set business hours and choose Default.
- Select When case is created, then click Save.

### 5. Escalation action settings

- Under Escalation Actions, click New.
- Age Over is 4 (hours).
- Under Auto-reassign cases, choose Queue and select Product Support Tier 2.
- For the reassignment Notification Template, select Support: Escalated Case Reassignment.
- Under Notify Users, Notify This User is Noah Larkin, with Notification Template Support: Escalated Case Notification.
- Select Notify Case Owner, then click Save.

### 6. Test the rule

- Open Cases from the App Launcher and click New. Choose the Product Support record type.
- Use Case Origin Phone, any Product, Type Electronic, Case Reason Performance, Subject Laptop Power, and Description Laptop doesn't turn on when the power button is pressed. Then click Save.
- In Setup, enter Case Escalations in Quick Find and select Case Escalations. Click Search to see the Escalate At column, which shows when the case is scheduled to escalate under the new rule.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Escalation rule | A rule that automatically reroutes a case and can notify a user if the case stays open after a set time. |
| Rule entry | A part of a rule that defines the order, criteria and escalation actions. |
| Escalation action | The step taken when a case reaches its Age Over time, such as reassigning to a queue and sending notifications. |
| Queue | A holding area where records wait to be processed by a member of a team. |
| Age Over | The time a case must be open before the escalation action runs. It is 4 hours in this project. |
| Case Escalations page | A Setup page that shows scheduled escalations, including the Escalate At time. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what an escalation rule does.
- [ ] Create the Product Support Tier 1 and Product Support Tier 2 queues for Case.
- [ ] Create the Case Escalation rule and keep it active.
- [ ] Configure the rule entry: Sort Order 1, Case Record Type equals Product Support, Default business hours, When case is created.
- [ ] Configure the escalation action: Age Over 4, reassign to the Product Support Tier 2 queue, and set the templates.
- [ ] Notify Noah Larkin and the case owner.
- [ ] Test by creating a Product Support case and checking Escalate At in Case Escalations.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does an escalation rule do?

- [x] **A. Automatically reroutes a case and can notify a user if the case stays open after a set time** ✅
- [ ] B. Assigns new leads to sales reps
- [ ] C. Closes cases after 4 hours
- [ ] D. Merges duplicate cases

**Answer:** A

> [!TIP]
>
> **Why:** An escalation rule reroutes a case, and can notify a user, if the case remains open after a certain time. The other options describe different features.

### Question 2

Why do you create the queues before the escalation rule?

- [ ] A. Queues are required to activate the org
- [x] **B. The rule reassigns cases to a queue, so the queue must already exist** ✅
- [ ] C. Escalation rules can't be saved without a user
- [ ] D. Queues set the business hours

**Answer:** B

> [!TIP]
>
> **Why:** The escalation action's Auto-reassign setting picks a queue, here Product Support Tier 2, so it has to exist first.

### Question 3

Which object must be selected for the queues in this project?

- [ ] A. Lead
- [x] **B. Case** ✅
- [ ] C. Account
- [ ] D. Opportunity

**Answer:** B

> [!TIP]
>
> **Why:** The queues hold cases, so Case is moved to Selected Objects.

### Question 4

Which are valid things an escalation rule can do? Select all that apply.

- [x] **A. Escalate a case to a queue** ✅
- [x] **B. Escalate a case to another user** ✅
- [x] **C. Notify a user automatically** ✅
- [ ] D. Delete the case

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Escalation can reassign to a queue or user and can notify users. It does not delete cases.

### Question 5

What criteria does the rule entry use?

- [ ] A. Case Origin equals Phone
- [x] **B. Case Record Type equals Product Support** ✅
- [ ] C. Case Reason equals Performance
- [ ] D. Priority equals High

**Answer:** B

> [!TIP]
>
> **Why:** The rule entry runs if Case: Case Record Type equals Product Support. Origin and Reason are only values entered on the test case.

### Question 6

What Age Over value is set, and to which queue is the case reassigned?

- [x] **A. 4, Product Support Tier 2** ✅
- [ ] B. 4, Product Support Tier 1
- [ ] C. 1, Product Support Tier 2
- [ ] D. 8, Product Support Tier 1

**Answer:** A

> [!TIP]
>
> **Why:** Noah wants tier 2 agents to own cases unresolved after 4 hours, so Age Over is 4 and the target queue is Product Support Tier 2.

### Question 7

Who is notified by the escalation action? Select all that apply.

- [x] **A. Noah Larkin** ✅
- [x] **B. The case owner** ✅
- [ ] C. All Tier 1 agents automatically
- [ ] D. The org's System Administrator only

**Answer:** A, B

> [!TIP]
>
> **Why:** The action uses Notify This User with Noah Larkin and selects Notify Case Owner.

### Question 8

After saving the test case, where do you see when it will escalate?

- [x] **A. The Escalate At column on the Case Escalations Setup page** ✅
- [ ] B. The Case Origin field
- [ ] C. The Queues page
- [ ] D. The Rule Entries Sort Order

**Answer:** A

> [!TIP]
>
> **Why:** In Setup, Case Escalations, clicking Search shows the Escalate At column with the scheduled escalation time.

### Question 9

Which option should be selected in the rule entry so business hours apply?

- [x] **A. Set business hours, then Default** ✅
- [ ] B. Ignore business hours
- [ ] C. Escalate on weekends only
- [ ] D. Set Sort Order to 0

**Answer:** A

> [!TIP]
>
> **Why:** The project selects Set business hours and chooses Default. It also selects When case is created.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | A, B |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create an Escalation Rule](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases/create-an-escalation-rule)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create a Process for Managing Support Cases**](../README.md) · [⬅️ Previous **2️⃣ Create Record Types**](../02-create-record-types/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
