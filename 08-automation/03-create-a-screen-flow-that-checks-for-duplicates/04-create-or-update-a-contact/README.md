# Create or Update a Contact

> [!NOTE]
>
> Section 4 of 5 · Project [Create a Screen Flow That Checks for Duplicates](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow) · original page: [Create or Update a Contact](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/create-or-update-a-contact)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit finishes the data elements of a simple duplicate-checking flow. On the Update Existing path, you use an Assignment element to put the matched contact's ID into the `contact` record variable. Then you use an Update Records element to update that contact with every value in the variable. On the Not Found path, you use a Create Records element to create a new contact from the same record variable. Keeping all the values in one record variable means you don't have to map each field one by one. The unit takes about 10 minutes and ends with a hands-on challenge worth 100 points. The next unit adds two screens that tell the user what happened.

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [⬅️ Previous **3️⃣ Confirm Whether to Update the Contact**](../03-confirm-whether-to-update-the-contact/README.md) · [↪️ Next **5️⃣ Present Confirmation Screens**](../05-present-confirmation-screens/README.md)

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

### 1. Set the Contact ID with an Assignment element (Update Existing path)

- The record variable needs to know which contact to update, so you first add the existing contact's ID to the `contact` record variable.
- On the Update Existing path, click the + icon and select Assignment.
- Label: `Set Contact ID`. The API Name is set automatically to `Set_Contact_ID`.
- Variable: `contact > Contact ID`. Operator: `Equals`. Value: `Contact from Find a Match > Contact ID`.
- The value comes from the Get Records element named Find a Match, which found the duplicate contact.
- Save the flow.

### 2. Update the existing contact with an Update Records element

- After the Set Contact ID element, click + and select Update Records.
- Label: `Update Contact`. API Name: `Update_Contact`.
- For How to Find Records to Update and Set Their Values, make sure `Use the IDs and all field values from a record or record collection` is selected.
- For Record or Record Collection, select the `contact` record variable.
- The element updates the record identified by the ID in the variable with every value stored in the variable. This is faster than selecting each field's value individually.
- This works only because the Assignment element already put the matching contact's ID into the variable.
- Save the flow.

### 3. Create a new contact with a Create Records element (Not Found path)

- The flow runs the Not Found path when no duplicate contact is found, so this path only needs to create the contact.
- On the Not Found path, click + and select Create Records.
- Label: `Create Contact`. The API Name is set automatically to `Create_Contact`.
- For How to set record field values, make sure `From a Record Variable` is selected.
- For How Many Records to Create, make sure `One` is selected.
- For Record, select the `contact` record variable.
- Save the flow.
- With these elements, all of the flow's data elements are done. The next unit adds two screens to keep users informed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Assignment element | A flow element that sets or changes the values of variables. Here it sets `contact > Contact ID` to the matched contact's ID. |
| Update Records element | A flow element that updates existing records. It can use the IDs and all field values from a record variable. |
| Create Records element | A flow element that creates new records. It can take its field values from a record variable. |
| Record variable | A flow variable that holds all the field values of one record. Here it is `contact`. |
| Update Existing path | The flow path that runs when a duplicate contact is found. |
| Not Found path | The flow path that runs when no duplicate contact is found. |
| Find a Match | The Get Records element earlier in the flow that looks for an existing matching contact. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Update Existing path: Assignment `Set Contact ID`, with `contact > Contact ID` Equals `Contact from Find a Match > Contact ID`.
- [ ] Then add Update Records `Update_Contact`, using the IDs and all field values from the `contact` record variable.
- [ ] Not Found path: Create Records `Create_Contact`, set From a Record Variable, One record, using the `contact` variable.
- [ ] Save the flow after each element.
- [ ] Next unit: two screens that tell the user what happened.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which element do you add first on the Update Existing path?

- [ ] A. Update Records
- [x] **B. Assignment** ✅
- [ ] C. Create Records
- [ ] D. Screen

**Answer:** B

> [!TIP]
>
> **Why:** The first element is an Assignment named `Set Contact ID`. It puts the existing contact's ID into the `contact` record variable. Update Records comes after it, and Create Records belongs on the Not Found path.

