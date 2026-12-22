# Use Summary Formulas in Your Reports

> [!NOTE]
>
> Section 5 of 7 · Project [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers) · original page: [Use Summary Formulas in Your Reports](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/use-summary-formulas-in-your-reports)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short hands-on project (about 15 minutes) in which you add a custom summary formula to a report. You modify the existing Opportunities by Rep report so it shows only closed opportunities, add a summary formula called Win Rate (won divided by closed), and save the result as a new report called Sales Rep Win Rates in the Global Sales Reports folder. The goal is to show a VP of Sales how well each rep is closing deals, not just what is in their pipelines. The project is done in your own hands-on org.

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **4️⃣ Group and Categorize Your Data**](../04-group-and-categorize-your-data/README.md) · [↪️ Next **6️⃣ Manage Reported Data**](../06-manage-reported-data/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. What summary formulas are

- Summary formulas calculate additional totals based on the numerical values in your report.
- They go beyond the standard summaries (sum, average, max, min) used in an earlier step.
- You can add up to five summary formulas to a summary report or a matrix report.
- They create calculated summaries of numerical fields, for example a ratio such as win rate.

### 2. Business scenario

- The VP of Sales already knows what is in each rep's pipeline. She now wants to see how reps are closing deals.
- The report shows what percentage of closed opportunities were actually won, by sales rep.

### 3. Step 1: Filter to closed opportunities

- Click the Reports tab.
- Click the arrow next to the Opportunities by Rep report and select Edit.
- In the Filters pane, click Opportunity Status, select Closed, then click Apply.

### 4. Step 2: Add the Win Rate summary formula

- Open the Outline pane. If options do not fit on screen, zoom out in your browser settings.
- Click the arrow next to Columns and click Add Summary Formula.
- Set Column Name to Win Rate.
- Set Description to Ratio of won to closed opportunities.
- Set Formula Output Type to Percent.
- Set Decimal Points to 2.
- On the Fields tab, search for won, select Won under Opportunity Information, choose Sum, and click Insert.
- Place the cursor after SUM, type /, then search for and select Closed, choose Sum, and click Insert.
- The formula must read `WON:SUM/CLOSED:SUM`.
- Click Validate to check for errors, then click Apply.
- At the bottom of the Preview pane, turn the Detail Rows toggle off.

### 5. Step 3: Save as a new report

- Click the arrow next to Save and choose Save As.
- Report Name: Sales Rep Win Rates.
- Click in the Report Unique Name box to auto-populate it. The unique name is not checked for this project.
- Report Description: How well are my sales reps closing?
- Make sure the folder is Global Sales Reports.
- Click Save, then click Run.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Summary formula | A custom calculation on the numeric summaries of a summary or matrix report. A report can have up to five. |
| Formula Output Type | The data type of the formula result, such as Percent. This project uses Percent. |
| Validate | The button that checks the formula for errors before you apply it. |
| Detail Rows toggle | A Preview pane control that shows or hides individual record rows. Turn it off to see only the summaries. |
| Outline pane | The report builder pane where you manage columns, groupings and summary formulas. |
| Win Rate | The custom formula `WON:SUM/CLOSED:SUM`, the ratio of won to closed opportunities. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Win Rate summary formula

```
WON:SUM/CLOSED:SUM
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Summary formulas: up to five per summary or matrix report
- [ ] Filter Opportunity Status = Closed
- [ ] Formula Win Rate, Percent, 2 decimals
- [ ] Formula is `WON:SUM/CLOSED:SUM`
- [ ] Validate, then Apply, then turn Detail Rows off
- [ ] Save As Sales Rep Win Rates in Global Sales Reports, then Run

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the maximum number of summary formulas you can add to a summary or matrix report?

- [ ] A. One
- [ ] B. Three
- [x] **C. Five** ✅
- [ ] D. Ten

**Answer:** C

> [!TIP]
>
> **Why:** The project states you can add up to five summary formulas to summary and matrix reports.

### Question 2

Which formula calculates the Win Rate in this project?

- [ ] A. `CLOSED:SUM/WON:SUM`
- [x] **B. `WON:SUM/CLOSED:SUM`** ✅
- [ ] C. `WON:SUM*CLOSED:SUM`
- [ ] D. `WON:SUM-CLOSED:SUM`

**Answer:** B

> [!TIP]
>
> **Why:** Win rate is the ratio of won to closed opportunities, so won is divided by closed. The reverse ratio would give a value over 100%.

### Question 3

Which Formula Output Type and decimal setting are used for the Win Rate formula?

- [ ] A. Number, 0
- [ ] B. Currency, 2
- [x] **C. Percent, 2** ✅
- [ ] D. Percent, 0

**Answer:** C

> [!TIP]
>
> **Why:** The project sets Formula Output Type to Percent and Decimal Points to 2.

### Question 4

Which filter change limits the Opportunities by Rep report to closed opportunities?

- [x] **A. Set Opportunity Status to Closed** ✅
- [ ] B. Set Opportunity Status to Open
- [ ] C. Remove all filters
- [ ] D. Group by Stage

**Answer:** A

> [!TIP]
>
> **Why:** In the Filters pane you click Opportunity Status, select Closed, and click Apply.

### Question 5

Where do you start adding the summary formula?

- [x] **A. Outline pane, arrow next to Columns, Add Summary Formula** ✅
- [ ] B. Filters pane, Add Filter
- [ ] C. Dashboard editor
- [ ] D. Setup, Formulas

**Answer:** A

> [!TIP]
>
> **Why:** Open the Outline pane, click the arrow next to Columns, and choose Add Summary Formula.

### Question 6

What does clicking Validate do?

- [ ] A. Saves the report
- [x] **B. Checks the formula for errors** ✅
- [ ] C. Runs the report in a dashboard
- [ ] D. Turns off Detail Rows

**Answer:** B

> [!TIP]
>
> **Why:** Validate checks that the formula has no errors before you click Apply.

### Question 7

Why turn the Detail Rows toggle off?

- [ ] A. To delete the records
- [x] **B. To show only the summarized values per rep instead of every record** ✅
- [ ] C. To change the output type
- [ ] D. To enable the formula

**Answer:** B

> [!TIP]
>
> **Why:** Turning off Detail Rows hides the individual records so the Preview shows the grouped summaries, including Win Rate.

### Question 8

How should you save the modified report, and where?

- [ ] A. Save over Opportunities by Rep in the private folder
- [x] **B. Save As a new report named Sales Rep Win Rates in the Global Sales Reports folder** ✅
- [ ] C. Export it as a CSV
- [ ] D. Clone it to a dashboard

**Answer:** B

> [!TIP]
>
> **Why:** The project uses Save As to create a new report, Sales Rep Win Rates, in the Global Sales Reports folder. The original report stays unchanged.

### Question 9

Which statements about summary formulas are true? (Select all that apply.)

- [x] **A. They work on numeric fields in the report** ✅
- [x] **B. They can be added to summary and matrix reports** ✅
- [ ] C. They can be added to tabular reports
- [x] **D. They extend the standard summaries** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Summary formulas calculate on numeric values and extend the standard summaries. They are for summary and matrix reports, and the project does not offer them for tabular reports.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A, B, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use Summary Formulas in Your Reports](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/use-summary-formulas-in-your-reports)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **4️⃣ Group and Categorize Your Data**](../04-group-and-categorize-your-data/README.md) · [↪️ Next **6️⃣ Manage Reported Data**](../06-manage-reported-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
