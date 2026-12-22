# Get Started with the Lightning App Builder

> [!NOTE]
>
> Section 1 of 7 · Module [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder) · original page: [Get Started with the Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_intro)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Lightning App Builder, a point-and-click tool for creating custom pages for Lightning Experience and the Salesforce mobile app. You learn what you can build with it, how a Lightning page differs from a Lightning component, what each part of the user interface does, and the three Lightning page types covered here: app page, Home page and record page. Editing a Lightning app from the App Manager in Setup also opens the Lightning App Builder, where you manage the app's settings.

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [↪️ Next **2️⃣ Build a Custom Home Page for Agentforce 360 Platform**](../02-build-a-custom-home-page-for-agentforce-360-platform/README.md)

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

### 1. Meet the Lightning App Builder

- The Lightning App Builder is a point-and-click tool for creating custom pages for the Salesforce mobile app and Lightning Experience.
- Custom pages put key information in front of users and give them an easy interface to update and add records.
- When you edit a Lightning app from the App Manager in Setup, you open the Lightning App Builder to manage the app's settings. You can update branding, navigation and options, and manage the Lightning pages assigned to that app.

### 2. What you can build

- Single-page apps that drill down into standard pages.
- Dashboard-style apps, for example tracking top sales prospects or key leads for the quarter.
- 'Point' apps that solve one task, such as an expense app where users enter expenses and monitor the ones they've submitted.
- Custom record pages for your objects, tailored to your users.
- Custom Home pages containing the components and features users use most.
- The source describes single-page apps with drill-down, not complex multi-page apps.

### 3. Lightning page vs. Lightning component

- A Lightning page is a custom layout for designing pages for the Salesforce mobile app or Lightning Experience. It is made of regions that contain components.
- The template you choose when creating the page divides it into regions. The template also controls how the page displays on a given device, so the page structure adapts to the device.
- A Lightning component is a compact, configurable and reusable element that you add to a Lightning page in the Lightning App Builder.

### 4. Types of Lightning components

- Standard components are Lightning components built by Salesforce.
- Custom components are Lightning components that you or someone else created. You can configure them to work in the Lightning App Builder.
- Third-party components are available on the AgentExchange, a marketplace for Lightning components. Packages there contain components that are already configured and ready to use in the Lightning App Builder.

### 5. The user interface

- Header (1): shows the page label and has a Pages list of the last 10 pages you modified. You can also return to Setup without saving, or open more help. When you edit an app, the header also shows the app name and an App Settings tab for branding, navigation and the utility bar. In an app context, the Pages list shows all active Lightning pages associated with that app.
- Toolbar (2): cut, copy and paste page content, and undo, redo, save or activate the page. You can also view the page in different formats, refresh the canvas and adjust the canvas size.
- Component palette (3): contains all standard and custom components supported for the page. Click and drag a component to add it. It has a search field, and a button at the bottom opens AgentExchange. On record pages, a Fields tab at the top holds object fields you can add.
- Lightning page canvas (4): where you build the page. Drag components to reorder them.
- Properties pane (5): shows either the overall page properties or the properties of the selected component. Click Page in the breadcrumb to get back to the page properties.

### 6. Lightning page types

- App page: a home page for a third-party app that you can add directly into the Salesforce mobile app and Lightning Experience navigation menus. Users get an app home page with quick access to the most important objects and items.
- Home page: contains features relevant to specific types of users. You assign customized pages to different apps or to app-and-user-profile combinations. Custom Home pages are supported in Lightning Experience only.
- Record page: a customized version of an object's record page. Custom record pages are supported in Lightning Experience and in the Salesforce mobile app.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning App Builder | A point-and-click tool for creating custom pages for Lightning Experience and the Salesforce mobile app. It is also used to manage a Lightning app's settings. |
| Lightning page | A custom layout for pages in Lightning Experience or the Salesforce mobile app, made of regions that contain components. |
| Lightning component | A compact, configurable, reusable element that you add to a Lightning page. |
| Template | The choice made when creating a page that divides it into regions and controls how it displays on a given device. |
| Region | An area of a Lightning page, defined by the template, that holds components. |
| Standard component | A Lightning component built by Salesforce. |
| Custom component | A Lightning component that you or someone else created, which can be configured to work in the Lightning App Builder. |
| AgentExchange | A marketplace for Lightning components, including packages ready to use in the Lightning App Builder. |
| App page | A Lightning page used as the home page of an app, which can be added to the navigation menus in the mobile app and Lightning Experience. |
| Home page | A custom Lightning page with features for specific user types. It is supported in Lightning Experience only. |
| Record page | A customized version of an object's record page, supported in Lightning Experience and the mobile app. |
| Properties pane | The pane that shows properties of the page or of the selected component. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what the Lightning App Builder is and what you can build with it.
- [ ] I can explain the difference between a Lightning page and a Lightning component.
- [ ] I can name the three kinds of components: standard, custom and third-party on AgentExchange.
- [ ] I can name the five parts of the UI and what each does.
- [ ] I know that the template controls regions and device display.
- [ ] I can describe app, Home and record pages and where each is supported.
- [ ] I know that Home pages are Lightning Experience only.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a Lightning Page?

