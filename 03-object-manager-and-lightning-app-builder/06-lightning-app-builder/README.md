# Lightning App Builder

> [!NOTE]
>
> Study guide for the Trailhead module [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder) · 7 sections · 69 quiz questions · ~2 hrs 50 mins · +3,100 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **5️⃣ Notes on Changing Custom Field Types**](../05-notes-on-changing-custom-field-types/README.md) · [↪️ Next **7️⃣ Formulas and Validations**](../07-formulas-and-validations/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with the Lightning App Builder](01-get-started-with-the-lightning-app-builder/README.md) · 10 questions
   - This unit introduces the Lightning App Builder, a point-and-click tool for creating custom pages for Lightning Experience and the Salesforce mobile app. You learn what you can build with it, how a Lightning page differs from a Lightning component, what each part of the user interface does, and the three Lightning page types covered here: app page, Home page and record page. Editing a Lightning app from the App Manager in Setup also opens the Lightning App Builder, where you manage the app's settings.
2. [2️⃣ Build a Custom Home Page for Agentforce 360 Platform](02-build-a-custom-home-page-for-agentforce-360-platform/README.md) · 10 questions
   - This unit shows how to build a custom Lightning Experience Home page in Lightning App Builder and roll it out to users. You create a Home page from the Standard Home Page template, rearrange standard components (Assistant, Performance, Today's Events, Key Deals, Today's Tasks), save it, activate it, and assign it to an app and profile combination (the Sales app and the System Administrator profile). You also learn the three activation options (org default, app default, app and profile) and the difference between a page copied from the standard page and one created from scratch. The challenge asks you to build a Home page labeled Sales Home (API name `Sales_Home`) and assign it to the Sales app and the Custom: Sales Profile profile. Use a brand-new Trailhead Playground, because an existing org can cause problems completing the badge.
3. [3️⃣ Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App](03-build-a-custom-record-page-for-agentforce-360-platform-and-s/README.md) · 10 questions
   - This unit shows how to use the Lightning App Builder to build a custom record page for an object (an Opportunity page in the walkthrough) that works in Lightning Experience on desktop and in the Salesforce mobile app. You pick a template, drag in components such as the Highlights Panel, Path, Chatter and Tabs, configure the tabs, then activate the page for your users. Activation can be the org default, an app default, an app/record type/profile assignment, or a form factor assignment. The hands-on challenge has you build a New Account Page (API name `New_Account_Page`) and make it the org default for desktop and phone.
4. [4️⃣ Get Started With Dynamic Forms](04-get-started-with-dynamic-forms/README.md) · 10 questions
   - This unit introduces Dynamic Forms, a Lightning App Builder feature that breaks the monolithic Record Detail component into individual field and section components. You can place these components anywhere on a Lightning record page, including in tabs and accordion sections, and control them with visibility rules. The unit walks through migrating an Opportunity record page with the migration wizard, adding the missing required field, trimming and reorganizing fields into a More Details tab, adding cross-object fields from a lookup, and replacing the Highlights Panel with the Dynamic Highlights Panel. It ends with a hands-on challenge on the Account page, including enabling Dynamic Forms on mobile.
5. [5️⃣ Add Visibility Rules for Dynamic Pages](05-add-visibility-rules-for-dynamic-pages/README.md) · 10 questions
   - This unit shows how to use visibility rules in the Lightning App Builder to make Lightning record pages dynamic. You add filter conditions and filter logic to components, fields and field sections so they appear only when criteria are met. Criteria can be field values, the device (form factor), the user's profile, or the user's permissions. You build the rules on the Opportunity record page from the previous units. You then test them on desktop and in the Salesforce mobile app. The unit ends with a challenge: add a Rich Text component that says "HOT ACCOUNT" and shows only when Rating equals Hot.
6. [6️⃣ Build an App Lightning Page](06-build-an-app-lightning-page/README.md) · 9 questions
   - This unit shows you how to build a Lightning app page in Lightning App Builder and make it available to users in Lightning Experience and the Salesforce mobile app. You create a page called Top Accounts and Opportunities from the Two Regions template. You add a List View component and a Recent Items component, and you add global actions to the page. You then activate the page, which sets its tab label, icon, visibility and navigation position. Finally, you test it in Lightning Experience and in the mobile app. The unit ends with a hands-on challenge: build an app page named MyData.
7. [7️⃣ Work with Custom Lightning Components](07-work-with-custom-lightning-components/README.md) · 10 questions
   - This unit shows how to add a custom Lightning component to a Lightning page built in the Lightning App Builder, and how to preview the result in the Salesforce mobile app and in Lightning Experience on desktop. Building a custom component takes programming skills (Lightning Web Components). Installing an existing component, for example from the AgentExchange, does not. You install a provided Opportunity Alert component by package ID, add it to the Top Accounts and Opportunities app page, set its properties, save, and test it on mobile and desktop. The unit takes about 30 minutes. The hands-on challenge asks you to add the ContactsToday custom Lightning component to your MyData Lightning page.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with the Lightning App Builder

