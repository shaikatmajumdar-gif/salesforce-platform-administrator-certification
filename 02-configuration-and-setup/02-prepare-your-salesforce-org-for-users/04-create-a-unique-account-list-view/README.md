# Create a Unique Account List View

> [!NOTE]
>
> Section 4 of 5 · Project [Prepare Your Salesforce Org for Users](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users) · original page: [Create a Unique Account List View](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/create-a-unique-account-list-view)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short hands-on project (about 10 minutes, with a +100 point challenge). Sales users need quick access to accounts in two industries: biotechnology and energy. You build a custom Accounts list view named `Energy and Biotech Accounts`. You make it visible to all users, set the owner filter to all accounts, add an `Industry` filter, and show the `Industry` column. The unit ends by pointing to the next project, Chatter groups, which lets sales reps collaborate.

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [⬅️ Previous **3️⃣ Customize the Home Page**](../03-customize-the-home-page/README.md) · [↪️ Next **5️⃣ Create Chatter Groups**](../05-create-chatter-groups/README.md)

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

### 1. Goal and scenario

- Sales users need fast access to accounts in two specific industries: biotechnology and energy.
- The solution is a customized list view on the Accounts tab, so users don't have to search or rebuild a filter each time.
- The VP of Sales likes the result and then wants a way for reps to collaborate. That leads to Chatter groups in the next project.

### 2. Create the new list view

- Click the App Launcher and select Sales.
- Click the Accounts tab.
- Click the List View Controls icon next to the current list view name, then select New.
- Set List Name to `Energy and Biotech Accounts`.
- Set Who sees this list view to All users can see this list view.
- Click Save.

### 3. Edit the list filters

- If the Filters panel isn't visible on the right, click Filters.
- Under Filter by Owner, choose All accounts, then click Done.
- Click Add Filter and set Field = `Industry`, Operator = equals, and Value = Energy and Biotechnology. This means choosing the Energy and Biotechnology industry values, so accounts in either industry appear.
- Click Save to save the filter.

### 4. Choose fields to display

- Click the gear icon in the upper right (List View Controls) and select Select Fields to Display.
- In Available Fields, choose `Industry` and click the Add arrow (>) to move it to Visible Fields.
- Click Save.
- Click Hide Filters (the funnel icon in the upper right) to close the filter panel and see the full list.

### 5. Result and next step

- The finished list view lets users quickly see all biotech and energy accounts, with the `Industry` column shown.
- The project is completed in your own hands-on Trailhead org, and you click Launch to start.
- Completing the challenge earns 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| List view | A saved, filtered display of records for an object, such as Accounts, with chosen columns. |
| List View Controls | The menu on a list view. It lets you create a new list view, edit filters, and choose the fields to display. |
| Filter by Owner | A list view filter that controls whose records appear. In this project it's set to All accounts. |
| Who sees this list view | A visibility setting. In this project it's set to All users can see this list view. |
| Select Fields to Display | A gear-icon option that chooses which columns appear in the list view. Here you add `Industry`. |
| Industry | A standard Account field. The list view filters on it for Energy and Biotechnology. |
| App Launcher | The menu used to switch apps. Here you use it to open the Sales app. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] App Launcher > Sales > Accounts tab > List View Controls > New.
- [ ] List Name is `Energy and Biotech Accounts`, visible to all users.
- [ ] Filter by Owner is All accounts, then click Done.
- [ ] Add the filter `Industry` equals Energy and Biotechnology, then Save.
- [ ] Gear icon > Select Fields to Display > add `Industry` > Save.
- [ ] Click Hide Filters (the funnel icon) to close the filter panel.
- [ ] Next project: Chatter groups for sales collaboration.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which app do you open from the App Launcher to start this project?

- [ ] A. Service
- [x] **B. Sales** ✅
- [ ] C. Marketing
- [ ] D. Setup

**Answer:** B

> [!TIP]
>
> **Why:** The steps say to click the App Launcher and select Sales, then open the Accounts tab.

### Question 2

What is the required List Name for the new list view?

- [ ] A. Biotech Accounts
- [ ] B. Energy Accounts
- [x] **C. Energy and Biotech Accounts** ✅
- [ ] D. Industry Accounts

**Answer:** C

> [!TIP]
>
> **Why:** The list must be named `Energy and Biotech Accounts`.

### Question 3

Which Who sees this list view setting is used?

- [ ] A. Only I can see this list view
- [x] **B. All users can see this list view** ✅
- [ ] C. Share with specific groups
- [ ] D. Visible to admins only

**Answer:** B

> [!TIP]
>
> **Why:** The project makes the view available to all users, so every sales user can use it.

### Question 4

What should Filter by Owner be set to?

- [ ] A. My accounts
- [ ] B. My team's accounts
- [x] **C. All accounts** ✅
- [ ] D. Queue accounts

**Answer:** C

> [!TIP]
>
> **Why:** The view should show every energy and biotech account regardless of owner, so Owner is set to All accounts.

### Question 5

Which filter criteria are added with Add Filter?

- [ ] A. Field Type, equals, Energy and Biotechnology
- [x] **B. Industry, equals, Energy and Biotechnology** ✅
- [ ] C. Rating, equals, Hot
- [ ] D. Industry, not equal to, Energy

**Answer:** B

> [!TIP]
>
> **Why:** The filter uses the `Industry` field with the equals operator and the Energy and Biotechnology values.

### Question 6

Where do you find Select Fields to Display?

- [x] **A. The gear icon (List View Controls) in the upper right** ✅
- [ ] B. Object Manager in Setup
- [ ] C. The App Launcher
- [ ] D. The Chatter tab

**Answer:** A

> [!TIP]
>
> **Why:** The gear icon in the upper right of the list view opens List View Controls, which includes Select Fields to Display.

### Question 7

Which field do you add to the displayed columns?

- [x] **A. Industry** ✅
- [ ] B. Account Owner
- [ ] C. Annual Revenue
- [ ] D. Billing City

**Answer:** A

> [!TIP]
>
> **Why:** You move `Industry` from Available Fields to Visible Fields with the Add arrow (>), so users see each account's industry.

### Question 8

The Filters panel isn't visible on the right. What should you do?

- [ ] A. Create a new list view
- [x] **B. Click Filters** ✅
- [ ] C. Refresh the org
- [ ] D. Switch to Setup

**Answer:** B

> [!TIP]
>
> **Why:** The steps say that if you don't see the Filters section, you click Filters.

### Question 9

What does the unit point to as the next project, after the VP of Sales wants reps to collaborate?

- [x] **A. Chatter groups** ✅
- [ ] B. Validation rules
- [ ] C. Flows
- [ ] D. Reports

**Answer:** A

> [!TIP]
>
> **Why:** The unit closes with 'Chatter groups to the rescue!' as the collaboration tool.

### Question 10

Which steps are part of finishing the filter and display setup? Select all that apply.

- [x] **A. Click Done after setting Filter by Owner** ✅
- [x] **B. Click Save after adding the Industry filter** ✅
- [x] **C. Click Save after adding Industry to Visible Fields** ✅
- [ ] D. Delete the standard All Accounts list view

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The project uses Done for the owner filter and Save for the industry filter and the field selection. It never deletes any existing list view.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Unique Account List View](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/create-a-unique-account-list-view)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [⬅️ Previous **3️⃣ Customize the Home Page**](../03-customize-the-home-page/README.md) · [↪️ Next **5️⃣ Create Chatter Groups**](../05-create-chatter-groups/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
