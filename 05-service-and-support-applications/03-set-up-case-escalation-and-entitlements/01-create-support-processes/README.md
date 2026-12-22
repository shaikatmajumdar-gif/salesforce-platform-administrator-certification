# Create Support Processes

> [!NOTE]
>
> Section 1 of 7 · Project [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements) · original page: [Create Support Processes](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-support-processes-cases)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you act as admin for Ursa Major Solar, Inc., a Southwest-based supplier of solar components and systems. You change how the company handles support cases. You add a support user, extend the Case `Status`, `Product` and `Type` picklists, and build two support processes: Product Support Process and Inquiry Process. You then build two feed-based case page layouts and two record types that tie the processes, layouts and picklist values together. You finish by logging a test Inquiry case for the contact Pat Stumuller. Use a brand-new Trailhead Playground, because an existing org can cause problems with the challenge. The project takes about 20 minutes. Later projects in the series cover queues, assignment rules, escalation rules and entitlements.

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [↪️ Next **2️⃣ Create Case Queues and Assignment Rules**](../02-create-case-queues-and-assignment-rules/README.md)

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

### 1. Goals and scenario

- You create processes that streamline a support team's workflow and case management.
- You customize fields, page layouts and record types for different kinds of cases, and define picklist values for each record type.
- Later projects in the series cover case assignment rules, queues, escalation rules and entitlements.
- Ursa Major Solar needs separate processes for product support cases and customer inquiries. The processes track case statuses, and agents specify the type of case they log.

### 2. Setup: playground and users

- Create a brand-new Trailhead Playground for this project. Creation typically takes 3–4 minutes.
- Add user Ada Balewa from Setup > Users > New User. Use the email ada.balewa@ursamajorsolar + your initials + today's date (DDMMYY).com. Set the user license to `Salesforce` and the profile to `Custom: Support Profile`. Check Service Cloud User, then save.
- Edit your own user and set Company to `Ursa Major Solar`.

### 3. Case Status picklist values

- Go to Object Manager > Case > Fields & Relationships > Status.
- Add three new statuses, each on its own line: `Product Defect Logged`, `Product Defect Fixed` and `On Hold`.
- Use Reorder to move `Escalated` and `Closed` to the bottom of the list, then save.

### 4. Support processes

- Open Setup > Support Processes and click New.
- Product Support Process: base it on Master, with the description 'Support process for product support cases'. Remove `On Hold` from Selected Values and save.
- Inquiry Process: base it on Product Support Process, with the description 'Support process for inquiries'. Remove `Product Defect Logged`, `Product Defect Fixed` and `Escalated`. Move `On Hold` to Selected Values if needed. You should be left with New, Working, On Hold and Closed.
- A support process controls which Case Status values are available to a record type.

### 5. Product and Type picklists

- Product (the picklist field, not the lookup): add `Solar Panels`, `Inverters`, `Charge Controllers` and `Batteries`. Then select all values, deselect those four, and click Deactivate Selected. The other values move to Inactive Values.
- Type: add `Product`, `Shipping`, `Warranty`, `Problem`, `Feature Request` and `Question`, each on its own line.

### 6. Case page layouts

- Product Support Case Layout: create it from None as a feed-based layout. Drag Case Reason, Product (the second Product field) and Type into the Case Detail section. In Layout Properties, select Show on edit page and Default for the Case Assignment checkbox.
- Inquiry Case Layout: clone Product Support Case Layout and make it feed-based. Remove the Product and Case Reason fields. Make sure Case Assignment Show on edit page and Default are selected.
- The record type determines which page layout you see when creating a case.

### 7. Record types

- Product Support record type: base it on Master, use the Product Support Process, make it Active, make it available to profiles, and assign Product Support Case Layout.
- Inquiry record type: base it on Product Support, use the Inquiry Process, make it Active and available to profiles, and assign Inquiry Case Layout.
- For the Inquiry record type, edit the Type picklist and remove Mechanical, Electrical, Electronic, Structural, Feature Request, Question and Problem. That leaves Other, Product, Shipping and Warranty.
- For the Product Support record type, edit Type and remove Feature Request, Question and Problem, along with other values not relevant to product support.

### 8. Testing

