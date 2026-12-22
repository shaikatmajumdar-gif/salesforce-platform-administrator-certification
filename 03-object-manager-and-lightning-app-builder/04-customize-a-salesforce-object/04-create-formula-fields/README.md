# Create Formula Fields

> [!NOTE]
>
> Section 4 of 8 · Project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · original page: [Create Formula Fields](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-formula-fields)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> In this unit, you act on a request from VP of Sales Allison Wheeler by creating custom formula fields on the Opportunity object. A formula field calculates its value from other fields. It can return a number, currency, text, date or checkbox value. You build three things. The first is a `Commission` currency field that pays 10 percent of `Amount`, but only when the opportunity is Closed Won. The second is a `Region/Zone` text field that pulls the Region and Zone values from the related account. The third is a `Discount Percentage` percent field plus an `Amount After Discount` currency formula that uses it. You work in Setup > Object Manager > Opportunity > Fields & Relationships.

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **3️⃣ Create Lookup Filters**](../03-create-lookup-filters/README.md) · [↪️ Next **5️⃣ Create Record Types**](../05-create-record-types/README.md)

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

### 1. Formula field basics

- A custom formula field defines a calculation that references other fields. It displays a numeric, text, date or checkbox value that fits a business need.
- You create one in Setup: Object Manager > the object > Fields & Relationships > New > Data Type Formula > Next.
- You choose the Formula Return Type (for example Currency or Text) on the first screen, before you write the formula.
- The formula editor has a Simple Formula tab and an Advanced Formula tab. It also has an Insert Field picklist, an Insert Operator picklist, a Functions list, and a Check Syntax button.
- Always click Check Syntax before you continue, to catch errors.
- Each field has a Description and Help Text. You also set field-level security (the Visible column) and then Save.

### 2. Commission field (Currency)

- Create the field on Opportunity with Field Label `Commission` and Field Name `Commission`. Set the return type to Currency.
- The first version of the formula is `Amount * 0.1`. You build it by choosing Amount from Insert Merge Field, choosing the Multiply operator, and typing 0.1.
- Description: Calculates sales rep commission of 10 percent when opportunity is won. Help Text: Sales rep commission when opportunity is won.
- Field-level security: clear all the Visible checkboxes (select and deselect the Visible header), then select only Sales User and System Administrator. Click Next and Save.
- Then edit the field and wrap the formula in an IF so commission is only calculated for won deals.
- The final formula is `IF( ISPICKVAL( StageName , "Closed Won") , Amount * 0.1, 0)`.
- `ISPICKVAL` is needed because Stage is a picklist field. A picklist field cannot be compared with `=` directly.
- If the stage is Closed Won, the formula returns Amount times 0.1. Otherwise it returns 0.

### 3. Region/Zone field (Text)

- Create a formula field on Opportunity with Field Label `Region/Zone` and Field Name `Region_Zone`. Set the return type to Text.
- The formula uses the Advanced Formula tab: `TEXT( Account.Region__c ) & "/" & TEXT( Account.Zone__c )`.
- `TEXT()` converts the picklist values Region and Zone into text. These are custom fields on Account, reached through the Account relationship with Insert Field > Account>.
- The `&` operator (Concatenate) joins the text pieces. The `"/"` literal goes between the two values.
- Description: Displays the Region and Zone values from the account record. Help Text: Account region and zone.
- Click Next, Next and Save. The field is visible to everyone because you keep the default field-level security.

### 4. Discount Percentage and Amount After Discount

- First create a custom Percent field on Opportunity called `Discount Percentage`, with Length 3. Make it visible only to Sales User and System Administrator, then click Next and Save.
- Next create a formula field with Field Label `Amount After Discount` and Field Name `Amount_After_Discount`. Set the return type to Currency.
- Use the Simple Formula tab: `Amount * ( 1 - Discount_Percentage__c )`.
- You build it with Insert Field (Amount), Multiply, Open Parenthesis, 1, Subtract, Insert Field (Discount Percentage), and Close Parenthesis.
- Description: Calculates the opportunity amount after any discount has been applied. Help Text: Opportunity amount after discount has been applied.
- Click Next, Next and Save. The next step in the project after this one is creating record types.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Formula field | A read-only custom field whose value is calculated from a formula that references other fields. |
| Formula Return Type | The data type the formula result is returned as, such as Currency, Text, Date or Checkbox. |
| ISPICKVAL | A function that checks whether a picklist field's value equals a given text literal. Example: `ISPICKVAL( StageName , "Closed Won")`. |
| IF | A function that takes a logical test, a value if true and a value if false, and returns one of the two values. |
| TEXT | A function that converts a value, such as a picklist, number or date, into text. |
| Concatenate (&) | An operator that joins text values together. |
| Check Syntax | A button in the formula editor that validates the formula and reports errors. |
| Percent field | A custom field type that stores a percentage, such as `Discount Percentage`. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Initial commission formula

```apex
Amount * 0.1
```

### Commission only for Closed Won opportunities

```apex
IF( ISPICKVAL( StageName , "Closed Won") , Amount * 0.1, 0)
```

### Region/Zone text formula

```apex
TEXT( Account.Region__c ) & "/" & TEXT( Account.Zone__c )
```

