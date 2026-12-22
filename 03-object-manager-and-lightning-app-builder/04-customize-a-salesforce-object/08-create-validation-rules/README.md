# Create Validation Rules

> [!NOTE]
>
> Section 8 of 8 · Project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · original page: [Create Validation Rules](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-validation-rules-1)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you create two validation rules to meet requests from Noah Larkin and Allison Wheeler. Validation rules let you specify your own criteria that prevent users from saving invalid data in one or more fields. The first rule is on Account. It requires a Support Plan Expiration Date when Has Support Plan is selected. The second rule is on Opportunity. It requires a Close Reason when the Stage is Closed Lost. An important point is that validation rules apply to both future and current data. An admin may need to populate data on existing records so that future integrations aren't blocked.

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **7️⃣ Enable Account Field History Tracking**](../07-enable-account-field-history-tracking/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Purpose of validation rules

- Validation rules let you specify your own criteria that prevent users from saving invalid data in one or more fields.
- Noah Larkin wants all users to enter the support plan expiration date when the Has Support Plan checkbox is selected on an account.
- Allison Wheeler wants sales reps to enter a Close Reason whenever an opportunity is lost.
- Validation rules apply to both future data and current data. The admin may need to populate required data on existing records so future integrations aren't blocked.

### 2. Account validation rule steps

- From Setup, click Object Manager, select Account, select Validation Rules, then click New.
- Rule Name: `Support_plan_expiration_date_required`. Ensure Active is selected.
- Description: Support plan expiration date is required when account is marked as having support plan.
- Error Condition Formula: `Has_Support_Plan__c = True && ISBLANK(Support_Plan_Expiration_Date__c)`. The rule fires (shows the error) when the formula evaluates to true.
- Click Check Syntax to ensure there are no errors.
- Error Message: You must enter an expiration date when an account has a support plan.
- Error Location: Field, with Support Plan Expiration Date as the Field. Then click Save.

### 3. Opportunity validation rule steps

- From Setup, click Object Manager, select Opportunity, select Validation Rules, then click New.
- Rule Name: `Close_reason_required_when_lost`. Ensure Active is selected.
- Description: A close reason is required when opportunity is closed lost.
- Error Condition Formula: `ISPICKVAL( StageName ,"Closed Lost") && ISBLANK(Close_Reason__c)`.
- `ISPICKVAL` is used because `StageName` is a picklist field. You can't compare a picklist to text with `=`.
- Click Check Syntax. Error Message: You must enter a close reason when opportunity is closed lost.
- Error Location: Field, with Close Reason as the Field. Then click Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Validation rule | A rule with an error condition formula that prevents users from saving a record when the data is invalid. |
| Error Condition Formula | The formula that returns true when the data is invalid, which triggers the error message. |
| Error Location | Where the error message appears: at the top of the page or next to a specific field. |
| ISBLANK | A formula function that returns true if a field has no value. |
| ISPICKVAL | A formula function that checks whether a picklist field's value equals a given text value. |
| Check Syntax | A button that tests the formula for errors before you save. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Account rule formula

```apex
Has_Support_Plan__c = True && ISBLANK(Support_Plan_Expiration_Date__c)
```

### Opportunity rule formula

```apex
ISPICKVAL( StageName ,"Closed Lost") && ISBLANK(Close_Reason__c)
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what a validation rule does.
- [ ] Know that validation rules affect existing and future data.
- [ ] Recall the account rule name and formula.
- [ ] Recall the opportunity rule name and formula.
- [ ] Explain why `ISPICKVAL` is used for `StageName`.
- [ ] Know the Error Location is Field for both rules.
- [ ] Use Check Syntax before saving.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the purpose of a validation rule?

- [x] **A. To prevent users from saving invalid data based on criteria you specify** ✅
- [ ] B. To automatically populate field values
- [ ] C. To control which fields appear on a page layout
- [ ] D. To track changes to field values over time

**Answer:** A

> [!TIP]
>
> **Why:** Validation rules specify criteria that prevent users from saving invalid data in one or more fields. The other options describe defaults, page layouts and field history tracking.

### Question 2

Which formula enforces an expiration date when Has Support Plan is selected on an account?

- [x] **A. `Has_Support_Plan__c = True && ISBLANK(Support_Plan_Expiration_Date__c)`** ✅
- [ ] B. `Has_Support_Plan__c = False && ISBLANK(Support_Plan_Expiration_Date__c)`
- [ ] C. `Has_Support_Plan__c = True && NOT(ISBLANK(Support_Plan_Expiration_Date__c))`
- [ ] D. `ISBLANK(Has_Support_Plan__c)`

**Answer:** A

> [!TIP]
>
> **Why:** The formula must return true when the data is invalid: the checkbox is selected and the date is blank. The other options test the wrong conditions.

### Question 3

Why does the opportunity rule use ISPICKVAL?

- [x] **A. StageName is a picklist field** ✅
- [ ] B. StageName is a checkbox
- [ ] C. Close_Reason__c is a formula field
- [ ] D. ISPICKVAL is required for all text comparisons

**Answer:** A

> [!TIP]
>
> **Why:** Picklist values must be compared using ISPICKVAL, not with =.

### Question 4

What is the effect of validation rules on existing records?

- [ ] A. They apply only to new records
- [x] **B. They apply to current and future data, so the admin may need to fix existing records** ✅
- [ ] C. They never affect integrations
- [ ] D. They delete invalid records

**Answer:** B

> [!TIP]
>
> **Why:** Validation rules apply to both future and current data. Existing records may need data populated so that integrations aren't blocked.

### Question 5

Which Error Location setting is used in both rules in this project?

- [ ] A. Top of Page
- [x] **B. Field** ✅
- [ ] C. Page footer
- [ ] D. Related list

**Answer:** B

> [!TIP]
>
> **Why:** Both rules use Field as the Error Location, with Support Plan Expiration Date and Close Reason as the respective fields.

### Question 6

Where do you navigate to create the account validation rule?

- [x] **A. Setup > Object Manager > Account > Validation Rules > New** ✅
- [ ] B. Setup > Process Automation > Flows
- [ ] C. Setup > Object Manager > Opportunity > Fields
- [ ] D. Setup > Users > Profiles

**Answer:** A

> [!TIP]
>
> **Why:** From Setup, open Object Manager, select Account, choose Validation Rules, and click New.

### Question 7

When does the opportunity rule display its error?

- [x] **A. When Stage is Closed Lost and Close Reason is blank** ✅
- [ ] B. When Stage is Closed Won and Close Reason is blank
- [ ] C. When Close Reason is filled in
- [ ] D. Whenever an opportunity is saved

**Answer:** A

> [!TIP]
>
> **Why:** The formula is true only when StageName is Closed Lost and Close_Reason__c is blank.

### Question 8

What should you do before saving a validation rule to confirm the formula is valid?

- [x] **A. Click Check Syntax** ✅
- [ ] B. Click Deactivate
- [ ] C. Delete the description
- [ ] D. Run a report

**Answer:** A

> [!TIP]
>
> **Why:** Check Syntax verifies the formula has no errors before saving.

### Question 9

Which are the rule names used in this project?

- [x] **A. `Support_plan_expiration_date_required`** ✅
- [x] **B. `Close_reason_required_when_lost`** ✅
- [ ] C. `Has_support_plan_rule`
- [ ] D. `Stage_closed_lost_check`

**Answer:** A, B

> [!TIP]
>
> **Why:** The account rule is Support_plan_expiration_date_required and the opportunity rule is Close_reason_required_when_lost. The others are invented.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A, B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Validation Rules](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-validation-rules-1)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **7️⃣ Enable Account Field History Tracking**](../07-enable-account-field-history-tracking/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