- In the Service app, search for Pat Stumuller (contact at Pyramid Construction) and click New in the Cases related list.
- Choose the `Inquiry` record type and enter Type `Warranty`, Status `Working`, Case Origin `Phone`, Subject `Warranty inquiry` and Description 'What is the warranty on solar panels?'. Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Support Process | A setup definition that selects which Case Status values are available to a record type. |
| Record Type | Associates a business process or support process, picklist values and a page layout with a type of record, such as Inquiry cases. |
| Page Layout | Controls which fields, sections and related lists appear on a record page. |
| Feed-Based Layout | A case page layout option that shows the Chatter feed as part of the case page. |
| Case Status | A picklist that tracks the life cycle of a case, such as New, Working, Escalated and Closed. |
| Case Type | A standard picklist on Case that classifies the kind of case, such as Warranty or Shipping. |
| Service Cloud User | A user option that gives a user access to Service Cloud features. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create a new playground and add Ada Balewa with the Support Profile and Service Cloud User.
- [ ] Add the statuses Product Defect Logged, Product Defect Fixed and On Hold, and reorder the list.
- [ ] Create Product Support Process (without On Hold) and Inquiry Process (New, Working, On Hold, Closed).
- [ ] Set the Product picklist to the four solar products and add the six Type values.
- [ ] Build both feed-based page layouts, with the Inquiry layout lacking Product and Case Reason.
- [ ] Create both record types and trim the Type values for each.
- [ ] Log the Pat Stumuller Inquiry test case.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Case Status values should remain in the Inquiry Process?

- [x] **A. New, Working, On Hold, Closed** ✅
- [ ] B. New, Working, Escalated, Closed
- [ ] C. Product Defect Logged, Product Defect Fixed, Closed
- [ ] D. All statuses

**Answer:** A

> [!TIP]
>
> **Why:** The Inquiry Process has Product Defect Logged, Product Defect Fixed and Escalated removed. That leaves New, Working, On Hold and Closed.

### Question 2

Which status is removed from the Product Support Process?

- [ ] A. Escalated
- [x] **B. On Hold** ✅
- [ ] C. Closed
- [ ] D. Working

**Answer:** B

> [!TIP]
>
> **Why:** Only `On Hold` is removed from the Product Support Process, which is based on Master.

### Question 3

What does a record type determine when a user creates a case?

- [x] **A. Which page layout and picklist values apply** ✅
- [ ] B. Which queue owns the case
- [ ] C. The user's license
- [ ] D. The entitlement

**Answer:** A

> [!TIP]
>
> **Why:** The record type is linked to a support process, a page layout and picklist values, so it drives what the user sees when creating a case.

### Question 4

Which Product field do you customize with Solar Panels, Inverters, Charge Controllers and Batteries?

- [ ] A. The lookup Product field
- [x] **B. The picklist Product field** ✅
- [ ] C. Case Reason
- [ ] D. Type

**Answer:** B

> [!TIP]
>
> **Why:** The picklist Product field is the one customized. Other values are deactivated so only the relevant products show.

### Question 5

Which values remain in the Type picklist for the Inquiry record type?

- [x] **A. Other, Product, Shipping, Warranty** ✅
- [ ] B. Mechanical, Electrical, Electronic, Structural
- [ ] C. Feature Request, Question, Problem
- [ ] D. All values

**Answer:** A

> [!TIP]
>
> **Why:** The Inquiry record type has Mechanical, Electrical, Electronic, Structural, Feature Request, Question and Problem removed. That leaves Other, Product, Shipping and Warranty.

### Question 6

Which fields are removed from the Inquiry Case Layout?

- [x] **A. Product and Case Reason** ✅
- [ ] B. Type and Status
- [ ] C. Subject and Description
- [ ] D. Case Origin

**Answer:** A

> [!TIP]
>
> **Why:** The Inquiry layout is cloned from the Product Support layout, and Product and Case Reason are then removed because they apply only to product cases.

### Question 7

Which statements about creating the test case are correct?

- [x] **A. Select the Inquiry record type** ✅
- [x] **B. Status is Working** ✅
- [x] **C. Case Origin is Phone** ✅
- [ ] D. Type is Shipping

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The test case uses the Inquiry record type, Status Working, Origin Phone and Type Warranty. Shipping is wrong.

### Question 8

Why should you use a brand-new Trailhead Playground?

- [x] **A. Existing orgs can cause problems completing the challenges** ✅
- [ ] B. It is required to add users
- [ ] C. It gives more storage
- [ ] D. Record types only work in new orgs

**Answer:** A

> [!TIP]
>
> **Why:** The project warns that using an existing org or playground can cause problems with the challenges.

### Question 9

Which statuses should be moved to the bottom of the Case Status list using Reorder?

- [x] **A. Escalated and Closed** ✅
- [ ] B. New and Working
- [ ] C. On Hold and New
- [ ] D. Product Defect Logged and Fixed

**Answer:** A

> [!TIP]
>
> **Why:** Escalated and Closed are moved to the bottom, after the new statuses are added.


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
| 6 | A |
| 7 | A, B, C |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Support Processes](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-support-processes-cases)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [↪️ Next **2️⃣ Create Case Queues and Assignment Rules**](../02-create-case-queues-and-assignment-rules/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
