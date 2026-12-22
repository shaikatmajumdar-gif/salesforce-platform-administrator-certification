# Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App

> [!NOTE]
>
> Section 3 of 7 · Module [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder) · original page: [Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_recordpage)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to use the Lightning App Builder to build a custom record page for an object (an Opportunity page in the walkthrough) that works in Lightning Experience on desktop and in the Salesforce mobile app. You pick a template, drag in components such as the Highlights Panel, Path, Chatter and Tabs, configure the tabs, then activate the page for your users. Activation can be the org default, an app default, an app/record type/profile assignment, or a form factor assignment. The hands-on challenge has you build a New Account Page (API name `New_Account_Page`) and make it the org default for desktop and phone.

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **2️⃣ Build a Custom Home Page for Agentforce 360 Platform**](../02-build-a-custom-home-page-for-agentforce-360-platform/README.md) · [↪️ Next **4️⃣ Get Started With Dynamic Forms**](../04-get-started-with-dynamic-forms/README.md)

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

### 1. Customizing record pages

- Use the Lightning App Builder to add, remove, or reorder components on a record page, giving users a customized view of each object's records.
- You can assign a customized record page to specific Lightning apps, so users see a page tailored to the app they are working in.
- You can create a custom record page from scratch using a template, clone another custom record page, or edit an existing page.
- Unlike the Home page, custom record pages are supported in Lightning Experience on desktop and also in the Salesforce mobile app.

### 2. Creating a custom record page (Opportunity walkthrough)

- From Setup, enter App Builder in Quick Find and select Lightning App Builder, then click New, select Record Page, and step through the wizard.
- Label the page New Opportunity Page and choose Opportunity as the object. Typing in the Object field filters the list.
- Choose the Header, Subheader, Right Sidebar template. The components pane shows the standard components available for the object plus any custom components installed in your org.
- From the settings menu, select Always show icons. The palette icons show which form factors each component supports. For example, Chatter Feed shows on desktop and in the mobile app, but Chatter Publisher is desktop only.
- Drag the Highlights Panel into the top region. Click See How It Works in the properties pane to see where its content comes from.
- Add the Path component under the highlights panel, a Chatter component in the lower right region, and a Tabs component in the lower left region.
- The Tabs component comes with default tabs. Click Add Tab in the details pane to add more. A new tab defaults to Details, so change its label.
- To rename a tab, click it, then choose Custom from the Tab Label dropdown (it may be at the top of the list) and enter a label such as Recent Items. Click Done.
- Select the Details tab on the canvas and drag a Record Detail component into the green highlighted area under it. Add Related Lists to the Related tab, Activities to the Activity tab, and the Recent Items component to the Recent Items tab.
- You cannot drag tabs on the canvas to reorder them. Select the Tabs component and change the order in the properties pane (here: Details, Activity, Recent Items, Related).
- Click Save, then Activate.

### 3. Activating the page

- There are four activation options: make it the org default for the object; make it the default object record page for specific Lightning apps; assign it to a combination of Lightning apps, record types, and profiles; or assign it to a form factor such as desktop or phone.
- Form factor assignment lets you build mobile-only pages with just what field users need and desktop-only pages for users at PCs or laptops.
- In the walkthrough, use the App, Record Type, and Profile tab, click Assign to Apps, Record Types, and Profiles, and step through the wizard. Assign to the Sales app, the Desktop and phone form factor, the Master record type, and the System Administrator profile.
- Review the assignments (the New Page column shows New Opportunity Page), then click Save.
- To deactivate: click Activation, open the App, Record Type, and Profile tab, and click Remove Assignments.

### 4. Challenge summary

- Create a Record Page labeled New Account Page for Account, using the Header and Right Sidebar template, with API name `New_Account_Page`.
- Add a Highlights Panel and a Tabs component. Add the Activity tab. Put Activities in the Activity tab, Record Detail in the Details tab, and Related Lists in the Related tab.
- Activate the page, assign it as the org default, and make it available to both desktop and phone users.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning App Builder | The point-and-click tool in Setup for building Lightning pages, including record pages, by dragging components onto a template. |
| Record page | A Lightning page that shows the details of a single record of an object. You can customize it for desktop and the Salesforce mobile app. |
| Template | The page layout structure with regions that you choose when creating a page, for example Header, Subheader, Right Sidebar. |
| Highlights Panel | A component placed at the top of a record page that shows key record information. |
| Path | A component that shows the stages of a process, such as opportunity stages, on the record page. |
| Tabs component | A component that organizes other components into tabs such as Details, Activity, and Related. Its tabs are added, labeled, and reordered in the properties pane. |
| Form factor | The type of device used to view a page, such as desktop or phone. |
| Activation | Making a page visible to users as the org default, an app default, or an assignment by app, record type, profile, or form factor. |
| Remove Assignments | The option on the App, Record Type, and Profile tab of Activation that deactivates a page's assignments. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can open Lightning App Builder from Setup and start a new Record Page.
- [ ] I can choose an object and a template and name the page.
- [ ] I can add Highlights Panel, Path, Chatter, and Tabs components.
- [ ] I can add, relabel (Custom), and reorder tabs in the properties pane.
- [ ] I know which components support which form factors (Always show icons).
- [ ] I can list the four activation options.
- [ ] I can assign a page to an app, record type, profile, and form factor.
- [ ] I can deactivate a page with Remove Assignments.
- [ ] I can complete the New Account Page challenge with API name `New_Account_Page` as the org default for desktop and phone.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which tool do you use to create a custom record page for Lightning Experience and the Salesforce mobile app?

