# Work with Standard and Custom Fields

> [!NOTE]
>
> Section 1 of 8 · Project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · original page: [Work with Standard and Custom Fields](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/standard-custom-fields)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project for AW Computing. Head of Sales Operations Yuko Ishikawa says her team uses the Account Rating field for sales prospecting, but account owners don't understand what it is for. As the admin, you clone profiles, relabel the standard Rating field, add help text and a picklist value, restrict who can edit the field with field-level security, and create two new custom fields on Account: a checkbox (`Has_Support_Plan`) and a date field (`Support_Plan_Expiration_Date`). The wider project objectives cover custom fields (formulas, picklists, lookups), page layouts, record types and business processes, history tracking and validation. This unit covers the first steps of that work.

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [↪️ Next **2️⃣ Create Picklists and Field Dependencies**](../02-create-picklists-and-field-dependencies/README.md)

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

### 1. Create Sales and Support profiles

- Profiles are created by cloning. In Setup, enter Profiles in Quick Find, select Profiles, and click Clone next to Standard User.
- Name the first clone `Sales User` and save it. Then click Clone again and name the second profile `Support User`.
- These two profiles are used later to control field-level security, so that only sales and support users can edit certain fields.

### 2. Rename a standard field label

- Standard fields can't be renamed in Object Manager, so use Rename Tabs and Labels. In Setup, enter Rename Tabs in Quick Find and select Rename Tabs and Labels.
- Click Edit next to Accounts, click Next, find Rating in the list of standard fields, and change it to `Prospect Rating` in the Singular column. Then click Save.
- Only the label changes. The field's API name stays the same.

### 3. Add help text, a picklist value and field-level security to Prospect Rating

- In Setup, open Object Manager, select Account, then Fields & Relationships. Click Prospect Rating, then Edit.
- Help text guides users. The text used here explains that the field shows the likelihood of a sale in the next six months: Cold means not likely, Warm means quite likely, and Hot means very likely.
- In the Account Rating Picklist Values section, click New and add the value `Not Known`.
- Click Set Field-Level Security. Select the Read-Only checkbox in the column header, which makes the field read-only for all profiles. Then deselect Read-Only for Sales User, so only the Sales User profile can edit the field.

### 4. Create the Has Support Plan checkbox field

- In Object Manager, go to Account, then Fields & Relationships, and click New. Choose the Checkbox data type.
- Field Label is `Has Support Plan`, Field Name is `Has_Support_Plan`, and Default Value is unchecked.
- Add a description (Sales users use this field to indicate to Support which customers have support plans) and help text (Does this customer have a current support plan? Check this box when you sell a support plan to this customer).
- On the field-level security step, select Read-Only in the column header, then deselect Read-Only for both Sales User and Support User. Click Next, then Save & New.

### 5. Create the Support Plan Expiration Date field

- Use the Date data type. Field Label is `Support Plan Expiration Date` and Field Name is `Support_Plan_Expiration_Date`.
- Description: Expiration date of current support plan. Help text: When is the current support plan due for renewal?
- Set field-level security the same way as for the checkbox. Read-Only is selected for all profiles except Sales User and Support User. Click Next and Save.

### 6. Playground and verification

- The project is completed in your own Trailhead Playground. Log in to Trailhead and click Launch, and keep the playground window open.
- After finishing the steps, return to Trailhead and click Verify step to complete the challenge (+100 points). The unit takes about 15 minutes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Profile | A Salesforce setting that controls what users can do and see, including field-level security. New profiles are created by cloning an existing one. |
| Rename Tabs and Labels | The Setup tool used to change the labels of standard objects, tabs and standard fields, such as renaming Rating to Prospect Rating. |
| Field-level security | Controls whether each profile can see or edit a field. The Read-Only setting prevents editing. |
| Help text | Hover text next to a field that explains its purpose to users. |
| Picklist value | One of the selectable options in a picklist field, such as Hot, Warm, Cold or Not Known. |
| Checkbox field | A custom field type that stores true or false, with a default of checked or unchecked. |
| Object Manager | The Setup area where you manage an object's fields, page layouts, record types and more. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Clone Standard User to create Sales User and Support User
- [ ] Rename Rating to Prospect Rating using Rename Tabs and Labels
- [ ] Add help text and the Not Known picklist value to Prospect Rating
- [ ] Make Prospect Rating read-only except for Sales User
- [ ] Create the Has_Support_Plan checkbox with description, help text and an unchecked default
- [ ] Create the Support_Plan_Expiration_Date date field
- [ ] Set both new fields editable only for Sales User and Support User
- [ ] Click Verify step in the playground challenge

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Setup tool do you use to change the label of the standard Rating field on Account to Prospect Rating?

