# Create a Simple Custom Report

> [!NOTE]
>
> Section 2 of 7 · Project [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers) · original page: [Create a Simple Custom Report](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/create-a-simple-custom-report)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through building your first custom report in Salesforce Lightning Report Builder. You first adjust settings: you assign yourself the CEO role so all report data is visible, and you update the Close Date on all existing opportunities to today's date so the current fiscal quarter report returns data. Then you create an Opportunities report. You group it by Opportunity Owner, filter it to open opportunities closing in the current fiscal quarter, remove unneeded columns, and summarize Amount with a Sum. Finally, you save it as `Opportunities by Rep` in the Global Sales Reports folder. The unit ends with a challenge worth 100 points.

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **1️⃣ Create Report and Dashboard Folders**](../01-create-report-and-dashboard-folders/README.md) · [↪️ Next **3️⃣ Filter Your Reports**](../03-filter-your-reports/README.md)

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

### 1. Adjust Settings: assign the CEO role

- Before creating the first report, associate the role of CEO with your own user so all report data is viewable.
- Path: gear icon > Setup > enter Users in Quick Find > Users > click Edit next to your name > set Role to CEO > Save.

### 2. Adjust Settings: update opportunity Close Dates

- All existing opportunities need their Close Date edited so the correct data appears when you run the current fiscal quarter report.
- Path: App Launcher > Sales > Opportunities tab > Recently Viewed > All Opportunities list view.
- Select the checkbox to the left of Opportunity Name to select all opportunities.
- Hover over the Close Date of one opportunity and click the pencil icon. Type today's date, select the checkbox Update 31 selected items, click Apply, then click Save at the bottom of the screen.
- If no checkboxes appear, opportunity record types may be applied in the org. Add a filter to the All Opportunities list view: Opportunity Record Type equals, with 0 options selected. Then click Done and Save.

### 3. Start a new report

- Click Reports > New Report. Under Recently Used on the left, click All.
- In Search Report Types enter Opportunities, select Opportunities, and click Start Report.

### 4. Lightning Report Builder panes

- Fields pane (1): shows fields from the selected report type, organized by folder. Use Quick Find and field type filters. Drag fields into the Outline or double click them to add them.
- Outline pane (2): add, remove and arrange columns by drag and drop. You can also add Bucket Columns and Summary Formula Columns here.
- Filters pane (3): sets the view, time frame and custom filters to limit the data shown.
- Preview (4): a dynamic preview where you can add, reorder and remove columns, summary fields, formulas, groupings and blocks. It shows only a limited number of records. Run the report to see all results.

### 5. Set grouping and filters

- Enable Update Preview Automatically in the upper-right of Report Builder.
- In the Preview, click the arrow next to the Opportunity Owner column heading and select Group Rows by This Field.
- In the Filters pane, ensure Close Date is set to Current FQ (current fiscal quarter).
- Click Opportunity Status, select Open, and click Apply.

### 6. Remove columns and add a summary

- In the Outline pane, click the X next to these columns to remove them: Owner Role, Fiscal Period, Expected Revenue, Age, Created Date, Next Step, Lead Source, Type.
- To add a summary field, click the arrow next to the Amount column heading, select Summarize, then click Sum.

### 7. Save the report

- Click Save & Run, then fill in the details. Report Name: `Opportunities by Rep`.
- Click in the Report Unique Name box to auto-populate it. The unique name isn't checked in this project.
- Report Description: What opportunities do reps have in the pipeline?
- Click Select Folder, choose Global Sales Reports, click Select Folder, then click Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning Report Builder | A visual editor for creating and editing reports, with Fields, Outline and Filters panes and a Preview. |
| Report type | Determines which records and fields are available in a report, for example Opportunities. |
| Summary report | A report whose rows are grouped by a field and that can show summaries, such as a sum, for each group. |
| Current FQ | A Close Date range value meaning the current fiscal quarter. |
| Bucket Column | A column, added in the Outline pane, that groups report values into categories you define. |
| Summary Formula Column | A formula column that can be added in the Outline pane to calculate over summarized data. |
| Update Preview Automatically | A Report Builder setting that refreshes the preview as you make changes. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Set your user Role to CEO in Setup > Users.
- [ ] Update all opportunities' Close Date to today's date using list view inline editing and Update 31 selected items.
- [ ] Create a new report with the Opportunities report type.
- [ ] Name the four Report Builder areas: Fields, Outline, Filters and Preview.
- [ ] Group rows by Opportunity Owner.
- [ ] Filter Close Date to Current FQ and Opportunity Status to Open.
- [ ] Remove the eight listed columns in the Outline pane.
- [ ] Summarize Amount with Sum.
- [ ] Save as Opportunities by Rep in Global Sales Reports with the description What opportunities do reps have in the pipeline?

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why do you set your user's Role to CEO at the start of this project?