- [ ] A. Schema Builder
- [x] **B. Lightning App Builder** ✅
- [ ] C. Process Builder
- [ ] D. Page Layout editor only

**Answer:** B

> [!TIP]
>
> **Why:** The Lightning App Builder is where you create record pages by choosing a template and adding components. The other options are not used for this.

### Question 2

Which of the following are valid activation options for a custom record page?

- [x] **A. Org default for the object** ✅
- [x] **B. Default record page for specific Lightning apps** ✅
- [x] **C. Combination of apps, record types, and profiles** ✅
- [x] **D. Assignment to a form factor such as desktop or phone** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are activation options listed in the unit.

### Question 3

How do you change the order of tabs in a Tabs component?

- [ ] A. Drag the tabs on the canvas
- [x] **B. Change the order in the properties pane of the Tabs component** ✅
- [ ] C. Clone the page
- [ ] D. You cannot reorder tabs

**Answer:** B

> [!TIP]
>
> **Why:** Tabs can't be dragged on the canvas. You adjust their order in the properties pane.

### Question 4

Which component is supported on desktop only, not in the Salesforce mobile app, according to the unit?

- [ ] A. Chatter Feed
- [x] **B. Chatter Publisher** ✅
- [ ] C. Highlights Panel
- [ ] D. Tabs

**Answer:** B

> [!TIP]
>
> **Why:** The unit says Chatter Feed shows on both desktop and mobile, but Chatter Publisher is supported on desktop only. The palette icons show form factor support.

### Question 5

How do you give a newly added tab a name other than the default Details label?

- [ ] A. Delete the Tabs component and recreate it
- [x] **B. Select Custom in the Tab Label dropdown and enter a label** ✅
- [ ] C. Rename the object
- [ ] D. Edit the tab in Object Manager

**Answer:** B

> [!TIP]
>
> **Why:** Select the tab, choose Custom from the Tab Label dropdown, and type a label such as Recent Items.

### Question 6

How do you deactivate a custom page that was assigned by app, record type, and profile?

- [ ] A. Delete the Lightning App
- [x] **B. Click Activation, open the App, Record Type, and Profile tab, and click Remove Assignments** ✅
- [ ] C. Change the template
- [ ] D. Rename the page

**Answer:** B

> [!TIP]
>
> **Why:** Remove Assignments on the App, Record Type, and Profile tab of Activation removes the page's assignments.

### Question 7

How do custom record pages differ from the Home page in terms of device support?

- [ ] A. Record pages work only on desktop
- [x] **B. Record pages work on desktop and in the Salesforce mobile app** ✅
- [ ] C. Home pages work in mobile but record pages do not
- [ ] D. There is no difference

**Answer:** B

> [!TIP]
>
> **Why:** The unit says that unlike the Home page, custom record pages are supported in Lightning Experience on desktop and in the Salesforce mobile app.

### Question 8

In the walkthrough, which values are used in the assignment wizard?

- [ ] A. Service app, Desktop only, Master record type, Standard User profile
- [x] **B. Sales app, Desktop and phone, Master record type, System Administrator profile** ✅
- [ ] C. Any app, Phone only, any record type, any profile
- [ ] D. Sales app, Desktop only, Master record type, System Administrator profile

**Answer:** B

> [!TIP]
>
> **Why:** The page is assigned to the Sales app, Desktop and phone form factor, Master record type, and System Administrator profile so you can view it on both desktop and phone.

### Question 9

In which ways can you start a custom record page?

- [x] **A. From scratch using a template** ✅
- [x] **B. Clone another custom record page** ✅
- [x] **C. Edit an existing page** ✅
- [ ] D. Import from a CSV file

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You can create it from scratch with a template, clone a custom page, or edit an existing page. CSV import isn't an option.

### Question 10

What does the challenge require for the New Account Page?

- [x] **A. Make it the org default and available to desktop and phone** ✅
- [ ] B. Assign it only to the System Administrator profile on phone
- [ ] C. Leave it inactive
- [ ] D. Use the Header, Subheader, Right Sidebar template

**Answer:** A

> [!TIP]
>
> **Why:** The challenge says to activate the page, assign it as the org default, and make it available to both desktop and phone. It uses the Header and Right Sidebar template.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B, C, D |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_recordpage)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **2️⃣ Build a Custom Home Page for Agentforce 360 Platform**](../02-build-a-custom-home-page-for-agentforce-360-platform/README.md) · [↪️ Next **4️⃣ Get Started With Dynamic Forms**](../04-get-started-with-dynamic-forms/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
