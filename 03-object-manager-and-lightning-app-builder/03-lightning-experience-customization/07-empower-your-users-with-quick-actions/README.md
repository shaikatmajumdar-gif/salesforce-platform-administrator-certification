# Empower Your Users with Quick Actions

> [!NOTE]
>
> Section 7 of 7 · Module [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization) · original page: [Empower Your Users with Quick Actions](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_actions)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how quick actions let users do tasks fast, such as creating records, logging calls and sending email. It covers the two kinds of quick actions: object-specific actions and global actions. You follow Maria at Ursa Major Solar as she creates a New Energy Audit object-specific action and adds it to the Account page layout. She then creates a New Campaign global action and adds it to the global publisher layout, which populates the global actions menu in Lightning Experience.

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **6️⃣ Create Custom Buttons and Links**](../06-create-custom-buttons-and-links/README.md)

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

### 1. Why actions matter

- Actions let users quickly do tasks such as create records, log calls and send email.
- Custom actions make navigation and workflow smoother by giving quick access to the information and tasks that matter most.
- Ask users what they wish they could do. An example is an Emergency Order action that lets delivery drivers order extra or missing food items. Useful actions can drive adoption.
- 'Quick action' is a category. It means the action is either object-specific or global, not some other kind of Salesforce action. Other action types exist, but some of them aren't customizable.

### 2. Object-specific actions

- They have automatic relationships to other records. For example, a contact created with an Account action on the Acme account is associated with Acme.
- They live on the page layout for the object.
- Create actions create records that are automatically associated with related records.
- Update a Record actions let users edit records. You define the fields available for update.
- Log a Call actions let users enter notes about calls, meetings or other interactions related to a record.
- Custom actions invoke Lightning components, flows, Visualforce pages or canvas apps.
- Send Email actions are available only on cases. They are a simplified version of the Case Feed Email action. They work in Salesforce Classic, Lightning Experience and the Salesforce mobile app.

### 3. Global actions

- They are created in a different place in Setup than object-specific actions (Global Actions, found by Quick Find).
- They can be put anywhere actions are supported. Users can log call details, create records or send email without leaving the page they're on.
- They live on the global publisher layout, which isn't associated with an object. This layout populates the global actions menu in Lightning Experience, which users open from the Salesforce header.
- If an object page layout isn't customized with actions, the actions on its record pages are inherited from the global publisher layout. The default actions in the Account highlights panel are inherited this way.

### 4. Creating an object-specific action

- Go to Setup, then Object Manager, then the object (Account), then Buttons, Links, and Actions, then New Action.
- Choose the action type (Create a Record), choose the target object (Energy Audit, the type of record created), and enter the label (New Energy Audit, the text users see). Then click Save.
- Use the action layout editor to customize the fields users complete. It works like the page layout editor, with a palette of fields from the target object above the action layout.
- Required fields have a red asterisk and are added to the action layout by default. If you remove a required field, users can't successfully complete the action.
- Non-required fields such as Audit Notes and Type of Installation can be left as they are, because they can be filled in after the record is created.

### 5. Adding an object-specific action to a page layout

- Go to the object's Page Layouts and open the layout (Account Layout).
- A page layout has two action sections. 'Quick Actions in the Salesforce Classic Publisher' controls actions in Salesforce Classic. 'Salesforce Mobile and Lightning Experience Actions' controls actions in Lightning Experience and the Salesforce mobile app.
- If you don't customize the action sections, Lightning Experience and the mobile app use Salesforce's default actions.
- Click to override the defaults in the 'Salesforce Mobile and Lightning Experience Actions' section. The result is the default actions plus the custom and standard buttons on the layout.
- After you override the defaults, any standard or custom button you want on the Lightning page must be included in that section as an action.
- Select Mobile & Lightning Actions in the palette and drag New Energy Audit into the section. Drag actions to reorder them. Actions appear in the action menu in the order they're listed on the layout.
- Maria also removed Thanks, Question, Sharing, Change Record Type, Get Contacts, Check for New Data and View Partner Scorecard by dragging them back to the palette, then clicked Save.
- Email, Log a Call, New Event and New Task don't show in the page action menu. They appear under the Activity tab. Standard Chatter actions such as Post and Poll appear under the Chatter tab.

