# Create Case Queues and Assignment Rules

> [!NOTE]
>
> Section 2 of 7 · Project [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements) · original page: [Create Case Queues and Assignment Rules](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-case-queues-assignment-rule)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project for Ursa Major Solar. You create three case queues (Product Support Tier 1, Product Support Tier 2 and Inquiry). You then build and activate a case assignment rule named Standard Case Assignment with two rule entries that route cases by record type. You rename the Automated Case User to System. Finally, you test the rule by creating a Product Support case from a contact and checking that the Case Owner is the Product Support Tier 1 queue. The next step in the series is an escalation rule that sends higher priority cases to Tier 2.

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **1️⃣ Create Support Processes**](../01-create-support-processes/README.md) · [↪️ Next **3️⃣ Create a Case Escalation Rule**](../03-create-a-case-escalation-rule/README.md)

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

### 1. Create Case Queues

- Queues are created in Setup by entering `Queues` in Quick Find and selecting Queues, then clicking New.
- Product Support Tier 1: queue email `Productsupport1@ursamajorsolar.com`, supported object Case, and you (the admin) as a queue member.
- Product Support Tier 2: queue email `productsupport2@ursamajorsolar.com`, supported object Case, and Ada Balewa as a member.
- Inquiry: queue email `inquiry@ursamajorsolar.com`, supported object Case, and Ada Balewa as a member.
- For each queue, select Case under Supported Objects and click Add. Do the same for the member under Queue Members, so they move to the Selected lists. Then click Save.
- The Tier 1 and Tier 2 queues let product support cases be routed based on case criteria and how long the case has been open.

### 2. Create a Case Assignment Rule

- Go to Setup, enter `Case Assignment Rules` in Quick Find and select it. Click New.
- Name the rule `Standard Case Assignment` and select the Active checkbox so it becomes the active case assignment rule. Click Save. Only one case assignment rule can be active at a time.
- Open the rule by clicking its link, then add entries under Rule Entries by clicking New.
- Entry 1: run the rule if the criteria are met, with Field `Case: Case Record Type`, Operator equals, Value Product Support. Assign to a Queue, Product Support Tier 1. Use the lookup icons to pick the values.
- Entry 2: Field `Case: Case Record Type`, Operator equals, Value Inquiry. Assign to a Queue, Inquiry.
- Each entry has a sort order, which sets the order in which entries are evaluated.

### 3. Rename the Automated Case User

- In Setup, enter `Support Settings` in Quick Find, select it, click Edit and set Automated Case User to `System`. Click Save.
- Automated case changes, such as those made by assignment rules, appear in case history under the automated case user. After this change they show as a System change instead of the admin's name.

### 4. Test the Case Assignment Rule

- Open the Service app from the App Launcher, go to the Contacts tab, select the Recently Viewed list view and open Pat Stumuller.
- In the Cases related list click New and choose the Product Support record type. Click Next.
- Enter these values: Product = Solar Panels, Type = Problem, Case Reason = Performance, Status = New, Case Origin = Phone, plus a Subject and a Description.
- Make sure the Assign using active assignment rules checkbox is selected, then click Save.
- Open the case number and confirm that the Case Owner is Product Support Tier 1.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Queue | A holding place where records such as cases wait until a member of the queue takes ownership. It can have an email address and members. |
| Case Assignment Rule | A rule made of ordered entries that automatically assigns cases to users or queues based on criteria. |
| Rule Entry | A single criteria and assignee pairing inside an assignment rule, evaluated in sort order. |
| Automated Case User | The user name shown in case history for automated changes. A Support Settings option controls it, and this project sets it to System. |
| Assign using active assignment rules | A checkbox on the case that tells Salesforce to run the active assignment rule on save. |
| Escalation Rule | A rule that escalates cases, for example to Tier 2, based on criteria and time. It is the next project in the series. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create the three case queues with their emails, Case as a supported object and the right members.
- [ ] I can create and activate the Standard Case Assignment rule.
- [ ] I can add rule entries for the Product Support and Inquiry record types.
- [ ] I can explain why the Automated Case User is renamed to System.
- [ ] I can test the rule and confirm the case owner is the Product Support Tier 1 queue.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you create case queues?

