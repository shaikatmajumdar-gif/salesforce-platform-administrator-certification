# Build an App Lightning Page

> [!NOTE]
>
> Section 6 of 7 · Module [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder) · original page: [Build an App Lightning Page](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_apphome)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows you how to build a Lightning app page in Lightning App Builder and make it available to users in Lightning Experience and the Salesforce mobile app. You create a page called Top Accounts and Opportunities from the Two Regions template. You add a List View component and a Recent Items component, and you add global actions to the page. You then activate the page, which sets its tab label, icon, visibility and navigation position. Finally, you test it in Lightning Experience and in the mobile app. The unit ends with a hands-on challenge: build an app page named MyData.

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **5️⃣ Add Visibility Rules for Dynamic Pages**](../05-add-visibility-rules-for-dynamic-pages/README.md) · [↪️ Next **7️⃣ Work with Custom Lightning Components**](../07-work-with-custom-lightning-components/README.md)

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

### 1. Learning objectives and purpose

- You learn to add components to a Lightning page, configure the properties of a page and its components, add actions to a page, and add the page to Lightning Experience and the mobile app.
- An app page is a custom page that you add to the navigation bars of Lightning Experience apps and the Salesforce mobile app. It gives users easy access to the objects and items that matter most in that app.

### 2. Creating the app page

- Open Lightning App Builder: from Setup, enter `App Builder` in Quick Find, select Lightning App Builder, then click New.
- Choose App Page, click Next, and name the page `Top Accounts and Opportunities`. Select the Two Regions template and click Done. Dismiss the walkthrough if it appears.
- Drag a List View component into the first region. In the properties pane, set the object to Account, the filter to Platinum and Gold SLA Customers, and the number of records to display to 5.
- Add a Recent Items component to the second region. Change its custom label to `Recent Opportunities`. Click Select and configure the Selected list so it contains only Opportunity.
- Click Page in the properties pane, then Select, and add the actions Log a Call, New Account and New Opportunity. Only global actions can be added to a Lightning app page.
- Change the toolbar view to Tablet-Landscape to preview the layout, then click Save and choose Not Yet (you activate in the next step).

### 3. Activating the page and adding it to navigation

- Users can't access an app page until you activate it. Activation lets you set the custom tab label, visibility, and navigation position in one place.
- By default the page label is used as the custom tab label, so don't change the name. The icon you choose, here the blue lightning bolt, is used in both the mobile app and Lightning Experience.
- Keep visibility open to all users. The Activate for the System Administrators only setting is useful while you work on a page, because only admins can see and test it.
- On the Lightning Experience tab, select the Sales app and click Add page to app. The page appears in second position by default. Leave it there, because in the top position it becomes the landing page for all Lightning Experience users.
- On the Mobile Navigation tab, select Mobile Navigation Menu and click Add page to app. This adds the page to the Mobile Only Lightning app in the Salesforce mobile app.
- Adding the page to the Sales app in Lightning Experience also makes it appear in the Sales app within the mobile app.
- New pages added to Mobile Only navigation appear below Smart Search Items, which puts them in the Apps section of the menu. Drag the page up to below the Today menu item, click Save, then save the page.

### 4. Testing the page

- Lightning Experience: return to Setup, open the App Launcher, select Sales, and click Top Accounts and Opportunities in the navigation bar. The lightning bolt icon shows, and the three actions appear in the highlights panel.
- Mobile app: log in with your Trailhead Playground credentials, open the App Launcher from the menu, and open the Sales app. You may need to pull to refresh the menu. Tap Top Accounts and Opportunities. The icon is at the lower left, and the three actions are in the action bar at the top.

### 5. Challenge summary

- Create an App Page with the label `MyData`, the One Region template, and the API name `MyData`.
- Add a Recent Items component and select the objects Account, Contact and Lead.
- Select Activate for All Users and add the page to the Mobile Navigation Menu.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning App Builder | The point-and-click tool in Setup for building Lightning pages, including app pages, from components and templates. |
| App Page | A custom Lightning page that you add to app navigation in Lightning Experience and the Salesforce mobile app. |
| Two Regions template | A page template with two regions. The unit uses it to hold a List View and Recent Items component. |
| List View component | A component that shows records of one object filtered by a list view. The unit uses the Account object with the Platinum and Gold SLA Customers filter and 5 records. |
| Recent Items component | A component that shows recently viewed records. You can set a custom label and limit the selected objects. |
| Global action | An action not tied to a specific object. Only global actions can be added to a Lightning app page. |
| Activation | The step that makes a page available to users. It sets the tab label, icon, visibility and navigation position. |
| Mobile Navigation Menu | The navigation for the Mobile Only Lightning app in the Salesforce mobile app. You add the app page here. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can open Lightning App Builder and create an App Page from a template.
- [ ] I can configure List View properties: object, filter and number of records.
- [ ] I can configure Recent Items: custom label and Selected objects.
- [ ] I know that only global actions can be added to an app page.
- [ ] I can activate the page, set its label, icon and visibility, and add it to the Sales app.
- [ ] I know why second position is used in Lightning Experience navigation.
- [ ] I can add the page to the Mobile Navigation Menu and move it under Today.
- [ ] I can test the page in Lightning Experience and in the mobile app.
- [ ] I know the MyData challenge requirements.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which type of action can you add to a Lightning app page?

