# Check for a Matching Contact in Your Org

> [!NOTE]
>
> Section 2 of 5 · Project [Create a Screen Flow That Checks for Duplicates](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow) · original page: [Check for a Matching Contact in Your Org](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/check-for-a-matching-contact-in-your-org)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> In this unit, you add two elements to a simple screen flow. First, a Get Records element named `Find_a_Match` looks in your org for an existing Contact whose Email equals the email the user entered on the Contact Info screen. Second, a Decision element named `Match_Found` checks whether a record came back. It has two paths: a `Found` outcome and a default outcome labeled `Not Found`. The unit takes about 10 minutes and ends with a hands-on challenge worth 100 points. The next unit builds on the Found path by adding a screen and another decision to confirm what the user wants to do.

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [⬅️ Previous **1️⃣ Collect Contact Info from Your User**](../01-collect-contact-info-from-your-user/README.md) · [↪️ Next **3️⃣ Confirm Whether to Update the Contact**](../03-confirm-whether-to-update-the-contact/README.md)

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

### 1. Find a Matching Contact With a Get Records Element

- Purpose: query the org for any existing Contact whose email matches the email the user entered in the flow.
- Placement: after the Contact Info element, click the add (+) icon on the canvas and select Get Records.
- Label is `Find a Match`. The API Name is set automatically to `Find_a_Match`.
- Object is `Contact`.
- In Filter Contact Records, Condition Requirements is `All Conditions Are Met (AND)`. Verify this is selected.
- The filter is Field `Email`, Operator `Equals`, Value `contact > Email`. The value is a flow resource that holds the email the user entered.
- Leave all other fields at their default values, then click Save.

### 2. Determine If a Matching Contact Was Found

- The flow must check whether Get Records found a contact with the same email. It then takes different actions depending on the result, so you use a Decision element to create multiple paths.
- Placement: after the `Find a Match` element, click the add (+) icon and select Decision.
- Decision Label is `Match Found?`. The API Name is set automatically to `Match_Found`.
- Outcome Label is `Found`. The API Name is `Found`.
- Condition Requirements to Execute Outcome is `All Conditions Are Met (AND)`.
- The condition is Resource `Contact from Find a Match > Entire Resource`, Operator `Is Blank`, Value `False`. Read this as: the found contact record is NOT blank, so a match exists.
- For the default outcome, set its Label to `Not Found`. This path runs when no matching contact is found.
- Save the flow. The Decision element now has two paths on the canvas, one for a found match and one for no match.

### 3. What comes next

- If a matching contact is found, the flow must confirm what the user wants to do.
- The next unit adds another screen and another decision to handle that confirmation.
- This project is done in your own hands-on org. Click Launch to start, or choose a different org by its name.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Get Records | A Flow element that queries Salesforce records of a chosen object, using filter conditions, and stores the result for later use in the flow. |
| Decision element | A Flow element that evaluates conditions and sends the flow down one of several paths (outcomes), including a default outcome. |
| Outcome | A path out of a Decision element, defined by a label and conditions. Here the custom outcome is `Found`. |
| Default outcome | The path taken when no custom outcome's conditions are met. In this project it is labeled `Not Found`. |
| Entire Resource | A way to reference the whole record (or record collection) stored by an element, rather than a single field. Here it is `Contact from Find a Match > Entire Resource`. |
| Is Blank | An operator that checks whether a resource has no value. Setting it to `False` means the resource must have a value. |
| API Name | The unique name for an element or resource, set automatically from the label with underscores for spaces and special characters removed. For example, `Find_a_Match`. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Conceptual equivalent of the Get Records filter