- [x] **A. Setup > Queues** ✅
- [ ] B. Setup > Case Assignment Rules
- [ ] C. Setup > Support Settings
- [ ] D. App Launcher > Service

**Answer:** A

> [!TIP]
>
> **Why:** Enter Queues in Quick Find in Setup and click New. Assignment Rules and Support Settings are used for other tasks.

### Question 2

Which queues are created in this unit?

- [x] **A. Product Support Tier 1** ✅
- [x] **B. Product Support Tier 2** ✅
- [x] **C. Inquiry** ✅
- [ ] D. Escalation

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The project creates the Tier 1, Tier 2 and Inquiry queues. No Escalation queue is created.

### Question 3

Which Supported Object must be added to each queue so it can hold cases?

- [ ] A. Lead
- [x] **B. Case** ✅
- [ ] C. Contact
- [ ] D. Account

**Answer:** B

> [!TIP]
>
> **Why:** Each queue must list Case as a supported object so that cases can be assigned to it.

### Question 4

What does the Standard Case Assignment rule need so it runs on new cases?

- [x] **A. The Active checkbox selected** ✅
- [ ] B. A Tier 2 entry
- [ ] C. An escalation rule
- [ ] D. A sort order of 0 only

**Answer:** A

> [!TIP]
>
> **Why:** Selecting Active makes it the active case assignment rule. Without it, the rule is not used.

### Question 5

Which criteria send cases to the Product Support Tier 1 queue?

- [x] **A. Case: Case Record Type equals Product Support** ✅
- [ ] B. Case: Case Record Type equals Inquiry
- [ ] C. Case Origin equals Phone
- [ ] D. Status equals New

**Answer:** A

> [!TIP]
>
> **Why:** The first rule entry uses Case Record Type equals Product Support and assigns to the Tier 1 queue. Inquiry cases go to the Inquiry queue.

### Question 6

Why rename the Automated Case User to System?

- [x] **A. So automated changes in case history show System instead of the admin's name** ✅
- [ ] B. So cases are routed to Tier 2
- [ ] C. So the assignment rule becomes active
- [ ] D. So queue emails are sent

**Answer:** A

> [!TIP]
>
> **Why:** Automated changes, such as those from assignment rules, appear in case history under the Automated Case User. Setting it to System avoids showing the admin's name.

### Question 7

Where is the Automated Case User changed?

- [x] **A. Support Settings** ✅
- [ ] B. Queues
- [ ] C. Case Assignment Rules
- [ ] D. Escalation Rules

**Answer:** A

> [!TIP]
>
> **Why:** It is a Support Settings option, changed with Edit.

### Question 8

When testing, what must be selected for the rule to run on the new case?

- [x] **A. Assign using active assignment rules** ✅
- [ ] B. Notify contact
- [ ] C. Escalate
- [ ] D. Internal comment

**Answer:** A

> [!TIP]
>
> **Why:** The Assign using active assignment rules checkbox makes Salesforce run the active rule when the case is saved.

### Question 9

After creating the Product Support test case for Pat Stumuller, who should be the Case Owner?

- [x] **A. Product Support Tier 1** ✅
- [ ] B. Product Support Tier 2
- [ ] C. Inquiry
- [ ] D. Ada Balewa

**Answer:** A

> [!TIP]
>
> **Why:** The Product Support record type matches the first rule entry, which assigns it to the Product Support Tier 1 queue.

### Question 10

What is the next step after this project?

- [x] **A. Create an Escalation Rule to send higher priority cases to Tier 2** ✅
- [ ] B. Delete the queues
- [ ] C. Create a new Inquiry record type
- [ ] D. Deactivate the assignment rule

**Answer:** A

> [!TIP]
>
> **Why:** The unit ends by saying that higher priority cases will be escalated to the Tier 2 team with an Escalation Rule.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A, B, C |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Case Queues and Assignment Rules](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-case-queues-assignment-rule)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **1️⃣ Create Support Processes**](../01-create-support-processes/README.md) · [↪️ Next **3️⃣ Create a Case Escalation Rule**](../03-create-a-case-escalation-rule/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
