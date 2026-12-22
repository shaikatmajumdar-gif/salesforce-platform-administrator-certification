# Create Reports and Dashboards for Sales and Marketing Managers

> [!NOTE]
>
> Study guide for the Trailhead project [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers) · 7 sections · 65 quiz questions · ~1 hr 40 mins · +700 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **6️⃣ Compare Access Levels for Report and Dashboard Folders**](../06-compare-access-levels-for-report-and-dashboard-folders/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Create Report and Dashboard Folders](01-create-report-and-dashboard-folders/README.md) · 10 questions
   - This unit introduces the reports and dashboards project and walks you through the first hands-on task: organizing your work in folders. You learn why reports and dashboards matter (visibility into data, time savings, flexibility), see the reporting needs of three stakeholders (VP of Sales, VP of Marketing, CEO), and then create and share the report and dashboard folders you will use for the rest of the project. Folders are created in the Sales app from the Reports and Dashboards tabs, and sharing is done with the Sales team roles using View access.
2. [2️⃣ Create a Simple Custom Report](02-create-a-simple-custom-report/README.md) · 10 questions
   - This unit walks you through building your first custom report in Salesforce Lightning Report Builder. You first adjust settings: you assign yourself the CEO role so all report data is visible, and you update the Close Date on all existing opportunities to today's date so the current fiscal quarter report returns data. Then you create an Opportunities report. You group it by Opportunity Owner, filter it to open opportunities closing in the current fiscal quarter, remove unneeded columns, and summarize Amount with a Sum. Finally, you save it as `Opportunities by Rep` in the Global Sales Reports folder. The unit ends with a challenge worth 100 points.
3. [3️⃣ Filter Your Reports](03-filter-your-reports/README.md) · 9 questions
   - This unit is a hands-on project in Report Builder. You build two reports for stakeholders. First, a Central and Eastern Target Accounts report for the VP of Marketing. It uses standard filters plus custom filter logic. Second, a Users Not Logged in Last 7 Days report for the CEO. It uses a relative date filter. You can add up to 20 additional filters in the Filters pane. You can combine them with AND, OR and NOT logic. Relative dates such as `LAST 7 DAYS` or `THIS YEAR` replace fixed calendar dates, so the report stays current. The project takes about 15 minutes and ends with a challenge worth 100 points.
4. [4️⃣ Group and Categorize Your Data](04-group-and-categorize-your-data/README.md) · 9 questions
   - This unit is a hands-on project in which you help a VP of Sales by grouping and categorizing opportunity data in Salesforce reports. First, you edit the existing Opportunities by Rep report so it is grouped by Opportunity Owner (rows) and by the calendar month of Close Date (columns). That turns it into a matrix report, and you save it as a new report. Then you build a new Opportunity report that uses a bucket column to sort deals into Small, Medium and Large by Amount. You group that report by Stage and Opportunity Owner (rows) and by Size (columns), and you save it as Pipeline Matrix Report Current FQ. The unit ends with a +100 point challenge that checks your work in your hands-on org.
5. [5️⃣ Use Summary Formulas in Your Reports](05-use-summary-formulas-in-your-reports/README.md) · 9 questions
   - This unit is a short hands-on project (about 15 minutes) in which you add a custom summary formula to a report. You modify the existing Opportunities by Rep report so it shows only closed opportunities, add a summary formula called Win Rate (won divided by closed), and save the result as a new report called Sales Rep Win Rates in the Global Sales Reports folder. The goal is to show a VP of Sales how well each rep is closing deals, not just what is in their pipelines. The project is done in your own hands-on org.
6. [6️⃣ Manage Reported Data](06-manage-reported-data/README.md) · 9 questions
   - This unit covers how to export a Salesforce report to a file so you can work with the data in spreadsheet software. Reports and dashboards are powerful, but sometimes you need a printable, adjustable copy of the data. In the project you run the Users Not Logged in Last 7 Days report, export its details as a comma-delimited .csv file, open it in a spreadsheet, and save it as Users Not Logged in Last 7 Days Export Details. The unit takes about 10 minutes and ends with a hands-on challenge worth 100 points.
