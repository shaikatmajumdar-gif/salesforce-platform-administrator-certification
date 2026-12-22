# Improve Data Quality in Salesforce

> [!NOTE]
>
> Section 1 of 2 · Module [Duplicate Management](https://trailhead.salesforce.com/content/learn/modules/sales_admin_duplicate_management) · original page: [Improve Data Quality in Salesforce](https://trailhead.salesforce.com/content/learn/modules/sales_admin_duplicate_management/sales_admin_duplicate_management_unit_1)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains why duplicate data hurts a company and its admins, and introduces Duplicate Management, the Salesforce tool for identifying, flagging and blocking duplicate records. It follows Ursa Major, where admin Maria Jimenez and sales manager Lincoln deal with reps who call leads and contacts that other reps already own. You learn the two building blocks, matching rules and duplicate rules, and you see what happens when a rep creates a record that might be a duplicate.

---
---

[↩️ Back to **Duplicate Management**](../README.md) · [↪️ Next **2️⃣ Resolve and Prevent Duplicate Data in Salesforce**](../02-resolve-and-prevent-duplicate-data-in-salesforce/README.md)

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

### 1. Why duplicate data is a problem

- Reps often don't know that duplicate records exist, so they inadvertently call leads and contacts that other reps own.
- Customers and prospects at Ursa Major said the company wastes their time, has multiple reps calling the same people (which seems overly aggressive), and appears disorganized.
- Appearing disorganized matters because customers may worry that their own interests will suffer, so the company's reputation is at stake.
- Duplicates also affect admins, because sales teams lose trust in the CRM system and question the validity of the data they rely on.
- Flagging potential duplicates saves reps time and helps them avoid missing sales opportunities. Reps still have access to all relevant details, and they can be confident they are capturing data in the correct record.

### 2. Advantages of duplicate-free data

- Reps don't have to guess whether a colleague is already qualifying the same prospect.
- Reps can find all information in one contact record instead of hunting for details in a duplicate record.
- Clean data builds reps' trust in the CRM, and in an admin who manages Salesforce with the teams' trust and success in mind.

### 3. Duplicate Management tools

- Duplicate Management is available at no charge for Professional, Enterprise and Unlimited editions.
- It helps you manage duplicates for business accounts, contacts, leads, person accounts and records created from custom objects.
- It helps reps handle duplicates from any device, and it lets you prevent or discourage reps from creating more duplicates.
- Standard matching detects potential duplicates based on exact matches, such as two contacts named Margaret Chan.
- You can set up a rule with fuzzy matching, which identifies potential duplicates based on variances of certain fields. For example, with fuzzy matching on first names, Margaret Chan and Maggie Chan are flagged as potential duplicates.

### 4. Matching rules and duplicate rules

- A matching rule defines the matching criteria used to identify duplicate records.
- Salesforce comes with three standard matching rules: one for business accounts, one for contacts and one for leads.
- If you enable Person Accounts, you get a fourth matching rule for person accounts. If you purchase Pardot Account Engagement (Advanced or Premium), you get a fifth matching rule for leads on accounts.
- A duplicate rule defines what happens when Salesforce encounters duplicates. It engages the matching rules and determines the actions to take.
- Depending on configuration, reps see an alert that they're about to create a duplicate, or they are blocked from creating it altogether.
- If your company started using Salesforce in Spring '15 or later, you get standard duplicate rules for business accounts, contacts, leads and person accounts. If your company started in Winter '15 or earlier, you create the rules yourself.
- You manage matching rules and duplicate rules from Setup.

### 5. How Duplicate Management works

- When a rep such as Erin creates a contact, Salesforce looks for possible duplicates.
- Based on the criteria in a matching rule, Salesforce provides a list of possible duplicates.
- The duplicate rule determines the rep's options. It can block the rep from creating the record, or let the rep create it and show an alert.
- If the rep does create the record, the rule can also add the potential duplicate to a report that the manager (Lincoln) can see.
- With the standard duplicate rule in the example, Erin is alerted and can go to the existing contact or continue creating the record even though it's a potential duplicate.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Duplicate Management | The Salesforce feature, free for Professional, Enterprise and Unlimited editions, that identifies potential duplicate records and lets you alert reps about them or block their creation. |
| Matching rule | A rule that defines the matching criteria used to identify duplicate records. |
| Duplicate rule | A rule that engages matching rules when duplicates are encountered and determines the action taken, such as alerting or blocking the rep, or reporting the duplicate. |
| Fuzzy matching | Matching that identifies potential duplicates based on variances of certain fields, such as Margaret and Maggie. |
| Exact matching | Standard matching that detects potential duplicates only when field values match exactly, such as two contacts named Margaret Chan. |
| Person account | An account type that stores information about an individual person. Enabling Person Accounts adds a fourth standard matching rule. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how duplicate data wastes reps' and customers' time and harms reputation.
- [ ] Explain how duplicates erode reps' trust in the CRM.
- [ ] List the benefits of duplicate-free data.
- [ ] Name the objects Duplicate Management supports and the editions that include it for free.
- [ ] Distinguish exact matching from fuzzy matching, with an example.
- [ ] Distinguish a matching rule from a duplicate rule.
- [ ] Recall the number of standard matching rules (three, plus a fourth for person accounts and a fifth for Pardot Account Engagement leads on accounts).
- [ ] Know that Spring '15 or later orgs get standard duplicate rules, while Winter '15 or earlier orgs create their own.
- [ ] Describe the flow when a rep creates a record: detect, list possible duplicates, then block or alert.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What's true about duplicate records?

- [ ] A. Reps can rely on multiple records for the same data.
- [ ] B. They can waste your reps' time.
- [ ] C. They're a safety net in case teammates inadvertently update a matching record.
- [ ] D. They negatively affect your company's reputation.
- [x] **E. B and D** ✅

**Answer:** E

> [!TIP]
>
> **Why:** Duplicates waste reps' time and make the company look disorganized and aggressive, which hurts its reputation, so B and D are both true. Reps can't rely on multiple records for the same data, and duplicates are not a safety net.

### Question 2

How can controlling duplicate records help admins?

- [x] **A. Sales teams trust that you manage your CRM system with their success in mind.** ✅
- [ ] B. You don't worry about sending alerts to duplicate email addresses for your sales reps.
- [ ] C. You don't run the risk of adding Salesforce users more than one time.
- [ ] D. Studies show that admins without duplicate records sleep better.

**Answer:** A

> [!TIP]
>
> **Why:** Clean data builds sales teams' trust in the CRM and in the admin who manages it. The other options are unrelated to Duplicate Management or are made up.

### Question 3

Eliminating duplicate data:

- [ ] A. Is a manual and time-intensive process
- [ ] B. Takes the guesswork out of wondering whether a prospect is already a customer
- [ ] C. Ensures that one rep doesn't try to qualify a lead that a colleague already owns
- [ ] D. A and C
- [x] **E. B and C** ✅

**Answer:** E

> [!TIP]
>
> **Why:** With duplicate-free data, reps don't have to guess about a prospect's status or whether a colleague is already qualifying the same lead. Duplicate Management is configurable and helps automate this, so it isn't necessarily manual and time-intensive.

### Question 4

Standard duplicate rules are available:

- [ ] A. On a first-come, first-served basis
- [x] **B. If your Salesforce org was created in Spring '15 or later** ✅
- [ ] C. If your Salesforce org was created in Winter '15 or earlier
- [ ] D. For Unlimited Edition customers only

**Answer:** B

> [!TIP]
>
> **Why:** Companies that started using Salesforce in Spring '15 or later get standard duplicate rules. Winter '15 or earlier orgs must create their own. The feature isn't limited to Unlimited Edition, since it's also available in Professional and Enterprise.

### Question 5

Duplicate Management helps sales reps:

- [x] **A. Know when they're creating a potential duplicate record** ✅
- [ ] B. Add a prospect as both a lead and a contact simultaneously
- [ ] C. Merge a contact with a case
- [ ] D. A and B
- [ ] E. A and C

**Answer:** A

> [!TIP]
>
> **Why:** Duplicate Management alerts reps, or blocks them, when they are about to create a potential duplicate. It doesn't add a prospect as both a lead and a contact, and it doesn't merge a contact with a case.

### Question 6

Which statement correctly describes the difference between a matching rule and a duplicate rule?

- [x] **A. A matching rule defines the criteria that identify duplicates, and a duplicate rule determines the action taken when duplicates are found.** ✅
- [ ] B. A matching rule blocks record creation, and a duplicate rule defines the matching fields.
- [ ] C. They are the same thing, managed in different places.
- [ ] D. A duplicate rule only applies to custom objects.

**Answer:** A

> [!TIP]
>
> **Why:** Matching rules define the criteria. Duplicate rules engage matching rules and decide the action, such as alerting, blocking or reporting. They are separate, and duplicate rules apply to standard objects as well as custom ones.

### Question 7

Which two records would fuzzy matching on first name most likely flag as potential duplicates?

- [x] **A. Margaret Chan and Maggie Chan** ✅
- [ ] B. Margaret Chan and Lincoln Smith
- [ ] C. Margaret Chan and Margaret Chan (exact same name only)
- [ ] D. Margaret Chan and an account named Chan Industries

**Answer:** A

> [!TIP]
>
> **Why:** Fuzzy matching identifies variances of a field, so Margaret and Maggie are treated as a likely match. Exact matching would catch only identical names such as two Margaret Chans.

### Question 8

Which editions include Duplicate Management at no extra charge?

- [ ] A. Professional
- [ ] B. Enterprise
- [ ] C. Unlimited
- [x] **D. All three of the above** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Duplicate Management is free for Professional, Enterprise and Unlimited editions.

### Question 9

What can a duplicate rule do when a rep creates a record that matches an existing one? Select all that apply.

- [x] **A. Block the rep from creating the record** ✅
- [x] **B. Let the rep create it and show an alert** ✅
- [x] **C. Add the potential duplicate to a report the manager can see** ✅
- [ ] D. Automatically delete the existing record

**Answer:** A, B, C

> [!TIP]
>
> **Why:** A duplicate rule can block creation, or allow it with an alert, and can also add the record to a report for a manager. It doesn't automatically delete existing records.

### Question 10

Which matching rules come as standard in Salesforce before you enable any extra features?

- [x] **A. Business accounts, contacts and leads** ✅
- [ ] B. Business accounts, contacts, leads and person accounts
- [ ] C. Only contacts
- [ ] D. Cases and opportunities

**Answer:** A

> [!TIP]
>
> **Why:** Three standard matching rules are provided, for business accounts, contacts and leads. A person account rule is added only if you enable Person Accounts, and a leads-on-accounts rule is added with Pardot Account Engagement (Advanced or Premium).


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | E |
| 2 | A |
| 3 | E |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | D |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Improve Data Quality in Salesforce](https://trailhead.salesforce.com/content/learn/modules/sales_admin_duplicate_management/sales_admin_duplicate_management_unit_1)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Duplicate Management**](../README.md) · [↪️ Next **2️⃣ Resolve and Prevent Duplicate Data in Salesforce**](../02-resolve-and-prevent-duplicate-data-in-salesforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
