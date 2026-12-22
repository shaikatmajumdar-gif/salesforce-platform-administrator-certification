# Present Confirmation Screens

> [!NOTE]
>
> Section 5 of 5 · Project [Create a Screen Flow That Checks for Duplicates](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow) · original page: [Present Confirmation Screens](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/present-confirmation-screens)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit finishes the flow built in earlier parts of the project by adding confirmation screens. Good UX tells users what changed, so you create a text formula resource that builds a record URL, then add a Contact Updated screen and a Contact Created screen. Each screen shows a Display Text component with a link to the affected contact record. You build the Contact Updated screen first, then copy and paste it to make the Contact Created screen. The unit takes about 15 minutes and ends with a challenge worth 100 points.

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [⬅️ Previous **4️⃣ Create or Update a Contact**](../04-create-or-update-a-contact/README.md)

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

### 1. Create a URL formula

- In the Toolbox, click New Resource and set Resource Type to Formula.
- Set API Name to `contactURL` and Data Type to Text.
- The formula is `"/lightning/r/Contact/" & {!contact.Id} & "/view"`.
- The `&` operator concatenates several text strings into one dynamic URL.
- `{!contact.Id}` inserts the ID of the contact that was updated or created.
- Click Check Syntax to verify the formula, click Done, then save the flow.

### 2. Add the Contact Updated screen

- Go to the Update Existing path, after the Update Contact element, click the + icon and select Screen.
- Set Label to `Contact Updated`. The API Name is set automatically to `Contact_Updated`.

### 3. Add a Display Text component with a link

- In the Components tab, search for Display and click the Display Text component to add it to the canvas.
- Set the component API Name to `contactUpdatedText`.
- In the text editor, enter the text `The contact has been updated.` followed on a new line by `{!contact.FirstName} {!contact.LastName}`.
- Highlight `{!contact.FirstName} {!contact.LastName}` and open the link editor. The Link Title should contain that same text.
- Set Link URL to `{!contactURL}` so the link opens the dynamic URL from the formula, then click Save in the link editor.
- When the screen runs, the contact's first and last name appear as a clickable link to the record.
- Click Done to close the Edit Screen window and save the flow.

### 4. Add the Contact Created screen by copy and paste

- Hover over the Contact Updated element, click its menu icon, and select Copy Element.
- On the Not Found path after the Create Contact element, click the + icon and select Paste 1 Element. This creates `Copy 1 of Contact Updated`.
- Click the copied element and set Label to `Contact Created` and API Name to `Contact_Created`.
- Click the Display Text component and change its API Name to `contactCreatedText`. Every API name must be unique within the flow.
- In the text editor, replace `updated` with `created`, then click Done and save the flow.

### 5. Running the finished flow

- Click Run to run the flow and confirm that contacts are created or updated.
- Click Debug and then Run to get more detailed information about what the flow does when it runs.
- The project is completed in your own hands-on org, and the unit ends with a challenge worth 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Formula resource | A Flow resource that calculates a value from an expression. In this unit it is a Text formula named `contactURL`. |
| `&` operator | The concatenation operator in formulas. It joins text strings together. |
| Display Text component | A screen component that shows formatted text. It can include merge fields and links. |
| Screen element | A flow element that shows information to the user or collects input from them. |
| Copy Element / Paste | A Flow Builder feature that duplicates an element so you can edit the copy instead of building it from scratch. |
| API Name | The unique identifier of an element or resource in a flow. It must be unique within the flow. |
| Debug | A Flow Builder option that runs the flow and shows detailed information about what happens during the run. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create a Text formula `contactURL` that uses `&` to build the contact URL.
- [ ] I can add a Screen named Contact Updated on the Update Existing path.
- [ ] I can add a Display Text component and turn the contact's name into a link to `{!contactURL}`.
- [ ] I can copy and paste an element to create the Contact Created screen on the Not Found path.
- [ ] I know that API names must be unique within a flow.
- [ ] I know how to run and debug the flow.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What Data Type should the `contactURL` formula resource use?

- [x] **A. Text** ✅
- [ ] B. Record
- [ ] C. Number
- [ ] D. Boolean

**Answer:** A

> [!TIP]
>
> **Why:** The formula builds a URL by joining text strings, so its Data Type is Text.

### Question 2

Which operator joins text strings in the `contactURL` formula?

- [ ] A. +
- [x] **B. &** ✅
- [ ] C. ||
- [ ] D. .

**Answer:** B

> [!TIP]
>
> **Why:** The `&` operator concatenates text strings into one dynamic URL.

### Question 3

What does `{!contact.Id}` do in the formula?

- [x] **A. It inserts the ID of the contact that was updated or created.** ✅
- [ ] B. It creates a new contact.
- [ ] C. It checks the formula syntax.
- [ ] D. It deletes the contact.

**Answer:** A

> [!TIP]
>
> **Why:** It is a merge field that gives the record ID, so the URL points to the right contact.

### Question 4

What value goes in the Link URL field of the link editor?

- [ ] A. {!contact.Id}
- [x] **B. {!contactURL}** ✅
- [ ] C. /lightning/r/Contact
- [ ] D. {!contactUpdatedText}

**Answer:** B

> [!TIP]
>
> **Why:** The link must reference the `contactURL` formula so it opens the dynamic record URL.

### Question 5

Where is the Contact Updated screen placed?

- [x] **A. On the Update Existing path, after the Update Contact element** ✅
- [ ] B. On the Not Found path, after the Create Contact element
- [ ] C. Before the Get Records element
- [ ] D. At the start of the flow

**Answer:** A

> [!TIP]
>
> **Why:** It confirms an update, so it follows the Update Contact element on the Update Existing path. The Not Found path is for the Contact Created screen.

### Question 6

Why do you change the API Name of the Display Text component in the copied screen to `contactCreatedText`?

- [x] **A. Because every API name must be unique within the flow** ✅
- [ ] B. Because Display Text components can't be copied
- [ ] C. Because the link would break otherwise
- [ ] D. Because Flow Builder requires the word Created

**Answer:** A

> [!TIP]
>
> **Why:** The pasted copy keeps the original component API name. API names must be unique within the flow, so it has to be changed.

### Question 7

Which steps are used to build the Contact Created screen?

- [x] **A. Copy the Contact Updated element** ✅
- [x] **B. Paste it on the Not Found path after Create Contact** ✅
- [x] **C. Rename the Label and API Name, and change the text** ✅
- [ ] D. Rebuild the formula from scratch

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit copies the Contact Updated screen, pastes it on the Not Found path, and edits it. The existing `contactURL` formula is reused, so there is no need to rebuild it.

### Question 8

Which option runs the flow and shows detailed information about what it does?

- [ ] A. Run only
- [ ] B. Check Syntax
- [x] **C. Debug, then Run** ✅
- [ ] D. Save

**Answer:** C

> [!TIP]
>
> **Why:** Click Debug and then Run for detailed information about what the flow does when it runs. Run alone only executes the flow.

### Question 9

What does the user see as a link on the Contact Updated screen?

- [x] **A. The contact's first and last name** ✅
- [ ] B. The formula's API name
- [ ] C. The contact's Id
- [ ] D. The text 'The contact has been updated.'

**Answer:** A

> [!TIP]
>
> **Why:** The highlighted text `{!contact.FirstName} {!contact.LastName}` is made into a link to the record.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A, B, C |
| 8 | C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Present Confirmation Screens](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/present-confirmation-screens)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [⬅️ Previous **4️⃣ Create or Update a Contact**](../04-create-or-update-a-contact/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
