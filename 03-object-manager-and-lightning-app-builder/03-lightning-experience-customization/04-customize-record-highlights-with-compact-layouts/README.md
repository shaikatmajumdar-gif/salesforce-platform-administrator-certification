# Customize Record Highlights with Compact Layouts

> [!NOTE]
>
> Section 4 of 7 · Module [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization) · original page: [Customize Record Highlights with Compact Layouts](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_compact_layouts)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how compact layouts control the key fields users see at a glance on a record. You learn what compact layouts do, where they appear (the highlights panel, expanded lookup cards, the activity timeline details, and the Salesforce mobile app), and how to create a custom compact layout for the Energy Audit custom object and make it the primary compact layout. The hands-on challenge asks you to build a compact layout for Opportunity.

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **3️⃣ Create and Customize List Views**](../03-create-and-customize-list-views/README.md) · [↪️ Next **5️⃣ Customize Record Page Components and Fields**](../05-customize-record-page-components-and-fields/README.md)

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

### 1. What compact layouts do

- Compact layouts control which fields users see in the highlights panel at the top of a record.
- They also control the fields shown in the expanded lookup card that appears when you hover over a link in record details.
- They control the fields shown in the details section when you expand an activity in the activity timeline.
- They control how records display in the Salesforce mobile app, where space is limited and quick recognition of records matters.
- They help teams be more productive by showing key information at a glance. Examples: phone number and region on an account, or stage, amount and owner on an opportunity.
- As with page layouts, there are separate compact layouts for each object.

### 2. How fields display

- The first several fields you assign to an object's compact layout appear in the highlights panel and in the expanded lookup card.
- The field placed first displays at the top in bold.
- On an opportunity record page, the highlights panel uses the opportunity compact layout, while the expanded lookup card for the related account uses the account compact layout.
- In the Account example, the record page shows account name, phone, type, industry, rating and account owner at the top.

### 3. Default compact layout

- When you create a custom object, it is automatically assigned the system default compact layout, which has only one field: the object name.
- To highlight more fields, create a custom compact layout and set it as the object's primary compact layout.

### 4. Creating a compact layout (Energy Audit example)

- From Setup, click Object Manager, open Energy Audit, then click Compact Layouts. System Default is currently the primary compact layout.
- Click New and label it Energy Audit Compact Layout.
- Add the fields in this order: Energy Audit Name, Account, Annual Energy Usage (kWh), Average Annual Electric Cost, Type of Installation. Then click Save.
- Saving does not make it the default. Click Compact Layout Assignment, then Edit Assignment, select Energy Audit Compact Layout and click Save to make it the primary compact layout.
- Changes can take time to appear. If refreshing does not help, change your display density to a different setting to force the page to reload.

### 5. More control and the challenge

- For more control over record page highlights, use Dynamic Forms and the Dynamic Highlights Panel component in Lightning App Builder.
- Related Help topics: Compact Layouts, Notes on Compact Layouts, and Assign Compact Layouts to Record Types.
- Challenge: create an Opportunity compact layout with label New Oppty Compact Layout and name New_Oppty_Compact_Layout.
- Include these fields in order: Opportunity Name, Probability (%), Close Date, Stage, Amount, Opportunity Owner.
- Make it the primary compact layout.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Compact layout | A per-object layout that controls which key fields appear in the highlights panel, expanded lookup cards, activity timeline details and the Salesforce mobile app. |
| Highlights panel | The area at the top of a record page that shows the first several fields from the object's compact layout. |
| Expanded lookup card | The card shown when you hover over a link in record details; it displays fields from the linked object's compact layout. |
| System default compact layout | The compact layout automatically assigned to a new custom object; it contains only the object name. |
| Primary compact layout | The compact layout assigned to an object as its default, set through Compact Layout Assignment. |
| Dynamic Highlights Panel | A Lightning App Builder component used with Dynamic Forms to tailor highlights on custom record pages. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe where compact layouts appear (highlights panel, lookup card, activity timeline, mobile app).
- [ ] I know the first field displays at the top in bold.
- [ ] I know new custom objects use a system default compact layout containing only the object name.
- [ ] I can create a compact layout from Object Manager > object > Compact Layouts > New.
- [ ] I know I must use Compact Layout Assignment > Edit Assignment to make a layout primary.
- [ ] I know to change display density if changes do not show.
- [ ] I know Dynamic Forms and the Dynamic Highlights Panel offer more control.
- [ ] I can complete the Opportunity compact layout challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do compact layouts control which fields users see?