### Question 2

Why do you set the Contact ID in the `contact` record variable before updating?

- [x] **A. So the variable knows which existing contact record to update** ✅
- [ ] B. So the flow can create a duplicate record
- [ ] C. So the flow can skip saving
- [ ] D. So the screen can display the ID

**Answer:** A

> [!TIP]
>
> **Why:** Update Records uses the IDs and field values in the variable. Without the ID, the element wouldn't know which contact to update.

### Question 3

What are the correct settings for the Assignment element?

- [x] **A. Variable: `contact > Contact ID`; Operator: `Equals`; Value: `Contact from Find a Match > Contact ID`** ✅
- [ ] B. Variable: `Contact from Find a Match > Contact ID`; Operator: `Add`; Value: `contact`
- [ ] C. Variable: `contact > Email`; Operator: `Equals`; Value: `Create_Contact`
- [ ] D. Variable: `contact`; Operator: `Equals`; Value: `Update_Contact`

**Answer:** A

> [!TIP]
>
> **Why:** The `contact` variable's Contact ID field is set to equal the Contact ID from the record found by Find a Match.

### Question 4

In the Update Records element, which option for 'How to Find Records to Update and Set Their Values' should be selected?

- [ ] A. Specify conditions to identify records, and set fields individually
- [x] **B. Use the IDs and all field values from a record or record collection** ✅
- [ ] C. Delete records
- [ ] D. Use a screen input

**Answer:** B

> [!TIP]
>
> **Why:** This option lets the element use the `contact` record variable's ID and all of its values at once. It is faster than setting fields one by one.

### Question 5

What does the Update Records element do when you select the `contact` record variable?

- [ ] A. It updates only the Email field
- [ ] B. It creates a new contact
- [x] **C. It updates the record specified in the variable with every value stored in the variable** ✅
- [ ] D. It deletes the matched contact

**Answer:** C

> [!TIP]
>
> **Why:** The element updates the record identified by the variable's ID with all the values stored in the variable.

### Question 6

When does the flow run the Not Found path?

- [ ] A. When a duplicate contact is found
- [x] **B. When no duplicate contact is found** ✅
- [ ] C. When the user cancels
- [ ] D. When the flow has an error

**Answer:** B

> [!TIP]
>
> **Why:** The Not Found path runs when Find a Match finds no duplicate. In that case the flow only needs to create the contact.

### Question 7

Which settings are correct for the Create Records element on the Not Found path?

- [x] **A. How to set record field values: `From a Record Variable`; How Many Records to Create: `One`; Record: `contact`** ✅
- [ ] B. How to set record field values: `Manually`; How Many Records: `Multiple`
- [ ] C. Record: `Contact from Find a Match`
- [ ] D. How Many Records: `One`, with no record selected

**Answer:** A

> [!TIP]
>
> **Why:** Create Contact creates one record using the values from the `contact` record variable.

### Question 8

Which API names are set in this unit?

- [x] **A. `Set_Contact_ID`** ✅
- [x] **B. `Update_Contact`** ✅
- [x] **C. `Create_Contact`** ✅
- [ ] D. `Find_a_Match`

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The three elements built here have the API names `Set_Contact_ID`, `Update_Contact` and `Create_Contact`. `Find_a_Match` is an element from an earlier unit, not one built here.

### Question 9

What comes in the next unit after all data elements are done?

- [ ] A. Deleting the flow
- [x] **B. Creating two more screens to tell users what happened** ✅
- [ ] C. Deploying to production
- [ ] D. Adding a scheduled trigger

**Answer:** B

> [!TIP]
>
> **Why:** The next unit creates two more screens so users are informed of the outcome.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | A |
| 8 | A, B, C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create or Update a Contact](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/create-or-update-a-contact)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [⬅️ Previous **3️⃣ Confirm Whether to Update the Contact**](../03-confirm-whether-to-update-the-contact/README.md) · [↪️ Next **5️⃣ Present Confirmation Screens**](../05-present-confirmation-screens/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
