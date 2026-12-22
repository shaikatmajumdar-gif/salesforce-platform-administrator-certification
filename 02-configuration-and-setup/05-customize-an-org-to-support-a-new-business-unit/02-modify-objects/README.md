# Modify Objects

> [!NOTE]
>
> Section 2 of 4 · Project [Customize an Org to Support a New Business Unit](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit) · original page: [Modify Objects](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit/modify-your-data-model)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you modify the data model of a Salesforce org to support a new support team led by manager Kenya Collins. You customize a field on Account (a custom Date field), create a dependent picklist on Opportunity, create two support processes, add Case Type picklist values, and create two Case record types (Billing and Product Support) that tie together processes, picklist values and page layouts. Finally, you create sample Product Support and Billing cases on the Edge Communications account to demonstrate the result. The project ends with a challenge worth 500 points and takes about 30 minutes.

---
---

[↩️ Back to **Customize an Org to Support a New Business Unit**](../README.md) · [⬅️ Previous **1️⃣ Manage User Access**](../01-manage-user-access/README.md) · [↪️ Next **3️⃣ Configure an Email Letterhead and Template**](../03-configure-an-email-letterhead-and-template/README.md)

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

### 1. Customize Fields

- Custom fields capture unique business data. You can add them to the objects your org uses, and the number allowed per object depends on your org edition (see the Custom Fields Allowed Per Object help article).
- A custom field name and label must be unique for the object to avoid merge and display issues. If a standard field called Email exists, adding a qualifier such as Email2 or Email Leads makes the custom field distinguishable.
- Path to create a field: Setup > Object Manager > Account > Fields & Relationships > New. Choose the data type (here the Date radio button), click Next, then enter Field Label, Description and Help Text.
- In Step 3 (field-level security) the project has you select the Read-Only checkbox in the column header, then deselect it for the Custom: Support Profile and System Administrator so only those profiles can edit the field. Then click Next and Save.
- To show users how to update the field, edit the standard Description field and set Field Usage to Active. Then open the Service app from the App Launcher, go to Accounts > Edge Communications > Details, and hover over the help icon to see the help text.
- Inline editing: click the edit pencil next to Support Plan Start Date, choose a date (one year ago in the project), and Save.

### 2. Create Dependent Picklists

- A dependent picklist is a custom or multi-select picklist whose valid values depend on the value of another field, the controlling field. It helps users enter accurate, consistent data.
- A controlling field can be any picklist (with at least one and fewer than 300 values) or a checkbox field on the same record.
- Path: Setup > Object Manager > Opportunity > Fields & Relationships > Field Dependencies > New. In the project the Controlling Field is Stage and the Dependent Field is Delivery/Installation Status.
- After clicking Continue, use Next to reach the Closed Won and Closed Lost columns. Double-click In progress, Yet to begin and Completed in the Closed Won column to highlight them (include them for that controlling value).
- Use Preview to test the dependency by choosing different stages, then Close, then Save. Click OK to accept the warning that not all dependent values have been included.

### 3. Create a Support Process

- A support process tracks the status of customer cases. Kenya's team needs two: one for product support and one for billing inquiries.
- Path: Setup > Quick Find > Support Processes > New. Base each on the Existing Support Process Master, give it a name and description, and click Save.
- After saving, ensure New is selected in the Default drop-down, then click Save again. Repeat for the second process.
- The support processes are later selected on the Case record types (Product Support and Billing).

### 4. Add Picklist Values

- Situation-specific picklist values reduce frustration and improve accuracy compared with a generic catch-all value. A product issue and a billing issue need different values.
- Path: Setup > Object Manager > Case > Fields & Relationships > Type > New under Case Type Picklist Values. Enter each value on its own line.
- Values added in the project: Refund, Credit Card, Subscription, Problem, Feature Request, Question. Click Save.

### 5. Create Record Types

- Record types determine the business processes, picklist values and page layouts available when creating records.
- Path: Setup > Object Manager > Case > Record Types > New. Base on Existing Record Type Master, set the Record Type Label (the Record Type Name is auto-generated), choose the Support Process (Product Support or Billing), add a description and select Active.
- Make Available: for Product Support, deselect the Make Available header checkbox, then select only Custom: Support Profile and System Administrator. Click Next.
- Step 2: keep Apply one layout to all profiles selected and choose the Case (Support) Layout, then Save.
- Product Support record type: in Picklists Available for Editing, edit Type and move Mechanical, Structural, Refund, Credit Card and Subscription from Selected Values to Available Values (removing them), with no default selected.
- Billing record type: edit Type and remove Mechanical, Electrical, Structural and Feature Request, with no default selected. Save.
- Test: from the Service app open Accounts > Edge Communications, scroll to the Cases related list, click New, choose the record type (Product Support or Billing), and click Next.
- Product Support sample case: any Product, Type Electrical, Case Origin Phone, Case Reason Performance, plus Subject and Description.
- Billing sample case: any Product, Type Electronic, Case Origin Email, Case Reason Other, plus Subject and Description. Click Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Custom field | A field you add to a standard or custom object to store business data unique to your organization. |
| Dependent picklist | A custom or multi-select picklist whose available values depend on the value of a controlling field. |
| Controlling field | A picklist (with at least one and fewer than 300 values) or checkbox on the same record that determines which values a dependent picklist shows. |
| Support process | A process that defines the Status picklist values available for cases, used to track the lifecycle of support cases. |
| Record type | A configuration that determines the business process, picklist values and page layouts available when creating a record. |
| Field Usage | A setting on standard fields such as Description that lets you mark the field as Active so it is used. |
| Object Manager | The Setup area where you manage fields, record types, page layouts and other configuration for an object. |
| Inline editing | Editing a field value directly on a record's detail page by clicking the pencil icon, without opening the full edit page. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create a Date custom field on Account with help text, and set it editable for the right profiles
- [ ] Explain why custom field labels must be unique
- [ ] Define a dependent picklist and its controlling field options
- [ ] Create the Stage to Delivery/Installation Status dependency on Opportunity
- [ ] Create two support processes from Master and set the Default
- [ ] Add the six new Case Type picklist values
- [ ] Create Billing and Product Support Case record types and tailor Type values for each
- [ ] Create sample Product Support and Billing cases on Edge Communications

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following can be a controlling field for a dependent picklist?

