# Format Your Report

> [!NOTE]
>
> Section 4 of 5 · Module [Reports & Dashboards for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards) · original page: [Format Your Report](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_report_formats)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the three report formats in Lightning Experience: Tabular, Summary, and Matrix. It explains when to use each one and walks through building a sample report in each format. Tabular is the default and gives a simple list. Summary groups rows and adds subtotals and charts. Matrix groups by both rows and columns for an at-a-glance overview. You also build a matrix report of Closed Won opportunity amounts by close month and type.

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [⬅️ Previous **3️⃣ Filter Your Report**](../03-filter-your-report/README.md) · [↪️ Next **5️⃣ Visualize Your Data with the Lightning Dashboard Builder**](../05-visualize-your-data-with-the-lightning-dashboard-builder/README.md)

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

### 1. Report formats at a glance

- There are three report formats: Tabular, Summary, and Matrix. Tabular is the default format.
- Tabular: primary use case is making a list.
- Summary: primary use case is grouping and summarizing.
- Matrix: primary use case is grouping and summarizing by both row and column.
- A tabular report can be used in a dashboard only if a row limit is set (the asterisk in the format comparison table).
- Bucket fields, formulas and cross-object formulas are listed in the comparison table but are not covered in this module.

### 2. Tabular reports

- Tabular reports are the simplest and fastest way to look at data. They work like a spreadsheet: an ordered set of fields in columns, with each matching record in a row.
- They are often best for tasks such as generating a mailing list.
- Example: Maria builds a report of all open opportunities for Lincoln. She uses the `Opportunities` report type.
- Filters used: Show Me = All opportunities, Opportunity Status = Open, and date filter on Created Date with range All Time.
- Default columns include Opportunity Name, Type, Lead Source, Amount, Close Date, Next Step, Stage, Probability (%), Fiscal Period, Age, Created Date, Opportunity Owner, Owner Role and Account Name.
- Save it as Open Opportunities This Year, add a description, store it in the Public Reports folder, then click Run.
- All Time is suggested for the Trailhead playground. In production, always set the smallest date range you can, because a report that sifts through many dates takes longer to return results.

### 3. Summary reports

- Summary reports are like tabular reports but also let you group rows, view subtotals and create charts.
- They are great for dashboards and are the workhorses of reporting. Most reports are in this format.
- Example: Roberto Alvarez (COO of Ursa Major Solar) wants to know how many closed cases were high, medium or low priority.
- Build it from the `Cases` report type in the Customer Support Reports category. Use Show Me = All Cases and Date Field = Opened Date with range All Time. Add a field filter where Closed equals True.
- Verify the columns: Case Owner, Subject, Date/Time Opened, Age, Open, Closed and Account Name.
- To make it a summary report, click Outline and under GROUP ROWS use Add group to select Priority.
- Turn off Detail Rows to see only the totals for each priority. You can click Detail Rows to toggle between showing and hiding the detail columns.
- Save as Closed Cases for All Time in the Public Reports folder.

### 4. Matrix reports

- Matrix reports group records by both rows and columns.
- They are the most time-consuming to set up but give the most detailed view of data.
- They suit an at-a-glance overview, especially totals such as revenue or quantity of products sold.
- Example: CEO Sita wants month-over-month revenue trends. Build a report from the `Opportunities` report type showing sales by type for each month.
- Filters: Show Me = All Opportunities, Opportunity Status = Closed Won, Date Field = Close Date with range All Time.
- Summarize the Amount column with Sum (the column menu, then Summarize, then Sum).
- Click Outline. Under GROUP ROWS add Close Month. Under GROUP COLUMNS add Type.
- Turn off Detail Rows because matrix reports are usually easiest to consume with details hidden.
- Save as Opportunities by Sum of Amount and click Run Report.

### 5. Hands-on challenge

- The challenge uses the `Cases` report type with Date = Opened Date and Range = All Time.
- Include the columns Case Owner, Subject and Account Name.
- Group rows by Status.
- Name the report Case Status and save it in the Public Reports folder.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Tabular report | The default and simplest format. It is a spreadsheet-like list of records in rows with fields in columns, with no grouping. |
| Summary report | A report that groups rows and shows subtotals. It can also have charts and is widely used in dashboards. |
| Matrix report | A report that groups records by both rows and columns, giving the most detailed at-a-glance view. |
| Outline | The report builder panel where you add groupings under GROUP ROWS and GROUP COLUMNS. |
| Detail Rows | A toggle that shows or hides the record-level rows so you can see only groupings and totals. |
| Report type | The choice made at the start of a new report (for example Opportunities or Cases) that determines which records and fields are available. |
| Standard filters | Built-in filters such as Show Me, status and date field with range, applied from the Filters panel. |
| Field filter | A filter added through the Add filter picklist on a specific field, for example Closed equals True. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three report formats and say that Tabular is the default.
- [ ] I can match each format to its use case: list, group and summarize, or group and summarize by row and column.
- [ ] I know a tabular report needs a row limit to be used in a dashboard.
- [ ] I can build a tabular report of open opportunities with the right standard filters.
- [ ] I can build a summary report by adding a row group in Outline and toggling Detail Rows.
- [ ] I can build a matrix report with Sum of Amount, rows grouped by Close Month and columns grouped by Type.
- [ ] I know to use the smallest practical date range in production.
- [ ] I can complete the Case Status challenge: Cases, Opened Date, All Time, grouped by Status, saved in Public Reports.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which report format is the default when you create a new report?