- [ ] A. A compact, configurable, and reusable element.
- [x] **B. A custom layout for creating pages in Lightning Experience and the Salesforce mobile app.** ✅
- [ ] C. The new name for a Salesforce page layout.
- [ ] D. A page you can access via a customer community.

**Answer:** B

> [!TIP]
>
> **Why:** A Lightning page is a custom layout for designing pages for Lightning Experience and the Salesforce mobile app. Option A describes a Lightning component. The other options are not definitions given in the unit.

### Question 2

What can you build with the Lightning App Builder?

- [ ] A. At-a-glance, dashboard-style apps.
- [ ] B. Custom Lightning pages.
- [ ] C. Complex,multi-page apps with drill-down capability.
- [x] **D. A and B** ✅
- [ ] E. A and C

**Answer:** D

> [!TIP]
>
> **Why:** You can build dashboard-style apps and custom Lightning pages, so A and B are both correct. The unit describes single-page apps that drill down into standard pages, not complex multi-page apps, so C is wrong.

### Question 3

Which part of the Lightning App Builder UI lets you drag components onto the page and, on record pages, also holds a Fields tab?

- [ ] A. Header
- [ ] B. Toolbar
- [x] **C. Component palette** ✅
- [ ] D. Properties pane

**Answer:** C

> [!TIP]
>
> **Why:** The component palette holds the standard and custom components you drag onto the page. On record pages it also has a Fields tab. The header holds the Pages list, the toolbar holds actions like save and undo, and the properties pane shows properties.

### Question 4

Which statements about Lightning components are true?

- [x] **A. A Lightning component is compact, configurable and reusable.** ✅
- [x] **B. Standard components are built by Salesforce.** ✅
- [x] **C. Third-party components can be found on AgentExchange.** ✅
- [ ] D. Only Salesforce can create components for Lightning pages.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Components are compact, configurable and reusable. Standard ones are built by Salesforce, and third-party ones are on AgentExchange. Custom components can be created by you or someone else, so the last option is false.

### Question 5

Which Lightning page type is supported in Lightning Experience only?

- [x] **A. Home page** ✅
- [ ] B. Record page
- [ ] C. Both Home and Record pages
- [ ] D. Neither

**Answer:** A

> [!TIP]
>
> **Why:** Custom Home pages are supported in Lightning Experience only. Custom record pages are supported in both Lightning Experience and the Salesforce mobile app.

### Question 6

What controls how a Lightning page is divided into regions and how it displays on a given device?

- [ ] A. The component palette
- [x] **B. The template chosen when creating the page** ✅
- [ ] C. The Pages list
- [ ] D. The user's profile

**Answer:** B

> [!TIP]
>
> **Why:** The template you choose when creating the page divides it into regions and controls how it displays on a given device.

### Question 7

How many recently modified pages does the Pages list in the header show when you work on a Lightning page (not in an app context)?

- [ ] A. 5
- [x] **B. 10** ✅
- [ ] C. 25
- [ ] D. All active pages

**Answer:** B

> [!TIP]
>
> **Why:** The Pages list shows the last 10 pages you modified. Only in an app context does it list all active Lightning pages associated with the app.

### Question 8

Where do you click Page in the breadcrumb to return to the overall page properties?

- [ ] A. Toolbar
- [ ] B. Header
- [ ] C. Component palette
- [x] **D. Properties pane** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The properties pane shows properties of the selected component. Clicking Page in its breadcrumb returns you to the page-level properties.

### Question 9

Which Lightning page type is used as a home page for a third-party app that you add directly to the navigation menus in the Salesforce mobile app and Lightning Experience?

- [x] **A. App page** ✅
- [ ] B. Home page
- [ ] C. Record page
- [ ] D. Utility page

**Answer:** A

> [!TIP]
>
> **Why:** An app page gives an app its own home page that can be added to the navigation menus. A Home page is the Lightning Experience home for users. A record page customizes an object's record page.

### Question 10

Which of these can you do from the toolbar?

- [x] **A. Undo and redo changes** ✅
- [x] **B. Save or activate the page** ✅
- [x] **C. Adjust canvas size** ✅
- [ ] D. Search the component palette

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The toolbar has cut, copy, paste, undo, redo, save and activate buttons, plus view formats, canvas refresh and canvas size. The search field is part of the component palette.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | C |
| 4 | A, B, C |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | D |
| 9 | A |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with the Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_intro)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [↪️ Next **2️⃣ Build a Custom Home Page for Agentforce 360 Platform**](../02-build-a-custom-home-page-for-agentforce-360-platform/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
