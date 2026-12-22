# Lightning Experience Customization

> [!NOTE]
>
> Study guide for the Trailhead module [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization) · 7 sections · 67 quiz questions · ~3 hrs · +2,700 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **2️⃣ Object Relationships Overview**](../02-object-relationships-overview/README.md) · [↪️ Next **4️⃣ Customize a Salesforce Object**](../04-customize-a-salesforce-object/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Set Up Your Org](01-set-up-your-org/README.md) · 9 questions
   - This unit follows Maria Jimenez, the admin at Ursa Major Solar, as she builds an Energy Audit custom object in Salesforce. Ursa Major Solar is a growing Southwest-based supplier of solar components and systems with about 200 employees. It is expanding into personalized energy assessments and needs somewhere to track the results. You learn the business value of custom objects and fields. You create a custom object, a custom tab and five custom fields. You then enter sample records and turn on feed tracking. The Energy Audit object is reused in later units of the badge, so the setup has to be right. The unit ends with a hands-on challenge worth 500 points. It takes about 30 minutes.
2. [2️⃣ Create and Customize Agentforce 360 Platform Apps](02-create-and-customize-agentforce-360-platform-apps/README.md) · 9 questions
   - This unit explains what a Lightning app is, how to manage apps in the Lightning Experience App Manager, what the Visible in Lightning Experience column means, how to create a custom-branded Lightning app (the Energy Consultations example for Ursa Major Solar), and best practices for planning apps for your org. It takes about 20 minutes. The app you build here is used in a challenge in a later unit, so build it in your own Trailhead playground.
3. [3️⃣ Create and Customize List Views](03-create-and-customize-list-views/README.md) · 10 questions
   - This unit shows how to create and customize list views in Lightning Experience, following Erin Donaghue, a sales rep at Ursa Major Solar. You create a list view, add filters, choose which columns display, sort and edit records inline, and add a list view chart to visualize data. It ends with a hands-on challenge: create an Opportunity list view named High Probability Opportunities. Users can do all of this themselves without an admin.
4. [4️⃣ Customize Record Highlights with Compact Layouts](04-customize-record-highlights-with-compact-layouts/README.md) · 9 questions
   - This unit explains how compact layouts control the key fields users see at a glance on a record. You learn what compact layouts do, where they appear (the highlights panel, expanded lookup cards, the activity timeline details, and the Salesforce mobile app), and how to create a custom compact layout for the Energy Audit custom object and make it the primary compact layout. The hands-on challenge asks you to build a compact layout for Opportunity.
5. [5️⃣ Customize Record Page Components and Fields](05-customize-record-page-components-and-fields/README.md) · 9 questions
   - This unit shows how to customize a Lightning Experience record page using two tools: the Lightning App Builder and the page layout editor. You follow Maria at Ursa Major Solar as she builds an Energy Audit record page for her sales team. You upgrade the Record Detail component to Dynamic Forms, rearrange fields, add the Files related list in the page layout editor, activate the page for a profile, app and form factors, and then view the result. The unit ends with a hands-on challenge on the Contact record page.
6. [6️⃣ Create Custom Buttons and Links](06-create-custom-buttons-and-links/README.md) · 10 questions
   - This unit explains how to create custom buttons and links in Lightning Experience and add them to page layouts. Custom buttons and links connect users to external URLs, Visualforce pages, your intranet, or back-office systems, and they can pass Salesforce data to the target through merge fields. There are three types: list buttons (on related lists), detail page links (in the Links section of the record details) and detail page buttons (in the actions menu of the highlights panel). In every case you define the button or link in Object Manager under Buttons, Links, and Actions, and then add it to the page layout so that users can see it.
7. [7️⃣ Empower Your Users with Quick Actions](07-empower-your-users-with-quick-actions/README.md) · 11 questions
   - This unit explains how quick actions let users do tasks fast, such as creating records, logging calls and sending email. It covers the two kinds of quick actions: object-specific actions and global actions. You follow Maria at Ursa Major Solar as she creates a New Energy Audit object-specific action and adds it to the Account page layout. She then creates a New Campaign global action and adds it to the global publisher layout, which populates the global actions menu in Lightning Experience.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Set Up Your Org

