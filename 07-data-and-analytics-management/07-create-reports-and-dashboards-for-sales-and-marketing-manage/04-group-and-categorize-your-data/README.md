# Group and Categorize Your Data

> [!NOTE]
>
> Section 4 of 7 · Project [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers) · original page: [Group and Categorize Your Data](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/group-and-categorize-your-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you help a VP of Sales by grouping and categorizing opportunity data in Salesforce reports. First, you edit the existing Opportunities by Rep report so it is grouped by Opportunity Owner (rows) and by the calendar month of Close Date (columns). That turns it into a matrix report, and you save it as a new report. Then you build a new Opportunity report that uses a bucket column to sort deals into Small, Medium and Large by Amount. You group that report by Stage and Opportunity Owner (rows) and by Size (columns), and you save it as Pipeline Matrix Report Current FQ. The unit ends with a +100 point challenge that checks your work in your hands-on org.

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **3️⃣ Filter Your Reports**](../03-filter-your-reports/README.md) · [↪️ Next **5️⃣ Use Summary Formulas in Your Reports**](../05-use-summary-formulas-in-your-reports/README.md)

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

### 1. Grouping data in reports

- In Report Builder you can drag groupings to move them between rows and columns.
- A matrix report shows summaries from two or more levels of groupings in a grid. It displays more data in less space and makes comparisons across groups quick.
- A number in parentheses next to a value, such as an Opportunity Owner name, shows that the column is grouped. If it isn't grouped, click the arrow next to the column heading and select `Group Rows by This Field`.
- To group columns, click the arrow next to a field in the Preview pane and select `Group Columns by This Field`.
- To group dates, click the arrow in the date's summary row, hover over `Group Date By`, and choose an option such as `Calendar Month`.

### 2. Editing Opportunities by Rep into a matrix

- Go to Reports > All Folders > Global Sales Reports. Click the arrow next to Opportunities by Rep and select Edit.
- Make sure Opportunity Owner is grouped by row.
- Select Group Columns by This Field on Close Date, then set Group Date By to Calendar Month.
- Turn off the Detail Rows toggle at the bottom of the Preview pane.
- Use Save As to save the report as Opportunities by Rep and Close Month. Click in the Report Unique Name box to auto-populate it, and use the description 'What opportunities do your sales reps have in the pipeline and when do they close?'. Save it in Global Sales Reports, then click Save and Run.

### 3. Bucket fields

- Bucketing segments report data on the fly. You define a set of categories, called buckets, and use them to sort, group or filter records.
- Use bucketing when you need to organize groupings by categories that don't exist as a field.
- Add one from the Outline pane: click the arrow next to Columns and select `Add Bucket Column`.

### 4. Building the Pipeline Matrix report

- Create a new report: Reports > New Report > All > search for and select the Opportunities report type > Start Report. Make sure Update Preview Automatically is enabled.
- In the Filters pane, set Close Date to Current FQ (current fiscal quarter). Set Opportunity Status to Open and click Apply.
- In the Outline pane, remove these columns: Owner Role, Fiscal Period, Age, Created Date, Next Step, Lead Source and Type.
- Bucket column: the field is Amount and the Bucket Name is Size. The ranges are &lt;=50000 named Small, >50,000 to 100000 named Medium, and >100,000 named Large.
- Leave 'Treat empty Amount values in the report as zeros' selected, then click Apply.
- Group Opportunity Owner and Stage by rows, and group Size by columns.
- Turn off the toggles for Detail Rows, Subtotals and Grand Total.
- Click Save & Run. Name the report Pipeline Matrix Report Current FQ and use the description 'How big are the deals at each stage in the pipeline this FQ?'. Save it in Global Sales Reports.

### 5. Project notes

- The project is done in your own hands-on org, and it takes about 15 minutes.
- The unit also has a Trail Together video that starts at 36:23, a screen reader version of the instructions, and a Challenge worth +100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Matrix report | A report that groups by both rows and columns, showing summaries from two or more levels of groupings in a grid. |
| Bucket field | A report column that sorts records into categories (buckets) that you define on the fly, for example Small, Medium and Large based on Amount. |
| Group Date By | An option on a date grouping that sets the date interval, such as Calendar Month. |
| Detail Rows | The individual record rows in a report. Turn off the toggle to show only summarized groupings. |
| Current FQ | A Close Date filter value meaning the current fiscal quarter. |
| Global Sales Reports | The report folder where the reports in this project are saved. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what a matrix report is and why it's useful.
- [ ] Group rows and columns, and set Group Date By to Calendar Month.
- [ ] Turn off Detail Rows, Subtotals and Grand Total in the Preview pane.
- [ ] Save an edited report with Save As and fill in the name, unique name and description.
- [ ] Create a bucket column on Amount named Size with Small, Medium and Large ranges.
- [ ] Apply the Current FQ and Open filters, and remove the unneeded columns.
- [ ] Save the reports in Global Sales Reports.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a matrix report used for?

