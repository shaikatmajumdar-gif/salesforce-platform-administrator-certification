# Create an Automation with Flow Builder

> [!NOTE]
>
> Section 4 of 7 · Project [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements) · original page: [Create an Automation with Flow Builder](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-flow-with-process-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project at Ursa Major Solar. You build a record-triggered flow in Flow Builder that emails product support specialist Ada Balewa (and you) whenever a new case is created for a large account. First you create a Classic Email Template and an Email Alert on the Case object. Then you build a record-triggered flow on Case, run when a record is created, with a Decision element that checks whether the account is large. The Yes outcome sends the email alert. Finally you save and activate the flow, then test it by creating a Product Support case on the United Oil & Gas Corp account.

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **3️⃣ Create a Case Escalation Rule**](../03-create-a-case-escalation-rule/README.md) · [↪️ Next **5️⃣ Enable Entitlements and Set Up Service Contracts**](../05-enable-entitlements-and-set-up-service-contracts/README.md)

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

### 1. Build a Template and Alert

- The flow references an email template and an email alert, so you create both before you build the flow.
- Create the template in Setup > Classic Email Templates > New Template. Choose the Text type.
- Template settings: Folder is `Unfiled Public Classic Email Templates`, and Available for Use is selected. Leave Template Unique Name and Encoding at their defaults. You supply the Email Template Name (Notification of New Case for Large Account), the Subject and the Email Body.
- Create the alert in Setup > Email Alerts > New Email Alert (click Continue first if a splash page appears).
- Alert settings: Object is `Case` and Email Template is the template you just created. Recipient Type is User, with Ada Balewa added to Selected Recipients. Add your own email under Additional Emails. From Email Address is Current User's email address. Leave Unique Name at its default.

### 2. Create the record-triggered flow

- Open the App Launcher, search for auto, select Automation, and click New in the Flows panel.
- Select Record-Triggered Flow (listed under Frequently Used).
- Set Object to `Case`.
- Under Configure Trigger, select A record is created.
- Under Condition Requirements, select None, so the flow runs for every new case.
- Select Actions and Related Records. This is the option for running the flow after the record is saved.

### 3. Add the Decision element

- On the path before the End component, click the + icon, search for and select Decision.
- Label the decision `Large Account?` with API Name `Large_Account`.
- Create an outcome labeled `Yes` with Outcome API Name `Yes`. Set Condition Requirements to Any Condition is Met (OR).
- Condition 1: Triggering Case > Account ID > Annual Revenue, Greater Than or Equal, `20000000`. Condition 2: Triggering Case > Account ID > Employees, Greater Than or Equal, `5000`.
- Choose the Account ID option that has a Record data type, shown by a > in its row, so you can reach the account's fields.
- Because the conditions use OR, an account counts as large if either its revenue or its employee count meets the threshold.
- Rename the Default Outcome to `No`.

### 4. Create an alert for the Yes outcome

- On the path under the Yes outcome, click + and select the Send Email Alert action.
- Select the email alert you created (Email Alert notifying support agents of new case at large account).
- Set Label to `Notification of Case for Large Account` and API Name to `Notification_of_Case_for_Large_Account`.
- Set Record ID to Triggering Case > Case Id.

### 5. Save and activate the flow

- Click Save and set Label to `Notification: Case for Large Account`.
- Check that the Flow API Name is `Notification_Case_for_Large_Account`.
- Set Description to `Notify Product Support Specialist regarding new cases for large accounts.`
- Click Save, then Activate, then click the back arrow.

### 6. Test the automation

- Open the Service app, go to Accounts, choose All Accounts, and open United Oil & Gas Corp. Its Annual Revenue and Employees on the Details tab show it is a large account.
- On the Related tab, click New in the Cases related list and select the Product Support record type.
- Enter these values: Type Problem, Case Reason Breakdown, Status New, Case Origin Phone, Product Charge Controllers. Also enter a Subject and Description, then Save.
- Check your email for the alert.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Record-Triggered Flow | A flow that starts automatically when a record is created, updated or deleted. |
| Decision element | A flow element that routes the flow down different paths (outcomes) based on conditions. |
| Default Outcome | The path taken when no other outcome's conditions are met. It is renamed No in this project. |
| Classic Email Template | A reusable email template, here a Text template, that an email alert references. |
| Email Alert | A configured email, tied to an object, with a template and recipients, that automation can send. |
| Triggering Case | The flow resource that holds the Case record that started the flow. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create a Text Classic Email Template in the Unfiled Public Classic Email Templates folder.
- [ ] Create an Email Alert on Case with Ada Balewa and your email as recipients.
- [ ] Create a Record-Triggered Flow on Case that runs when a record is created, with condition requirements None.
- [ ] Add the Decision `Large Account?` with a Yes outcome using OR: Annual Revenue >= 20000000, Employees >= 5000.
- [ ] Rename the Default Outcome to No.
- [ ] Add a Send Email Alert action on the Yes path, with Record ID set to Triggering Case > Case Id.
- [ ] Save the flow as `Notification: Case for Large Account` and activate it.
- [ ] Test by creating a Product Support case on United Oil & Gas Corp and check your email.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which two things must exist before you build the flow, because the flow references them?

