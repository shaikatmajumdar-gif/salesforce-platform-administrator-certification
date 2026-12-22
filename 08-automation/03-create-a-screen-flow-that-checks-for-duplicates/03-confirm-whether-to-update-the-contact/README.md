# Confirm Whether to Update the Contact

> [!NOTE]
>
> Section 3 of 5 · Project [Create a Screen Flow That Checks for Duplicates](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow) · original page: [Confirm Whether to Update the Contact](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/branch-the-flow)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> In this unit, you extend the Found path of a screen flow. After the `Match Found?` decision finds an existing contact with the same email address, you add a screen named `Update or Leave`. The screen shows the existing and newly entered values and has a toggle for the user's choice. You then add a Decision element, `What Did User Choose`, that splits the Found path into two paths: update the existing contact, or do nothing. The flow then has three paths in total. Two of them still need elements that act on the data, which you build in the next unit.

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [⬅️ Previous **2️⃣ Check for a Matching Contact in Your Org**](../02-check-for-a-matching-contact-in-your-org/README.md) · [↪️ Next **4️⃣ Create or Update a Contact**](../04-create-or-update-a-contact/README.md)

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

### 1. Why add a confirmation screen

- If the flow finds a matching contact, the user can update it. The user may not want to, because users sometimes enter data incorrectly.
- The `Update or Leave` screen asks the user how to proceed before anything is changed.

### 2. Add the Screen element

- On the Found path after the `Match Found?` element, click the add (+) icon and select Screen.
- Set Label to `Update or Leave`. The API Name is set automatically to `Update_or_Leave`.

### 3. Display Text component

- Purpose: tell the user the existing contact's values and compare them with the values entered on the previous screen.
- In the Components tab, search for `display` and click Display Text to add it to the canvas.
- Set API Name to `duplicateInfo`.
- The text says a contact with that email already exists and asks whether to update it. It then lists Existing Name, New Name, Existing Account and New Account.
- Existing values come from the record variable returned by the Get Records element, such as `{!Find_a_Match.FirstName}`, `{!Find_a_Match.LastName}` and `{!Find_a_Match.Account.Name}`.
- User-entered values come from the `contact` variable, such as `{!contact.FirstName}`, `{!contact.LastName}` and `{!contact.Account.Name}`.
- You can type the references or pick them with the Insert a resource field.
- Click Done, then save the flow.

### 4. Toggle component

- Open the `Update or Leave` screen canvas by clicking the element, then click Toggle in the Components tab. It goes just below the Display Text component.
- API Name is `update_toggle`.
- Label is `Click to Update`.
- Active Label is `Update existing contact`.
- Inactive Label is `Leave existing contact unchanged`.
- Click Done, then save the flow.

### 5. Decision element

- The Found path needs its own split: one path updates the existing contact and the other leaves it unchanged. The path taken depends on the user's choice.
- After the `Update or Leave` element, click the add (+) icon and select Decision.
- Decision Label is `What Did User Choose`. The API Name is `What_Did_User_Choose`.
- Outcome Label is `Update Existing`. The API Name is `Update_Existing`.
- Condition Requirements is All Conditions Are Met (AND).
- The condition is Resource `Update or Leave > Click to Update > value`, Operator Equals, Value `True`.
- Under Outcome Order, select Default Outcome and set its label to `Do Nothing`.
- Save the flow.
- The flow now ends in three paths, and two of them need elements that act on the data. You build those in the next unit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Screen element | A flow element that shows components to the user and collects input. |
| Display Text component | A screen component that shows formatted text, which can include resource references. |
| Toggle component | A screen component with active and inactive labels. Its value is True when on and False when off. |
| Decision element | A flow element that routes the flow down different outcomes based on conditions. |
| Default Outcome | The path a Decision takes when no other outcome's conditions are met. Here it is labeled `Do Nothing`. |
| Insert a resource | A field in the text editor that lets you pick resources to insert as merge-field references. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Display Text content for duplicateInfo

