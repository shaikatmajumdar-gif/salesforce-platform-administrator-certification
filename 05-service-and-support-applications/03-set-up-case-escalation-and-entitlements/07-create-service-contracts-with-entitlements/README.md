# Create Service Contracts with Entitlements

> [!NOTE]
>
> Section 7 of 7 · Project [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements) · original page: [Create Service Contracts with Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-service-contracts-with-entitlements)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project. You create a service contract for Edge Communications, add an entitlement to it, log a Product Support case that uses the entitlement, and add the Milestones component to the Case record page. The Milestones component shows the milestone countdown. The project finishes the end-to-end support process for Ursa Major Solar: custom fields, page layouts, record types, assignment rules, escalation rules, entitlements and milestones. It assumes the entitlement process and milestones are already set up. The source text has a few inconsistencies, which are noted below.

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **6️⃣ Create an Entitlement Process**](../06-create-an-entitlement-process/README.md)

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

### 1. Create a Service Contract

- Open the App Launcher, select Service, open the Service Contracts tab, click New, and enter the details.
- Contract Name is `123-456789`.
- Account Name is Edge Communications, chosen from the lookup after typing Edge.
- Start Date is today. End Date is one year from today. Term (months) is `12`.
- Click Save.

### 2. Add an Entitlement to the Service Contract

- On the service contract, open the Related tab and click New in the Entitlements related list.
- The step intro calls it a Platinum Phone Support entitlement that uses the Standard Support entitlement process. The field values given are Entitlement Name `Basic Phone Support`, Account Name Edge Communications, Start Date today, End Date one year from today, and SLA Policy `Platinum Support`.
- The SLA Policy field is what links the entitlement to the entitlement process.
- Click Save.

### 3. Log a Case to Test the Process

- From the service contract, click the Account Name link (Edge Communications) to open the Account record.
- Click Edit, set the Support Level field to Platinum, and Save.
- On the account's Related tab, click New in the Cases related list. Choose the Product Support record type and click Next.
- Case values are Type Problem, Case Reason Performance, Case Origin Phone, Product Batteries, and Entitlement Name `Basic Phone Support`. The Subject is `Batteries not working`, which a later step confirms. The Description value is not given.
- Save the case. Open it by clicking its case number, which is first in the list, and scroll down to the details.
- The case shows the Entitlement Name and SLA Policy Start Time fields. These show that the entitlement is applied and the SLA clock has started.

### 4. Take a Look at the Milestone Tracker

- The milestone tracker shows how much time remains before milestones in an entitlement process are hit.
- Open the new case, click the gear icon, and choose Edit Page. This opens Lightning App Builder.
- From the Lightning Components menu, drag the Milestones component to the top-right of the canvas. It goes above the case details and below the highlight panel.
- Click Save, then Activate, then Assign as Org Default. Leave Desktop selected, click Next, click Save, and click Save again. Then return to the record.
- Refresh the case page if the component doesn't appear. Click Show More in the Milestones component.
- The countdown has started for both the First Response and Resolution Time milestones.

### 5. Resources and Challenge

- The project takes about 15 minutes and has a Challenge worth 100 points.
- The listed resources are the Salesforce Help articles Entitlements, Service Contracts, Set Up Service Contracts and Work with Service Contracts.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Service Contract | A record of a customer support agreement. It holds a contract name, account, start and end dates, and term, and it can have entitlements. |
| Entitlement | A record that defines the support a customer is eligible for. It is tied to an account and a date range, and an SLA Policy links it to an entitlement process. |
| Entitlement Process | A timeline of milestones that a case must meet to satisfy the support terms. This project uses the Standard Support process. |
| Milestone | A required step in a support process with a time limit, such as First Response or Resolution Time. |
| Milestone Tracker (Milestones component) | A Lightning component on the Case record page that shows the time remaining for each milestone. |
| SLA Policy Start Time | A field on the case showing when the entitlement process started on that case. |
| Lightning App Builder | The tool, opened with Edit Page from the gear icon, used to add components such as Milestones to record pages. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create service contract `123-456789` for Edge Communications with a 12-month term.
- [ ] Add the entitlement from the Entitlements related list with SLA Policy `Platinum Support`.
- [ ] Set the account's Support Level to Platinum.
- [ ] Log a Product Support case with Entitlement Name `Basic Phone Support`.
- [ ] Check Entitlement Name and SLA Policy Start Time on the case.
- [ ] Add the Milestones component to the Case record page, then Save, Activate and Assign as Org Default for Desktop.
- [ ] Confirm the First Response and Resolution Time countdowns are running.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which two milestones show a running countdown on the test case in the Milestones component?

