# Visualize Your Data

> [!NOTE]
>
> Section 7 of 7 · Project [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers) · original page: [Visualize Your Data](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/visualize-your-data-with-conditional-highlighting-report-charts-and-dashboards)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit finishes the sales and marketing reports project by turning report data into visuals. First you add a vertical bar (column) chart to the `Sales Rep Win Rates` report. Then you build a `Global Sales Dashboard` in Lightning Experience from several components: a vertical bar chart, a metric, a Lightning table and a gauge. The components draw on the `Opportunities by Rep` and `Sales Rep Win Rates` reports. You do the work in your own hands-on org, and the challenge is worth 100 points. Component arrangement on the dashboard is not checked when the step is verified.

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **6️⃣ Manage Reported Data**](../06-manage-reported-data/README.md)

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

### 1. Report charts

- Lightning Experience offers enhanced data charts that summarize reported data visually.
- You can change the chart type without changing the report itself.
- To add a chart: open the Reports tab, open `Sales Rep Win Rates`, and click Add Chart.
- Click the gear icon in the upper right of the chart to open the chart editor. Choose Column for a vertical bar chart.
- Set Chart Title to `Sales Rep Win Rates` and set the Y-Axis to Win Rate. Click the gear icon again to close the editor.
- Save with the arrow next to Edit, then choose Save.

### 2. What a dashboard is

- A dashboard is a visual representation of data from multiple reports.
- It displays data from custom source reports.
- It has a running user, who determines what data is visible.
- It shows data as of the last time it was refreshed.
- It can be scheduled to refresh and be emailed automatically.
- The Lightning Experience dashboard editor uses drag-and-drop and is responsive.

### 3. Creating the Global Sales Dashboard

- Open the Dashboards tab and click New Dashboard.
- Name it `Global Sales Dashboard`.
- Select the folder `Global Sales Dashboards` and click Create.

### 4. Dashboard components

- Vertical bar chart: click +Widget, choose Chart or Table, and select the `Opportunities by Rep` report. Display As is Vertical Bar Chart, Y-Axis is Record Count, and Show Values is selected. Title is `Sales Pipeline` and Subtitle is `Number of Open Opportunities by Rep`.
- Metric: use `Opportunities by Rep` and set Display As to Metric. Measure is Sum of Amount and Display Units is Shortened Number. Segment Range values are 1000000 and 3000000, replacing 33 and 67. Title is `Total Open Opportunities` and Footer is `Value of open opps in sales pipeline`. Drag it to the right of the bar chart.
- Table: use `Sales Rep Win Rates` and set Display As to Lightning Table. Remove the Account Name, Stage and Probability (%) columns, which leaves Opportunity Name and Amount. Title is `Opportunities Won`. Drag it to a third column.
- Gauge: use `Sales Rep Win Rates` and set Display As to Gauge. Leave the segment ranges as they are and set Measure to Win Rate. Title is `Company Win Rate` and Footer is `Ratio of won to closed opps`. Drag it to a fourth column.
- Resize components to fit four columns. Click Save, then Done.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Report chart | A visual summary of report data that can be changed without altering the report. |
| Dashboard | A visual representation of data from multiple reports, shown as of its last refresh and viewed through a running user. |
| Running user | The user whose access determines what data a dashboard shows. |
| Metric component | A dashboard component that shows a single key number, with optional segment ranges. |
| Gauge component | A dashboard component that shows a value against segment ranges, here the Win Rate. |
| Lightning Table | A Display As option that shows report columns as a table in a dashboard component. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can add a Column chart to Sales Rep Win Rates and save the report.
- [ ] I can list the characteristics of a dashboard.
- [ ] I can create the Global Sales Dashboard in the Global Sales Dashboards folder.
- [ ] I can build the bar chart, metric, table and gauge components with the correct reports, titles and settings.
- [ ] I know the metric segment ranges are 1000000 and 3000000.
- [ ] I know component arrangement isn't verified.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which are characteristics of a dashboard?

- [x] **A. Displays data from custom source reports** ✅
- [x] **B. Has a running user that determines what data is visible** ✅
- [ ] C. Always shows real-time data
- [x] **D. Can be scheduled to refresh and be emailed** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Dashboards use source reports, have a running user, and can be scheduled for refresh and email. They show data as of the last refresh, not in real time.

### Question 2

How do you change a report chart to a vertical bar chart?

- [x] **A. Choose Column in the chart editor** ✅
- [ ] B. Choose Gauge in the chart editor
- [ ] C. Create a new report
- [ ] D. Edit the report type

**Answer:** A

> [!TIP]
>
> **Why:** The gear icon opens the chart editor, where Column gives a vertical bar chart. The report itself doesn't change.

### Question 3

What is the Y-Axis for the Sales Rep Win Rates report chart?

- [ ] A. Record Count
- [x] **B. Win Rate** ✅
- [ ] C. Sum of Amount
- [ ] D. Probability

**Answer:** B

> [!TIP]
>
> **Why:** The chart's Y-Axis is set to Win Rate.

### Question 4

Which report feeds the Sales Pipeline chart?

- [ ] A. Sales Rep Win Rates
- [x] **B. Opportunities by Rep** ✅
- [ ] C. Global Sales
- [ ] D. Accounts by Rep

**Answer:** B

> [!TIP]
>
> **Why:** The Sales Pipeline vertical bar chart uses `Opportunities by Rep`, with Record Count on the Y-Axis.

### Question 5

What are the Segment Range values for the Total Open Opportunities metric?

- [ ] A. 33 and 67
- [x] **B. 1000000 and 3000000** ✅
- [ ] C. 1 and 3
- [ ] D. 100 and 300

**Answer:** B

> [!TIP]
>
> **Why:** The default 33 and 67 are replaced with 1000000 and 3000000, which are 1 million and 3 million.

### Question 6

Which columns remain in the Opportunities Won table?

- [x] **A. Opportunity Name and Amount** ✅
- [ ] B. Account Name and Stage
- [ ] C. Stage and Probability
- [ ] D. All columns

**Answer:** A

> [!TIP]
>
> **Why:** Account Name, Stage and Probability (%) are removed, which leaves Opportunity Name and Amount.

### Question 7

Which Measure does the Company Win Rate gauge use?

- [ ] A. Record Count
- [ ] B. Sum of Amount
- [x] **C. Win Rate** ✅
- [ ] D. Average Amount

**Answer:** C

> [!TIP]
>
> **Why:** The gauge uses `Sales Rep Win Rates` with Measure set to Win Rate.

### Question 8

Is component arrangement checked when the step is verified?

- [ ] A. Yes, all four columns must be exact
- [x] **B. No, arrangement is not checked** ✅
- [ ] C. Only the metric position is checked
- [ ] D. Only the gauge position is checked

**Answer:** B

> [!TIP]
>
> **Why:** The project says component arrangement isn't checked during verification.

### Question 9

Which folder holds the Global Sales Dashboard?

- [x] **A. Global Sales Dashboards** ✅
- [ ] B. Public Reports
- [ ] C. Private Dashboards
- [ ] D. Sales Reports

**Answer:** A

> [!TIP]
>
> **Why:** You select the `Global Sales Dashboards` folder when creating the dashboard.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, D |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | C |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Visualize Your Data](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/visualize-your-data-with-conditional-highlighting-report-charts-and-dashboards)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **6️⃣ Manage Reported Data**](../06-manage-reported-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
