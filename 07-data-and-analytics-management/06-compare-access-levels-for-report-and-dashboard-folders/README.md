# Compare Access Levels for Report and Dashboard Folders

> [!NOTE]
>
> Link · ~10 mins · original page: [Compare Access Levels for Report and Dashboard Folders](https://help.salesforce.com/articleView?id=sf.analytics_folder_access_chart.htm&type=5)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a quick-reference comparison of the three folder access levels used with enhanced folder sharing for report and dashboard folders: Viewer, Editor, and Manager. Each level builds on the one before it. Viewer is for consuming content, Editor adds changing content, and Manager adds control over the folder itself and who has access to it. The unit also stresses that folder access is only half of the picture. Working with reports and dashboards also requires user permissions, such as the permissions to create and customize reports and dashboards. The effective ability to do something is therefore the combination of the folder access level and the user's permissions. Note: the scraped page text did not include the chart's individual cells, so the capability details below summarize the standard behavior of the three levels. Check the live chart for exact row-by-row detail.

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **5️⃣ Reports & Dashboards for Lightning Experience**](../05-reports-dashboards-for-lightning-experience/README.md) · [↪️ Next **7️⃣ Create Reports and Dashboards for Sales and Marketing Managers**](../07-create-reports-and-dashboards-for-sales-and-marketing-manage/README.md)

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

### 1. The three access levels

- Enhanced folder sharing gives each person, group, or role that a folder is shared with one of three access levels: Viewer, Editor, or Manager.
- Access levels are cumulative. Viewer is the most limited, Editor includes Viewer abilities plus more, and Manager includes everything Editor can do plus folder administration.
- The chart on the help page compares what each level enables users to do for report and dashboard folders.

### 2. What each level is for

- Viewer: consume content. Viewers can open the folder and view and run the reports and dashboards in it. They can't change the content.
- Editor: maintain content. Editors can do everything Viewers can, and can also create, edit, move, and delete the reports and dashboards in the folder.
- Manager: administer the folder. Managers can do everything Editors can, and can also manage the folder itself. This includes changing who it is shared with and at what access level, renaming it, and deleting it.

### 3. Folder access plus user permissions

- Working with reports and dashboards requires user permissions in addition to folder permissions.
- Folder access alone does not let a user create or edit content. Without the matching user permission, an Editor still can't build or customize reports or dashboards.
- The related topic 'User Permissions for Sharing Reports and Dashboards' lists the required user permissions.
- The related topic 'Enhanced Folder Sharing for Reports and Dashboards' explains how folder sharing works in general.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Viewer | The folder access level that lets a user view and run the reports and dashboards in a folder without changing them. |
| Editor | The folder access level that adds the ability to create, edit, move, and delete the content in a folder, on top of Viewer abilities. |
| Manager | The highest folder access level. It adds folder administration, such as managing sharing and access and renaming or deleting the folder, on top of Editor abilities. |
| Enhanced folder sharing | The sharing model for report and dashboard folders that lets you assign Viewer, Editor, or Manager access to users, groups, or roles. |
| User permissions | Profile or permission set settings that are required in addition to folder access to work with reports and dashboards. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the three folder access levels: Viewer, Editor, Manager.
- [ ] Explain that the levels are cumulative.
- [ ] Describe in one line what each level is for: consume, maintain content, administer the folder.
- [ ] Remember that user permissions are required in addition to folder access.
- [ ] Know the related topics: User Permissions for Sharing Reports and Dashboards, and Enhanced Folder Sharing for Reports and Dashboards.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which access levels does enhanced folder sharing offer for report and dashboard folders?

- [x] **A. Viewer, Editor, Manager** ✅
- [ ] B. Read, Write, Admin
- [ ] C. Viewer, Contributor, Owner
- [ ] D. Public, Private, Shared

**Answer:** A

> [!TIP]
>
> **Why:** Enhanced folder sharing uses three access levels: Viewer, Editor, and Manager. The other options are not folder access levels.

### Question 2

Which access level is the most limited?

- [ ] A. Manager
- [ ] B. Editor
- [x] **C. Viewer** ✅
- [ ] D. They are all equal

**Answer:** C

> [!TIP]
>
> **Why:** Viewer is the lowest level. It lets users view and run content but not change it. Editor and Manager add abilities.

### Question 3

A user has Editor access to a folder but lacks the user permission needed to create and customize reports. What is the result?

- [ ] A. They can still build reports, because folder access is enough
- [x] **B. Folder access alone is not enough, because user permissions are also required** ✅
- [ ] C. They automatically become a Manager
- [ ] D. They can't see the folder at all

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that working with reports and dashboards requires user permissions in addition to folder permissions.

### Question 4

Which level can manage who a folder is shared with?

- [ ] A. Viewer
- [ ] B. Editor
- [x] **C. Manager** ✅
- [ ] D. Viewer and Editor

**Answer:** C

> [!TIP]
>
> **Why:** Managing the folder itself, including its sharing and access, is the Manager level. Viewers and Editors work with the content only.

### Question 5

Which statements about the relationship between access levels are true?

- [x] **A. Editor includes Viewer abilities** ✅
- [x] **B. Manager includes Editor abilities** ✅
- [ ] C. Viewer includes Manager abilities
- [x] **D. Each level builds on the previous one** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Access levels are cumulative: Manager includes Editor, and Editor includes Viewer. Viewer does not include Manager abilities.

### Question 6

Which level should you give someone who only needs to read and run the reports in a folder?

- [x] **A. Viewer** ✅
- [ ] B. Editor
- [ ] C. Manager
- [ ] D. None of them can run reports

**Answer:** A

> [!TIP]
>
> **Why:** Viewer is enough to view and run content, and it follows the principle of least privilege.

### Question 7

Which level lets a user edit and delete reports and dashboards in a folder without administering the folder itself?

- [ ] A. Viewer
- [x] **B. Editor** ✅
- [ ] C. Manager
- [ ] D. Public

**Answer:** B

> [!TIP]
>
> **Why:** Editor adds content changes over Viewer. Folder administration, such as sharing changes, remains with Manager.

### Question 8

Where would you look to learn which user permissions are needed in addition to folder access?

- [x] **A. User Permissions for Sharing Reports and Dashboards** ✅
- [ ] B. The Cookie Consent Manager
- [ ] C. Only the folder's Viewer list
- [ ] D. Apex Developer Guide

**Answer:** A

> [!TIP]
>
> **Why:** The page points to the 'User Permissions for Sharing Reports and Dashboards' topic for the required user permissions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A, B, D |
| 6 | A |
| 7 | B |
| 8 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Compare Access Levels for Report and Dashboard Folders](https://help.salesforce.com/articleView?id=sf.analytics_folder_access_chart.htm&type=5)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **5️⃣ Reports & Dashboards for Lightning Experience**](../05-reports-dashboards-for-lightning-experience/README.md) · [↪️ Next **7️⃣ Create Reports and Dashboards for Sales and Marketing Managers**](../07-create-reports-and-dashboards-for-sales-and-marketing-manage/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
