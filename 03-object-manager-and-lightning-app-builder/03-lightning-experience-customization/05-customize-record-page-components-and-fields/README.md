# Customize Record Page Components and Fields

> [!NOTE]
>
> Section 5 of 7 · Module [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization) · original page: [Customize Record Page Components and Fields](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_page_layouts)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to customize a Lightning Experience record page using two tools: the Lightning App Builder and the page layout editor. You follow Maria at Ursa Major Solar as she builds an Energy Audit record page for her sales team. You upgrade the Record Detail component to Dynamic Forms, rearrange fields, add the Files related list in the page layout editor, activate the page for a profile, app and form factors, and then view the result. The unit ends with a hands-on challenge on the Contact record page.

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **4️⃣ Customize Record Highlights with Compact Layouts**](../04-customize-record-highlights-with-compact-layouts/README.md) · [↪️ Next **6️⃣ Create Custom Buttons and Links**](../06-create-custom-buttons-and-links/README.md)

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

### 1. Learning objectives

- Create, customize, and manage Lightning pages.
- Use the Lightning App Builder.
- Assign a Lightning page to a profile.

### 2. Lightning App Builder vs. page layout editor

- Most pages in Lightning Experience, such as the Home page and record pages, are Lightning pages. A Lightning page is a collection of components arranged in regions.
- The Lightning App Builder controls which components appear on Lightning pages, lets you create custom Lightning pages for different apps and users, and controls which fields appear on record pages.
- The page layout editor controls which related lists and custom links users see, which standard and custom buttons appear on records and related lists, and which quick actions appear on the page.
- In short, the App Builder handles page structure, component position, and record detail fields. The page layout editor handles buttons, links, actions, and related lists.

### 3. Parts of a record page

- Record highlights show key fields. You customize them with compact layouts. The area also holds buttons and actions.
- The Related tab contains related lists, which are lists of other records associated with the record. For example, an account can have related contacts and opportunities.
- The Details tab shows information about the record, such as fields and links.

### 4. Creating a custom Lightning record page

- When a custom object is created, a system default record page is created too. Until you create a custom page, everyone sees that default.
- Open a record, click the gear icon, and select Edit Page. The page opens in the Lightning App Builder.
- In the page properties, set the Label (Energy Audit Record Page for Sales) and the API Name (`Energy_Audit_Record_Page_for_Sales`).
- On the Details tab, the Record Detail component shows all fields in one non-customizable block. Click Upgrade Now in the properties pane to start the Dynamic Forms migration wizard.
- Dynamic Forms migrates fields and sections from the existing layout into individual components. You can then add, remove, and move them like other page components. Users see only the fields and sections they need.
- In the wizard, select the page layout as the source (Energy Audit Layout) and click Finish.
- After the migration you can drag fields, for example Audit Notes to the right column above Owner, Type of Installation above Audit Notes, and Account below Energy Audit Name.
- Click Save. Choose Not Yet if the page is not ready to activate, because activation makes it available to users.

### 5. Customizing related lists

- Related lists are managed in the page layout editor, not the App Builder.
- A custom object has no related lists by default.
- Steps: in the App Builder click Back, then Setup from the gear menu. Go to Object Manager, Energy Audit, Page Layouts, Energy Audit Layout, then scroll to Related Lists.
- Click Related Lists in the palette at the top and drag the Files element into the Related Lists section. Files lets reps add files to a record and see the files associated with it.
- Click Quick Save, then Yes.

### 6. Activating the page

- Open Lightning App Builder from Setup (Quick Find: App Builder), click Edit next to the page, then click Activation.
- There are four activation options. You can make the page the org default for the object. You can make it the default record page for specific Lightning apps. You can assign it to a combination of apps, record types, and profiles. You can assign it to a form factor such as desktop or phone.
- In the example, use the App, Record Type, and Profile tab and click Assign to Apps, Record Types, and Profiles.
- Maria assigns the page to the Energy Consultations app, the Desktop and phone form factor, the Master record type, and the Custom: Sales Profile. The System Administrator profile is added only because the learner is logged in as an admin and needs to see the page.
- Review the New Page column, which shows the page being activated, then click Save.

### 7. Viewing the result and the challenge

