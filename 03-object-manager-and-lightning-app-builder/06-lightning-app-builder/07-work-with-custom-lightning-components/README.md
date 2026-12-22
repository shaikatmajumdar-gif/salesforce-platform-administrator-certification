# Work with Custom Lightning Components

> [!NOTE]
>
> Section 7 of 7 · Module [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder) · original page: [Work with Custom Lightning Components](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_custom_comps)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to add a custom Lightning component to a Lightning page built in the Lightning App Builder, and how to preview the result in the Salesforce mobile app and in Lightning Experience on desktop. Building a custom component takes programming skills (Lightning Web Components). Installing an existing component, for example from the AgentExchange, does not. You install a provided Opportunity Alert component by package ID, add it to the Top Accounts and Opportunities app page, set its properties, save, and test it on mobile and desktop. The unit takes about 30 minutes. The hands-on challenge asks you to add the ContactsToday custom Lightning component to your MyData Lightning page.

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **6️⃣ Build an App Lightning Page**](../06-build-an-app-lightning-page/README.md)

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

- Install a custom Lightning component.
- Use your mobile device to preview your app in the Salesforce mobile app.

### 2. Custom Lightning components in the Lightning App Builder

- Creating a custom Lightning component requires programming skills. You can build one with Lightning Web Components, or install an existing one from the AgentExchange.
- Custom components in your org that are configured for use in the Lightning App Builder appear in the Lightning Components pane.
- Custom components do not automatically work on Lightning pages or in the Lightning App Builder. The component and its component bundle must be configured to be compatible with both. The Lightning Web Components Developer Guide has the details.
- The component provided in this unit is already configured for the Lightning App Builder, so admins need no programming skills.

### 3. Installing the custom component

- Launch your Trailhead Playground from any unit with a hands-on challenge by scrolling to the bottom of the page and clicking Launch.
- If you see an Install a Package tab, click it. Otherwise open the App Launcher and choose Playground Starter. If that app is missing, use the package installation link and follow the Salesforce Help article Install a Package or App to Complete a Trailhead Challenge.
- Paste the package ID `04tHu000003FTJG` into the field and click Install.
- Select Install for Admins Only, then click Install.
- The component installed in the walkthrough is Opportunity Alert. The challenge package ID is `04t1a000000REQ2`, and it provides the ContactsToday component.

### 4. Adding the component to the app page

- From Setup, enter App Builder in Quick Find and click Lightning App Builder.
- Click Edit next to the Top Accounts and Opportunities page you created in the previous unit.
- Add the Opportunity Alert component above the List View component.
- In the properties pane, change Days Since Last Modified to 6. The text inside the component changes to match the new value.
- Deselect Has Open Tasks, then click Save.
- The page was already activated in the previous unit, so you don't need to activate it again. Changes are immediately available in Lightning Experience and the mobile app.

### 5. Testing the component

- On mobile, open the Salesforce mobile app, log in with your Trailhead Playground credentials if needed, and go to the Top Accounts and Opportunities page in the Sales app. Scroll down to the new component. You may need to refresh the screen.
- On desktop, view the page in Lightning Experience. Because the page uses the Two Columns template, it displays in two columns on desktop and tablet.

### 6. Challenge

- Prerequisite: complete the Create a Lightning app using standard components challenge from the previous unit first.
- Task: add the ContactsToday custom Lightning component to your MyData Lightning page. The challenge is worth 500 points.

### 7. Resources

- Lightning Web Components Developer Guide.
- Lightning Web Components Developer Guide: Configure a Component for Lightning App Builder.
- Salesforce Help: Custom Lightning Page Components.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning App Builder | The point-and-click tool for building Lightning pages (app, home and record pages) from components. |
| Custom Lightning component | A component built with code (Lightning Web Components) or installed from a package or the AgentExchange that you can add to Lightning pages. |
| Lightning Components pane | The pane in the Lightning App Builder that lists standard components and the custom components configured for it. |
| Opportunity Alert | The sample custom component in this unit. It has properties such as Days Since Last Modified and Has Open Tasks. |
| Package ID | An identifier starting with 04t that you paste into the Install a Package tab to install a package. |
| Install for Admins Only | The installation option selected for the package in this unit. |
| Two Columns template | The page template used for the Top Accounts and Opportunities page. It shows two columns on desktop and tablet. |
| AgentExchange | The place to find existing Lightning components and other solutions to install instead of building your own. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why creating a custom component needs programming skills but installing one does not.
- [ ] I can install a package using its package ID and the Install for Admins Only option.
- [ ] I know that custom components must be configured to appear in the Lightning Components pane.
- [ ] I can add Opportunity Alert above List View and set its properties.
- [ ] I know how to preview a page in the Salesforce mobile app and on desktop.
- [ ] I know the challenge prerequisite and task (ContactsToday on the MyData page).

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What do you need in order to install an existing custom Lightning component into your org?

