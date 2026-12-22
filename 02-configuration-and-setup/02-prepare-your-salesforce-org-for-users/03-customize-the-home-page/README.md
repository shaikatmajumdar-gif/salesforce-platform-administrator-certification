# Customize the Home Page

> [!NOTE]
>
> Section 3 of 5 · Project [Prepare Your Salesforce Org for Users](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users) · original page: [Customize the Home Page](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/customize-the-home-page)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project. You build a customized Lightning Experience Home page for support reps using Lightning App Builder, then activate it for the Service Console app and two profiles. The home page is the first thing users see after logging in, so showing information relevant to them helps them work faster. You create a Home Page called Support Home Page from the Standard Home Page template. You add a Recent Items component relabeled "Recent Cases", a Chatter Feed, Today's Tasks and Today's Events components, and a Rich Text component that links to the Salesforce Trust site. Then you save and activate the page. The unit ends by pointing to the next request: a custom account list view for sales reps.

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [⬅️ Previous **2️⃣ Update the Exchange Rate with ACM**](../02-update-the-exchange-rate-with-acm/README.md) · [↪️ Next **4️⃣ Create a Unique Account List View**](../04-create-a-unique-account-list-view/README.md)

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

### 1. Why customize the Home page

- The Home page is what users see first after logging in.
- It can be customized to highlight information specific to the user. Easy access to pertinent information means more efficiency.
- Home pages are customized with Lightning App Builder.

### 2. Create the Home page in Lightning App Builder

- From Setup, enter `Lightning App` in Quick Find and select Lightning App Builder.
- Click New, select Home Page, then click Next.
- Label the page `Support Home Page` and click Next.
- Choose the Standard Home Page template and click Done.

### 3. Show the five most recent cases (Recent Items)

- Drag the Recent Items component onto the canvas.
- Set Label to Custom and enter `Recent Cases` as the Custom Label.
- Click Select. Move the currently selected object (API Anomaly Event Store) to Available with the left arrow. Then move `Case` from Available to Selected with the right arrow, and click OK.
- Set Number of Records to Display to `5`.

### 4. Chatter, tasks and events

- Drag the Chatter Feed component onto the canvas and set Feed Type to `To Me`. This shows posts where the support rep is @mentioned.
- Drag on the Today's Tasks component.
- Drag on the Today's Events component to show upcoming events for today.

### 5. Link to the Salesforce Trust site (Rich Text)

- Drag the Rich Text component into the Today's Tasks box. A text entry field appears below the box.
- Enter `Be sure to check the Salesforce Trust site.`
- Highlight the text "Salesforce Trust" and click the Link button. Enter the URL `https://trust.salesforce.com`, then click Save.

### 6. Activate the page

- Click Save in the upper right, then Activate.
- Click App and Profile, then Assign to Apps and Profiles.
- Select the Service Console app and click Next.
- Select the profiles `Custom: Support Profile` and `System Administrator`, then click Next and Save.
- Your layout may differ. Click the back arrow to leave Lightning App Builder.
- Users with the support profile now have a personalized home page. The next task is a custom account list view for sales reps.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning App Builder | The Setup tool used to build and customize Lightning pages, including Home pages, by dragging components onto a canvas. |
| Standard Home Page template | The page template chosen when creating Support Home Page. It provides the starting layout for components. |
| Recent Items component | A Home page component listing recently used records. It can be relabeled and limited to chosen objects and a number of records. |
| Chatter Feed component | A component that shows a Chatter feed. With Feed Type `To Me`, it shows posts that @mention the user. |
| Rich Text component | A component for entering formatted text and links, used here to link to the Salesforce Trust site. |
| App and Profile assignment | An activation option that assigns the Home page to specific apps and profiles. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can open Lightning App Builder from Setup and create a Home Page labeled Support Home Page using the Standard Home Page template.
- [ ] I can configure Recent Items with the Custom label Recent Cases, the Case object only, and 5 records.
- [ ] I can set the Chatter Feed type to To Me.
- [ ] I can add Today's Tasks and Today's Events components.
- [ ] I can add a Rich Text link to https://trust.salesforce.com.
- [ ] I can activate the page for the Service Console app and the Custom: Support Profile and System Administrator profiles.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which tool do you use to customize the Home page in this project?