- Open an Energy Audit record from the App Launcher. You may need to refresh. The Details tab is more condensed, and the Related tab shows the Files related list.
- Challenge: from a contact record choose Edit Page and upgrade to Dynamic Forms using the Contact Layout as the field source. Fax, Other Phone, and Home Phone are the fields named in the challenge.
- Also in the challenge, remove Notes & Attachments from the Contact Layout page layout and replace it with Files. Then save and activate as the org default for both desktop and phone.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning page | A page in Lightning Experience made up of components arranged in regions, such as the Home page or a record page. |
| Lightning App Builder | The tool used to customize page structure, component placement, and record detail fields, and to create custom Lightning pages. |
| Page layout editor | The tool that controls related lists, custom links, buttons, and quick actions on a record page. |
| Dynamic Forms | A feature that migrates fields and sections from a page layout into individual components that you configure in the App Builder. |
| Related list | A list of other records associated with the record you are viewing, shown on the Related tab. |
| Activation | The step that makes a Lightning page available to users, by org default, app, record type, profile, or form factor. |
| Form factor | The device type a page is assigned to, such as desktop or phone. |
| Record Detail component | The component showing all object fields in a single non-customizable block until upgraded to Dynamic Forms. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what the App Builder controls and what the page layout editor controls.
- [ ] Describe the parts of a record page: record highlights, Related tab, Details tab.
- [ ] Edit a record page and set its label and API name.
- [ ] Upgrade a Record Detail component with the Dynamic Forms wizard.
- [ ] Add the Files related list to a page layout.
- [ ] Name the four activation options.
- [ ] Assign a page to an app, form factor, record type, and profile.
- [ ] Remember the challenge: Contact page, Dynamic Forms, replace Notes & Attachments with Files, activate as org default for desktop and phone.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which tool do you use to add the Files related list to a record page?

- [ ] A. Lightning App Builder
- [x] **B. Page layout editor** ✅
- [ ] C. Compact layout editor
- [ ] D. Schema Builder

**Answer:** B

> [!TIP]
>
> **Why:** Related lists, buttons, links, and quick actions are controlled by the page layout editor. The App Builder controls components and fields.

### Question 2

What does clicking Upgrade Now on the Record Detail component start?

- [ ] A. The activation wizard
- [x] **B. The Dynamic Forms migration wizard** ✅
- [ ] C. A page layout clone
- [ ] D. A compact layout assignment

**Answer:** B

> [!TIP]
>
> **Why:** Upgrade Now starts the Dynamic Forms migration wizard, which turns the fields and sections from a page layout into individual components.

### Question 3

Which are activation options for a Lightning record page?

- [x] **A. Org default for the object** ✅
- [x] **B. Default for specific Lightning apps** ✅
- [x] **C. Combination of apps, record types, and profiles** ✅
- [x] **D. Form factor such as desktop or phone** ✅
- [ ] E. Assign only to a single user

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The four options are org default, app default, app/record type/profile assignment, and form factor. Assigning to a single user is not an option.

### Question 4

Which tool controls which fields appear on a record page and where components are positioned?

- [x] **A. Lightning App Builder** ✅
- [ ] B. Page layout editor
- [ ] C. Process Builder
- [ ] D. Data Import Wizard

**Answer:** A

> [!TIP]
>
> **Why:** The Lightning App Builder controls components, page structure, and record detail fields (with Dynamic Forms).

### Question 5

Why was the System Administrator profile also assigned in the unit's activation step?

- [ ] A. Sales users require it
- [x] **B. So the learner, logged in as an admin, can see the new page** ✅
- [ ] C. Required for all pages
- [ ] D. To enable phone access

**Answer:** B

> [!TIP]
>
> **Why:** Maria would normally assign only Custom: Sales Profile. The admin profile is added so the learner can see the result.

### Question 6

Why does a new custom object like Energy Audit show no related lists by default?

- [ ] A. Custom objects cannot have related lists
- [x] **B. It has none until you add them in the page layout** ✅
- [ ] C. The App Builder hides them
- [ ] D. They need Dynamic Forms

**Answer:** B

> [!TIP]
>
> **Why:** A custom object has no related lists until you add them, here by dragging Files into the Related Lists section of the page layout.

### Question 7

After saving the new page in the App Builder, what does choosing Not Yet mean?

- [ ] A. The page is deleted
- [x] **B. The page is saved but not activated, so users don't see it** ✅
- [ ] C. The page is active only for admins
- [ ] D. The page is active on phone only

**Answer:** B

> [!TIP]
>
> **Why:** Activating makes the page available to users. Choosing Not Yet saves it without activating it.

### Question 8

Which form factors did Maria assign the page to?

- [ ] A. Desktop only
- [ ] B. Phone only
- [x] **C. Desktop and phone** ✅
- [ ] D. Tablet only

**Answer:** C

> [!TIP]
>
> **Why:** She assigned the Desktop and phone form factor so users can work from desktops and mobile devices.

### Question 9

Which two items can the page layout editor control on a record page?

- [x] **A. Standard and custom buttons** ✅
- [x] **B. Quick actions** ✅
- [ ] C. Which regions the page has
- [ ] D. Page API name

**Answer:** A, B

> [!TIP]
>
> **Why:** The page layout editor controls buttons, quick actions, related lists, and custom links. Page structure and properties are set in the App Builder.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A, B, C, D |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | C |
| 9 | A, B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize Record Page Components and Fields](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_page_layouts)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **4️⃣ Customize Record Highlights with Compact Layouts**](../04-customize-record-highlights-with-compact-layouts/README.md) · [↪️ Next **6️⃣ Create Custom Buttons and Links**](../06-create-custom-buttons-and-links/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