- [ ] A. Programming skills in Apex
- [x] **B. A package ID or an installation link** ✅
- [ ] C. A Lightning Web Components certification
- [ ] D. A mobile device

**Answer:** B

> [!TIP]
>
> **Why:** You install the provided package by pasting its ID (for example 04tHu000003FTJG) into the Install a Package tab. No programming skills are needed to install one.

### Question 2

Where do custom components that are configured for the Lightning App Builder appear?

- [x] **A. In the Lightning Components pane** ✅
- [ ] B. Only in Setup under Apex Classes
- [ ] C. In the Page Layout editor only
- [ ] D. In the mobile app settings

**Answer:** A

> [!TIP]
>
> **Why:** Configured custom components appear in the Lightning Components pane of the Lightning App Builder.

### Question 3

Do custom Lightning components automatically work in the Lightning App Builder and on Lightning pages?

- [ ] A. Yes, every custom component does
- [x] **B. No, the component and its bundle must be configured for compatibility** ✅
- [ ] C. Yes, but only on the Home page
- [ ] D. No, they only work in the mobile app

**Answer:** B

> [!TIP]
>
> **Why:** The component and its component bundle must be configured to be compatible with the App Builder and Lightning pages.

### Question 4

Which installation option is selected in this unit?

- [ ] A. Install for All Users
- [ ] B. Install for Specific Profiles
- [x] **C. Install for Admins Only** ✅
- [ ] D. Install for Guest Users

**Answer:** C

> [!TIP]
>
> **Why:** The steps say to select Install for Admins Only, then click Install.

### Question 5

Where do you place the Opportunity Alert component on the Top Accounts and Opportunities page?

- [ ] A. Below the List View component
- [x] **B. Above the List View component** ✅
- [ ] C. In the page header
- [ ] D. In the right sidebar of the record page

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to add Opportunity Alert above the List View component.

### Question 6

Which property changes did you make to the Opportunity Alert component?

- [x] **A. Set Days Since Last Modified to 6** ✅
- [x] **B. Deselect Has Open Tasks** ✅
- [ ] C. Set Days Since Last Modified to 60
- [ ] D. Select Has Open Tasks

**Answer:** A, B

> [!TIP]
>
> **Why:** You set Days Since Last Modified to 6 and deselected Has Open Tasks, then saved.

### Question 7

Why don't you need to activate the page again after adding the component?

- [ ] A. Custom components activate pages automatically
- [x] **B. The page was already activated in the previous unit** ✅
- [ ] C. Pages never need activation
- [ ] D. Mobile pages activate on refresh

**Answer:** B

> [!TIP]
>
> **Why:** The page was activated previously, so saved changes are available immediately in Lightning Experience and the mobile app.

### Question 8

Why does the Top Accounts and Opportunities page show two columns on desktop and tablet?

- [x] **A. It was created with the Two Columns template** ✅
- [ ] B. Two columns is the only supported layout
- [ ] C. The component forces it
- [ ] D. The mobile app setting enables it

**Answer:** A

> [!TIP]
>
> **Why:** The page was created using the Two Columns template, so it uses that format on desktop and tablet.

### Question 9

What is the task in the challenge for this unit?

- [x] **A. Add ContactsToday to the MyData Lightning page** ✅
- [ ] B. Add Opportunity Alert to the Home page
- [ ] C. Create a new Apex class
- [ ] D. Deactivate the MyData page

**Answer:** A

> [!TIP]
>
> **Why:** The challenge is to add the ContactsToday custom Lightning component to your MyData Lightning page.

### Question 10

Which technology can you use to create your own custom Lightning component?

- [x] **A. Lightning Web Components** ✅
- [ ] B. Process Builder
- [ ] C. Report Builder
- [ ] D. Flow Trigger Explorer only

**Answer:** A

> [!TIP]
>
> **Why:** The unit says you can create a custom component using Lightning Web Components.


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
| 6 | A, B |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Work with Custom Lightning Components](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_custom_comps)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **6️⃣ Build an App Lightning Page**](../06-build-an-app-lightning-page/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