```text
We found an existing contact that already has that email address. Do you want to update the existing contact?
Existing Name: {!Find_a_Match.FirstName} {!Find_a_Match.LastName}
New Name: {!contact.FirstName} {!contact.LastName}
Existing Account: {!Find_a_Match.Account.Name}
New Account:{!contact.Account.Name}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Add the `Update or Leave` screen on the Found path after `Match Found?`.
- [ ] Add Display Text with API Name `duplicateInfo`, using `Find_a_Match` for existing values and `contact` for new values.
- [ ] Add the Toggle with API Name `update_toggle` and the correct label, active label and inactive label.
- [ ] Add the `What Did User Choose` Decision after the screen.
- [ ] Set the `Update Existing` outcome condition to the toggle's value Equals True.
- [ ] Set the Default Outcome label to `Do Nothing`.
- [ ] Save the flow after each step.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you add the `Update or Leave` screen?

- [ ] A. On the Not Found path
- [x] **B. On the Found path after the `Match Found?` element** ✅
- [ ] C. Before the Get Records element
- [ ] D. At the start of the flow

**Answer:** B

> [!TIP]
>
> **Why:** The screen asks about an existing matching contact, so it goes on the Found path after `Match Found?`. The Not Found path has no existing contact to compare.

### Question 2

What is the API Name of the Display Text component?

- [x] **A. duplicateInfo** ✅
- [ ] B. update_toggle
- [ ] C. Update_or_Leave
- [ ] D. Find_a_Match

**Answer:** A

> [!TIP]
>
> **Why:** The Display Text component's API Name is `duplicateInfo`. `update_toggle` is the toggle, `Update_or_Leave` is the screen, and `Find_a_Match` is the Get Records element.

### Question 3

Which reference shows the existing contact's last name in the Display Text?

- [ ] A. {!contact.LastName}
- [x] **B. {!Find_a_Match.LastName}** ✅
- [ ] C. {!Update_or_Leave.LastName}
- [ ] D. {!duplicateInfo.LastName}

**Answer:** B

> [!TIP]
>
> **Why:** `Find_a_Match` holds the record that was found. `contact` holds the values the user entered, which are the new values.

### Question 4

What is the Active Label of the toggle?

- [ ] A. Click to Update
- [ ] B. Leave existing contact unchanged
- [x] **C. Update existing contact** ✅
- [ ] D. True

**Answer:** C

> [!TIP]
>
> **Why:** The Active Label is `Update existing contact`. `Click to Update` is the toggle's Label, and `Leave existing contact unchanged` is the Inactive Label.

### Question 5

Which condition defines the `Update Existing` outcome?

- [ ] A. `update_toggle` Equals False
- [x] **B. Click to Update > value Equals True** ✅
- [ ] C. `duplicateInfo` Is Null False
- [ ] D. `Match Found?` Equals True

**Answer:** B

> [!TIP]
>
> **Why:** The outcome fires when the toggle's value (`Update or Leave > Click to Update > value`) equals True, meaning the user chose to update.

### Question 6

What is the Default Outcome labeled in the `What Did User Choose` decision?

- [ ] A. Leave
- [x] **B. Do Nothing** ✅
- [ ] C. Update Existing
- [ ] D. Not Found

**Answer:** B

> [!TIP]
>
> **Why:** The Default Outcome is labeled `Do Nothing`. It runs when the toggle is off, so the existing contact stays unchanged.

### Question 7

Which are true about the Display Text component's purpose? Select all that apply.

- [x] **A. It shows the existing contact's values** ✅
- [x] **B. It compares them with the values the user entered earlier** ✅
- [ ] C. It updates the contact record
- [ ] D. It lets the user choose whether to update

**Answer:** A, B

> [!TIP]
>
> **Why:** Display Text only presents information, namely the existing and new values. The toggle collects the choice, and a later element performs the update.

### Question 8

After this unit, how many paths does the flow end in?

- [ ] A. One
- [ ] B. Two
- [x] **C. Three** ✅
- [ ] D. Four

**Answer:** C

> [!TIP]
>
> **Why:** The flow ends in three paths: Not Found, Update Existing and Do Nothing.

### Question 9

Why is the Decision element needed after the screen?

- [ ] A. To display the toggle
- [x] **B. To route the flow to update the contact or leave it, based on the user's choice** ✅
- [ ] C. To save the flow
- [ ] D. To find the matching contact

**Answer:** B

> [!TIP]
>
> **Why:** The screen collects the toggle value. The Decision reads that value and sends the flow down the matching path.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A, B |
| 8 | C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Confirm Whether to Update the Contact](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/branch-the-flow)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [⬅️ Previous **2️⃣ Check for a Matching Contact in Your Org**](../02-check-for-a-matching-contact-in-your-org/README.md) · [↪️ Next **4️⃣ Create or Update a Contact**](../04-create-or-update-a-contact/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