- [x] **A. Any picklist field with at least one and fewer than 300 values** ✅
- [x] **B. A checkbox field on the same record** ✅
- [ ] C. A text area field
- [ ] D. A formula field returning a date

**Answer:** A, B

> [!TIP]
>
> **Why:** Controlling fields can be picklists (with at least one and fewer than 300 values) or checkboxes on the same record. Text areas and date formulas cannot control a picklist.

### Question 2

In the project, which field controls the Delivery/Installation Status field on Opportunity?

- [x] **A. Stage** ✅
- [ ] B. Type
- [ ] C. Lead Source
- [ ] D. Close Date

**Answer:** A

> [!TIP]
>
> **Why:** The field dependency uses Stage as the controlling field and Delivery/Installation Status as the dependent field.

### Question 3

Why should a custom field label be unique for an object?

- [x] **A. To avoid merge and display issues with existing fields such as a standard Email field** ✅
- [ ] B. Because Salesforce limits objects to one custom field
- [ ] C. So the field can be used in reports only
- [ ] D. To allow it to be Read-Only

**Answer:** A

> [!TIP]
>
> **Why:** A duplicate name or label, like Email, may make the merge field unable to distinguish between the custom and standard field. Adding a qualifier, e.g. Email2, fixes this.

### Question 4

Which are determined by a record type?

- [x] **A. Business processes** ✅
- [x] **B. Picklist values** ✅
- [x] **C. Page layouts** ✅
- [ ] D. The org's edition

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Record types control the business process, available picklist values and page layouts. The org edition is not controlled by record types.

### Question 5

When creating the two support processes, what is the Existing Support Process you base them on?

- [x] **A. Master** ✅
- [ ] B. Billing
- [ ] C. Product Support
- [ ] D. Standard

**Answer:** A

> [!TIP]
>
> **Why:** Both support processes are based on the Master support process. Billing and Product Support are the names of the new processes you create.

### Question 6

Which Case Type values are removed from the Billing record type?

- [x] **A. Mechanical, Electrical, Structural and Feature Request** ✅
- [ ] B. Refund, Credit Card and Subscription
- [ ] C. Problem and Question
- [ ] D. None; all values stay

**Answer:** A

> [!TIP]
>
> **Why:** Billing should keep billing-related values such as Refund, Credit Card and Subscription, so the product-related values Mechanical, Electrical, Structural and Feature Request are removed.

### Question 7

Where do you add new picklist values to the Case Type field?

- [x] **A. Setup > Object Manager > Case > Fields & Relationships > Type** ✅
- [ ] B. Setup > Object Manager > Account > Fields & Relationships
- [ ] C. Setup > Support Processes
- [ ] D. Setup > Object Manager > Case > Record Types

**Answer:** A

> [!TIP]
>
> **Why:** Case Type values are added in the Type field's Case Type Picklist Values section using New. Record types only select which existing values are available.

### Question 8

After saving a new support process, what must you ensure before saving again?

- [x] **A. New is selected in the Default drop-down** ✅
- [ ] B. The process is deleted
- [ ] C. Master is deactivated
- [ ] D. The process is assigned to Account

**Answer:** A

> [!TIP]
>
> **Why:** The project instructs you to ensure New is selected in the Default drop-down and save again.

### Question 9

Which profiles are given access to the Support Plan Start Date field edit and to the new record types in the project?

- [x] **A. Custom: Support Profile and System Administrator** ✅
- [ ] B. Standard User and Read Only
- [ ] C. Marketing User and Guest
- [ ] D. Only System Administrator

**Answer:** A

> [!TIP]
>
> **Why:** The project deselects/selects checkboxes so that Custom: Support Profile and System Administrator are the profiles used for field access and record type availability.

### Question 10

Which page layout is assigned to both the Billing and Product Support record types?

- [x] **A. Case (Support) Layout** ✅
- [ ] B. Case Layout (Sales)
- [ ] C. Account Layout
- [ ] D. Opportunity Layout

**Answer:** A

> [!TIP]
>
> **Why:** With Apply one layout to all profiles selected, the project chooses Case (Support) Layout for both record types.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B |
| 2 | A |
| 3 | A |
| 4 | A, B, C |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Modify Objects](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit/modify-your-data-model)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize an Org to Support a New Business Unit**](../README.md) · [⬅️ Previous **1️⃣ Manage User Access**](../01-manage-user-access/README.md) · [↪️ Next **3️⃣ Configure an Email Letterhead and Template**](../03-configure-an-email-letterhead-and-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