### Amount After Discount formula

```apex
Amount * ( 1 - Discount_Percentage__c )
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can open the formula field wizard from Object Manager > Opportunity > Fields & Relationships > New.
- [ ] I know to pick the return type before writing the formula.
- [ ] I can write `Amount * 0.1` and then wrap it in `IF( ISPICKVAL( StageName , "Closed Won") , Amount * 0.1, 0)`.
- [ ] I know why `ISPICKVAL` is used with Stage.
- [ ] I can build `TEXT( Account.Region__c ) & "/" & TEXT( Account.Zone__c )`.
- [ ] I can create the `Discount Percentage` percent field with Length 3.
- [ ] I can write `Amount * ( 1 - Discount_Percentage__c )`.
- [ ] I remember to click Check Syntax and to set field-level security to Sales User and System Administrator where required.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What formula return type should the Commission field use?

- [ ] A. Text
- [x] **B. Currency** ✅
- [ ] C. Percent
- [ ] D. Checkbox

**Answer:** B

> [!TIP]
>
> **Why:** Commission is a money amount calculated from `Amount`, so Currency is the right return type. Text would not hold a numeric money value.

### Question 2

Which formula calculates commission only when the opportunity is Closed Won?

- [ ] A. `Amount * 0.1`
- [ ] B. `IF( StageName = "Closed Won", Amount * 0.1, 0)`
- [x] **C. `IF( ISPICKVAL( StageName , "Closed Won") , Amount * 0.1, 0)`** ✅
- [ ] D. `ISPICKVAL( Amount , "Closed Won")`

**Answer:** C

> [!TIP]
>
> **Why:** Stage is a picklist, so `ISPICKVAL` is needed inside an `IF`. Option A applies to all stages. Option B compares a picklist with `=`, which is not valid. Option D tests the wrong field.

### Question 3

Why is ISPICKVAL used in the commission formula?

- [x] **A. Stage is a picklist field** ✅
- [ ] B. Amount is a text field
- [ ] C. It converts numbers to text
- [ ] D. It concatenates strings

**Answer:** A

> [!TIP]
>
> **Why:** A picklist value cannot be compared directly with a text literal, so `ISPICKVAL` is used to test it.

### Question 4

Which operator joins the Region and Zone text values in the Region/Zone formula?

- [ ] A. `*`
- [x] **B. `&`** ✅
- [ ] C. `-`
- [ ] D. `/`

**Answer:** B

> [!TIP]
>
> **Why:** `&` is the Concatenate operator. The `"/"` is just a text literal placed between the two values.

### Question 5

What is the Field Name for the field labeled Region/Zone?

- [ ] A. Region/Zone
- [ ] B. RegionZone
- [x] **C. Region_Zone** ✅
- [ ] D. Region-Zone

**Answer:** C

> [!TIP]
>
> **Why:** Field names cannot contain a slash, so the project uses `Region_Zone`.

### Question 6

Which function converts the Account Region and Zone picklist values into text in the formula?

- [x] **A. `TEXT`** ✅
- [ ] B. `ISPICKVAL`
- [ ] C. `IF`
- [ ] D. `VALUE`

**Answer:** A

> [!TIP]
>
> **Why:** `TEXT( Account.Region__c )` converts the picklist value to text so it can be concatenated.

### Question 7

Which formula correctly calculates Amount After Discount?

- [ ] A. `Amount * Discount_Percentage__c`
- [ ] B. `Amount + ( 1 - Discount_Percentage__c )`
- [x] **C. `Amount * ( 1 - Discount_Percentage__c )`** ✅
- [ ] D. `Amount - 1`

**Answer:** C

> [!TIP]
>
> **Why:** Multiplying `Amount` by one minus the discount percentage leaves the remaining portion of the amount. Option A returns only the discount.

### Question 8

Which are true about the Discount Percentage field created in this unit?

- [x] **A. It is a Percent data type** ✅
- [x] **B. It has Length 3** ✅
- [ ] C. It is a formula field
- [x] **D. It is made visible to Sales User and System Administrator** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** It is a custom Percent field with Length 3, visible to Sales User and System Administrator. It is not a formula field. The `Amount After Discount` formula references it.

### Question 9

Which profiles are given visibility to the Commission field?

- [ ] A. Every profile
- [x] **B. Sales User and System Administrator** ✅
- [ ] C. Only Standard User
- [ ] D. Only System Administrator

**Answer:** B

> [!TIP]
>
> **Why:** You clear all the Visible checkboxes and then select Sales User and System Administrator, so commission is visible only to those profiles.

### Question 10

What should you do after writing a formula to make sure it has no errors?

- [x] **A. Click Check Syntax** ✅
- [ ] B. Click Insert Operator
- [ ] C. Delete the Description
- [ ] D. Change the return type

**Answer:** A

> [!TIP]
>
> **Why:** Check Syntax validates the formula and reports any errors before you save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | A |
| 7 | C |
| 8 | A, B, D |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Formula Fields](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-formula-fields)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **3️⃣ Create Lookup Filters**](../03-create-lookup-filters/README.md) · [↪️ Next **5️⃣ Create Record Types**](../05-create-record-types/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