- [x] **A. A Classic Email Template** ✅
- [ ] B. A permission set
- [x] **C. An Email Alert** ✅
- [ ] D. A validation rule

**Answer:** A, C

> [!TIP]
>
> **Why:** The flow's Send Email Alert action uses an email alert, which in turn uses a classic email template. Neither a permission set nor a validation rule is needed.

### Question 2

Which trigger setting is used for the flow?

- [ ] A. A record is updated
- [x] **B. A record is created** ✅
- [ ] C. A record is deleted
- [ ] D. A record is created or updated

**Answer:** B

> [!TIP]
>
> **Why:** The flow notifies Ada about new cases, so it uses A record is created on the Case object.

### Question 3

How should the Yes outcome's Condition Requirements be set?

- [ ] A. All Conditions Are Met (AND)
- [x] **B. Any Condition is Met (OR)** ✅
- [ ] C. Custom Condition Logic
- [ ] D. None

**Answer:** B

> [!TIP]
>
> **Why:** An account is large if either Annual Revenue >= 20000000 or Employees >= 5000, so the conditions are joined with OR.

### Question 4

What threshold values define a large account in this flow?

- [x] **A. Annual Revenue >= 20000000 or Employees >= 5000** ✅
- [ ] B. Annual Revenue >= 2000000 and Employees >= 500
- [ ] C. Annual Revenue > 5000 or Employees > 20000000
- [ ] D. Annual Revenue >= 20000000 and Employees >= 5000

**Answer:** A

> [!TIP]
>
> **Why:** The project uses Greater Than or Equal 20000000 for Annual Revenue (seven zeros) and 5000 for Employees, joined with OR.

### Question 5

When selecting the resource for the conditions, which Account ID option should you choose?

- [ ] A. The one with a text data type
- [x] **B. The one with a Record data type, shown by a >** ✅
- [ ] C. Any, they are identical
- [ ] D. Case Id

**Answer:** B

> [!TIP]
>
> **Why:** Only the record-type Account ID lets you drill down to the account's Annual Revenue and Employees fields.

### Question 6

What should the Record ID be for the Send Email Alert action?

- [x] **A. Triggering Case > Case Id** ✅
- [ ] B. Triggering Case > Account ID
- [ ] C. The Decision element ID
- [ ] D. Ada Balewa's User ID

**Answer:** A

> [!TIP]
>
> **Why:** The alert is on the Case object, so it needs the ID of the triggering case.

### Question 7

What is the Default Outcome renamed to?

- [ ] A. Large
- [x] **B. No** ✅
- [ ] C. Default
- [ ] D. Skip

**Answer:** B

> [!TIP]
>
> **Why:** The Default Outcome label is set to No. It is the path for accounts that are not large.

### Question 8

Which account and record type are used to test the flow?

- [ ] A. Any small account with the Billing record type
- [x] **B. United Oil & Gas Corp with the Product Support record type** ✅
- [ ] C. Ada Balewa's account with the Warranty record type
- [ ] D. United Oil & Gas Corp with the Billing record type

**Answer:** B

> [!TIP]
>
> **Why:** United Oil & Gas Corp is a large account. A new Product Support case on it should trigger the email alert.

### Question 9

Which Condition Requirements setting on the trigger makes the flow run for every new case?

- [x] **A. None** ✅
- [ ] B. All Conditions Are Met (AND)
- [ ] C. Formula Evaluates to True
- [ ] D. Any Condition is Met (OR)

**Answer:** A

> [!TIP]
>
> **Why:** With None selected, no entry criteria filter new cases, so the Decision element does the large account check instead.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, C |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create an Automation with Flow Builder](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-flow-with-process-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **3️⃣ Create a Case Escalation Rule**](../03-create-a-case-escalation-rule/README.md) · [↪️ Next **5️⃣ Enable Entitlements and Set Up Service Contracts**](../05-enable-entitlements-and-set-up-service-contracts/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