- [x] **A. First Response** ✅
- [x] **B. Resolution Time** ✅
- [ ] C. Escalation Time
- [ ] D. Closure Time

**Answer:** A, B

> [!TIP]
>
> **Why:** After you click Show More in the Milestones component, the countdown has begun for the First Response and Resolution Time milestones. The other two are not milestones in this project.

### Question 2

What term and dates does the service contract use?

- [x] **A. Term of 12 months, start today, end one year from today** ✅
- [ ] B. Term of 6 months, start today, end in six months
- [ ] C. Term of 24 months, start today, end in two years
- [ ] D. No term, only a start date

**Answer:** A

> [!TIP]
>
> **Why:** The contract lasts a year, so Term (months) is 12 and the End Date is one year from today.

### Question 3

Where do you add the entitlement to the service contract?

- [x] **A. The Entitlements related list on the Related tab of the service contract** ✅
- [ ] B. The Setup menu under Entitlement Settings
- [ ] C. The Milestones component
- [ ] D. The Cases tab

**Answer:** A

> [!TIP]
>
> **Why:** On the service contract's Related tab you click New in the Entitlements related list.

### Question 4

Which field on the entitlement links it to the entitlement process?

- [x] **A. SLA Policy** ✅
- [ ] B. Support Level
- [ ] C. Case Origin
- [ ] D. Term (months)

**Answer:** A

> [!TIP]
>
> **Why:** The SLA Policy field is set (to Platinum Support in this project) and ties the entitlement to its process. Support Level is an account field, and Case Origin is a case field.

### Question 5

Which Support Level value do you set on the Edge Communications account before logging the case?

- [x] **A. Platinum** ✅
- [ ] B. Basic
- [ ] C. Gold
- [ ] D. Standard

**Answer:** A

> [!TIP]
>
> **Why:** You edit the account and add Platinum to the Support Level field.

### Question 6

Which case record type do you select when logging the test case?

- [x] **A. Product Support** ✅
- [ ] B. Billing Support
- [ ] C. Feature Request
- [ ] D. Internal

**Answer:** A

> [!TIP]
>
> **Why:** You select Product Support and click Next before entering case details.

### Question 7

Which fields on the case show that the entitlement was applied?

- [x] **A. Entitlement Name and SLA Policy Start Time** ✅
- [ ] B. Contract Name and Term
- [ ] C. Support Level and Product
- [ ] D. Case Reason and Type

**Answer:** A

> [!TIP]
>
> **Why:** The case details show Entitlement Name and SLA Policy Start Time. The others are not the fields the project points you to.

### Question 8

Which steps are needed to make the Milestones component appear for agents?

- [x] **A. Edit Page from the gear icon, drag Milestones onto the page, Save and Activate as Org Default** ✅
- [ ] B. Add Milestones as a field on the page layout
- [ ] C. Create a new Apex trigger
- [ ] D. Enable it in the Service Contracts tab

**Answer:** A

> [!TIP]
>
> **Why:** You edit the Lightning record page in App Builder, add the Milestones component, then Save and Activate it. You assign it as Org Default for Desktop.

### Question 9

How do you reach the Account record from the service contract so you can set Support Level?

- [x] **A. Click the Account Name link on the Service Contract page** ✅
- [ ] B. Use the Entitlements related list
- [ ] C. Open Setup and search for accounts
- [ ] D. Click the gear icon

**Answer:** A

> [!TIP]
>
> **Why:** Clicking the Account Name field on the Service Contract page opens the account, where you click Edit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Service Contracts with Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-service-contracts-with-entitlements)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **6️⃣ Create an Entitlement Process**](../06-create-an-entitlement-process/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
