# Formulas and Validations

> [!NOTE]
>
> Study guide for the Trailhead module [Formulas and Validations](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic) · 3 sections · 28 quiz questions · ~1 hr · +1,500 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **6️⃣ Lightning App Builder**](../06-lightning-app-builder/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Use Formula Fields](01-use-formula-fields/README.md) · 10 questions
   - This unit introduces formula fields in Salesforce. A formula field is a read-only custom field whose value is calculated automatically from other fields, operators and functions. You use them to divide numbers into a percentage, turn text into a clickable hyperlink, or calculate the days between two dates. The unit shows how to find and use the formula editor, walks through two hands-on examples (a cross-object formula and a Days to Close number formula), and covers common syntax errors and how to debug them. It ends with extra examples and a challenge: create a `Days_Remaining` Number formula field on Contract.
2. [2️⃣ Implement Roll-Up Summary Fields](02-implement-roll-up-summary-fields/README.md) · 9 questions
   - This unit introduces roll-up summary fields. These fields calculate values from a set of related detail records and display the result on the master record. They work only across a master-detail relationship. The unit covers what they are, the four roll-up types (COUNT, SUM, MIN, MAX), the steps to create one on Account, some further examples, and the hands-on challenge, which creates a `Potential_Value` field on Account. The unit's learning objectives also include applying field-level security to the field. In the field-creation wizard, that is the step you reach when you click Next after choosing the field options.
3. [3️⃣ Create Validation Rules](03-create-validation-rules/README.md) · 9 questions
   - This unit explains validation rules in Salesforce. A validation rule checks the data a user enters in a record before it can be saved. It uses a formula that returns `TRUE` when the data is invalid, and it shows an error message to the user. This unit covers two use cases, the elements of a rule, how to build one in Object Manager, and five example formulas. The hands-on challenge asks you to build a rule named `Contact_must_be_in_Account_ZIP_Code`.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Use Formula Fields

- [ ] I can navigate to the formula editor from Object Manager.
- [ ] I know why the Advanced editor is recommended.
- [ ] I can name the editor tools: Insert Field, Insert Operator, Functions and Check Syntax.
- [ ] I can explain what a return type is and how to pick one.
- [ ] I can build the Days to Close formula with `TODAY()`.
- [ ] I can explain a cross-object formula.
- [ ] I can list the six common syntax errors and their causes.
- [ ] I know what `HYPERLINK()`, `ROUND()` and checkbox formulas do.
- [ ] I know the challenge: a Contract `Days_Remaining` Number formula using end date minus today.

### Implement Roll-Up Summary Fields

- [ ] I can explain how roll-up summary fields differ from formula fields.
- [ ] I know the field is defined on the master object and needs a master-detail relationship.
- [ ] I can name the four roll-up types and say which field types each supports.
- [ ] I can list the steps to create a roll-up summary field on Account.
- [ ] I know the fix when Amount is missing from Field to Aggregate.
- [ ] I can describe the example roll-ups (earliest created date, total price, minimum list price).
- [ ] I know the challenge: Potential Value, API name Potential_Value, total expected revenue of the account's opportunities.
- [ ] I remember that field-level security is applied during field creation.

### Create Validation Rules

- [ ] I can explain that `TRUE` means invalid data and blocks the save.
- [ ] I can give two use cases for validation rules.
- [ ] I can list the elements of a rule: name, description, formula, error message and error location.
- [ ] I can create a rule through Setup, Object Manager, Account, Validation Rules, New.
- [ ] I can explain `AND`, `OR`, `NOT`, `ISBLANK`, `ISNUMBER`, `LEN`, `YEAR`, `TODAY` and `<>`.
- [ ] I can write the logic for the `Contact_must_be_in_Account_ZIP_Code` challenge.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Formulas and Validations](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **6️⃣ Lightning App Builder**](../06-lightning-app-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