- [ ] A. Schema Builder
- [x] **B. Lightning App Builder** ✅
- [ ] C. Process Builder
- [ ] D. Flow Builder

**Answer:** B

> [!TIP]
>
> **Why:** The Home page is customized with Lightning App Builder, found by entering Lightning App in Setup Quick Find. The other tools build data models or automation, not pages.

### Question 2

What label is given to the new Home page, and which template is used?

- [x] **A. Support Home Page; Standard Home Page template** ✅
- [ ] B. Service Home; Header and Right Sidebar
- [ ] C. Support Home Page; Header and Two Regions
- [ ] D. Home Support; Standard Home Page template

**Answer:** A

> [!TIP]
>
> **Why:** You label the page `Support Home Page` and click the Standard Home Page template.

### Question 3

To show the five most recent cases, which component do you use and how do you configure it?

- [ ] A. Chatter Feed with Feed Type To Me
- [x] **B. Recent Items, with Custom label Recent Cases, only the Case object selected, and 5 records** ✅
- [ ] C. Today's Tasks with 5 records
- [ ] D. Rich Text with a link to Cases

**Answer:** B

> [!TIP]
>
> **Why:** Recent Items is configured with the Custom label `Recent Cases`. `Case` is moved into Selected, replacing API Anomaly Event Store, and Number of Records to Display is set to 5.

### Question 4

Which Chatter Feed setting shows posts where the support rep is @mentioned?

- [ ] A. Feed Type: News Feed
- [ ] B. Feed Type: Company
- [x] **C. Feed Type: To Me** ✅
- [ ] D. Feed Type: Bookmarked

**Answer:** C

> [!TIP]
>
> **Why:** The `To Me` feed type shows posts that mention the user. The other options show different feeds.

### Question 5

Which components are added to show today's work for the support rep? (Select all that apply.)

- [x] **A. Today's Tasks** ✅
- [x] **B. Today's Events** ✅
- [ ] C. Report Chart
- [ ] D. Dashboard

**Answer:** A, B

> [!TIP]
>
> **Why:** The project adds the Today's Tasks and Today's Events components. Report Chart and Dashboard are not used.

### Question 6

How do you add a link to the Salesforce Trust site?

- [x] **A. Drag a Rich Text component into the Today's Tasks box, enter the text, highlight "Salesforce Trust", click Link, and enter https://trust.salesforce.com** ✅
- [ ] B. Add a Chatter Feed and post the URL
- [ ] C. Edit the Recent Items component and add a URL
- [ ] D. Add a custom Visualforce page

**Answer:** A

> [!TIP]
>
> **Why:** A Rich Text component supports formatted text and links. You highlight the words and use the Link button to enter the URL.

### Question 7

Which apps and profiles is the page assigned to in the activation step? (Select all that apply.)

- [x] **A. Service Console app** ✅
- [x] **B. Custom: Support Profile** ✅
- [x] **C. System Administrator** ✅
- [ ] D. Sales app

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You choose Assign to Apps and Profiles, select the Service Console app, then select the profiles Custom: Support Profile and System Administrator. The Sales app is not selected.

### Question 8

After saving, what is the sequence to activate the page?

- [x] **A. Activate, then App and Profile, then Assign to Apps and Profiles** ✅
- [ ] B. Click Activate, then Org Default only
- [ ] C. Publish the page from Setup > Users
- [ ] D. Clone the page then Save

**Answer:** A

> [!TIP]
>
> **Why:** Click Save, then Activate. Then choose App and Profile and Assign to Apps and Profiles.

### Question 9

What is the main reason for customizing the Home page?

- [ ] A. To reduce storage usage
- [x] **B. To highlight user-specific information so users are more efficient** ✅
- [ ] C. To replace the need for profiles
- [ ] D. To create new objects

**Answer:** B

> [!TIP]
>
> **Why:** The home page is the first thing users see. Surfacing pertinent information makes them more efficient.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | A, B |
| 6 | A |
| 7 | A, B, C |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize the Home Page](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/customize-the-home-page)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [⬅️ Previous **2️⃣ Update the Exchange Rate with ACM**](../02-update-the-exchange-rate-with-acm/README.md) · [↪️ Next **4️⃣ Create a Unique Account List View**](../04-create-a-unique-account-list-view/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
