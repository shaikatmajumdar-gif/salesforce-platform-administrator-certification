# Reports & Dashboards for Lightning Experience

> [!NOTE]
>
> Study guide for the Trailhead module [Reports & Dashboards for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards) · 5 sections · 49 quiz questions · ~1 hr 50 mins · +2,100 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **4️⃣ How to Update Records Using the External ID Using Data Loader**](../04-how-to-update-records-using-the-external-id-using-data-loade/README.md) · [↪️ Next **6️⃣ Compare Access Levels for Report and Dashboard Folders**](../06-compare-access-levels-for-report-and-dashboard-folders/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get to Know Lightning Reports and Dashboards](01-get-to-know-lightning-reports-and-dashboards/README.md) · 9 questions
   - This unit introduces the core building blocks of Lightning Experience analytics: reports, report types, and dashboards. It shows how to turn a business question into a reporting requirement and then into report criteria, using the story of admin Maria Jimenez and CEO Sita Nagappan-Alvarez at Ursa Major Solar. You learn what each building block does and how folders control access. After this unit you should be able to phrase business needs as answerable reporting questions and explain the difference between a report, a report type, and a dashboard.
2. [2️⃣ Create Reports with the Report Builder](02-create-reports-with-the-report-builder/README.md) · 10 questions
   - This unit walks you through building your first report in the Lightning Experience drag-and-drop report builder. You follow Lance Park, a sales rep at Ursa Major Solar, who wants to learn more about his accounts. You choose a report type, start the report, preview data, and save it as Direct Customer Accounts. You also learn what the Outline tab, the Filters tab and the Fields panel do, and how to run a report. The hands-on challenge asks you to build a Leads report named Lead Source Report and save it in the Public Reports folder.
3. [3️⃣ Filter Your Report](03-filter-your-report/README.md) · 10 questions
   - This unit shows how to narrow report results with filters in the Lightning Experience report builder. You learn the five filter types (standard filters, field filters, filter logic, cross filters and row limits), how to build each one using the Ursa Major Solar examples (Lance and Erin), and how to lock a filter so people can't change it on the report run page. The unit ends with a hands-on challenge: a Cases report that combines field filters with filter logic.
4. [4️⃣ Format Your Report](04-format-your-report/README.md) · 10 questions
   - This unit covers the three report formats in Lightning Experience: Tabular, Summary, and Matrix. It explains when to use each one and walks through building a sample report in each format. Tabular is the default and gives a simple list. Summary groups rows and adds subtotals and charts. Matrix groups by both rows and columns for an at-a-glance overview. You also build a matrix report of Closed Won opportunity amounts by close month and type.
5. [5️⃣ Visualize Your Data with the Lightning Dashboard Builder](05-visualize-your-data-with-the-lightning-dashboard-builder/README.md) · 10 questions
   - This unit explains how to visualize Salesforce data with the Lightning dashboard builder. You learn how dashboards (several report-based widgets on one page) differ from report charts (a single chart at the top of one report). You build a source report (Leads by Lead Source) and a dashboard (Leads Dashboard) with a donut chart widget. You also learn how dynamic dashboards show each viewer the data they can access, so one dashboard can replace many. The scenario is Ursa Major Solar, where Maria builds a pipeline view for Roberto.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get to Know Lightning Reports and Dashboards

- [ ] I can turn a business question into follow-up questions, requirements, and criteria.
- [ ] I can define a report, a report type, and a dashboard and say how they differ.
- [ ] I know a report type has a primary object and optional related objects.
- [ ] I know when to use a custom report type rather than a standard one.
- [ ] I know each dashboard widget uses one source report.
- [ ] I can explain the running user and dynamic dashboards.
- [ ] I know folders can be public, hidden, or shared, and which factors control access.

### Create Reports with the Report Builder

- [ ] I can open the report builder from the App Launcher or the Analytics tab.
- [ ] I can explain that the report type decides the available records and fields.
- [ ] I know to click All Time when the preview is empty.
- [ ] I can save a report with a name, an auto-generated unique name and a description.
- [ ] I can describe what the Outline tab, the Filters tab and the Fields panel do.
- [ ] I can add a field by searching or by dragging it.
- [ ] I know that Run executes the report and opens the run page.
- [ ] I know the challenge settings: Leads, State/Province, Lead Source, Lead Source Report, Public Reports.

### Filter Your Report

- [ ] Name the five filter types and what each does.
- [ ] Know that filter logic works only on field filters and needs at least 1 field filter.
- [ ] Know the default combination (AND) and how to write OR and NOT with parentheses.
- [ ] Know the steps to add a cross filter and subfilter, and that the child object determines the subfilter fields.
- [ ] Remember the not equals performance warning.
- [ ] Know how to lock a filter and that you save the report before sharing it.
- [ ] Recall the challenge: Cases report, Units = Days, logic (1 OR 2) AND 3 AND NOT 4, name Cases by Status, folder Public Reports.

### Format Your Report

- [ ] I can name the three report formats and say that Tabular is the default.
- [ ] I can match each format to its use case: list, group and summarize, or group and summarize by row and column.
- [ ] I know a tabular report needs a row limit to be used in a dashboard.
- [ ] I can build a tabular report of open opportunities with the right standard filters.
- [ ] I can build a summary report by adding a row group in Outline and toggling Detail Rows.
- [ ] I can build a matrix report with Sum of Amount, rows grouped by Close Month and columns grouped by Type.
- [ ] I know to use the smallest practical date range in production.
- [ ] I can complete the Case Status challenge: Cases, Opened Date, All Time, grouped by Status, saved in Public Reports.

### Visualize Your Data with the Lightning Dashboard Builder

- [ ] I can explain the difference between a dashboard and a report chart.
- [ ] I can name the four widget types and when to use each.
- [ ] I know that joined and historical trend reports cannot be dashboard sources.
- [ ] I can build a source report and then a dashboard with a donut chart widget.
- [ ] I can set up a dynamic dashboard with View Dashboard As set to The dashboard viewer.
- [ ] I know a dynamic dashboard cannot be stored in a private folder.
- [ ] I know which permissions let managers preview their team's view.
- [ ] I can add or hide a chart on a report.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Reports & Dashboards for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **4️⃣ How to Update Records Using the External ID Using Data Loader**](../04-how-to-update-records-using-the-external-id-using-data-loade/README.md) · [↪️ Next **6️⃣ Compare Access Levels for Report and Dashboard Folders**](../06-compare-access-levels-for-report-and-dashboard-folders/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