- [x] **A. Rename Tabs and Labels** ✅
- [ ] B. Schema Builder
- [ ] C. Edit the field's API name in Object Manager
- [ ] D. Process Builder

**Answer:** A

> [!TIP]
>
> **Why:** Standard field labels are changed in Rename Tabs and Labels. Object Manager does not let you rename standard field labels directly, and renaming changes only the label, not the API name.

### Question 2

How do you create the Sales User and Support User profiles in this project?

- [x] **A. Clone the Standard User profile** ✅
- [ ] B. Create them from permission sets
- [ ] C. Import them from a CSV
- [ ] D. Clone the System Administrator profile

**Answer:** A

> [!TIP]
>
> **Why:** The steps clone Standard User to make Sales User, then clone again to make Support User.

### Question 3

Which picklist value is added to the Prospect Rating field?

- [x] **A. Not Known** ✅
- [ ] B. Unknown Hot
- [ ] C. Very Hot
- [ ] D. Not Rated

**Answer:** A

> [!TIP]
>
> **Why:** The project adds the value `Not Known` in the Account Rating Picklist Values section.

### Question 4

To make Prospect Rating editable only by the Sales User profile, what do you do in field-level security?

- [x] **A. Select Read-Only in the column header, then deselect it for Sales User** ✅
- [ ] B. Deselect Visible for Sales User
- [ ] C. Select Read-Only for Sales User only
- [ ] D. Delete the field from the page layout

**Answer:** A

> [!TIP]
>
> **Why:** Selecting the header makes the field read-only for all profiles. Deselecting Sales User then gives that profile edit access.

### Question 5

What is the API name of the checkbox field created on Account?

- [ ] A. Has_Support_Plan__c
- [x] **B. Has_Support_Plan** ✅
- [ ] C. Support_Plan
- [ ] D. HasSupportPlan

**Answer:** B

> [!TIP]
>
> **Why:** The project enters the Field Name `Has_Support_Plan`. Salesforce adds the `__c` suffix automatically, but the Field Name you type is `Has_Support_Plan`, so `Has_Support_Plan__c` is not what you enter.

### Question 6

Which profiles should be able to edit the Has Support Plan and Support Plan Expiration Date fields?

- [x] **A. Sales User and Support User** ✅
- [ ] B. Sales User only
- [ ] C. Support User only
- [ ] D. All profiles

**Answer:** A

> [!TIP]
>
> **Why:** Read-Only is set for all profiles in the header, then deselected for both Sales User and Support User.

### Question 7

What is the purpose of the help text on Prospect Rating?

- [x] **A. To explain the likelihood of a sale in the next six months and what Cold, Warm and Hot mean** ✅
- [ ] B. To restrict who can edit the field
- [ ] C. To add a new picklist value
- [ ] D. To make the field required

**Answer:** A

> [!TIP]
>
> **Why:** Help text is guidance shown to users. It does not control access, values or whether the field is required.

### Question 8

Which data types are used for the two new Account fields?

- [x] **A. Checkbox and Date** ✅
- [ ] B. Text and Number
- [ ] C. Picklist and Lookup
- [ ] D. Formula and Roll-Up Summary

**Answer:** A

> [!TIP]
>
> **Why:** Has Support Plan is a checkbox with a default of unchecked, and Support Plan Expiration Date is a date field.

### Question 9

Which are default settings or steps used when creating Has Support Plan?

- [x] **A. Default value unchecked** ✅
- [x] **B. Add a description and help text** ✅
- [x] **C. Select Read-Only in the header, then deselect for Sales and Support User** ✅
- [ ] D. Make it a formula field

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The field is a checkbox, not a formula field. The other three options are steps from the project.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Work with Standard and Custom Fields](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/standard-custom-fields)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [↪️ Next **2️⃣ Create Picklists and Field Dependencies**](../02-create-picklists-and-field-dependencies/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