```soql
// Conceptual only: the flow builds this query for you.
// The email value comes from the flow resource contact > Email.
SELECT Id, Email FROM Contact WHERE Email = :contactEmailFromFlow
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe what the Get Records element `Find a Match` queries and why.
- [ ] I can recall its settings: Object Contact, Email Equals contact > Email, All Conditions Are Met (AND), other fields left at defaults.
- [ ] I know the Decision label `Match Found?` (`Match_Found`) and outcome `Found`.
- [ ] I can explain the condition: Contact from Find a Match > Entire Resource, Is Blank, False.
- [ ] I know the default outcome is labeled `Not Found`.
- [ ] I know the flow must be saved after each element is added.
- [ ] I know the next unit adds a screen and another decision to confirm the user's choice when a match is found.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the purpose of the `Find a Match` Get Records element in this flow?

- [ ] A. To create a new Contact record
- [x] **B. To query the org for an existing Contact whose email matches the one the user entered** ✅
- [ ] C. To send an email to the user
- [ ] D. To delete duplicate contacts

**Answer:** B

> [!TIP]
>
> **Why:** Get Records retrieves existing records. Here it looks for a Contact whose Email equals the email the user entered. It does not create, email, or delete anything.

### Question 2

What API Name is automatically assigned when you enter the label `Find a Match`?

- [ ] A. Find a Match
- [ ] B. FindAMatch
- [x] **C. Find_a_Match** ✅
- [ ] D. find-a-match

**Answer:** C

> [!TIP]
>
> **Why:** Flow Builder replaces spaces with underscores to build the API Name, giving `Find_a_Match`.

### Question 3

Which filter configuration is used in the Get Records element?

- [x] **A. Field Email, Operator Equals, Value contact > Email** ✅
- [ ] B. Field Name, Operator Contains, Value contact > Name
- [ ] C. Field Id, Operator Equals, Value Find_a_Match
- [ ] D. Field Email, Operator Is Null, Value True

**Answer:** A

> [!TIP]
>
> **Why:** The flow matches on the Contact Email field using Equals against the email the user entered, referenced as `contact > Email`.

### Question 4

Which object do you select in the Get Records element?

- [ ] A. Lead
- [ ] B. Account
- [x] **C. Contact** ✅
- [ ] D. User

**Answer:** C

> [!TIP]
>
> **Why:** The flow checks for an existing Contact, so Object is set to `Contact`.

### Question 5

Why is a Decision element added after the Get Records element?

- [ ] A. To save the flow automatically
- [x] **B. To create multiple paths depending on whether a matching contact was found** ✅
- [ ] C. To filter the Contact records
- [ ] D. To display a screen to the user

**Answer:** B

> [!TIP]
>
> **Why:** The flow needs to take different actions depending on whether a match exists. A Decision element provides those separate paths. It does not query records and is not a screen.

### Question 6

Which resource does the `Found` outcome condition evaluate?

- [ ] A. Email from the Contact Info screen
- [x] **B. Contact from Find a Match > Entire Resource** ✅
- [ ] C. The Decision element's API Name
- [ ] D. The running user's Contact

**Answer:** B

> [!TIP]
>
> **Why:** The condition checks the whole Contact record that `Find a Match` stored (`Contact from Find a Match > Entire Resource`) to see whether it is blank.

### Question 7

The `Found` outcome uses the operator Is Blank with the value False. What does this mean?

- [ ] A. The contact record is empty, so no match was found
- [x] **B. The contact record is not blank, so a match was found** ✅
- [ ] C. The email field is hidden
- [ ] D. The condition is always ignored

**Answer:** B

> [!TIP]
>
> **Why:** Is Blank = False means the resource is NOT blank. A contact record was returned, so a match exists. Is Blank = True would mean no match.

### Question 8

What label do you give the default outcome of the Decision element?

- [x] **A. Not Found** ✅
- [ ] B. No Match
- [ ] C. Default Outcome
- [ ] D. Create New

**Answer:** A

> [!TIP]
>
> **Why:** The project has you set the default outcome's label to `Not Found`. It runs when the `Found` conditions are not met.

### Question 9

Which statements about the Decision element after this unit are correct?

- [x] **A. It is labeled `Match Found?` with API Name `Match_Found`** ✅
- [x] **B. It has two paths coming from it** ✅
- [ ] C. It has only one path
- [x] **D. Its custom outcome is labeled `Found`** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The Decision is `Match Found?` (`Match_Found`). It has the custom outcome `Found` plus the default `Not Found`, so it has two paths, not one.

### Question 10

For Condition Requirements in the Get Records filter and the Decision outcome, which setting is used?

- [ ] A. Any Condition Is Met (OR)
- [x] **B. All Conditions Are Met (AND)** ✅
- [ ] C. Custom Condition Logic
- [ ] D. Formula Evaluates to True

**Answer:** B

> [!TIP]
>
> **Why:** Both elements use `All Conditions Are Met (AND)`. The project has you verify or select it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | A, B, D |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Check for a Matching Contact in Your Org](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/check-for-a-matching-contact-in-your-org)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [⬅️ Previous **1️⃣ Collect Contact Info from Your User**](../01-collect-contact-info-from-your-user/README.md) · [↪️ Next **3️⃣ Confirm Whether to Update the Contact**](../03-confirm-whether-to-update-the-contact/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
