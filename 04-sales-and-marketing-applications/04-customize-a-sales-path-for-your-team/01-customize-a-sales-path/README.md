# Customize a Sales Path

> [!NOTE]
>
> Section 1 of 3 · Project [Customize a Sales Path for Your Team](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team) · original page: [Customize a Sales Path](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team/customize-a-sales-path)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Sales Paths in Lightning Experience and walks you through the first two setup steps for a B2B team: creating a custom sales process and creating a matching opportunity record type. A sales path guides reps through the stages of a process so they stay focused on important tasks and close deals faster. The Path component is available on the opportunity, lead, campaign, contract, contact, order and custom object record detail pages in Lightning Experience. This project focuses on opportunities. The unit ends with a hands-on challenge in your own org (+100 points).

---
---

[↩️ Back to **Customize a Sales Path for Your Team**](../README.md) · [↪️ Next **2️⃣ Customize Opportunity Stages**](../02-customize-opportunity-stages/README.md)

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

### 1. Why sales paths matter

- A sales path helps reps adopt and follow the company's sales process without getting sidetracked.
- Paths keep sales users focused on important sales tasks so they can close deals quickly.
- The Path component is used on the opportunity, lead, campaign, contract, contact, order and custom object record detail pages in Lightning Experience.
- This project focuses on the opportunity record detail page.

### 2. Create a sales process

- A sales process maps out the stages an opportunity follows through its sales cycle. It affects what is available to view in a sales path.
- Within a sales process you can add and remove stages.
- Navigation: click the setup gear, select Setup, enter Sales Processes in Quick Find, then select Sales Processes.
- Create a new process with these values: Existing Sales Process: Master. Sales Process Name: B2B Sales Process. Description: Process for logging sales data for B2B opportunities. Then click Save.
- The stages removed from the selected values are Value Proposition (Open, 50%, Pipeline), Id. Decision Makers (Open, 60%, Pipeline) and Perception Analysis (Open, 70%, Pipeline).
- Select those stages and click Remove to move them to the Available Values menu, then click Save.

### 3. Create a record type

- Record types determine the business processes, picklist values and page layouts available when creating records.
- You must create a record type that corresponds to the new sales process before you customize the path.
- Navigation: Setup, then the Object Manager tab, then Opportunity, then Record Types, then New.
- Values: Existing Record Type: Master. Record Type Label: B2B Opportunities. Record Type Name: auto-completes. Sales Process: B2B Sales Process. Description: Use to log B2B opportunities. Active: Yes.
- Under Make Available, deselect the checkbox in the column header, then select only Standard User and System Administrator. Click Next.
- In Step 2, make sure Apply one layout to all profiles is selected. Choose Opportunity Layout from the Select Page Layout list, then click Save.
- After this, the next step is to customize the sales path itself.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Sales path | A Path component that guides reps through the stages of a sales process so they stay on track and close deals. |
| Sales process | A definition of the stages an opportunity follows through its sales cycle. It determines which stages are available in a sales path. |
| Record type | A setting that determines the business processes, picklist values and page layouts available when creating records. |
| Object Manager | The Setup area where you manage an object's settings, including its record types. |
| Available Values | The list that stages move to when you remove them from a sales process's selected values. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what a sales path does and where Path can be used.
- [ ] Describe what a sales process is.
- [ ] Create the B2B Sales Process based on Master and remove the three stages.
- [ ] Create the B2B Opportunities record type linked to the B2B Sales Process.
- [ ] Make the record type available only to Standard User and System Administrator.
- [ ] Apply Opportunity Layout to all profiles.
- [ ] Complete the hands-on challenge in your org.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the main purpose of a sales path?

- [x] **A. To help reps adopt and follow the company's sales process without getting sidetracked** ✅
- [ ] B. To store customer contracts
- [ ] C. To replace page layouts
- [ ] D. To create user profiles

**Answer:** A

> [!TIP]
>
> **Why:** Paths guide sales users through the sales process and keep them focused on important tasks. The other options describe unrelated features.

### Question 2

Which record pages can use the Path component in Lightning Experience?

- [x] **A. Opportunity** ✅
- [x] **B. Lead** ✅
- [x] **C. Order** ✅
- [x] **D. Custom objects** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The Path component is used on opportunity, lead, campaign, contract, contact, order and custom object record detail pages.

### Question 3

What does a sales process define?

- [x] **A. The stages an opportunity follows through its sales cycle** ✅
- [ ] B. The login hours of users
- [ ] C. The fields on a contact
- [ ] D. The email templates for leads

**Answer:** A

> [!TIP]
>
> **Why:** A sales process maps out the opportunity stages and affects what is available to view in a sales path.

### Question 4

Which Quick Find term takes you to the page for creating a sales process?

- [x] **A. Sales Processes** ✅
- [ ] B. Path Settings
- [ ] C. Record Types
- [ ] D. Profiles

**Answer:** A

> [!TIP]
>
> **Why:** In Setup, enter Sales Processes in Quick Find and select Sales Processes.

### Question 5

Which stage was NOT among those removed from the B2B Sales Process in this project?

- [ ] A. Value Proposition
- [ ] B. Id. Decision Makers
- [ ] C. Perception Analysis
- [x] **D. Closed Won** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Value Proposition, Id. Decision Makers and Perception Analysis are removed. Closed Won is not mentioned as removed.

### Question 6

What do record types determine?

- [x] **A. Business processes, picklist values and page layouts** ✅
- [ ] B. Only the org's time zone
- [ ] C. Only sharing rules
- [ ] D. Only the login IP ranges

**Answer:** A

> [!TIP]
>
> **Why:** Record types control which business processes, picklist values and page layouts are available when creating records.

### Question 7

Where do you create the B2B Opportunities record type?

- [x] **A. Setup > Object Manager > Opportunity > Record Types > New** ✅
- [ ] B. Setup > Users > Profiles
- [ ] C. Setup > Flows
- [ ] D. App Launcher > Reports

**Answer:** A

> [!TIP]
>
> **Why:** Opportunity record types are created from the Opportunity object in Object Manager under Record Types.

### Question 8

Which profiles are made available for the B2B Opportunities record type?

- [x] **A. Standard User and System Administrator** ✅
- [ ] B. All profiles
- [ ] C. Only System Administrator
- [ ] D. Only Standard User

**Answer:** A

> [!TIP]
>
> **Why:** You deselect the header checkbox, then select only Standard User and System Administrator.

### Question 9

Which Sales Process value must be chosen when creating the B2B Opportunities record type?

- [x] **A. B2B Sales Process** ✅
- [ ] B. Master
- [ ] C. None
- [ ] D. Default

**Answer:** A

> [!TIP]
>
> **Why:** The record type is linked to the new B2B Sales Process so the path matches the process. Master is only the existing record type or process it is based on.

### Question 10

In Step 2 of record type creation, what should you do?

- [x] **A. Apply one layout to all profiles and select Opportunity Layout** ✅
- [ ] B. Create a new layout per profile
- [ ] C. Skip page layouts
- [ ] D. Select Account Layout

**Answer:** A

> [!TIP]
>
> **Why:** Ensure Apply one layout to all profiles is selected, choose Opportunity Layout, then click Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A, B, C, D |
| 3 | A |
| 4 | A |
| 5 | D |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize a Sales Path](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team/customize-a-sales-path)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Sales Path for Your Team**](../README.md) · [↪️ Next **2️⃣ Customize Opportunity Stages**](../02-customize-opportunity-stages/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