- [x] **A. Tabular** ✅
- [ ] B. Summary
- [ ] C. Matrix
- [ ] D. Joined

**Answer:** A

> [!TIP]
>
> **Why:** Tabular is the default format. You change to Summary or Matrix by adding groupings. Joined is not one of the three formats covered in this unit.

### Question 2

Which formats let you group records by BOTH rows and columns?

- [ ] A. Tabular
- [ ] B. Summary
- [x] **C. Matrix** ✅
- [ ] D. All three formats

**Answer:** C

> [!TIP]
>
> **Why:** Only matrix reports have both GROUP ROWS and GROUP COLUMNS. Summary reports group rows only, and tabular reports do not group.

### Question 3

Maria needs a simple list of all open opportunities, like a mailing list. Which format fits best?

- [x] **A. Tabular** ✅
- [ ] B. Summary
- [ ] C. Matrix
- [ ] D. Matrix with Detail Rows off

**Answer:** A

> [!TIP]
>
> **Why:** Tabular reports are the simplest and fastest option, with an ordered set of fields in columns and each record as a row. They suit lists such as mailing lists.

### Question 4

Which are true of summary reports? Select all that apply.

- [x] **A. They let you group rows and view subtotals** ✅
- [x] **B. They can have charts** ✅
- [ ] C. They are the most time-consuming format to set up
- [x] **D. They are the workhorses of reporting and are great for dashboards** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Summary reports add grouping, subtotals and charts to tabular reports, and most reports use this format. Matrix reports are the ones described as most time-consuming to set up.

### Question 5

In the summary report example, how do you see only the totals for each priority level?

- [x] **A. Turn off Detail Rows** ✅
- [ ] B. Remove the Priority grouping
- [ ] C. Change the date range to All Time
- [ ] D. Add a Closed = True filter

**Answer:** A

> [!TIP]
>
> **Why:** Turning off Detail Rows hides the individual records and leaves the grouped totals. Removing the grouping would undo the summary, and the filters change which records are included, not how they are displayed.

### Question 6

In the matrix report built for CEO Sita, how are the groupings set up?

- [ ] A. Rows by Type, columns by Close Month
- [x] **B. Rows by Close Month, columns by Type** ✅
- [ ] C. Rows by Close Month only
- [ ] D. Columns by Stage, rows by Owner

**Answer:** B

> [!TIP]
>
> **Why:** The steps add Close Month under GROUP ROWS and Type under GROUP COLUMNS, which shows sales by type for each month.

### Question 7

Which filter combination did the matrix report use to show revenue?

- [ ] A. Open opportunities, Created Date
- [x] **B. Closed Won opportunities, Close Date, All Time** ✅
- [ ] C. All cases, Opened Date
- [ ] D. Closed Lost opportunities, Close Date

**Answer:** B

> [!TIP]
>
> **Why:** The matrix example uses Show Me = All Opportunities, Opportunity Status = Closed Won, and Date Field = Close Date with All Time, then sums Amount.

### Question 8

What is the recommended practice for date ranges in a production org?

- [ ] A. Always use All Time
- [x] **B. Set the smallest date range you can** ✅
- [ ] C. Never filter on dates
- [ ] D. Use only Created Date

**Answer:** B

> [!TIP]
>
> **Why:** All Time is suggested only for the Trailhead playground. In production, a smaller range gives faster results because the report has to sift through fewer dates.

### Question 9

Where do you add row and column groupings when converting a report to summary or matrix format?

- [x] **A. The Outline panel** ✅
- [ ] B. The Filters panel
- [ ] C. The Save dialog
- [ ] D. The report folder

**Answer:** A

> [!TIP]
>
> **Why:** Clicking Outline shows GROUP ROWS and GROUP COLUMNS, each with an Add group picklist. Filters only limit which records appear.

### Question 10

In the hands-on challenge, what is the report grouped by?

- [ ] A. Priority
- [x] **B. Status** ✅
- [ ] C. Close Month
- [ ] D. Type

**Answer:** B

> [!TIP]
>
> **Why:** The challenge is a Cases report with Opened Date, All Time, and the columns Case Owner, Subject and Account Name. It is grouped by Status and named Case Status. Priority and Close Month were used in other examples.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A |
| 4 | A, B, D |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Format Your Report](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_report_formats)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [⬅️ Previous **3️⃣ Filter Your Report**](../03-filter-your-report/README.md) · [↪️ Next **5️⃣ Visualize Your Data with the Lightning Dashboard Builder**](../05-visualize-your-data-with-the-lightning-dashboard-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
