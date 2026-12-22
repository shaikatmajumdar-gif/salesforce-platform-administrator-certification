# Create Report and Dashboard Folders

> [!NOTE]
>
> Section 1 of 7 · Project [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers) · original page: [Create Report and Dashboard Folders](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/run-and-modify-a-report)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the reports and dashboards project and walks you through the first hands-on task: organizing your work in folders. You learn why reports and dashboards matter (visibility into data, time savings, flexibility), see the reporting needs of three stakeholders (VP of Sales, VP of Marketing, CEO), and then create and share the report and dashboard folders you will use for the rest of the project. Folders are created in the Sales app from the Reports and Dashboards tabs, and sharing is done with the Sales team roles using View access.

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [↪️ Next **2️⃣ Create a Simple Custom Report**](../02-create-a-simple-custom-report/README.md)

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

### 1. Benefits of Reports and Dashboards

- Visibility into data: reports and dashboards give easy access to key data insights, helping managers make better decisions.
- Time savings: you do not have to dig manually through objects, records, and fields. Reports answer simple or complex questions quickly.
- Flexibility: you can pull data from all standard and custom objects and fields, and tailor reports and dashboards to the needs of specific end users.

### 2. Stakeholder Reporting Needs

- VP of Sales: a simple report of her teams' closed won opportunities this year, by rep.
- VP of Sales: a report of opportunities by rep, grouped by Close Date and shown in a table.
- VP of Sales: a matrix report of opportunities by owner, stage, and size in the pipeline this fiscal quarter.
- VP of Sales: a report showing the percentage of closed opportunities being won, and a visual comparison of rep win rates.
- VP of Sales: a dashboard showing key information from her sales reports, also accessible to her team.
- VP of Marketing: a list of customer accounts in Texas, North Carolina, Illinois, and New York that have a rating of Hot or Warm, or annual revenue over $2 million.
- CEO: the ability to export a report and manipulate it in spreadsheet software.

### 3. Create the Report Folders

- If you are not in the Sales app, open the App Launcher and select Sales, then click the Reports tab.
- Click New Folder. For Folder Label enter `Global Sales Reports`. Click in the Folder Unique Name box to auto-populate it (the unique name is not checked), then click Save.
- If the New Folder button is missing, the guidance is to create a new Trailhead Playground.
- Create three more folders as subfolders under Global Sales Reports: `Admin Lightning Experience Reports`, `Marketing Reports`, and `Adoption Reports`.

### 4. Create the Dashboard Folder

- Click the Dashboards tab, then New Folder.
- For Folder Label enter `Global Sales Dashboards`, click the Folder Unique Name box to auto-populate it, and click Save.

### 5. Share the Folders with the Sales Team

- Under Folders, click Created by Me, click the arrow beside Global Sales Dashboards, and select Share.
- In the Share With dropdown choose Role and Internal Subordinates.
- In the Search Roles box select Channel Sales Team, Eastern Sales Team, and Western Sales Team.
- Leave Access as View, click Share, then click Done.
- On the Reports tab, click Created by Me and repeat the sharing steps for Global Sales Reports.
- The three subfolders are automatically shared with the same teams as their parent folder, so you do not share them separately.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Report | A way to compare, evaluate, and categorize Salesforce data to answer business questions. |
| Dashboard | A visual display of key information drawn from reports. |
| Folder | A container used to organize reports or dashboards and to control who can access them. |
| Folder Unique Name | The API-style name auto-populated when you click its box. In this project it is not checked. |
| Role and Internal Subordinates | A sharing option that shares a folder with a chosen role and all roles below it in the hierarchy. |
| View access | Folder access level that lets users see the contents but not change them. |
| Subfolder | A folder created inside another folder. It inherits the parent folder's sharing. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three benefits of reports and dashboards.
- [ ] I can list each stakeholder's reporting needs.
- [ ] I can create the Global Sales Reports folder and its three subfolders.
- [ ] I can create the Global Sales Dashboards folder.
- [ ] I can share a folder using Role and Internal Subordinates with the three sales team roles at View access.
- [ ] I know subfolders inherit sharing from their parent folder.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which are benefits of reports and dashboards named in this unit?

