# Create Validation Rules

> [!NOTE]
>
> Section 3 of 3 · Module [Formulas and Validations](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic) · original page: [Create Validation Rules](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic/validation_rules)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains validation rules in Salesforce. A validation rule checks the data a user enters in a record before it can be saved. It uses a formula that returns `TRUE` when the data is invalid, and it shows an error message to the user. This unit covers two use cases, the elements of a rule, how to build one in Object Manager, and five example formulas. The hands-on challenge asks you to build a rule named `Contact_must_be_in_Account_ZIP_Code`.

---
---

[↩️ Back to **Formulas and Validations**](../README.md) · [⬅️ Previous **2️⃣ Implement Roll-Up Summary Fields**](../02-implement-roll-up-summary-fields/README.md)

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

### 1. Introduction to validation rules

- Validation rules verify that data entered by users meets the standards you specify before the record can be saved.
- A rule contains a formula or expression that evaluates one or more fields and returns `TRUE` or `FALSE`.
- When the formula returns `TRUE`, the data contains an invalid value, so the error fires and the save is blocked. When it returns `FALSE`, the data is valid.
- A rule can include an error message that is displayed to the user when invalid values are entered.
- Use cases: make sure phone number fields have a specified format, or make sure discounts on certain products never exceed a defined percentage.
- Using these rules effectively contributes to quality data.

### 2. Elements of a validation rule

- Rule Name: for example `Account_Number_8_Characters`.
- Description: explains what the rule validates.
- Error Condition Formula: returns `TRUE` for invalid data.
- Error Message: the text shown to the user.
- Error Location: the field where the message appears, such as Account Number or Billing Country.
- You can create validation rules for objects, fields, campaign members, or case milestones.

### 3. Creating a validation rule

- From Setup, go to Object Manager and click Account.
- In the left sidebar, click Validation Rules, then click New.
- Enter the Rule Name `Account_Number_8_Characters`.
- Enter the Error Condition Formula `LEN( AccountNumber) <> 8`.
- Enter the Error Message `Account number must be 8 characters long.`
- Click Check Syntax to check the formula for errors, then click Save.

### 4. Example: Account Number is numeric

- The formula is `AND(NOT(ISBLANK(AccountNumber)), NOT(ISNUMBER(AccountNumber)))`.
- `AND` returns `TRUE` only if all its arguments are true. `ISBLANK` checks whether an expression has a value. `ISNUMBER` checks whether a value is a number. `NOT` reverses TRUE and FALSE.
- The rule fires when the account number is not blank and is not a number. The error location is Account Number.

### 5. Example: Date must be in the current year

- `YEAR` returns the four-digit year of a date. `TODAY` returns the current date. `<>` is the Not Equal operator.
- The rule compares the year of the date field with the year of today's date. If they are not equal, it returns `TRUE` and shows the error.
- The custom date field is My Date, and the error message is `Date must be in the current year.`

### 6. Example: Number range validation

- The rule checks whether the difference between Salary Max and Salary Min is greater than $20,000.
- The rule fires when the range exceeds $20,000. The error location is Salary Max.
- Error message: `Salary range must be within $20,000. Adjust the Salary Max or Salary Min values.`

### 7. Example: Website extension

- `AND` combines six `<>` comparisons on `RIGHT( Web_Site__c, 4)` against `.COM`, `.com`, `.ORG`, `.org`, `.NET` and `.net`.
- The rule returns `TRUE` and sends an error only if the last four characters differ from all six valid extensions.
- If the extension matches any one of them, the result is `FALSE` and there is no error.

### 8. Example: Valid billing country

- `OR` returns `TRUE` if one or more expressions are true. `LEN` returns the number of characters in a text string.
- The formula is `OR(LEN(BillingCountry) = 1, NOT(CONTAINS(<list of ISO 3166 two-letter codes>, BillingCountry)))`.
- The rule fires if the country is one character long or is not in the list of valid two-letter codes.
- Error message: `A valid two-letter country code is required.` The error location is Billing Country.

### 9. Challenge

- Rule Name: `Contact_must_be_in_Account_ZIP_Code`.
- Use `AND` so the rule is true only if both conditions are true.
- Condition 1: the contact is associated with an account, meaning the account ID is not blank.
- Condition 2: `MailingPostalCode` is different from `Account.ShippingPostalCode`, using the `<>` operator.
- Enter an error message for the rule.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Validation rule | A rule that verifies the data users enter meets your standards before the record can be saved. |
| Error condition formula | The formula that returns `TRUE` when the data is invalid and so triggers the error. |
| Error location | Where the error message appears, either at the top of the page or next to a chosen field. |
| Check Syntax | A button that checks a formula for errors before you save. |
| `AND` | Returns `TRUE` if all values are true. |
| `OR` | Returns `TRUE` if one or more expressions are true. |
| `NOT` | Reverses a Boolean value. |
| `ISBLANK` | Determines whether an expression has a value. |
| `ISNUMBER` | Determines whether a value is a number. |
| `LEN` | Returns the number of characters in a text string. |
| `YEAR` | Returns the four-digit year of a date. |
| `TODAY` | Returns the current date. |
| `<>` | The Not Equal operator. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Account number must be 8 characters

```apex
LEN( AccountNumber) <> 8
```

### Account Number is numeric

```apex
AND(
  NOT(ISBLANK(AccountNumber)),
  NOT(ISNUMBER(AccountNumber))
)
```

### Website extension