- [ ] I can explain what the Lightning App Builder is and what you can build with it.
- [ ] I can explain the difference between a Lightning page and a Lightning component.
- [ ] I can name the three kinds of components: standard, custom and third-party on AgentExchange.
- [ ] I can name the five parts of the UI and what each does.
- [ ] I know that the template controls regions and device display.
- [ ] I can describe app, Home and record pages and where each is supported.
- [ ] I know that Home pages are Lightning Experience only.

### Build a Custom Home Page for Agentforce 360 Platform

- [ ] I can name three ways to create a custom Home page.
- [ ] I can explain the difference between a copy of the standard page and a page created from scratch.
- [ ] I can list the steps to open Lightning App Builder and create a Home page from the Standard Home Page template.
- [ ] I know that a page must be activated, not just saved, before users can see it.
- [ ] I can name the three activation options: org default, app default, and app and profile.
- [ ] I can walk through assigning a page to the Sales app and a profile.
- [ ] I remember the challenge values: label Sales Home, API name `Sales_Home`, components Performance, Assistant, Today's Tasks and Key Deals, and assignment to the Sales app and Custom: Sales Profile.
- [ ] I know to use a brand-new Trailhead Playground.

### Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App

- [ ] I can open Lightning App Builder from Setup and start a new Record Page.
- [ ] I can choose an object and a template and name the page.
- [ ] I can add Highlights Panel, Path, Chatter, and Tabs components.
- [ ] I can add, relabel (Custom), and reorder tabs in the properties pane.
- [ ] I know which components support which form factors (Always show icons).
- [ ] I can list the four activation options.
- [ ] I can assign a page to an app, record type, profile, and form factor.
- [ ] I can deactivate a page with Remove Assignments.
- [ ] I can complete the New Account Page challenge with API name `New_Account_Page` as the org default for desktop and phone.

### Get Started With Dynamic Forms

- [ ] Explain how Dynamic Forms pages differ from standard record pages.
- [ ] List the benefits of Dynamic Forms.
- [ ] Describe the two ways to start using Dynamic Forms.
- [ ] Know how to find Upgrade Now and run the migration wizard.
- [ ] Remember that universally required fields missing from the layout must be added manually.
- [ ] Explain why the Record Detail component is removed after migration.
- [ ] Know that the App Builder preview always shows Comfy density.
- [ ] Move field sections into tabs and use custom labels.
- [ ] Add cross-object fields by drilling into arrow-marked lookup fields.
- [ ] Replace the Highlights Panel with the Dynamic Highlights Panel (up to 12 fields, configurable actions).
- [ ] Know which objects don't support Dynamic Forms and how to tell.
- [ ] Review the Account page challenge requirements, including enabling Dynamic Forms on mobile.

### Add Visibility Rules for Dynamic Pages

- [ ] I can add a filter to a component in the Lightning App Builder using Field, Operator, and Value.
- [ ] I can set a Device filter so a component appears only on phones.
- [ ] I can use Any filters are true versus All filters are true.
- [ ] I can explain how field rules differ from field section rules (dynamic vs. evaluated after save).
- [ ] I can recognize the eyeball icon for visibility filters.
- [ ] I can warn about empty regions when all components in them are hidden.
- [ ] I can explain why the Activity tab is missing on mobile.
- [ ] I can build the HOT ACCOUNT challenge filter: Record Field, Rating, Equal, Hot.

### Build an App Lightning Page

- [ ] I can open Lightning App Builder and create an App Page from a template.
- [ ] I can configure List View properties: object, filter and number of records.
- [ ] I can configure Recent Items: custom label and Selected objects.
- [ ] I know that only global actions can be added to an app page.
- [ ] I can activate the page, set its label, icon and visibility, and add it to the Sales app.
- [ ] I know why second position is used in Lightning Experience navigation.
- [ ] I can add the page to the Mobile Navigation Menu and move it under Today.
- [ ] I can test the page in Lightning Experience and in the mobile app.
- [ ] I know the MyData challenge requirements.

### Work with Custom Lightning Components

- [ ] I can explain why creating a custom component needs programming skills but installing one does not.
- [ ] I can install a package using its package ID and the Install for Admins Only option.
- [ ] I know that custom components must be configured to appear in the Lightning Components pane.
- [ ] I can add Opportunity Alert above List View and set its properties.
- [ ] I know how to preview a page in the Salesforce mobile app and on desktop.
- [ ] I know the challenge prerequisite and task (ContactsToday on the MyData page).


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **5️⃣ Notes on Changing Custom Field Types**](../05-notes-on-changing-custom-field-types/README.md) · [↪️ Next **7️⃣ Formulas and Validations**](../07-formulas-and-validations/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
