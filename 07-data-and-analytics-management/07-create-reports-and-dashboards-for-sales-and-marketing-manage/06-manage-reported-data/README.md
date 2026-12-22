# Manage Reported Data

> [!NOTE]
>
> Section 6 of 7 · Project [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers) · original page: [Manage Reported Data](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/manage-reported-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers how to export a Salesforce report to a file so you can work with the data in spreadsheet software. Reports and dashboards are powerful, but sometimes you need a printable, adjustable copy of the data. In the project you run the Users Not Logged in Last 7 Days report, export its details as a comma-delimited .csv file, open it in a spreadsheet, and save it as Users Not Logged in Last 7 Days Export Details. The unit takes about 10 minutes and ends with a hands-on challenge worth 100 points.

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **5️⃣ Use Summary Formulas in Your Reports**](../05-use-summary-formulas-in-your-reports/README.md) · [↪️ Next **7️⃣ Visualize Your Data**](../07-visualize-your-data/README.md)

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

### 1. Why export a report

- Exporting lets you manipulate report data in spreadsheet software, and you can also print it.
- Salesforce lets you export report details in .CSV or .XLS formats.
- In the scenario, the CEO wants a printable, adjustable output of the Users Not Logged in Last 7 Days report.
- The export does not include formatting, groupings, or subtotals.

### 2. Run the report

- Click the Reports tab.
- Click the Users Not Logged in Last 7 Days report to run it.

### 3. Export the report as CSV

- Click the arrow next to Edit, then click Export.
- Choose Details Only, not Formatted Report.
- Set Format to Comma Delimited .csv.
- Set Encoding to ISO-8859-1 (General US & Western European, ISO-LATIN-1).
- Click Export, then find the file on your computer and open it. The report data appears in the spreadsheet, where you can manipulate and print it.
- Save the file as Users Not Logged in Last 7 Days Export Details.

### 4. Project logistics

- The project is done in your own hands-on org. Click Launch to start, or click the org name to choose a different org.
- A Trail Together video (starting at 51:45) walks through this step with an expert.
- The challenge is worth 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| CSV | Comma-separated values, a plain-text file format that spreadsheet software can open. In this unit it is the Comma Delimited .csv export format. |
| Details Only export | An export option that outputs the report's row-level data without formatting, groupings, or subtotals. |
| Encoding | The character set used in the exported file. This unit uses ISO-8859-1 (General US & Western European, ISO-LATIN-1). |
| Users Not Logged in Last 7 Days | The report that you run and export in this project. |
| Trail Together | A video series in which an expert follows along with the project steps. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state why you would export a report (spreadsheet manipulation and printing).
- [ ] I know that the export supports .CSV and .XLS.
- [ ] I know that exports lose formatting, groupings, and subtotals.
- [ ] I can find Export under the arrow next to Edit.
- [ ] I remember to choose Details Only, Comma Delimited .csv, and ISO-8859-1 encoding.
- [ ] I know to save the file as Users Not Logged in Last 7 Days Export Details.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which file formats can Salesforce report details be exported to, according to this unit?

- [x] **A. .CSV** ✅
- [ ] B. PDF
- [x] **C. XLS** ✅
- [ ] D. .DOCX

**Answer:** A, C

> [!TIP]
>
> **Why:** The unit says report details can be exported in .CSV or .XLS formats. PDF and .DOCX are not mentioned.

### Question 2

Which of these is NOT included in an exported report?

- [x] **A. Formatting** ✅
- [x] **B. Groupings** ✅
- [x] **C. Subtotals** ✅
- [ ] D. Report data rows

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The export does not include formatting, groupings, or subtotals. The row data is exported.

### Question 3

Where do you find the Export option for a report that you have run?

- [x] **A. From the arrow next to Edit** ✅
- [ ] B. From the Setup menu
- [ ] C. From the Dashboards tab
- [ ] D. From the App Launcher

**Answer:** A

> [!TIP]
>
> **Why:** Click the arrow next to Edit, then click Export.

### Question 4

Which export view should you choose in this project?

- [ ] A. Formatted Report
- [x] **B. Details Only** ✅
- [ ] C. Summary Only
- [ ] D. Dashboard Snapshot

**Answer:** B

> [!TIP]
>
> **Why:** The project instructs you to click Details Only.

### Question 5

Which format and encoding do you select for the export?

- [x] **A. Comma Delimited .csv with ISO-8859-1** ✅
- [ ] B. Excel .xls with UTF-8
- [ ] C. Comma Delimited .csv with UTF-16
- [ ] D. Tab Delimited with ISO-8859-1

**Answer:** A

> [!TIP]
>
> **Why:** The project uses Comma Delimited .csv and ISO-8859-1 (General US & Western European, ISO-LATIN-1).

### Question 6

Which report do you export in this project?

- [x] **A. Users Not Logged in Last 7 Days** ✅
- [ ] B. Opportunities by Stage
- [ ] C. Open Leads by Source
- [ ] D. Cases by Status

**Answer:** A

> [!TIP]
>
> **Why:** The CEO wants a printable, adjustable output of the Users Not Logged in Last 7 Days report.

### Question 7

What should the saved file be named?

- [x] **A. Users Not Logged in Last 7 Days Export Details** ✅
- [ ] B. Export
- [ ] C. Users Report
- [ ] D. Report Details CSV

**Answer:** A

> [!TIP]
>
> **Why:** The last step is to save the file as Users Not Logged in Last 7 Days Export Details.

### Question 8

Why would you export a report instead of just using it in Salesforce?

- [x] **A. To manipulate the data in spreadsheet software and print it** ✅
- [ ] B. To keep groupings and subtotals unchanged
- [ ] C. To automatically create a dashboard
- [ ] D. To increase the number of Salesforce licenses

**Answer:** A

> [!TIP]
>
> **Why:** Exporting gives a printable, adjustable copy for spreadsheet software. The export loses groupings and subtotals, and it does not create dashboards.

### Question 9

What is the first step before exporting?

- [x] **A. Click the Reports tab and open the report** ✅
- [ ] B. Create a new dashboard
- [ ] C. Open the spreadsheet software
- [ ] D. Change the encoding in Setup

**Answer:** A

> [!TIP]
>
> **Why:** You first click the Reports tab and run the Users Not Logged in Last 7 Days report. Then you can export it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, C |
| 2 | A, B, C |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Manage Reported Data](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/manage-reported-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **5️⃣ Use Summary Formulas in Your Reports**](../05-use-summary-formulas-in-your-reports/README.md) · [↪️ Next **7️⃣ Visualize Your Data**](../07-visualize-your-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
