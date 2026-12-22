# Automate Case Management

> [!NOTE]
>
> Section 3 of 4 · Module [Service Cloud Administration](https://trailhead.salesforce.com/content/learn/modules/service_lex) · original page: [Automate Case Management](https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_case_manage)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to automate basic case management in Salesforce Go Service. You learn what queues, assignment rules, escalation rules and auto-response rules do. You plan which tool fits which team need, then set each one up. Case management means getting customer cases into one place and making sure they reach the right person, for the right answer, by the right time. The unit ends with a hands-on challenge: create a queue, an assignment rule that routes cases to it, and an escalation rule.

---
---

[↩️ Back to **Service Cloud Administration**](../README.md) · [⬅️ Previous **2️⃣ Administer Service Cloud**](../02-administer-service-cloud/README.md) · [↪️ Next **4️⃣ Create Basic Service Channels**](../04-create-basic-service-channels/README.md)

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

### 1. Case management features in Salesforce Go

- Queues: prioritize the service team's workload by creating lists from which specific reps can jump in and solve certain types of cases.
- Assignment Rules: automatically assign incoming cases to specific reps so the right people work on the right cases.
- Escalation Rules: automatically escalate cases to the right people when they aren't solved by a certain time.
- Auto-Response Rules: automatically send personalized email responses to customers based on each case's details.
- Salesforce Go is a feature discovery and setup hub across Salesforce products (Sales, Service, Revenue and more). Setup gives direct access to the individual configuration pages for a feature.

### 2. Planning for case automation

- Ask the service team how they handle customer issues, then match the answers to tools.
- Reps work as a team off a list of emails as they arrive: Queues.
- Team structure such as Gold and Platinum support, where Platinum shares a workload: Queues or Assignment Rules.
- Reps work on specific products or have special skills (for example installation vs. performance or quality): Assignment Rules.
- Cases must escalate if not solved by a set time (for example, customers can't wait more than 5 hours): Escalation Rules.
- Customers should get an automatic acknowledgement: Auto-Response Rules.

### 3. Queues

- Setup path in Salesforce Go: choose Salesforce Go from the Setup Menu, click My Clouds, then View All from Service. On the Features tab, click Set Up on Case Management. Click Get Started, then Turn On and Confirm. Installation can take a few minutes.
- After installation, click Create sample queues. On the Queues Setup page, click Edit next to a sample queue.
- Update the Label and Name (for example, Platinum Support). Make sure Case is in Selected Objects. Add members, including yourself, and save.
- Reps view the queue in the Service Console app: open the Cases tab and choose the queue from Search lists.

### 4. Assignment rules

- Cases can be assigned to one person, groups of people, or queues.
- In Salesforce Go, search Features for Case Management, click Review next to Create sample case assignment rules, then click New, name the rule (for example, Installation) and save.
- Add rule entries with Sort Order. Entries are processed in order. When a case matches an entry, it's assigned and later entries are skipped.
- Entry criteria can use fields from other records such as accounts, contacts, assets or users. Example: Case: Case Reason equals Installation.
- Choose the User (or queue) assigned and optionally an Email Template so the assignee is notified.
- Mark the rule Active by editing it. Activating an assignment rule disables any other assignment rules in the org, so the active rule must include every assignment entry the team needs.

### 5. Escalation rules

- Setup path: Setup, then Quick Find 'Escalation Rules', then New. Name the rule (for example, Gold Support), check Active and save. Activating a rule deactivates any existing active escalation rule.
- Add a rule entry: Sort Order 1, criteria such as Case: Status equals New, business hours, and whether escalation times are based on case creation.
- The org's default business hours mean 24 hours a day, 7 days a week. You can change Business Hours in Company Settings in Setup.
- Add an escalation action: Age Over sets the time before escalation (hours, with minutes in 30-minute increments). You can auto-assign the case to a user, and choose a user to notify plus a Notification Template.
- In real life, assign escalated cases to a service manager or team.
- To keep the 'Assign using active assignment rule' box checked by default on cases, update Layout Properties on case page layouts.

### 6. Auto-response rules

- Setup path: Setup, then Quick Find 'Case Auto-Response Rules', then New. Name it (for example, Welcome to Support), check Active and save. Activating a rule deactivates any existing active rule.
- Add a rule entry with Sort Order 1 and criteria such as Case: Case Origin equals Email. Criteria can use fields from other records.
- Specify the name and email address for the From line, and pick an email template to send to the customer.
- Typically one response rule has many entries, processed in order. The first matching entry applies.

### 7. Challenge summary

- Create a queue with Label and Name Panel2, object Case, and your own user as a member.
- Create an assignment rule named Assign Panel2: Case: Description contains Panel2, assigned to the Panel2 queue. Save and activate it.
- Create an escalation rule named Panel2 (not checked): Case: Status not equal to Closed, Age Over 30 minutes, auto-reassign to your own user.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Case management | Organizing customer cases in one place and making sure they go to the right person, for the right answer, by the right time. |
| Queue | A list of records, such as cases, that a group of members can pick up and work, used to share workloads. |
| Assignment rule | A rule whose entries automatically assign incoming cases to a user or queue based on criteria. |
| Escalation rule | A rule that automatically reassigns or notifies when a case matching criteria isn't solved within a set age. |
| Auto-response rule | A rule that automatically sends an email template to the customer based on case criteria. |
| Rule entry | A row in a rule with a sort order and criteria. Entries are processed in order, and the first match applies. |
| Sort Order | The number that sets the sequence in which rule entries are evaluated. |
| Age Over | The escalation action setting that defines how long a case waits before escalating, in 30-minute increments. |
| Business hours | The hours escalation times are measured against. The default is 24/7. |
| Salesforce Go | A feature discovery and setup hub across Salesforce features and products. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the four case automation tools and what each does.
- [ ] I can match team needs to queues, assignment, escalation or auto-response rules.
- [ ] I can create a queue and make sure Case is a selected object.
- [ ] I know entries are processed by Sort Order and the first match wins.
- [ ] I know activating a rule deactivates other active rules of that type.
- [ ] I can set up an escalation action with Age Over, an auto-assign user and a notification.
- [ ] I know the default business hours are 24/7 and where to change them.
- [ ] I can complete the Panel2 queue, assignment rule and escalation rule challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which tool should you use to let Platinum support reps share a workload of incoming cases from a common list?

- [x] **A. Queues** ✅
- [ ] B. Escalation Rules
- [ ] C. Auto-Response Rules
- [ ] D. Business Hours

**Answer:** A

> [!TIP]
>
> **Why:** Queues create lists from which specific reps can pick up and work cases. Escalation and auto-response rules handle timing and customer emails, not shared lists.

### Question 2

What happens when you activate a new assignment rule?

- [ ] A. It runs alongside all other active assignment rules
- [x] **B. It disables any other assignment rules in the org** ✅
- [ ] C. It deletes the other rules
- [ ] D. Nothing, because only one rule can exist

**Answer:** B

> [!TIP]
>
> **Why:** Activating an assignment rule disables other assignment rules, so the active rule must include all the entries the team needs.

### Question 3

How are multiple entries within a rule processed?

- [ ] A. All at once, and every match applies
- [ ] B. In random order
- [x] **C. In sort order, and the first match applies without checking later entries** ✅
- [ ] D. Alphabetically by name

**Answer:** C

> [!TIP]
>
> **Why:** Entries are processed in order of Sort Order. Once a case matches an entry, it's handled without proceeding to other entries.

### Question 4

Some reps specialize in product installation and others in performance. Which tool best routes cases to them?

- [ ] A. Auto-Response Rules
- [x] **B. Assignment Rules** ✅
- [ ] C. Escalation Rules
- [ ] D. Queues only

**Answer:** B

> [!TIP]
>
> **Why:** Assignment rules route cases to specific reps based on criteria like Case Reason. Skills or product focus point to assignment rules.

### Question 5

Customers must not wait more than 5 hours. Which tool and setting fit?

- [ ] A. Auto-Response Rule with Case Origin
- [ ] B. Queue with 5 members
- [x] **C. Escalation Rule with an action where Age Over is 5 hours** ✅
- [ ] D. Assignment Rule with Sort Order 5

**Answer:** C

> [!TIP]
>
> **Why:** Escalation rules have actions with an Age Over time that triggers reassignment or notification if the case isn't resolved by then.

### Question 6

Which are valid things you can choose in an escalation action? (Select all that apply.)

- [x] **A. Age Over in hours, with minutes in 30-minute increments** ✅
- [x] **B. Auto-assign the case to a user** ✅
- [x] **C. A user to notify with a notification template** ✅
- [ ] D. The customer's From address for a welcome email

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Escalation actions set the age, the reassign target and the notification. The From address belongs to auto-response rules.

### Question 7

What do the org's default business hours represent for escalation rules?

- [ ] A. 9 to 5 on weekdays
- [x] **B. Support available 24 hours a day, 7 days a week** ✅
- [ ] C. Only weekends
- [ ] D. No business hours are applied

**Answer:** B

> [!TIP]
>
> **Why:** The default business hours mean the service team is available 24/7. They can be changed under Company Settings in Setup.

### Question 8

An auto-response rule entry should send a template to customers who email in. Which criteria fit?

- [x] **A. Case: Case Origin equals Email** ✅
- [ ] B. Case: Status equals Closed
- [ ] C. Case: Priority equals Low
- [ ] D. User: Role equals Manager

**Answer:** A

> [!TIP]
>
> **Why:** Case Origin equals Email matches cases created from email, which is what the unit uses. Other options don't identify how the case came in.

### Question 9

In the challenge, which criteria does the assignment rule use to send cases to the Panel2 queue?

- [ ] A. Case: Subject equals Panel2
- [x] **B. Case: Description contains Panel2** ✅
- [ ] C. Case: Status not equal to Closed
- [ ] D. Case: Origin equals Web

**Answer:** B

> [!TIP]
>
> **Why:** The challenge requires Field Case: Description, Operator Contains, Value Panel2, with the Panel2 queue as the assignee. The Status not equal to Closed criterion belongs to the escalation rule.

### Question 10

Which statement about activating escalation or auto-response rules is true?

- [ ] A. You can have many active at once
- [x] **B. Activating a rule deactivates any existing active rule of that type** ✅
- [ ] C. They activate automatically on save
- [ ] D. They can't be activated in Setup

**Answer:** B

> [!TIP]
>
> **Why:** The unit notes that activating a rule deactivates the existing active rules, so you keep one active rule with many entries.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | C |
| 6 | A, B, C |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Automate Case Management](https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_case_manage)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Service Cloud Administration**](../README.md) · [⬅️ Previous **2️⃣ Administer Service Cloud**](../02-administer-service-cloud/README.md) · [↪️ Next **4️⃣ Create Basic Service Channels**](../04-create-basic-service-channels/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
