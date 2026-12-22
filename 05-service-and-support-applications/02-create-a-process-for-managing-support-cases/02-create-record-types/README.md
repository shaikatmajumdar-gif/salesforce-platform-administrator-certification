# Create Record Types

> [!NOTE]
>
> Section 2 of 3 · Project [Create a Process for Managing Support Cases](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases) · original page: [Create Record Types](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases/support-cases-record-types)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you create two Case record types for AW Computing: Product Support and Inquiry. Each record type is tied to one of the support processes built in the previous step. Record types determine the business processes, page layouts, and picklist values that agents use. You make both record types available to all profiles, so any support agent can create a case of either type. You also trim the Type picklist for each record type so agents only see relevant values. The project ends with a hint at the next step: an escalation rule for product support cases, so Noah's support team meets its service level agreement.

---
---

[↩️ Back to **Create a Process for Managing Support Cases**](../README.md) · [⬅️ Previous **1️⃣ Create Support Processes**](../01-create-support-processes/README.md) · [↪️ Next **3️⃣ Create an Escalation Rule**](../03-create-an-escalation-rule/README.md)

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

### 1. Why record types matter here

- Record types determine the business processes, page layouts, and picklist values that agents use.
- AW Computing needs two Case record types, one for each support process created in the previous step: Product Support Process and Inquiry Process.
- Both record types are enabled for all profiles so any support agent can create a case for either record type.

### 2. Create the Product Support record type

- In Object Manager, open Case and select Record Types, then create a new record type.
- Existing Record Type: Master. Record Type Label: Product Support. Support Process: Product Support Process. Description: Record type for product support cases.
- Ensure Active is selected.
- Select the Make Available checkbox so that all profile checkboxes in the column are selected, then click Next.
- Ensure Apply one layout for all profiles is selected, choose Case Layout from the picklist, and click Save.
- In the Picklists Available for Editing section, click Edit next to the Type field.
- Hold down Control or Command and select Mechanical, Electrical, and Structural in the Selected Values list, then click remove to move them out of Selected Values. Click Save.
- Result: Product Support cases keep Product Specifications, Shipping, and Warranty as Type values.

### 3. Create the Inquiry record type

- In Object Manager, open Case and select Record Types, then create a new record type.
- Existing Record Type: Master. Record Type Label: Inquiry. Support Process: Inquiry Process. Description: Record type for inquiries.
- Ensure Active is selected.
- Select the Make Available checkbox so all profile checkboxes are selected, then click Next.
- Ensure Apply one layout for all profiles is selected, choose Case Layout, and click Save.
- In Picklists Available for Editing, click Edit next to the Type field.
- Hold down Control or Command and select Product Specifications, Shipping, and Warranty in the Selected Values list, then click remove to move them to the Available Values list. Click Save.
- Result: Inquiry cases keep Mechanical, Electrical, and Structural as Type values.

### 4. What comes next

- After the record types are set up, the next step is to create an escalation rule for product support cases so the support team adheres to its service level agreement.
- The project is completed in your own hands-on org, and the unit has a Challenge worth 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Record type | A configuration that determines the business process, page layouts, and picklist values available to users creating a record. |
| Support process | A Case business process that defines which Status picklist values are available. Each record type here is linked to one (Product Support Process or Inquiry Process). |
| Make Available | A checkbox in the record type setup that makes the record type available to profiles. Selecting it in the header column selects all profiles. |
| Apply one layout for all profiles | A record type option that assigns a single page layout (here, Case Layout) to all profiles. |
| Picklists Available for Editing | A section on the record type detail page where you choose which picklist values, such as Type, are available for that record type. |
| Escalation rule | A rule that escalates cases that are not resolved in time. It is the next step after this unit, for product support cases. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Record types determine business processes, page layouts, and picklist values.
- [ ] Create two Case record types, Product Support and Inquiry, both from Master.
- [ ] Product Support uses Product Support Process, and Inquiry uses Inquiry Process.
- [ ] Make both active and available to all profiles.
- [ ] Use one layout for all profiles: Case Layout.
- [ ] For Product Support, remove Mechanical, Electrical, and Structural from Type.
- [ ] For Inquiry, remove Product Specifications, Shipping, and Warranty from Type.
- [ ] Next step: an escalation rule for product support cases.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which three things do record types determine for agents?