7. [7️⃣ Visualize Your Data](07-visualize-your-data/README.md) · 9 questions
   - This unit finishes the sales and marketing reports project by turning report data into visuals. First you add a vertical bar (column) chart to the `Sales Rep Win Rates` report. Then you build a `Global Sales Dashboard` in Lightning Experience from several components: a vertical bar chart, a metric, a Lightning table and a gauge. The components draw on the `Opportunities by Rep` and `Sales Rep Win Rates` reports. You do the work in your own hands-on org, and the challenge is worth 100 points. Component arrangement on the dashboard is not checked when the step is verified.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Create Report and Dashboard Folders

- [ ] I can name the three benefits of reports and dashboards.
- [ ] I can list each stakeholder's reporting needs.
- [ ] I can create the Global Sales Reports folder and its three subfolders.
- [ ] I can create the Global Sales Dashboards folder.
- [ ] I can share a folder using Role and Internal Subordinates with the three sales team roles at View access.
- [ ] I know subfolders inherit sharing from their parent folder.

### Create a Simple Custom Report

- [ ] Set your user Role to CEO in Setup > Users.
- [ ] Update all opportunities' Close Date to today's date using list view inline editing and Update 31 selected items.
- [ ] Create a new report with the Opportunities report type.
- [ ] Name the four Report Builder areas: Fields, Outline, Filters and Preview.
- [ ] Group rows by Opportunity Owner.
- [ ] Filter Close Date to Current FQ and Opportunity Status to Open.
- [ ] Remove the eight listed columns in the Outline pane.
- [ ] Summarize Amount with Sum.
- [ ] Save as Opportunities by Rep in Global Sales Reports with the description What opportunities do reps have in the pipeline?

### Filter Your Reports

- [ ] Remember the limit of 20 additional filters.
- [ ] Create the four account filters and write `1 AND 2 AND (3 OR 4)`.
- [ ] Save Central and Eastern Target Accounts in Marketing Reports.
- [ ] Use a relative date filter, Last Login not equal to `LAST 7 DAYS`, in the Users report.
- [ ] Add the Login Access Exp. Date column.
- [ ] Save Users Not Logged in Last 7 Days in Adoption Reports.

### Group and Categorize Your Data

- [ ] Explain what a matrix report is and why it's useful.
- [ ] Group rows and columns, and set Group Date By to Calendar Month.
- [ ] Turn off Detail Rows, Subtotals and Grand Total in the Preview pane.
- [ ] Save an edited report with Save As and fill in the name, unique name and description.
- [ ] Create a bucket column on Amount named Size with Small, Medium and Large ranges.
- [ ] Apply the Current FQ and Open filters, and remove the unneeded columns.
- [ ] Save the reports in Global Sales Reports.

### Use Summary Formulas in Your Reports

- [ ] Summary formulas: up to five per summary or matrix report
- [ ] Filter Opportunity Status = Closed
- [ ] Formula Win Rate, Percent, 2 decimals
- [ ] Formula is `WON:SUM/CLOSED:SUM`
- [ ] Validate, then Apply, then turn Detail Rows off
- [ ] Save As Sales Rep Win Rates in Global Sales Reports, then Run

### Manage Reported Data

- [ ] I can state why you would export a report (spreadsheet manipulation and printing).
- [ ] I know that the export supports .CSV and .XLS.
- [ ] I know that exports lose formatting, groupings, and subtotals.
- [ ] I can find Export under the arrow next to Edit.
- [ ] I remember to choose Details Only, Comma Delimited .csv, and ISO-8859-1 encoding.
- [ ] I know to save the file as Users Not Logged in Last 7 Days Export Details.

### Visualize Your Data

- [ ] I can add a Column chart to Sales Rep Win Rates and save the report.
- [ ] I can list the characteristics of a dashboard.
- [ ] I can create the Global Sales Dashboard in the Global Sales Dashboards folder.
- [ ] I can build the bar chart, metric, table and gauge components with the correct reports, titles and settings.
- [ ] I know the metric segment ranges are 1000000 and 3000000.
- [ ] I know component arrangement isn't verified.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **6️⃣ Compare Access Levels for Report and Dashboard Folders**](../06-compare-access-levels-for-report-and-dashboard-folders/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