- [x] **A. The highlights panel at the top of a record** ✅
- [x] **B. The expanded lookup card shown on hover** ✅
- [x] **C. The Salesforce mobile app record display** ✅
- [ ] D. The list of all fields in the Setup menu

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Compact layouts drive the highlights panel, expanded lookup cards, activity timeline details and mobile record display. They do not control the Setup menu.

### Question 2

What does the system default compact layout of a new custom object contain?

- [ ] A. All fields on the object
- [x] **B. Only the object name field** ✅
- [ ] C. Name and owner
- [ ] D. No fields

**Answer:** B

> [!TIP]
>
> **Why:** A new custom object is automatically assigned the system default compact layout, which has just the object name.

### Question 3

How does the first field in a compact layout display?

- [ ] A. At the bottom of the panel
- [ ] B. Hidden
- [x] **C. At the top in bold** ✅
- [ ] D. In red

**Answer:** C

> [!TIP]
>
> **Why:** The field placed first appears at the top in bold.

### Question 4

After saving a new compact layout, what must you do to make it the object's default?

- [ ] A. Nothing; it is automatic
- [x] **B. Use Compact Layout Assignment > Edit Assignment and select it** ✅
- [ ] C. Delete the System Default layout
- [ ] D. Add it to a permission set

**Answer:** B

> [!TIP]
>
> **Why:** A saved layout is not automatically primary. You must assign it through Compact Layout Assignment, then Edit Assignment.

### Question 5

When viewing an opportunity, the expanded lookup card for the related account reflects which compact layout?

- [ ] A. The opportunity compact layout
- [x] **B. The account compact layout** ✅
- [ ] C. The system default only
- [ ] D. The page layout

**Answer:** B

> [!TIP]
>
> **Why:** The highlights panel uses the opportunity compact layout, while the hover card for the account uses the account compact layout.

### Question 6

Are compact layouts shared across all objects?

- [ ] A. Yes, one for the whole org
- [x] **B. No, there are separate compact layouts for each object** ✅
- [ ] C. Only for custom objects
- [ ] D. Only for standard objects

**Answer:** B

> [!TIP]
>
> **Why:** As with page layouts, each object has its own compact layouts.

### Question 7

Your compact layout change does not appear after refreshing. What does the unit suggest?

- [ ] A. Recreate the object
- [x] **B. Change your display density to force the page to reload** ✅
- [ ] C. Log out of the org permanently
- [ ] D. Delete the layout

**Answer:** B

> [!TIP]
>
> **Why:** Changes can take time to appear. Changing display density forces a reload.

### Question 8

Which tools give more control over record page highlights on custom pages?

- [x] **A. Dynamic Forms** ✅
- [x] **B. Dynamic Highlights Panel component in Lightning App Builder** ✅
- [ ] C. Validation rules
- [ ] D. Workflow rules

**Answer:** A, B

> [!TIP]
>
> **Why:** Dynamic Forms and the Dynamic Highlights Panel component in Lightning App Builder let you tailor highlights.

### Question 9

In the challenge, which field order is required for New Oppty Compact Layout?

- [x] **A. Opportunity Name, Probability (%), Close Date, Stage, Amount, Opportunity Owner** ✅
- [ ] B. Amount, Stage, Close Date, Opportunity Name, Probability (%), Opportunity Owner
- [ ] C. Opportunity Owner, Amount, Stage, Close Date, Probability (%), Opportunity Name
- [ ] D. Stage, Amount, Opportunity Name, Close Date, Probability (%), Opportunity Owner

**Answer:** A

> [!TIP]
>
> **Why:** The challenge specifies Opportunity Name, Probability (%), Close Date, Stage, Amount, Opportunity Owner, in that order, and the layout must be made primary.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A, B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize Record Highlights with Compact Layouts](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_compact_layouts)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **3️⃣ Create and Customize List Views**](../03-create-and-customize-list-views/README.md) · [↪️ Next **5️⃣ Customize Record Page Components and Fields**](../05-customize-record-page-components-and-fields/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