### 6. Creating a global action and adding it to the global actions menu

- Create the action: from Setup, enter Global Actions in Quick Find, click Global Actions, then New Action. Choose Create a Record, target object Campaign, label New Campaign, then Save.
- On the action layout, Maria removed Parent Campaign and added Expected Revenue in Campaign and Campaign Owner, then saved.
- Add it to the menu: in Quick Find enter Publisher and click Publisher Layouts, then click Edit next to Global Layout.
- If the 'Salesforce Mobile and Lightning Experience Actions' section isn't customized, click to override it.
- Under Mobile & Lightning Actions in the palette, drag New Campaign into the section and save. Refresh the browser and open the global actions menu to see it.
- The result is that anyone at Ursa Major Solar can create a campaign from anywhere in Salesforce.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Quick action | A category of action that is either object-specific or global. |
| Object-specific action | An action that lives on an object's page layout and automatically relates records it creates to the record it's used from. |
| Global action | An action that can be put anywhere actions are supported. It is created under Global Actions in Setup and placed on the global publisher layout. |
| Global publisher layout | A layout not tied to an object that populates the global actions menu. Object pages without customized actions inherit its actions. |
| Action layout editor | A tool, like the page layout editor, for choosing the fields users see and fill in when they run an action. |
| Salesforce Mobile and Lightning Experience Actions section | The section of a page layout that controls actions in Lightning Experience and the Salesforce mobile app. |
| Quick Actions in the Salesforce Classic Publisher | The section of a page layout that controls actions in Salesforce Classic. |
| Create a Record action | An action type that creates a record of a chosen target object. |
| Log a Call action | An action type that lets users enter notes about calls, meetings or other interactions related to a record. |
| Send Email action | An object-specific action available only on cases. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how actions help users and why to ask users what they need.
- [ ] Distinguish object-specific actions from global actions.
- [ ] List the object-specific action types, and remember that Send Email is cases only.
- [ ] Know that global actions live on the global publisher layout, which feeds the global actions menu.
- [ ] Create an object-specific action: Object Manager, Buttons, Links, and Actions, New Action.
- [ ] Explain required fields on the action layout and what happens if you remove one.
- [ ] Know the two action sections on a page layout and what overriding the defaults does.
- [ ] Know that actions appear in the order listed on the layout.
- [ ] Know where activity and Chatter actions appear.
- [ ] Create a global action and add it through Publisher Layouts, then Global Layout.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How do custom actions help your users?

- [ ] A. By allowing them to create custom objects
- [ ] B. By giving them more ways to view and edit records
- [ ] C. By making it fast and easy to interact with information in your org
- [ ] D. A and B
- [x] **E. B and C** ✅

**Answer:** E

> [!TIP]
>
> **Why:** Custom actions give users more ways to view, create and edit records, and they make interacting with org information fast and easy. Actions don't let users create custom objects, so A is wrong. That makes B and C correct.

### Question 2

What’s the main difference between object-specific actions and global actions?

- [x] **A. Object-specific actions have automatic relationships to other records, and global actions don't.** ✅
- [ ] B. Global actions perform actions outside of Salesforce, and object-specific actions only perform actions inside Salesforce.
- [ ] C. Object-specific actions perform actions only on specific objects.
- [ ] D. You can use object-specific actions wherever actions are supported in Salesforce.

**Answer:** A

> [!TIP]
>
> **Why:** Object-specific actions are tied to an object's record context, so records they create are automatically related to it. Global actions have no such relationship. Global actions can be used wherever actions are supported, so option D describes global actions, not object-specific ones. Neither type acts outside Salesforce.

### Question 3

Where do global actions live?

- [ ] A. On each object's page layout
- [x] **B. On the global publisher layout** ✅
- [ ] C. In the Classic sidebar only
- [ ] D. On the Home tab layout

