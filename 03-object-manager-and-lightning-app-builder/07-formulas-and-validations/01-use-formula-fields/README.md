# Use Formula Fields

> [!NOTE]
>
> Section 1 of 3 · Module [Formulas and Validations](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic) · original page: [Use Formula Fields](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic/formula_fields)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces formula fields in Salesforce. A formula field is a read-only custom field whose value is calculated automatically from other fields, operators and functions. You use them to divide numbers into a percentage, turn text into a clickable hyperlink, or calculate the days between two dates. The unit shows how to find and use the formula editor, walks through two hands-on examples (a cross-object formula and a Days to Close number formula), and covers common syntax errors and how to debug them. It ends with extra examples and a challenge: create a `Days_Remaining` Number formula field on Contract.

---
---

[↩️ Back to **Formulas and Validations**](../README.md) · [↪️ Next **2️⃣ Implement Roll-Up Summary Fields**](../02-implement-roll-up-summary-fields/README.md)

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

### 1. Why formula fields are useful

- Formula fields let users understand data at a glance without doing calculations in their heads.
- Typical uses: divide two numeric fields to make a percentage, make a field a clickable hyperlink, or calculate the number of days between two dates.
- A formula field can be added to page layouts, reports and list views, for example the days left until an Opportunity close date.
- When learning, start with simple formulas and build up to more complex ones.

### 2. Finding the formula editor

- You can create custom formula fields on any standard or custom object.
- Path: Setup > Object Manager > choose the object > Fields & Relationships > New > select Formula > Next.
- Enter a Field Label (Field Name fills in automatically) and choose the return type, the type of data the formula returns. For example, choose Currency for a commission calculation.
- Click Next to reach the formula editor.

### 3. Using the formula editor

- The editor has two flavors, Simple and Advanced. Salesforce recommends Advanced, which gives you more tools. It does not mean more complicated.
- Insert Field opens a menu of fields to use and generates the correct syntax for you.
- Insert Operator gives a dropdown of mathematical and logical operators.
- The Functions menu lists preimplemented operations. Some need no parameters, such as `TODAY()`, which returns the current date. Others need parameters, such as `LEN(text)`. `LEN("Hello")` returns 5.
- Whitespace does not matter, so you can add spaces and line breaks freely.
- Some aspects are case sensitive, so watch capitalization of field and object names.
- The standard order of operations applies to numbers.
- Check Syntax tests the formula before you save and reports specific problems.

### 4. Example 1: cross-object formula

- A cross-object formula shows a field from a related record. Example: show the Account Number on the Contact detail page.
- On Contact, create a formula field labeled Account Number with a Text return type.
- In the Advanced editor, use Insert Field and select Contact > Account > Account Number, then Insert, Check Syntax and Next.
- Accept the field-level security settings, click Next, then Save. The field then appears on the Contact detail page.

### 5. Example 2: Days to Close

- Create a formula field `Days to Close` on Opportunity with a Number return type.
- Formula: Opportunity Close Date minus `TODAY()`, that is `CloseDate - TODAY()`. Subtract one date from the other to get the difference in days.
- Insert Close Date with Insert Field, choose the - Subtract operator, then insert `TODAY()` from the Functions menu with Insert Selected Function.
- To show it in a report, create a new report with the Opportunities report type and type Days to Close in the Add column field. The column is added automatically.

### 6. Debugging formulas

- Check Syntax reports what error was found and where.
- Missing parentheses: opening and closing counts do not match. A forgotten comma between function parameters can also trigger this, even though the error looks unrelated. Splitting the formula across lines helps.
- Incorrect parameter type: a function got, for example, a number when it expects text.
- Incorrect number of parameters for function: too many or too few parameters.
- Formula result is incompatible with formula return type: the formula returns a different data type than the one selected, for example a Number field whose formula returns `TODAY()`, a date.
- Field does not exist: check spelling and capitalization, or re-insert the field from Insert Field. It also appears if you forget quotation marks around a text literal or hyperlink.
- Unknown function: the function is misspelled or not supported by Salesforce.

### 7. Further examples and the challenge

- `HYPERLINK()` creates a clickable link to an external website on a page layout.
- A discount example applies 12% to the opportunity amount and uses `ROUND()` to round to two decimal places.
- A checkbox formula can flag a big opportunity: account employees greater than 1,000 AND amount greater than 10,000. If both are true the box is checked, otherwise it is blank.
- The formulas documentation has many more examples, but many use advanced concepts not covered here.
- Challenge: on Contract, create a Formula field with label Days Remaining, name `Days_Remaining`, return type Number. It calculates the days between the contract end date and today, which is `EndDate - TODAY()`.
- Use a brand-new Trailhead Playground for the hands-on challenge to avoid problems.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Formula field | A custom field whose value is calculated automatically from other fields, operators and functions. |
| Return type | The data type a formula returns, such as Text, Number, Currency, Date or Checkbox. It is chosen when the field is created. |
| Cross-object formula | A formula that shows a field from a related object, such as an Account field on a Contact. |
| Function | A preimplemented operation, such as `TODAY()`, `LEN()`, `ROUND()` or `HYPERLINK()`. It may take parameters. |
| Parameter | An extra piece of information a function needs, such as the text passed to `LEN(text)`. |
| Check Syntax | An editor button that validates a formula and reports errors and their locations before you save. |
| Advanced formula editor | The recommended editor, offering more tools than Simple, including field, operator and function insertion. |
| `TODAY()` | A function that returns the current date. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Days to Close formula

