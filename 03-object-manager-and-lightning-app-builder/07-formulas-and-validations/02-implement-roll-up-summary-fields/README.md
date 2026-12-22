# Implement Roll-Up Summary Fields

> [!NOTE]
>
> Section 2 of 3 · Module [Formulas and Validations](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic) · original page: [Implement Roll-Up Summary Fields](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic/roll_up_summary_fields)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces roll-up summary fields. These fields calculate values from a set of related detail records and display the result on the master record. They work only across a master-detail relationship. The unit covers what they are, the four roll-up types (COUNT, SUM, MIN, MAX), the steps to create one on Account, some further examples, and the hands-on challenge, which creates a `Potential_Value` field on Account. The unit's learning objectives also include applying field-level security to the field. In the field-creation wizard, that is the step you reach when you click Next after choosing the field options.

---
---

[↩️ Back to **Formulas and Validations**](../README.md) · [⬅️ Previous **1️⃣ Use Formula Fields**](../01-use-formula-fields/README.md) · [↪️ Next **3️⃣ Create Validation Rules**](../03-create-validation-rules/README.md)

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

### 1. What a roll-up summary field is

- Formula fields calculate values using fields within a single record. Roll-up summary fields calculate values from a set of related records, such as those in a related list.
- The value is displayed automatically on the master record and is based on the detail records.
- The detail records must be directly related to the master through a master-detail relationship.
- You can count the detail records, or calculate the sum, minimum or maximum of a field in the detail records.
- Example uses: a custom account field that totals all related pending opportunities, or a custom order field that sums unit prices of products whose description you specify.

### 2. Master-detail relationships and where the field lives

- A master-detail relationship closely links objects so that the master record controls specific behaviors of the detail and subdetail records.
- You define a roll-up summary field on the object on the master side of the relationship. For example, you can create one on Account to summarize related opportunities.

### 3. Roll-up types

- COUNT totals the number of related records.
- SUM totals the values in the Field to Aggregate. Only number, currency and percent fields are available.
- MIN displays the lowest value of the Field to Aggregate across all directly related records. Number, currency, percent, date and date/time fields are available.
- MAX displays the highest value of the Field to Aggregate across all directly related records. Number, currency, percent, date and date/time fields are available.
- The type of calculation determines which field types you can aggregate. Date and date/time fields are available only for MIN and MAX.

### 4. Creating the field (steps)

- From Setup, open Object Manager and click Account. Then click Fields & Relationships and click New.
- Choose the Roll-Up Summary field type and click Next.
- Enter the Field Label (for example, Sum of Opportunities) and click Next.
- Choose the Summarized Object, which is the detail object you want to summarize (for example, Opportunities).
- Choose the roll-up type (SUM) and the Field to Aggregate (Amount).
- If Amount does not appear in Field to Aggregate, disable Advanced Currency Management in Currency Setup.
- Click Next, Next, and Save. The Next screens include field-level security, which controls who can see the field.

### 5. Further examples

- Date opportunity first created: on Account, use MIN of the Created Date field on Opportunities to show the earliest date an opportunity was created for the account.
- Total price of all products on an opportunity: on Opportunity, summarize Total Price on the Opportunity Product object to get the grand total of products.
- Minimum list price on an opportunity: on Opportunity, use MIN of List Price on Opportunity Product to find the lowest-priced product.

### 6. Challenge

- Create a roll-up summary field on Account with Field Label `Potential Value` and Field Name `Potential_Value`.
- It should calculate the total expected revenue of all the opportunities related to the account. Use the Opportunities summarized object, the SUM type and the Expected Amount field (expected revenue), which is a currency field.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Roll-up summary field | A field on a master record that calculates COUNT, SUM, MIN or MAX over related detail records. |
| Master-detail relationship | A relationship in which the master record controls specific behaviors of the detail records. It is required for roll-up summary fields. |
| Summarized Object | The detail object whose records are rolled up. |
| Field to Aggregate | The detail-object field that SUM, MIN or MAX operates on. |
| COUNT | A roll-up type that totals the number of related records. |
| SUM | A roll-up type that totals values of a number, currency or percent field. |
| MIN / MAX | Roll-up types that give the lowest or highest value of a number, currency, percent, date or date/time field. |
| Formula field | A field that calculates a value using fields within a single record. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how roll-up summary fields differ from formula fields.
- [ ] I know the field is defined on the master object and needs a master-detail relationship.
- [ ] I can name the four roll-up types and say which field types each supports.
- [ ] I can list the steps to create a roll-up summary field on Account.
- [ ] I know the fix when Amount is missing from Field to Aggregate.
- [ ] I can describe the example roll-ups (earliest created date, total price, minimum list price).
- [ ] I know the challenge: Potential Value, API name Potential_Value, total expected revenue of the account's opportunities.
- [ ] I remember that field-level security is applied during field creation.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does a roll-up summary field differ from a formula field?