- [ ] I can explain the business value of custom objects and fields.
- [ ] I can create the Energy Audit custom object with the right labels and Allow Search.
- [ ] I know a custom tab is needed before an object can be added to an app.
- [ ] I can create the five custom fields with the right types and settings.
- [ ] I can enter Energy Audit records from the App Launcher.
- [ ] I can enable feed tracking on the Energy Audit object and choose its fields.

### Create and Customize Agentforce 360 Platform Apps

- [ ] I can describe the benefits of Lightning apps: the navigation bar, quick access to records and lists, App Launcher switching, and branding.
- [ ] I can list what can go in a Lightning app: standard and custom objects, Visualforce, Lightning component and web tabs, Canvas apps via Visualforce tabs, Lightning page tabs, and utilities.
- [ ] I know the App Manager is in Setup and what it is used for.
- [ ] I can explain the Visible in Lightning Experience column.
- [ ] I can create a Lightning app with name, description, image, color, navigation items and profile assignment.
- [ ] I remember the image rules: JPG, PNG, BMP or GIF, under 5 MB, 128 by 128 pixels best.
- [ ] I can state two planning best practices: talk to users, and prioritize or trim the navigation items per group.

### Create and Customize List Views

- [ ] I can create a list view from the Accounts tab and set its visibility.
- [ ] I can add filters with a field, operator and value, and stack several filters.
- [ ] I can use Select Fields to Display to add and remove columns.
- [ ] I know how to sort by a column and what the arrow means.
- [ ] I know the pencil and lock icons for inline editing.
- [ ] I can create a list view chart and explain aggregate type, aggregate field and grouping field.
- [ ] I know a chart is tied to the object and not to one list view, and that Recently Viewed is excluded.
- [ ] I can build the High Probability Opportunities list view for the challenge.

### Customize Record Highlights with Compact Layouts

- [ ] I can describe where compact layouts appear (highlights panel, lookup card, activity timeline, mobile app).
- [ ] I know the first field displays at the top in bold.
- [ ] I know new custom objects use a system default compact layout containing only the object name.
- [ ] I can create a compact layout from Object Manager > object > Compact Layouts > New.
- [ ] I know I must use Compact Layout Assignment > Edit Assignment to make a layout primary.
- [ ] I know to change display density if changes do not show.
- [ ] I know Dynamic Forms and the Dynamic Highlights Panel offer more control.
- [ ] I can complete the Opportunity compact layout challenge.

### Customize Record Page Components and Fields

- [ ] Explain what the App Builder controls and what the page layout editor controls.
- [ ] Describe the parts of a record page: record highlights, Related tab, Details tab.
- [ ] Edit a record page and set its label and API name.
- [ ] Upgrade a Record Detail component with the Dynamic Forms wizard.
- [ ] Add the Files related list to a page layout.
- [ ] Name the four activation options.
- [ ] Assign a page to an app, form factor, record type, and profile.
- [ ] Remember the challenge: Contact page, Dynamic Forms, replace Notes & Attachments with Files, activate as org default for desktop and phone.

### Create Custom Buttons and Links

- [ ] I can name the three types of custom buttons and links and say where each appears.
- [ ] I can create a button or link in Object Manager under Buttons, Links, and Actions.
- [ ] I can use merge fields such as `{!Account.Name}` in a URL.
- [ ] I can add a list button to a related list on a page layout.
- [ ] I can add a detail page link to the Custom Links section and set it to Detail Page.
- [ ] I can add a detail page button to the Custom Buttons area of a page layout.
- [ ] I know that detail page links do not work on Dynamic Forms pages.
- [ ] I know how to fix a custom button missing from the actions menu.

### Empower Your Users with Quick Actions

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

## 🔗 Source

- [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **2️⃣ Object Relationships Overview**](../02-object-relationships-overview/README.md) · [↪️ Next **4️⃣ Customize a Salesforce Object**](../04-customize-a-salesforce-object/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
