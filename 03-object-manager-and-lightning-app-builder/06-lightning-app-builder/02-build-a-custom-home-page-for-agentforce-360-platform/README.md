# Build a Custom Home Page for Agentforce 360 Platform

> [!NOTE]
>
> Section 2 of 7 · Module [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder) · original page: [Build a Custom Home Page for Agentforce 360 Platform](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_homepage)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to build a custom Lightning Experience Home page in Lightning App Builder and roll it out to users. You create a Home page from the Standard Home Page template, rearrange standard components (Assistant, Performance, Today's Events, Key Deals, Today's Tasks), save it, activate it, and assign it to an app and profile combination (the Sales app and the System Administrator profile). You also learn the three activation options (org default, app default, app and profile) and the difference between a page copied from the standard page and one created from scratch. The challenge asks you to build a Home page labeled Sales Home (API name `Sales_Home`) and assign it to the Sales app and the Custom: Sales Profile profile. Use a brand-new Trailhead Playground, because an existing org can cause problems completing the badge.

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **1️⃣ Get Started with the Lightning App Builder**](../01-get-started-with-the-lightning-app-builder/README.md) · [↪️ Next **3️⃣ Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App**](../03-build-a-custom-record-page-for-agentforce-360-platform-and-s/README.md)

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

### 1. Learning objectives and setup

- After this unit you can create a custom Home page for Lightning Experience users, assign different Home pages to different profiles, and set the default Home page.
- Use a brand-new Trailhead Playground. To create one, scroll to the bottom of the page, click the three dots next to Launch, and select Create a Trailhead Playground. It typically takes 3-4 minutes.
- Using an existing org or playground can cause problems completing the badge.

### 2. Ways to create a custom Home page

- You can create a custom Home page from scratch using a template, clone it from another custom Home page, or edit a page from the Home tab in a Lightning app.
- To edit an existing page, click the gear icon on the Home page and select Edit Page. If a customized page is already active, Edit Page opens that page.
- You can customize the page for different types of users. You can assign custom pages to different apps and to app-and-profile combinations.
- The first time you select Edit Page, Salesforce makes a copy of the standard page, and you edit that copy in Lightning App Builder. Copies keep a reference to the standard page, so Salesforce can upgrade them with new capabilities automatically.
- A page created from scratch is fully owned by you. New page capabilities that Salesforce rolls out do not appear automatically.

### 3. Building the page in Lightning App Builder

- From Setup, enter App Builder in Quick Find and click Lightning App Builder.
- Click New, select Home Page, then click Next. In the wizard, name the page, choose the Standard Home Page template, and click Done.
- The components pane lists all standard components available for a Home page, plus any custom components installed in your org.
- In the unit, you drag Assistant to the top-right region, Performance to the top-left, Today's Events to the lower left, and Key Deals to the lower right. You add Today's Tasks above the Assistant. Then you click Save.
- Saving is not enough. Lightning pages must be activated before users can see them.
- If the page isn't ready, click Not Yet to save and return to the App Builder. You can activate later with the Activation button in the toolbar.

### 4. Activating and assigning the page

- When you activate a Home page you have three options: make it the default for everyone in the org, make it the default for an app, or assign it to one or more app and profile combinations.
- App and profile assignment gives users a page designed for their role.
- Steps: click App and Profile, then Assign to Apps and Profiles. Select the Sales app and click Next. Select the System Administrator profile and click Next. Review the assignment and click Save.
- After this, all System Administrator users see the new page while working in the Sales app.
- To verify, go to the Home page of the Sales app in Lightning Experience and compare it with the standard default Home page. Some components are in new places.

### 5. Challenge requirements

- Create a Home page. Label: Sales Home. Template: Standard Home Page. API name: `Sales_Home`.
- Include the components Performance, Assistant, Today's Tasks, and Key Deals.
- Activate the page with app assignment Sales and profile assignment Custom: Sales Profile.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning App Builder | The point-and-click tool in Setup for building Lightning pages, including Home pages, by dragging components onto a template. |
| Standard Home Page template | The template used to create the Home page in this unit. It has regions where you place components. |
| Activation | Making a saved Lightning page visible to users. A saved but inactive page is not seen by users. |
| App and Profile assignment | An activation option that assigns a Home page to specific app and profile combinations, so users in a given role see a page designed for them. |
| Org default | An activation option that makes the Home page the default for everyone in the org. |
| App default | An activation option that makes the Home page the default for a particular app. |
| Page copy | A page made by choosing Edit Page on the standard page. It keeps a reference to the standard page, so Salesforce can upgrade it with new capabilities. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name three ways to create a custom Home page.
- [ ] I can explain the difference between a copy of the standard page and a page created from scratch.
- [ ] I can list the steps to open Lightning App Builder and create a Home page from the Standard Home Page template.
- [ ] I know that a page must be activated, not just saved, before users can see it.
- [ ] I can name the three activation options: org default, app default, and app and profile.
- [ ] I can walk through assigning a page to the Sales app and a profile.
- [ ] I remember the challenge values: label Sales Home, API name `Sales_Home`, components Performance, Assistant, Today's Tasks and Key Deals, and assignment to the Sales app and Custom: Sales Profile.
- [ ] I know to use a brand-new Trailhead Playground.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