- [x] **A. It calculates values from a set of related records rather than from a single record** ✅
- [ ] B. It can only be created on detail objects
- [ ] C. It can only be created on custom objects
- [ ] D. It requires a lookup relationship

**Answer:** A

> [!TIP]
>
> **Why:** Formula fields use fields within one record. Roll-up summary fields calculate from a set of related detail records. They are defined on the master object and need a master-detail relationship, not a lookup.

### Question 2

On which object do you define a roll-up summary field?

- [ ] A. The detail object
- [x] **B. The master object** ✅
- [ ] C. Either object
- [ ] D. A junction object only

**Answer:** B

> [!TIP]
>
> **Why:** The field is defined on the master side of the master-detail relationship and summarizes the detail records.

### Question 3

What relationship must exist between the summarized object and the object holding the roll-up field?

- [ ] A. Lookup
- [x] **B. Master-detail** ✅
- [ ] C. Hierarchical
- [ ] D. External lookup

**Answer:** B

> [!TIP]
>
> **Why:** Detail records must be directly related to the master through a master-detail relationship.

### Question 4

Which roll-up types are available?

- [x] **A. COUNT** ✅
- [x] **B. SUM** ✅
- [ ] C. AVERAGE
- [x] **D. MIN** ✅
- [x] **E. MAX** ✅

**Answer:** A, B, D, E

> [!TIP]
>
> **Why:** The unit lists COUNT, SUM, MIN and MAX. AVERAGE is not a roll-up type.

### Question 5

Which field types can you aggregate with SUM?

- [x] **A. Number, currency and percent** ✅
- [ ] B. Date and date/time
- [ ] C. Text
- [ ] D. Number, currency, percent, date and date/time

**Answer:** A

> [!TIP]
>
> **Why:** SUM supports only number, currency and percent fields. Date and date/time are available only with MIN and MAX.

### Question 6

You want to show the earliest date an opportunity was created for each account. Which setup is correct?

- [ ] A. SUM of Created Date on Opportunities
- [ ] B. COUNT of Opportunities
- [x] **C. MIN of Created Date on Opportunities, defined on Account** ✅
- [ ] D. MAX of Created Date on Accounts, defined on Opportunity

**Answer:** C

> [!TIP]
>
> **Why:** MIN works on date fields and returns the lowest (earliest) value. The field is defined on the master, Account, and summarizes Opportunities. SUM cannot be used on dates.

### Question 7

When creating Sum of Opportunities on Account, Amount is missing from Field to Aggregate. What does the unit suggest?

- [ ] A. Change the field to a formula
- [x] **B. Disable Advanced Currency Management in Currency Setup** ✅
- [ ] C. Change the Account to a custom object
- [ ] D. Choose the COUNT type

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that if Amount isn't visible, you should disable Advanced Currency Management in your Currency Setup.

### Question 8

Which tool finds the product with the lowest price related to an opportunity?

- [x] **A. A roll-up on Opportunity using MIN of List Price on Opportunity Product** ✅
- [ ] B. A roll-up on Opportunity Product using MAX of Opportunity
- [ ] C. A roll-up on Account using SUM of List Price
- [ ] D. A formula on Opportunity Product

**Answer:** A

> [!TIP]
>
> **Why:** A MIN roll-up on the Opportunity (master) summarizing List Price on Opportunity Product (detail) gives the lowest price.

### Question 9

In the challenge, which roll-up configuration fits the Potential Value field?

- [x] **A. On Account, SUM of the Expected Amount field on Opportunities** ✅
- [ ] B. On Opportunity, SUM of Account Amount
- [ ] C. On Account, COUNT of Contacts
- [ ] D. On Account, MAX of Close Date

**Answer:** A

> [!TIP]
>
> **Why:** Potential Value totals the expected revenue of all related opportunities. That is a SUM roll-up on Account over Opportunities, aggregating Expected Amount.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A, B, D, E |
| 5 | A |
| 6 | C |
| 7 | B |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Implement Roll-Up Summary Fields](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic/roll_up_summary_fields)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Formulas and Validations**](../README.md) · [⬅️ Previous **1️⃣ Use Formula Fields**](../01-use-formula-fields/README.md) · [↪️ Next **3️⃣ Create Validation Rules**](../03-create-validation-rules/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