- [x] **A. Only global actions** ✅
- [ ] B. Only object-specific actions
- [ ] C. Only quick actions tied to Opportunity
- [ ] D. Any action, including custom Visualforce-only actions

**Answer:** A

> [!TIP]
>
> **Why:** App pages aren't tied to a specific object, so only global actions (such as Log a Call, New Account and New Opportunity) can be added.

### Question 2

Why does the unit leave the app page in the second position in the Sales app navigation?

- [ ] A. The first position is reserved for Home
- [ ] B. Second is the only position allowed
- [x] **C. In the top position it becomes the landing page for all Lightning Experience users** ✅
- [ ] D. Second position hides it from mobile

**Answer:** C

> [!TIP]
>
> **Why:** Placing the page first makes it the landing page for all Lightning Experience users. Second position avoids that. Other positions are allowed.

### Question 3

What is the purpose of activating a page for System Administrators only?

- [ ] A. It makes the page visible only on mobile
- [x] **B. It lets you see and test the page while users can't see it** ✅
- [ ] C. It deletes the page for other users
- [ ] D. It makes the page the org default

**Answer:** B

> [!TIP]
>
> **Why:** Restricting to admins is useful during development, because you can test the page without exposing it to users.

### Question 4

Which are used by default or controlled during activation of the app page? (Select all that apply.)

- [x] **A. The Lightning page label is used as the custom tab label** ✅
- [x] **B. The icon you choose is used in the mobile app and Lightning Experience** ✅
- [x] **C. Visibility of the tab** ✅
- [ ] D. The page's template can be changed

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Activation covers the tab label (defaulting to the page label), the icon and visibility. The template is chosen at creation, not during activation.

### Question 5

Where do you add the page so it appears in the Mobile Only Lightning app in the mobile app?

- [ ] A. Lightning Experience tab, Sales app
- [x] **B. Mobile Navigation tab, Mobile Navigation Menu** ✅
- [ ] C. Utility bar settings
- [ ] D. Page layout of Opportunity

**Answer:** B

> [!TIP]
>
> **Why:** The Mobile Navigation tab with Mobile Navigation Menu adds the page to the Mobile Only app navigation.

### Question 6

After adding the page to the Mobile Navigation Menu, where does it appear by default, and what do you do about it?

- [ ] A. Above Today, so nothing needs to change
- [x] **B. Below Smart Search Items in the Apps section, so you drag it under Today** ✅
- [ ] C. At the bottom of the screen, so you delete it
- [ ] D. In Setup only, so you reactivate it

**Answer:** B

> [!TIP]
>
> **Why:** By default it lands below Smart Search Items and shows in the Apps section. Dragging it under the Today menu item moves it out of that section.

### Question 7

Which template and components does the Top Accounts and Opportunities page use?

- [ ] A. One Region with Recent Items
- [x] **B. Two Regions with List View and Recent Items** ✅
- [ ] C. Three Regions with Report Chart
- [ ] D. Header and Right Sidebar with Related List

**Answer:** B

> [!TIP]
>
> **Why:** The page uses the Two Regions template. It has a List View (Account) in the first region and Recent Items in the second.

### Question 8

Adding the page to the Sales app in Lightning Experience also has what effect on mobile?

- [ ] A. None
- [x] **B. The page appears in the Sales app in the Salesforce mobile app too** ✅
- [ ] C. The page replaces Home
- [ ] D. The page becomes visible only to admins

**Answer:** B

> [!TIP]
>
> **Why:** The unit notes that adding the page to the Sales app ensures it appears in the Sales app within the mobile app too.

### Question 9

In the challenge, which settings are required for the MyData page?

- [x] **A. One Region template, Recent Items with Account, Contact and Lead, Activate for All Users, add to the Mobile Navigation Menu** ✅
- [ ] B. Two Regions template, List View, admins only
- [ ] C. One Region template, Opportunity only, no activation
- [ ] D. App Page with Tablet-Landscape only

**Answer:** A

> [!TIP]
>
> **Why:** The challenge asks for an App Page labeled MyData, with the One Region template and a Recent Items component for Account, Contact and Lead. It must be activated for all users and added to the Mobile Navigation Menu.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build an App Lightning Page](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_apphome)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **5️⃣ Add Visibility Rules for Dynamic Pages**](../05-add-visibility-rules-for-dynamic-pages/README.md) · [↪️ Next **7️⃣ Work with Custom Lightning Components**](../07-work-with-custom-lightning-components/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