- [x] **A. Visibility into data** ✅
- [x] **B. Time savings** ✅
- [x] **C. Flexibility** ✅
- [ ] D. Automatic data deletion

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists visibility, time savings, and flexibility. Reports do not delete data.

### Question 2

What is the Folder Label for the top-level report folder you create?

- [x] **A. Global Sales Reports** ✅
- [ ] B. Sales Reports Global
- [ ] C. Global Sales Dashboards
- [ ] D. Reports

**Answer:** A

> [!TIP]
>
> **Why:** The report folder is named Global Sales Reports. Global Sales Dashboards is the dashboard folder.

### Question 3

Which subfolders are created under Global Sales Reports?

- [x] **A. Admin Lightning Experience Reports** ✅
- [x] **B. Marketing Reports** ✅
- [x] **C. Adoption Reports** ✅
- [ ] D. Executive Reports

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The three subfolders are Admin Lightning Experience Reports, Marketing Reports, and Adoption Reports. Executive Reports is not part of the project.

### Question 4

Where do you click to create the dashboard folder?

- [x] **A. The Dashboards tab, then New Folder** ✅
- [ ] B. The Reports tab, then New Folder
- [ ] C. Setup, then Folders
- [ ] D. The App Launcher, then Dashboards Folder

**Answer:** A

> [!TIP]
>
> **Why:** Dashboard folders are created from the Dashboards tab with New Folder.

### Question 5

Which Share With option do you select when sharing the folders?

- [ ] A. Public Groups
- [ ] B. Users
- [x] **C. Role and Internal Subordinates** ✅
- [ ] D. Portal Roles

**Answer:** C

> [!TIP]
>
> **Why:** The steps say to choose Role and Internal Subordinates and then search for the sales team roles.

### Question 6

Which roles do you share the folders with?

- [x] **A. Channel Sales Team, Eastern Sales Team, Western Sales Team** ✅
- [ ] B. CEO, VP of Sales, VP of Marketing
- [ ] C. Marketing Team only
- [ ] D. System Administrator

**Answer:** A

> [!TIP]
>
> **Why:** The folders are shared with the Channel, Eastern, and Western Sales Teams.

### Question 7

What access level do you leave when sharing the folders?

- [ ] A. Edit
- [ ] B. Manage
- [x] **C. View** ✅
- [ ] D. No access

**Answer:** C

> [!TIP]
>
> **Why:** The instructions say to leave Access as View.

### Question 8

Do you need to share each subfolder separately?

- [ ] A. Yes, every subfolder must be shared individually
- [x] **B. No, subfolders are automatically shared with the same teams as the parent folder** ✅
- [ ] C. Only the Marketing Reports subfolder needs sharing
- [ ] D. No, subfolders can never be shared

**Answer:** B

> [!TIP]
>
> **Why:** The subfolders are automatically shared with the same teams as their parent folder.

### Question 9

Which stakeholder needs to export a report and manipulate it in spreadsheet software?

- [ ] A. VP of Sales
- [ ] B. VP of Marketing
- [x] **C. CEO** ✅
- [ ] D. Sales rep

**Answer:** C

> [!TIP]
>
> **Why:** The CEO needs to export and manipulate a report in spreadsheet software.

### Question 10

What should you do if the New Folder button is not present?

- [x] **A. Create a new Trailhead Playground** ✅
- [ ] B. Delete the Reports tab
- [ ] C. Use the Marketing app
- [ ] D. Ignore the step

**Answer:** A

> [!TIP]
>
> **Why:** The unit recommends creating a new Trailhead Playground if New Folder is missing.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C |
| 2 | A |
| 3 | A, B, C |
| 4 | A |
| 5 | C |
| 6 | A |
| 7 | C |
| 8 | B |
| 9 | C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Report and Dashboard Folders](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/run-and-modify-a-report)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [↪️ Next **2️⃣ Create a Simple Custom Report**](../02-create-a-simple-custom-report/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