- [x] **A. Business processes, page layouts, and picklist values** ✅
- [ ] B. Sharing rules, field-level security, and validation rules
- [ ] C. Email templates, queues, and escalation rules
- [ ] D. Profiles, roles, and permission sets

**Answer:** A

> [!TIP]
>
> **Why:** Record types determine the business processes, page layouts, and picklist values that agents use. The other options describe different features.

### Question 2

Which support process should the Product Support record type use?

- [ ] A. Inquiry Process
- [x] **B. Product Support Process** ✅
- [ ] C. Master
- [ ] D. Standard Process

**Answer:** B

> [!TIP]
>
> **Why:** Product Support uses Product Support Process. Inquiry Process belongs to the Inquiry record type. Master is the existing record type to clone from.

### Question 3

What value do you choose for Existing Record Type when creating either record type?

- [x] **A. Master** ✅
- [ ] B. Product Support
- [ ] C. Inquiry
- [ ] D. None

**Answer:** A

> [!TIP]
>
> **Why:** Both record types are created from the Master existing record type.

### Question 4

How do you make the new record types available to every agent?

- [x] **A. Select Make Available and ensure all checkboxes in the column are selected** ✅
- [ ] B. Assign a permission set to each agent
- [ ] C. Create a queue for each profile
- [ ] D. Add the record type to a Lightning app only

**Answer:** A

> [!TIP]
>
> **Why:** Selecting the Make Available checkbox, with all profile checkboxes in the column selected, enables the record type for all profiles.

### Question 5

Which Type picklist values are removed from the Product Support record type?

- [ ] A. Product Specifications, Shipping, Warranty
- [x] **B. Mechanical, Electrical, Structural** ✅
- [ ] C. Mechanical, Shipping, Structural
- [ ] D. None are removed

**Answer:** B

> [!TIP]
>
> **Why:** For Product Support you remove Mechanical, Electrical, and Structural, so only Product Specifications, Shipping, and Warranty remain.

### Question 6

Which Type picklist values are removed from the Inquiry record type?

- [ ] A. Mechanical, Electrical, Structural
- [x] **B. Product Specifications, Shipping, Warranty** ✅
- [ ] C. Electrical and Warranty only
- [ ] D. All values

**Answer:** B

> [!TIP]
>
> **Why:** For Inquiry you remove Product Specifications, Shipping, and Warranty, so only Mechanical, Electrical, and Structural remain.

### Question 7

Which keys do you hold to select multiple values in the Selected Values list?

- [ ] A. Shift only
- [x] **B. Control or Command** ✅
- [ ] C. Alt or Tab
- [ ] D. Escape

**Answer:** B

> [!TIP]
>
> **Why:** The project instructs you to hold Control (Windows) or Command (Mac) while selecting multiple values.

### Question 8

Which page layout settings do you use for both record types?

- [x] **A. Apply one layout for all profiles, with Case Layout** ✅
- [ ] B. Assign a different layout to each profile
- [ ] C. Use a Lightning page only
- [ ] D. Leave the layout unassigned

**Answer:** A

> [!TIP]
>
> **Why:** Both record types use Apply one layout for all profiles and select Case Layout from the picklist.

### Question 9

What is the next step after creating the record types?

- [x] **A. Create an escalation rule for product support cases** ✅
- [ ] B. Create a Web-to-Case form
- [ ] C. Delete the Master record type
- [ ] D. Create a new Case object

**Answer:** A

> [!TIP]
>
> **Why:** The unit ends by pointing to an escalation rule for product support cases so the team meets its service level agreement.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Record Types](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases/support-cases-record-types)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create a Process for Managing Support Cases**](../README.md) · [⬅️ Previous **1️⃣ Create Support Processes**](../01-create-support-processes/README.md) · [↪️ Next **3️⃣ Create an Escalation Rule**](../03-create-an-escalation-rule/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