```apex
AND(
  RIGHT( Web_Site__c, 4) <> ".COM",
  RIGHT( Web_Site__c, 4) <> ".com",
  RIGHT( Web_Site__c, 4) <> ".ORG",
  RIGHT( Web_Site__c, 4) <> ".org",
  RIGHT( Web_Site__c, 4) <> ".NET",
  RIGHT( Web_Site__c, 4) <> ".net"
)
```

### Challenge pattern (one possible solution)

```apex
AND(
  NOT(ISBLANK(AccountId)),
  MailingPostalCode <> Account.ShippingPostalCode
)
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain that `TRUE` means invalid data and blocks the save.
- [ ] I can give two use cases for validation rules.
- [ ] I can list the elements of a rule: name, description, formula, error message and error location.
- [ ] I can create a rule through Setup, Object Manager, Account, Validation Rules, New.
- [ ] I can explain `AND`, `OR`, `NOT`, `ISBLANK`, `ISNUMBER`, `LEN`, `YEAR`, `TODAY` and `<>`.
- [ ] I can write the logic for the `Contact_must_be_in_Account_ZIP_Code` challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does a validation rule formula return when the user's data is invalid?

- [ ] A. `FALSE`
- [x] **B. `TRUE`** ✅
- [ ] C. A null value
- [ ] D. A number

**Answer:** B

> [!TIP]
>
> **Why:** A formula that returns `TRUE` means the data contains an invalid value, so the error message is shown and the record is not saved. `FALSE` means the data is valid.

### Question 2

Which are valid use cases for validation rules?

- [x] **A. Make sure phone number fields have a specified format** ✅
- [x] **B. Make sure discounts on products never exceed a defined percentage** ✅
- [ ] C. Automatically send an email when a record is created
- [ ] D. Create a new related record

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit gives phone format and a discount cap as use cases. Sending emails and creating records are done by automation, not validation rules.

### Question 3

Which formula validates that an account number is exactly 8 characters long?

- [x] **A. `LEN( AccountNumber) <> 8`** ✅
- [ ] B. `LEN( AccountNumber) = 8`
- [ ] C. `ISNUMBER(AccountNumber)`
- [ ] D. `RIGHT(AccountNumber, 8)`

**Answer:** A

> [!TIP]
>
> **Why:** The rule must return `TRUE` for invalid data, so it fires when the length is not equal to 8.

### Question 4

Which steps are part of creating a validation rule on Account?

- [x] **A. From Setup, go to Object Manager and click Account** ✅
- [x] **B. Click Validation Rules in the left sidebar and click New** ✅
- [x] **C. Click Check Syntax to test the formula** ✅
- [ ] D. Deploy the rule using a change set before saving

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You open the Account object in Object Manager, go to Validation Rules, click New, optionally check the syntax, then save. No change set is needed.

### Question 5

In the Account Number is numeric example, when does the rule return `TRUE`?

- [ ] A. When the account number is blank
- [x] **B. When the account number is not blank and is not a number** ✅
- [ ] C. When the account number is a number
- [ ] D. When the account number has 8 characters

**Answer:** B

> [!TIP]
>
> **Why:** `AND(NOT(ISBLANK(AccountNumber)), NOT(ISNUMBER(AccountNumber)))` is true only when a value exists and it is not numeric. A blank value is allowed.

### Question 6

In the Website Extension rule, why is `AND` used with six `<>` comparisons?

- [x] **A. The error should fire only if the extension differs from all six valid ones** ✅
- [ ] B. The error should fire if the extension differs from any one of them
- [ ] C. To count the characters
- [ ] D. To convert the text to upper case

**Answer:** A

> [!TIP]
>
> **Why:** `AND` is true only when all six comparisons are true, meaning the extension matches none of the valid values. If it matches any one, the result is `FALSE` and there is no error.

### Question 7

Which function returns `TRUE` if at least one expression is true, as in the Valid Billing Country rule?

- [ ] A. `AND`
- [x] **B. `OR`** ✅
- [ ] C. `NOT`
- [ ] D. `ISBLANK`

**Answer:** B

> [!TIP]
>
> **Why:** `OR` returns `TRUE` if one or more expressions are true. The Billing Country rule fires if the length is 1 or the code is not in the valid list.

### Question 8

Which function returns the four-digit year of a date?

- [ ] A. `TODAY`
- [x] **B. `YEAR`** ✅
- [ ] C. `LEN`
- [ ] D. `RIGHT`

**Answer:** B

> [!TIP]
>
> **Why:** `YEAR` returns the four-digit year. `TODAY` returns the current date, and the rule compares the two years using `<>`.

### Question 9

For the challenge rule `Contact_must_be_in_Account_ZIP_Code`, which logic is correct?

- [x] **A. `AND(NOT(ISBLANK(AccountId)), MailingPostalCode <> Account.ShippingPostalCode)`** ✅
- [ ] B. `OR(ISBLANK(AccountId), MailingPostalCode = Account.ShippingPostalCode)`
- [ ] C. `MailingPostalCode = Account.ShippingPostalCode`
- [ ] D. `LEN(MailingPostalCode) <> 5`

**Answer:** A

> [!TIP]
>
> **Why:** The rule must be true only when the contact has an account and the mailing ZIP differs from the account shipping ZIP. That requires `AND` and the `<>` operator.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Validation Rules](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic/validation_rules)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Formulas and Validations**](../README.md) · [⬅️ Previous **2️⃣ Implement Roll-Up Summary Fields**](../02-implement-roll-up-summary-fields/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