- [x] **A. So all report data is viewable** ✅
- [ ] B. So you can create list views
- [ ] C. So you can install Salesforce Starter
- [ ] D. So the report unique name is validated

**Answer:** A

> [!TIP]
>
> **Why:** Associating the CEO role with your user lets you see all report data. The other options aren't reasons given in the project.

### Question 2

Why do you change the Close Date of all existing opportunities to today's date?

- [ ] A. To delete old opportunities
- [x] **B. So the correct data appears when you run the current fiscal quarter report** ✅
- [ ] C. To change the owner of each opportunity
- [ ] D. To make the Amount field editable

**Answer:** B

> [!TIP]
>
> **Why:** The report filters on Close Date = Current FQ, so the opportunities need Close Dates in the current quarter to appear.

### Question 3

Which Report Builder pane lets you add, remove and arrange columns by drag and drop, and add Bucket Columns?

- [ ] A. Fields pane
- [x] **B. Outline pane** ✅
- [ ] C. Filters pane
- [ ] D. Preview only

**Answer:** B

> [!TIP]
>
> **Why:** The Outline pane handles columns, bucket columns and summary formula columns. The Fields pane lists available fields, and the Filters pane limits data.

### Question 4

Which report type do you select for this report?

- [ ] A. Accounts
- [ ] B. Leads
- [x] **C. Opportunities** ✅
- [ ] D. Campaigns

**Answer:** C

> [!TIP]
>
> **Why:** You search Report Types for Opportunities and select it before clicking Start Report.

### Question 5

Which statements about the Preview are true?

- [ ] A. It shows all records in the report
- [x] **B. It shows only a limited number of records** ✅
- [x] **C. You can add, reorder and remove columns and groupings in it** ✅
- [x] **D. You must run the report to see all results** ✅

**Answer:** B, C, D

> [!TIP]
>
> **Why:** The Preview is dynamic and editable but limited in rows. Run the report to see all results. It does not show every record.

### Question 6

How do you group the report by rep?

- [x] **A. Click the arrow next to Opportunity Owner and select Group Rows by This Field** ✅
- [ ] B. Click the arrow next to Amount and select Summarize
- [ ] C. Set Close Date to Current FQ
- [ ] D. Remove the Owner Role column

**Answer:** A

> [!TIP]
>
> **Why:** Grouping is done from the column heading menu for Opportunity Owner. Summarize adds a calculation, and the Close Date setting is a filter.

### Question 7

Which filter settings are used in this report?

- [x] **A. Close Date = Current FQ** ✅
- [x] **B. Opportunity Status = Open** ✅
- [ ] C. Opportunity Status = Closed Won
- [ ] D. Close Date = All Time

**Answer:** A, B

> [!TIP]
>
> **Why:** The scope is Close Date set to Current FQ and Opportunity Status set to Open.

### Question 8

How do you add a total of the Amount column?

- [x] **A. Amount column arrow > Summarize > Sum** ✅
- [ ] B. Amount column arrow > Remove column
- [ ] C. Add a Bucket Column
- [ ] D. Change Role to CEO

**Answer:** A

> [!TIP]
>
> **Why:** Use the arrow on the Amount heading, choose Summarize, then Sum.

### Question 9

Where and under what name do you save the finished report?

- [ ] A. Private Reports folder as My Opps
- [x] **B. Global Sales Reports folder as Opportunities by Rep** ✅
- [ ] C. Public Reports folder as Pipeline
- [ ] D. Global Sales Reports folder as Sales Dashboard

**Answer:** B

> [!TIP]
>
> **Why:** The project saves the report as Opportunities by Rep in the Global Sales Reports folder.

### Question 10

You don't see checkboxes next to opportunities in the All Opportunities list view. What is the likely cause and fix?

- [x] **A. Opportunity record types are applied; add a filter Opportunity Record Type equals with 0 options selected, then Save** ✅
- [ ] B. Your role is not CEO; delete the list view
- [ ] C. The report type is wrong; restart the report
- [ ] D. Close Date is empty; clear the filter

**Answer:** A

> [!TIP]
>
> **Why:** The project notes that record types in the org can hide checkboxes. The fix is the Opportunity Record Type filter with 0 options selected, then Done and Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | B, C, D |
| 6 | A |
| 7 | A, B |
| 8 | A |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Simple Custom Report](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/create-a-simple-custom-report)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **1️⃣ Create Report and Dashboard Folders**](../01-create-report-and-dashboard-folders/README.md) · [↪️ Next **3️⃣ Filter Your Reports**](../03-filter-your-reports/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
