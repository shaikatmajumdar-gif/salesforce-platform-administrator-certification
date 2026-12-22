# Learn About Flow Variables

> [!NOTE]
>
> Section 4 of 4 · Module [Flow Builder Basics](https://trailhead.salesforce.com/content/learn/modules/flow-basics) · original page: [Learn About Flow Variables](https://trailhead.salesforce.com/content/learn/modules/flow-basics/learn-about-flow-variables)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains what flow variables are, why nearly every flow needs them, which data types they can hold, and how to create one in Flow Builder. It also compares variables with other flow resources: constants, formulas, and text templates. It ends with a hands-on challenge where you build a screen flow containing a Boolean variable, a Number variable, and a Number formula.

---
---

[↩️ Back to **Flow Builder Basics**](../README.md) · [⬅️ Previous **3️⃣ Meet Flow Builder**](../03-meet-flow-builder/README.md)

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

### 1. What Is a Variable?

- In a flow, a variable is a container that holds a piece of information.
- Flow stores values in variables, and the flow can change those values. That is why it is called a variable: it can be varied.
- Variables are a type of flow resource.

### 2. Why Do You Need Variables?

- Most flow use cases need at least one variable. Variables store much of the information a flow uses.
- Common uses: store the ID of the record a screen flow is displayed on so the flow knows which record to update; store a number that changes with user choices; store the result of joining two text strings; retrieve record values to use in calculations, copy to another record, or show to a user; assemble a collection of values to create a record; change or delete every record that meets certain criteria; keep a running tally of how many times a loop has run.
- You do not have to create every variable yourself. Many flow elements output their own variables, and it is often best to use those.

### 3. What Can You Store in a Variable?

- When you create a variable, you choose the data type it can store, just like when you create a custom field.
- Text: a string of letters, numbers, and characters. If you only need a Salesforce ID and not the whole record, use a Text variable. Examples: `yes`, `01ZEE0000004GxOIAU`.
- Number and Currency: a numerical value. Do not include currency symbols such as $ or €. Examples: `42`, `246.01`.
- Boolean: a true or false value. It can only contain the True, False, or Empty String global constants: `{!GlobalConstant.True}` and `{!GlobalConstant.False}`. If you do not use the global constants, Flow Builder reads "true" and "false" as text.
- Date and Date/Time: specially formatted values. Examples: `2063-04-05` and `1955-11-12T22:04:00Z`.
- Record: all the values of a Salesforce record stored together in one variable. Each value keeps its own data type, and the flow can retrieve or update each value individually.
- There are other variable types that this unit does not cover.
- Data type matters because a variable needs the right type to interact with other things. A date held in a Text variable can be read and displayed, but to have the flow adjust it (for example, add a year) the variable must be Date or Date/Time.
- Some variables can store multiple values, but you only need that when passing values into something that expects more than one value. You do not need to stack values into one variable to cut the variable count. Extra variables do not hurt performance or cause problems.
- Every time a flow runs, all its variables start with their default value. If the default is blank, the variable starts blank. Values are never carried from user to user or from one flow instance to another.

### 4. Creating a Variable

- You can create a variable where you need to use it, or in the Toolbox.
- Steps in the Toolbox: open the App Launcher, search for and select Automation, click New in the Flows panel, select Screen Flow under Frequently Used, display the Toolbox, click New Resource, set Resource Type to Variable, enter an API name and description, set Data Type (for example Text), and click Done.
- The other settings in the New Resource dialog are covered in other Flow badges. As a general rule, do not enable them unless you know you need them.

### 5. Things Similar to Variables

- Constant: like a variable, but its value cannot change. You set the value when you create it and the flow cannot change it. Example: API name `pi`, Data Type Number, Value `3.14159`.
- Formula: very similar to a custom formula field in structure, format, and data use. You can use most formula field functions and use variables and screen components as merge fields. Merge field formatting differs, so use the resource picker to add them correctly. Formulas are recalculated every time they are accessed, so a formula used twice in one flow may give different results the second time if the variables it uses have changed.
- Text Template: basically a constant that stores a large amount of rich text (fonts, sizes, colors, lists, or other formatting). Use it for an email body or formatted text reused on several screens. Like formulas, text templates can use variables and screen components as merge fields.

### 6. Hands-On Challenge

- Create a screen flow with a Boolean variable named `boolean` whose default value is False.
- Add a Number variable named `number` with 0 decimal places.
- Add a Number formula named `numberFormula` with 0 decimal places. Its formula subtracts 100 from the `number` variable.
- Save the flow with the label `Variables` and the API name `Variables`.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Variable | A flow resource that acts as a container for a piece of information. The flow can change its value. |
| Constant | A flow resource like a variable whose value is set when created and cannot be changed by the flow. |
| Formula (flow resource) | A resource that calculates a value like a formula field. It is recalculated every time it is accessed. |
| Text Template | A constant-like resource that stores a large amount of rich text and can use merge fields. |
| Record variable | A variable that holds all the values of a Salesforce record, each keeping its own data type. |
| Boolean | A data type that holds True or False, set with the `{!GlobalConstant.True}` or `{!GlobalConstant.False}` global constants. |
| Toolbox | The Flow Builder panel where you create and find flow resources, such as with New Resource. |
| Default value | The value a variable holds when a flow starts. If blank, the variable starts blank. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what a variable is and why it is called a variable.
- [ ] I can list common use cases for variables.
- [ ] I know the data types: Text, Number, Currency, Boolean, Date, Date/Time, and Record.
- [ ] I know Boolean variables use the True and False global constants.
- [ ] I know why the data type matters, with the date-in-text example.
- [ ] I know variables reset to their default value on each flow run.
- [ ] I can create a variable from the Toolbox with New Resource.
- [ ] I can describe constants, formulas, and text templates and how they differ from variables.
- [ ] I know the challenge: the `boolean`, `number`, and `numberFormula` resources in a flow named `Variables`.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a variable in a flow?

- [x] **A. A container that holds a piece of information and whose value the flow can change** ✅
- [ ] B. A value that can never change once set
- [ ] C. A connector between two elements
- [ ] D. A block of rich text used in emails

**Answer:** A

> [!TIP]
>
> **Why:** A variable is a container for information, and the flow can vary its value. A value that cannot change is a constant, and rich text storage is a text template.

### Question 2

Which of these is the correct way to set a Boolean variable to true?

- [ ] A. The text "true"
- [x] **B. `{!GlobalConstant.True}`** ✅
- [ ] C. 1
- [ ] D. Yes

**Answer:** B

> [!TIP]
>
> **Why:** Boolean variables take the True, False, or Empty String global constants. Without them, Flow Builder reads "true" as text.

### Question 3

You only need to store a Salesforce record ID, not the whole record. Which data type fits best?

- [ ] A. Record
- [ ] B. Boolean
- [x] **C. Text** ✅
- [ ] D. Date

**Answer:** C

> [!TIP]
>
> **Why:** A Salesforce ID can be stored in a Text variable. A Record variable is for all of a record's values.

### Question 4

Why shouldn't you store a date in a Text variable if the flow needs to add a year to it?

- [ ] A. Text variables cannot be displayed
- [x] **B. The flow can only adjust dates held in Date or Date/Time variables** ✅
- [ ] C. Text variables are slower
- [ ] D. Dates cannot be stored at all

**Answer:** B

> [!TIP]
>
> **Why:** A Text variable can be read and displayed, but date arithmetic needs the Date or Date/Time data type.

### Question 5

A flow runs for User A and sets a variable. When it runs later for User B, what does the variable contain at the start?

- [ ] A. User A's value
- [x] **B. Its default value** ✅
- [ ] C. A random value
- [ ] D. The last value from any user

**Answer:** B

> [!TIP]
>
> **Why:** All variables start with their default value on every run. Values are never carried from user to user or between flow instances.

### Question 6

Which statements about formula resources are true? (Select all that apply.)

- [x] **A. They are recalculated every time they are accessed** ✅
- [x] **B. They can use variables and screen components as merge fields** ✅
- [ ] C. Their value is fixed once the flow starts
- [x] **D. They are very similar to custom formula fields** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Flow formulas work like formula fields, accept merge fields, and are recalculated on each access. Their value is not fixed, so a formula used twice can differ if its variables change.

### Question 7

Which resource would you use to store the formatted body of an email to reuse on multiple screens?

- [ ] A. Number variable
- [ ] B. Constant
- [x] **C. Text Template** ✅
- [ ] D. Boolean variable

**Answer:** C

> [!TIP]
>
> **Why:** Text Templates store large amounts of rich text, including formatting, and can be reused.

### Question 8

What is the difference between a variable and a constant?

- [x] **A. A constant's value cannot be changed by the flow** ✅
- [ ] B. A constant can hold records and a variable cannot
- [ ] C. A variable cannot have a data type
- [ ] D. There is no difference

**Answer:** A

> [!TIP]
>
> **Why:** You set a constant's value when creating it and the flow cannot change it. A variable's value can change.

### Question 9

Should you reduce the number of variables by stacking values into one variable for performance?

- [ ] A. Yes, extra variables slow the flow
- [x] **B. No, extra variables do not affect performance or cause problems** ✅
- [ ] C. Yes, flows allow only a few variables
- [ ] D. No, because variables cannot store multiple values

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that having extra variables does not impact performance. Multi-value variables are only needed when passing values to something that expects more than one.

### Question 10

Which values are valid for a Number or Currency variable?

- [ ] A. $42
- [x] **B. 246.01** ✅
- [ ] C. €10
- [ ] D. forty-two

**Answer:** B

> [!TIP]
>
> **Why:** Number and Currency values are numeric and must not include currency symbols.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | A, B, D |
| 7 | C |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn About Flow Variables](https://trailhead.salesforce.com/content/learn/modules/flow-basics/learn-about-flow-variables)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Flow Builder Basics**](../README.md) · [⬅️ Previous **3️⃣ Meet Flow Builder**](../03-meet-flow-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
