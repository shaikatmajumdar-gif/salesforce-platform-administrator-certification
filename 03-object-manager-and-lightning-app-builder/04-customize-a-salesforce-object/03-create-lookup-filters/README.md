# Create Lookup Filters

> [!NOTE]
>
> Section 3 of 8 · Project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · original page: [Create Lookup Filters](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-lookup-filters)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you create lookup filters for AW Computing. Noah Larkin, VP of Services, wants reps to record a backup rep on a case when they are away. He also wants new cases to be linked only to contacts from the same account. You do two things on the Case object. First, you create a `Backup Agent` lookup field to User that only Support Users can edit. Second, you add a required lookup filter to the standard Contact Name field so it only offers contacts from the case's account.

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **2️⃣ Create Picklists and Field Dependencies**](../02-create-picklists-and-field-dependencies/README.md) · [↪️ Next **4️⃣ Create Formula Fields**](../04-create-formula-fields/README.md)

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

### 1. What lookup filters do

- A lookup filter limits the records that are available in a lookup field.
- A filter can reference fields on the same record (the source).
- It can reference fields on the records of the lookup object (the target).
- It can reference fields on the user's record, profile and role.
- It can reference fields on records directly related to the target object.

### 2. Create the Backup Agent lookup field

- From Setup, open Object Manager, select Case, then Fields & Relationships and click New.
- Choose Lookup Relationship as the Data Type, click Next, then choose User in the Related To picklist and click Next.
- Set Field Label to `Backup Agent` and Field Name to `Backup_Agent`.
- Description: Used to identify the assigned support rep when case owner is away — for support use only.
- Help Text: Who is the assigned support rep when case owner is away?
- In the Lookup Filter section, click Show Filter Settings and set Field to User: Profile: Name, Operator to equals, and Value/Field to Value / Support User. This means only users with the Support User profile can be picked as backup agent.
- Leave the other settings as they are and click Next.

### 3. Field-level security and page layouts for Backup Agent

- On the field-level security step, select the Read-Only column header checkbox. This makes the field read-only for all profiles.
- Then deselect the Read-Only checkbox for Support User. This makes the field editable by Support Users only.
- Click Next. On the page layout step, deselect the checkbox in front of the Close Case Layout, so the field is not added to that layout.
- Click Save.

### 4. Filter the Contact Name field on Case

- While viewing the Case object, go to Fields & Relationships, select Contact Name and click Edit.
- In the Lookup Filter section, click Show Filter Settings.
- Set Field to Contact Name: Account ID, Operator to equals, and Value/Field to Field / Case: Account ID.
- This compares the contact's account with the case's own Account Name field, so only contacts from that account are available.
- Make sure Required is selected next to Filter Type. A required filter blocks invalid values. Then click Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lookup filter | A setting on a lookup, master-detail or hierarchical relationship field that limits which records users can select. |
| Source object | The record that holds the lookup field. In this project it is the Case. |
| Target object | The object the lookup points to, such as User or Contact. |
| Required filter type | A filter option that enforces the criteria, so users cannot save a value that doesn't match. |
| Backup Agent | The custom `Backup_Agent` lookup to User on Case. It identifies the support rep covering when the case owner is away. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define a lookup filter and list what it can reference.
- [ ] Create the `Backup_Agent` lookup to User on Case, with its description and help text.
- [ ] Set the filter User: Profile: Name equals Support User.
- [ ] Make the field read-only for all profiles except Support User.
- [ ] Deselect the Close Case Layout before saving.
- [ ] Edit Contact Name on Case with the filter Contact Name: Account ID equals Field / Case: Account ID.
- [ ] Confirm the filter type is Required.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which object does the new Backup Agent field look up to?

- [ ] A. Contact
- [x] **B. User** ✅
- [ ] C. Account
- [ ] D. Profile

**Answer:** B

> [!TIP]
>
> **Why:** The field is a Lookup Relationship with User chosen in the Related To picklist. Backup agents are support reps, who are users.

### Question 2

What filter criteria restrict the Backup Agent field to support reps?

- [ ] A. User: Role equals Support User
- [x] **B. User: Profile: Name equals Support User** ✅
- [ ] C. User: Active equals True
- [ ] D. Case: Owner equals Support User

**Answer:** B

> [!TIP]
>
> **Why:** The filter is Field User: Profile: Name, Operator equals, Value Support User.

### Question 3

Which settings make Backup Agent editable by Support Users only?

- [x] **A. Select the Read-Only column header, then deselect Read-Only for Support User** ✅
- [ ] B. Deselect the Visible header
- [ ] C. Leave the defaults
- [ ] D. Select Read-Only for Support User only

**Answer:** A

> [!TIP]
>
> **Why:** Making the field read-only for every profile and then clearing Read-Only for Support User leaves only that profile able to edit it.

### Question 4

What filter makes Contact Name on Case show only contacts from the case's account?

- [x] **A. Contact Name: Account ID equals Field / Case: Account ID** ✅
- [ ] B. Contact Name: Account ID equals Value / Case
- [ ] C. Account: Name equals Contact Name
- [ ] D. Case: Contact ID equals Value

**Answer:** A

> [!TIP]
>
> **Why:** The target field Contact Name: Account ID is compared with the source field Case: Account ID, using Field rather than Value.

### Question 5

Which are valid sources that a lookup filter can reference? (Select all that apply.)

- [x] **A. Fields on the source record** ✅
- [x] **B. Fields on the target object's records** ✅
- [x] **C. Fields on the user's profile and role** ✅
- [x] **D. Fields on records directly related to the target object** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** A lookup filter can reference the source record, the target object, the user's record, profile and role, and records directly related to the target.

### Question 6

Why select Required next to Filter Type on the Contact Name filter?

- [ ] A. It makes the field mandatory on every layout
- [x] **B. It enforces the filter so users cannot save a contact outside the account** ✅
- [ ] C. It hides the field from non-support users
- [ ] D. It makes the filter apply only to new fields

**Answer:** B

> [!TIP]
>
> **Why:** A required filter enforces the criteria and blocks invalid records. It does not make the field itself required.

### Question 7

Which page layout do you deselect when adding Backup Agent?

- [ ] A. Case Layout
- [x] **B. Close Case Layout** ✅
- [ ] C. Support Layout
- [ ] D. All layouts

**Answer:** B

> [!TIP]
>
> **Why:** The project deselects the checkbox in front of the Close Case Layout, so the field is not added there.

### Question 8

What is the API name of the new field?

- [x] **A. Backup_Agent__c** ✅
- [ ] B. BackupAgent
- [ ] C. Backup_Agent
- [ ] D. Backup Agent

**Answer:** A

> [!TIP]
>
> **Why:** You enter the Field Name `Backup_Agent`. Salesforce appends `__c` to custom fields, so the full API name is `Backup_Agent__c`. The Field Label is `Backup Agent`.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | A, B, C, D |
| 6 | B |
| 7 | B |
| 8 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Lookup Filters](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-lookup-filters)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **2️⃣ Create Picklists and Field Dependencies**](../02-create-picklists-and-field-dependencies/README.md) · [↪️ Next **4️⃣ Create Formula Fields**](../04-create-formula-fields/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