After you save a new Home page in Lightning App Builder, what must you do so users can see it?

- [ ] A. Nothing, saved pages are visible immediately
- [x] **B. Activate it** ✅
- [ ] C. Clone it
- [ ] D. Export it

**Answer:** B

> [!TIP]
>
> **Why:** Lightning pages must be activated before users can see them. Saving alone does not make the page visible.

### Question 2

Which are valid activation options for a Home page? (Select all that apply.)

- [x] **A. Default for everyone in the org** ✅
- [x] **B. Default for an app** ✅
- [x] **C. Assignment to app and profile combinations** ✅
- [ ] D. Assignment to a single record

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists three options: org default, app default, and app and profile combinations. Assignment to a single record is not a Home page option.

### Question 3

What is true about a Home page created by selecting Edit Page on the standard page for the first time?

- [ ] A. It is created from scratch and never changes
- [x] **B. It is a copy that retains a reference to the standard page, so Salesforce can upgrade it** ✅
- [ ] C. It cannot be edited
- [ ] D. It is deleted when activated

**Answer:** B

> [!TIP]
>
> **Why:** Copies of the standard page keep a reference to it, so Salesforce can add new capabilities to them. Pages built from scratch don't get these upgrades automatically.

### Question 4

Which statement about pages created from scratch is correct?

- [ ] A. They automatically receive new Salesforce page capabilities
- [x] **B. You own them fully, and new capabilities don't appear automatically** ✅
- [ ] C. They can't be assigned to profiles
- [ ] D. They only work in Salesforce mobile

**Answer:** B

> [!TIP]
>
> **Why:** A page built from scratch is owned completely by you. New capabilities Salesforce releases do not appear on it automatically.

### Question 5

What is the first navigation step to open Lightning App Builder?

- [x] **A. From Setup, enter App Builder in Quick Find and click Lightning App Builder** ✅
- [ ] B. Open the Sales app and press Edit
- [ ] C. Open Object Manager
- [ ] D. Open the App Launcher and search Home

**Answer:** A

> [!TIP]
>
> **Why:** The unit says to use Setup, then Quick Find with App Builder, then click Lightning App Builder.

### Question 6

Which of these is NOT a way to create a custom Home page?

- [ ] A. From scratch using a template
- [ ] B. Clone another custom Home page
- [ ] C. Edit a page from the Home tab in a Lightning app
- [x] **D. Convert a Visualforce email template** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The three ways are: create from scratch with a template, clone another custom Home page, or edit from the Home tab in a Lightning app.

### Question 7

In the unit's assignment, which app and profile get the New Home Page?

- [ ] A. Service app and Standard User
- [x] **B. Sales app and System Administrator** ✅
- [ ] C. Sales app and Custom: Sales Profile
- [ ] D. Marketing app and System Administrator

**Answer:** B

> [!TIP]
>
> **Why:** The walkthrough assigns the page to the Sales app and the System Administrator profile. The Custom: Sales Profile is used in the challenge, not the walkthrough.

### Question 8

What are the requirements of the challenge? (Select all that apply.)

- [x] **A. Label Sales Home with API name Sales_Home** ✅
- [x] **B. Standard Home Page template** ✅
- [x] **C. Components Performance, Assistant, Today's Tasks, Key Deals** ✅
- [x] **D. Assigned to Sales app and Custom: Sales Profile** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are part of the challenge: label and API name, the template, the four components, and activation for the Sales app and Custom: Sales Profile.

### Question 9

Why does the unit recommend a brand-new Trailhead Playground?

- [x] **A. Existing orgs can cause problems completing the badge** ✅
- [ ] B. Existing orgs can't use Lightning App Builder
- [ ] C. New playgrounds have more storage
- [ ] D. It is required to activate pages

**Answer:** A

> [!TIP]
>
> **Why:** The unit says that using an existing org or playground can run into problems completing the badge.

### Question 10

What does the Not Yet button do in the activation prompt?

- [ ] A. Deletes the page
- [x] **B. Saves the page and returns you to the App Builder without activating** ✅
- [ ] C. Activates it for the Sales app only
- [ ] D. Assigns it to the System Administrator profile

**Answer:** B

> [!TIP]
>
> **Why:** Not Yet saves the page and returns you to App Builder, which is useful when you aren't ready to make it public. You can activate it later with the Activation button.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B, C |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | D |
| 7 | B |
| 8 | A, B, C, D |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build a Custom Home Page for Agentforce 360 Platform](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/lightning_app_builder_homepage)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **1️⃣ Get Started with the Lightning App Builder**](../01-get-started-with-the-lightning-app-builder/README.md) · [↪️ Next **3️⃣ Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App**](../03-build-a-custom-record-page-for-agentforce-360-platform-and-s/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