**Answer:** B

> [!TIP]
>
> **Why:** Global actions live on the global publisher layout, which isn't associated with an object and populates the global actions menu.

### Question 4

Maria creates a New Energy Audit action on Account and a user runs it from the Acme account. What is the result?

- [ ] A. The audit record is created with no relationship to Acme
- [x] **B. The audit record is automatically associated with Acme** ✅
- [ ] C. The action only works from the global actions menu
- [ ] D. The user must pick the account manually

**Answer:** B

> [!TIP]
>
> **Why:** Object-specific actions have automatic relationships to the record they're launched from, so the new audit is tied to Acme.

### Question 5

What happens if you remove a required field from an action layout?

- [ ] A. Nothing, because required fields are optional on actions
- [x] **B. Users can't successfully complete the action** ✅
- [ ] C. The field moves to the page layout
- [ ] D. The action becomes global

**Answer:** B

> [!TIP]
>
> **Why:** Required fields (red asterisk) are added by default. If you remove one, users can't complete the action, such as creating the record.

### Question 6

Which are valid object-specific action types? Select all that apply.

- [x] **A. Create** ✅
- [x] **B. Update a Record** ✅
- [x] **C. Log a Call** ✅
- [ ] D. Send Email on any object

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Create, Update a Record and Log a Call are object-specific action types, as are custom actions. Send Email is available only on cases, so D is wrong.

### Question 7

After you override the defaults in the 'Salesforce Mobile and Lightning Experience Actions' section, what must you do for a standard or custom button to appear on the Lightning page?

- [ ] A. Nothing, because buttons still come from the button sections
- [x] **B. Include the button in that section as an action** ✅
- [ ] C. Create a global action for it
- [ ] D. Add it to the Classic Publisher section

**Answer:** B

> [!TIP]
>
> **Why:** Once you override the defaults, any standard or custom buttons you want on the Lightning page must be included in that section as actions.

### Question 8

What happens if an object page layout isn't customized with actions?

- [ ] A. No actions appear
- [x] **B. Actions are inherited from the global publisher layout** ✅
- [ ] C. Only Classic actions appear
- [ ] D. Actions are inherited from the Account layout

**Answer:** B

> [!TIP]
>
> **Why:** Object record pages without customized actions inherit actions from the global publisher layout.

### Question 9

Where do Email, Log a Call, New Event and New Task appear on a record page in Lightning Experience?

- [ ] A. In the page-level action menu
- [ ] B. In the global actions menu only
- [x] **C. Under the Activity tab** ✅
- [ ] D. Under the Chatter tab

**Answer:** C

> [!TIP]
>
> **Why:** These actions are associated with activities, so they appear under the Activity tab. Standard Chatter actions such as Post and Poll appear under the Chatter tab.

### Question 10

Which steps add a New Campaign global action to the global actions menu? Select all that apply.

- [x] **A. Create the action under Global Actions in Setup** ✅
- [x] **B. Open Publisher Layouts and edit the Global Layout** ✅
- [x] **C. Drag the action from Mobile & Lightning Actions into the Salesforce Mobile and Lightning Experience Actions section** ✅
- [ ] D. Add the action to the Account page layout

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You create the global action, edit the Global Layout under Publisher Layouts, override the section if needed and drag the action in. The Account page layout is for object-specific actions.

### Question 11

Which action type is available only on cases?

- [ ] A. Log a Call
- [x] **B. Send Email** ✅
- [ ] C. Create a Record
- [ ] D. Update a Record

**Answer:** B

> [!TIP]
>
> **Why:** The simplified Send Email action is available only on cases. It works in Classic, Lightning Experience and the Salesforce mobile app.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | E |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, B, C |
| 7 | B |
| 8 | B |
| 9 | C |
| 10 | A, B, C |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Empower Your Users with Quick Actions](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_actions)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **6️⃣ Create Custom Buttons and Links**](../06-create-custom-buttons-and-links/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