- [ ] A. Showing only individual record details
- [x] **B. Displaying summaries from two or more levels of groupings in a grid** ✅
- [ ] C. Exporting data to a spreadsheet
- [ ] D. Creating dashboards automatically

**Answer:** B

> [!TIP]
>
> **Why:** A matrix report groups by both rows and columns. That shows more data in less space and makes comparisons across groups easy. The other options don't describe matrix reports.

### Question 2

How do you group the Close Date by month in the Opportunities by Rep report?

- [x] **A. Select Group Columns by This Field on Close Date, then Group Date By > Calendar Month** ✅
- [ ] B. Add a bucket column on Close Date
- [ ] C. Filter Close Date to Current FQ
- [ ] D. Delete the Close Date column

**Answer:** A

> [!TIP]
>
> **Why:** You group Close Date by columns, then use Group Date By in the summary row to select Calendar Month. Bucketing and filtering don't group by month.

### Question 3

What does bucketing let you do?

- [x] **A. Define categories on the fly to sort, group or filter records** ✅
- [ ] B. Delete records in bulk
- [ ] C. Change field-level security
- [ ] D. Schedule a report

**Answer:** A

> [!TIP]
>
> **Why:** Bucketing segments report data by categories that you define.

### Question 4

In the Pipeline Matrix report, which field is the bucket column based on?

- [ ] A. Stage
- [x] **B. Amount** ✅
- [ ] C. Close Date
- [ ] D. Opportunity Owner

**Answer:** B

> [!TIP]
>
> **Why:** The bucket column Size is based on Amount, with ranges for Small, Medium and Large.

### Question 5

Which ranges and names are used for the Size bucket?

- [x] **A. &lt;=50000 Small; >50,000 to 100000 Medium; >100,000 Large** ✅
- [ ] B. &lt;=10000 Small; >10,000 to 50000 Medium; >50,000 Large
- [ ] C. &lt;=100000 Small; >100,000 Medium; >500,000 Large
- [ ] D. &lt;=50000 Large; >50,000 to 100000 Medium; >100,000 Small

**Answer:** A

> [!TIP]
>
> **Why:** The project defines Small as &lt;=50000, Medium as >50,000 to 100000, and Large as >100,000.

### Question 6

Which groupings does the Pipeline Matrix Report Current FQ use?

- [x] **A. Owner and Stage by rows, Size by columns** ✅
- [ ] B. Size by rows, Owner by columns
- [ ] C. Close Date by rows only
- [ ] D. Stage by columns only

**Answer:** A

> [!TIP]
>
> **Why:** Opportunity Owner and Stage are grouped by rows, and Size is grouped by columns, which makes it a matrix.

### Question 7

Which filters are used for the Pipeline Matrix report?

- [x] **A. Close Date = Current FQ and Opportunity Status = Open** ✅
- [ ] B. Close Date = Last Year and Status = Closed
- [ ] C. Owner = My Opportunities only
- [ ] D. No filters are used

**Answer:** A

> [!TIP]
>
> **Why:** The report shows open opportunities closing this fiscal quarter.

### Question 8

Which of these are done to the Opportunities by Rep report before saving it as a new report? Select all that apply.

- [x] **A. Group Close Date by columns** ✅
- [x] **B. Set the date grouping to Calendar Month** ✅
- [x] **C. Turn off Detail Rows** ✅
- [ ] D. Add a bucket column

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The bucket column is added in the Pipeline Matrix report, not the Opportunities by Rep and Close Month report.

### Question 9

How can you tell whether the Opportunity Owner column is already grouped?

- [x] **A. A number in parentheses appears next to the owner name** ✅
- [ ] B. The column is bold
- [ ] C. The column is hidden
- [ ] D. A bucket icon appears

**Answer:** A

> [!TIP]
>
> **Why:** A number in parentheses next to the name shows that the column is grouped. If there isn't one, use Group Rows by This Field.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Group and Categorize Your Data](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/group-and-categorize-your-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **3️⃣ Filter Your Reports**](../03-filter-your-reports/README.md) · [↪️ Next **5️⃣ Use Summary Formulas in Your Reports**](../05-use-summary-formulas-in-your-reports/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