```
CloseDate - TODAY()
```

### Days Remaining on Contract (challenge)

```
EndDate - TODAY()
```

### LEN function

```
LEN("Hello")
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can navigate to the formula editor from Object Manager.
- [ ] I know why the Advanced editor is recommended.
- [ ] I can name the editor tools: Insert Field, Insert Operator, Functions and Check Syntax.
- [ ] I can explain what a return type is and how to pick one.
- [ ] I can build the Days to Close formula with `TODAY()`.
- [ ] I can explain a cross-object formula.
- [ ] I can list the six common syntax errors and their causes.
- [ ] I know what `HYPERLINK()`, `ROUND()` and checkbox formulas do.
- [ ] I know the challenge: a Contract `Days_Remaining` Number formula using end date minus today.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which are good reasons to use formula fields?

- [x] **A. Divide two numeric fields to show a percentage** ✅
- [x] **B. Calculate the number of days between two dates** ✅
- [x] **C. Make a field a clickable hyperlink** ✅
- [ ] D. Let users manually type values into a calculated field

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Formula fields calculate or display values automatically: percentages, date differences and hyperlinks. They are calculated, not manually entered, so the last option is wrong.

### Question 2

Which editor type does Salesforce recommend, and why?

- [ ] A. Simple, because it is less complicated
- [x] **B. Advanced, because it offers more tools** ✅
- [ ] C. Neither; formulas are typed in Apex
- [ ] D. Simple, because it checks syntax automatically

**Answer:** B

> [!TIP]
>
> **Why:** Advanced is recommended. It does not mean more complicated, just more tools for creating powerful formulas.

### Question 3

What does `LEN("Hello")` return?

- [ ] A. Hello
- [ ] B. 4
- [x] **C. 5** ✅
- [ ] D. 6

**Answer:** C

> [!TIP]
>
> **Why:** `LEN(text)` returns the length of the text parameter. "Hello" has 5 characters.

### Question 4

You create a Number formula field with the formula `TODAY()`. What error do you get?

- [ ] A. Unknown function
- [ ] B. Missing parentheses
- [x] **C. Formula result is incompatible with formula return type** ✅
- [ ] D. Field does not exist

**Answer:** C

> [!TIP]
>
> **Why:** `TODAY()` returns a date, but the field expects a number, so the return type does not match.

### Question 5

Which formula calculates days until an Opportunity closes?

- [ ] A. `TODAY() + CloseDate`
- [x] **B. `CloseDate - TODAY()`** ✅
- [ ] C. `LEN(CloseDate)`
- [ ] D. `ROUND(CloseDate)`

**Answer:** B

> [!TIP]
>
> **Why:** Subtracting today's date from the close date gives the number of days remaining. The return type should be Number.

### Question 6

You get a missing parentheses error even though your parentheses match. What else should you check?

- [x] **A. The commas between function parameters** ✅
- [ ] B. The object's API version
- [ ] C. The page layout
- [ ] D. Field-level security

**Answer:** A

> [!TIP]
>
> **Why:** A forgotten comma between function parameters can trigger this misleading error.

### Question 7

Which are true about writing formulas in the editor?

- [x] **A. Extra whitespace and line breaks do not affect execution** ✅
- [x] **B. Capitalization of field and object names can matter** ✅
- [x] **C. The standard order of operations applies to numbers** ✅
- [ ] D. Check Syntax can only be used after saving

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Whitespace is ignored, some parts are case sensitive and normal order of operations applies. Check Syntax is used before saving.

### Question 8

You get a 'Field does not exist' error. Which is a possible cause?

- [x] **A. You forgot quotation marks around a text literal or hyperlink** ✅
- [ ] B. You used too many parameters
- [ ] C. You selected a Number return type
- [ ] D. You used `TODAY()`

**Answer:** A

> [!TIP]
>
> **Why:** Besides misspelled field names, a missing quotation mark around a text literal or hyperlink causes this error. Too many parameters gives a different error.

### Question 9

What is a cross-object formula, as in the Account Number on Contact example?

- [x] **A. A formula that displays a field from a related object** ✅
- [ ] B. A formula that deletes related records
- [ ] C. A formula that only works in reports
- [ ] D. A formula using two return types

**Answer:** A

> [!TIP]
>
> **Why:** The Account Number formula on Contact referenced Contact > Account > Account Number, so it showed a field from a related record.

### Question 10

The big opportunity checkbox formula checks employees > 1,000 AND amount > $10,000. When does the box appear checked?

- [ ] A. If either condition is true
- [x] **B. Only if both are true** ✅
- [ ] C. Only if employees > 1,000
- [ ] D. Always

**Answer:** B

> [!TIP]
>
> **Why:** The AND logic requires both statements to be true. Otherwise the box is blank.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C |
| 2 | B |
| 3 | C |
| 4 | C |
| 5 | B |
| 6 | A |
| 7 | A, B, C |
| 8 | A |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use Formula Fields](https://trailhead.salesforce.com/content/learn/modules/point_click_business_logic/formula_fields)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Formulas and Validations**](../README.md) · [↪️ Next **2️⃣ Implement Roll-Up Summary Fields**](../02-implement-roll-up-summary-fields/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
