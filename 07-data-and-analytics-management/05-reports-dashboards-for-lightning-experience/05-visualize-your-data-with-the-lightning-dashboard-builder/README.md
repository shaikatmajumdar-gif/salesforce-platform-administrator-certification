# Visualize Your Data with the Lightning Dashboard Builder

> [!NOTE]
>
> Section 5 of 5 · Module [Reports & Dashboards for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards) · original page: [Visualize Your Data with the Lightning Dashboard Builder](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_visualizing_data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to visualize Salesforce data with the Lightning dashboard builder. You learn how dashboards (several report-based widgets on one page) differ from report charts (a single chart at the top of one report). You build a source report (Leads by Lead Source) and a dashboard (Leads Dashboard) with a donut chart widget. You also learn how dynamic dashboards show each viewer the data they can access, so one dashboard can replace many. The scenario is Ursa Major Solar, where Maria builds a pipeline view for Roberto.

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [⬅️ Previous **4️⃣ Format Your Report**](../04-format-your-report/README.md)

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

### 1. Dashboards versus report charts

- A dashboard presents multiple reports side by side as dashboard widgets on a single page layout. Widgets can be charts, tables, metrics, or gauges.
- Each widget shows rich text, an image, or data from one source report.
- A report chart is a single chart placed at the top of a report, so you see the chart and the report results in one view. Use it when you do not need a full dashboard.
- You can also add charts to record page layouts.

### 2. Dashboard builder and widget types

- Launch the dashboard builder from the Dashboards tab by clicking New Dashboard. Enter a name and click Create.
- Click + Widget to add a widget, or + Filter to add a filter. Click a widget to resize it, delete it, or change its source report. Drag widgets to position them. A responsive grid layout supports different widget sizes.
- Chart: shows data graphically, with many chart types available.
- Gauge: shows a single value within a range of custom values.
- Metric: shows one key value.
- Table: shows a set of report data in columns.
- You cannot choose joined reports or historical trend reports as the source report for a dashboard widget.

### 3. Creating the report and dashboard

- Create the source report first. On the Reports tab, click New Report, select the Leads report type, and click Start Report.
- Set the Show Me filter to All Leads. Set the Date Field to Create Date and the Range to All Time.
- Group rows by Lead Source. Include columns such as Lead Owner, First Name, Last Name, Title, Company/Account, Rating, Street, and Email. Save the report as Leads by Lead Source and run it.
- Create the dashboard from the Dashboards tab by clicking New Dashboard. Name it Leads Dashboard, optionally add a description, and click Create.
- Click + Widget and choose Chart or Table. Select the report Leads by Lead Source and choose the donut chart. Confirm the title, optionally add a subtitle and footer, and click Add.
- Click Save, then click Done.

### 4. Dynamic dashboards

- In a dynamic dashboard, each viewer sees the data they have access to, based on their security and sharing settings. You do not need a separate dashboard per user.
- In the Ursa Major Solar example (1 VP, 4 managers, 40 reps), 45 dashboards are replaced by two dynamic dashboards in one folder. One is for reps (bookings gauge and activities table). The other is for managers and the VP (bookings gauge and close rates column chart).
- Managers with the View My Team's Dashboards or View All Data permission can preview the dashboard as users under them in the role hierarchy.
- You cannot save a dynamic dashboard in a private folder.
- Setup: create a dashboard folder and a report folder and share them with the audience. Create or edit the dashboard and open its properties. Under View Dashboard As, select The dashboard viewer. Optionally select Let dashboard viewers choose whom they view the dashboard as. Click Save in Properties, then Save in the dashboard builder.

### 5. Adding a report chart

- Open the report from the Reports tab. A chart may already appear at the top. If not, click the add chart button.
- You can show or hide the chart at any time with the chart icon.

### 6. Challenge summary

- Build an Opportunities report with Close Date, All Time, the columns Opportunity Name and Opportunity Owner, grouped by Stage. Name it Opportunities in Stages.
- Create a dashboard named Big Deals. Add a Chart or Table widget with the report Opportunities in Stages, the title Opportunities in Stages, and a donut chart. Save the dashboard.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Dashboard | A page of widgets that present data from multiple source reports graphically. |
| Dashboard widget | A component on a dashboard (chart, gauge, metric, table, rich text, or image). Data widgets draw on one report. |
| Report chart | A single chart added at the top of a report. |
| Dynamic dashboard | A dashboard that runs as the viewer, so each person sees only the data they can access. |
| Gauge | A widget that shows a single value within a range of custom values. |
| Metric | A widget that shows one key value. |
| Source report | The report that supplies data to a widget. It cannot be a joined or historical trend report. |
| View Dashboard As | A dashboard property that sets the running user. Choosing The dashboard viewer makes the dashboard dynamic. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

Which report types can NOT be used as the source report for a dashboard widget?

- [x] **A. Joined reports** ✅
- [x] **B. Historical trend reports** ✅
- [ ] C. Summary reports
- [ ] D. Tabular reports

**Answer:** A, B

> [!TIP]
>
> **Why:** Joined reports and historical trend reports cannot be dashboard source reports. Summary and tabular reports can.

### Question 2

Which widget type should you use to show a single value within a range of custom values?

- [ ] A. Chart
- [x] **B. Gauge** ✅
- [ ] C. Metric
- [ ] D. Table

**Answer:** B

> [!TIP]
>
> **Why:** A gauge shows a single value within a range. A metric shows one key value without a range. A chart shows data graphically, and a table shows columns of data.

### Question 3

What is the main advantage of a dynamic dashboard?

- [ ] A. It refreshes automatically every minute
- [x] **B. Each viewer sees the data they can access, so one dashboard serves many users** ✅
- [ ] C. It can be stored in a private folder
- [ ] D. It can use joined reports

**Answer:** B

> [!TIP]
>
> **Why:** A dynamic dashboard runs as the viewer, so the data follows their security and sharing settings. Dynamic dashboards cannot be saved in private folders.

### Question 4

Which setting under View Dashboard As makes a dashboard dynamic?

- [ ] A. Me
- [ ] B. A specific user
- [x] **C. The dashboard viewer** ✅
- [ ] D. The dashboard owner

**Answer:** C

> [!TIP]
>
> **Why:** Selecting The dashboard viewer makes the dashboard run as whoever is viewing it.

### Question 5

In the Ursa Major Solar example, how many dynamic dashboards replace the 45 individual ones?

- [ ] A. One
- [x] **B. Two** ✅
- [ ] C. Four
- [ ] D. Forty-five

**Answer:** B

> [!TIP]
>
> **Why:** One dashboard serves the reps. A second serves managers and the VP, who need the same metrics.

### Question 6

How does a report chart differ from a dashboard?

- [ ] A. A report chart can combine many reports
- [x] **B. A report chart is one chart shown at the top of a single report** ✅
- [ ] C. A report chart can only be a table
- [ ] D. A report chart needs a dynamic dashboard

**Answer:** B

> [!TIP]
>
> **Why:** A report chart sits at the top of one report. A dashboard combines widgets from multiple reports.

### Question 7

Which permissions let a manager preview a dashboard as users under them in the role hierarchy?

- [x] **A. View My Team's Dashboards** ✅
- [x] **B. View All Data** ✅
- [ ] C. Modify All Data
- [ ] D. Manage Dashboards

**Answer:** A, B

> [!TIP]
>
> **Why:** Managers with View My Team's Dashboards or View All Data can preview the dashboard from their team members' point of view.

### Question 8

What must you do first when building the Leads Dashboard?

- [x] **A. Create the source report, Leads by Lead Source** ✅
- [ ] B. Create a report folder only
- [ ] C. Add a filter
- [ ] D. Select the donut chart

**Answer:** A

> [!TIP]
>
> **Why:** Widgets draw on source reports, so the report must exist before you add the widget.

### Question 9

Where can a dynamic dashboard NOT be saved?

- [ ] A. A shared folder
- [x] **B. A private folder** ✅
- [ ] C. A dashboard folder shared with users
- [ ] D. A public folder

**Answer:** B

> [!TIP]
>
> **Why:** Dynamic dashboards cannot be saved in a private folder. Store them in a folder shared with the intended audience.

### Question 10

Which are valid actions after you click a widget in the dashboard builder?

- [x] **A. Resize it** ✅
- [x] **B. Delete it** ✅
- [x] **C. Change its source report** ✅
- [ ] D. Convert it into a joined report

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You can resize a widget, delete it, or change its source report. You cannot turn it into a joined report, and joined reports are not allowed as sources anyway.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A, B |
| 8 | A |
| 9 | B |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Visualize Your Data with the Lightning Dashboard Builder](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_visualizing_data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [⬅️ Previous **4️⃣ Format Your Report**](../04-format-your-report/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
