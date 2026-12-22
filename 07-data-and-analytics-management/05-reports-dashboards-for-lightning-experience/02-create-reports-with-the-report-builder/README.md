# Create Reports with the Report Builder

> [!NOTE]
>
> Section 2 of 5 · Module [Reports & Dashboards for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards) · original page: [Create Reports with the Report Builder](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_using_report_builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through building your first report in the Lightning Experience drag-and-drop report builder. You follow Lance Park, a sales rep at Ursa Major Solar, who wants to learn more about his accounts. You choose a report type, start the report, preview data, and save it as Direct Customer Accounts. You also learn what the Outline tab, the Filters tab and the Fields panel do, and how to run a report. The hands-on challenge asks you to build a Leads report named Lead Source Report and save it in the Public Reports folder.

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Lightning Reports and Dashboards**](../01-get-to-know-lightning-reports-and-dashboards/README.md) · [↪️ Next **3️⃣ Filter Your Report**](../03-filter-your-report/README.md)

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

### 1. Starting a new report

- Open the App Launcher, find and select Reports, then click New Report. Another route is to click the Analytics tab and select Create > Report under the Lightning section.
- Choose a report type. The report type decides which records and fields you can see in the report.
- If you can't find the report type you want, change the category or filter by objects or fields in the Create Report window.
- Click Start Report to open the report builder. Settings are on the left and the report preview is on the right.

### 2. Previewing data

- Whether data shows in the preview depends on the underlying data and on the filters applied.
- If the preview is empty, click the All Time link. This applies a standard filter that shows results for all time.
- You can refresh the preview manually when you're ready. Or you can turn automatic previews on to see sample records after each edit.

### 3. Saving a report

- Click Save. In the example, the report is named Direct Customer Accounts, and you accept the auto-generated unique name.
- Enter a brief description of the report's purpose and what it includes, then click Save.
- In the challenge, you save the report in the Public Reports folder.

### 4. The left panel: Outline, Filters and Fields

- The Outline tab lets you group the report by rows (summary report) or by rows and columns (matrix report). The Format Reports unit covers this in more detail.
- The Filters tab lets you apply standard filters and add field filters, filter logic, cross-filters and row limit filters. The Filter Your Report unit covers these options.
- The number beside the Filters tab name shows how many filtering restrictions are currently applied.
- The Fields panel lists every field you can add to the report. The available fields depend on the report type.
- Click the right-facing arrow to show the Fields list. Click X to hide it.

### 5. Adding fields and running the report

- To add a field on the Outline or Filters tab, start typing in the search box and select from the matching fields.
- You can also drag a field from the Fields list to the Outline tab, the Filters tab, or straight onto the report preview.
- Click Run to execute the report and go to the report run page.

### 6. Hands-on challenge

- Use a brand-new Trailhead Playground. An existing org can cause problems with the challenges.
- Report type: Leads.
- Add the State/Province and Lead Source fields.
- Clicking All Time when the preview has no data is suggested, but the challenge doesn't check for it.
- Report name: Lead Source Report. Report folder: Public Reports.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Report type | The choice that determines which records and fields are available in a report. |
| Report builder | The drag-and-drop Lightning Experience tool for creating and editing reports, with settings on the left and a preview on the right. |
| Outline tab | The tab for grouping a report by rows (summary) or by rows and columns (matrix). |
| Filters tab | The tab for standard filters, field filters, filter logic, cross-filters and row limit filters. |
| Fields panel | The list of all fields available for the selected report type, which you can drag into the report. |
| All Time | A standard filter link that shows results for all time and often makes data appear in the preview. |
| Run | The button that executes the report and opens the report run page. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can open the report builder from the App Launcher or the Analytics tab.
- [ ] I can explain that the report type decides the available records and fields.
- [ ] I know to click All Time when the preview is empty.
- [ ] I can save a report with a name, an auto-generated unique name and a description.
- [ ] I can describe what the Outline tab, the Filters tab and the Fields panel do.
- [ ] I can add a field by searching or by dragging it.
- [ ] I know that Run executes the report and opens the run page.
- [ ] I know the challenge settings: Leads, State/Province, Lead Source, Lead Source Report, Public Reports.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does your choice of report type determine?

- [x] **A. The records and fields you can see in the report** ✅
- [ ] B. Only the report's folder
- [ ] C. Only the report's name
- [ ] D. Who can run the report

**Answer:** A

> [!TIP]
>
> **Why:** The report type selects which records and fields are available. It doesn't set the name, folder or sharing.

### Question 2

Your report preview shows no data. What does the unit suggest you try?

- [ ] A. Delete the report
- [x] **B. Click the All Time link to apply a standard filter** ✅
- [ ] C. Change the report name
- [ ] D. Click Run before saving

**Answer:** B

> [!TIP]
>
> **Why:** Clicking All Time applies a standard filter that shows results for all time. Data in the preview depends on the underlying data and the filters.

### Question 3

Which tab lets you group a report by rows or by rows and columns?

- [ ] A. Filters tab
- [ ] B. Fields panel
- [x] **C. Outline tab** ✅
- [ ] D. Preview tab

**Answer:** C

> [!TIP]
>
> **Why:** The Outline tab handles grouping. Grouping by rows gives a summary report, and grouping by rows and columns gives a matrix report.

### Question 4

Which of the following can you set on the Filters tab? Select all that apply.

- [x] **A. Standard filters** ✅
- [x] **B. Cross-filters** ✅
- [x] **C. Row limit filters** ✅
- [x] **D. Filter logic** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The Filters tab supports standard filters, field filters, filter logic, cross-filters and row limit filters.

### Question 5

What does the number beside the Filters tab name indicate?

- [ ] A. The number of fields in the report
- [x] **B. The number of filtering restrictions currently applied** ✅
- [ ] C. The number of report runs
- [ ] D. The number of groupings

**Answer:** B

> [!TIP]
>
> **Why:** The number shows how many filtering restrictions are currently applied to the report.

### Question 6

What determines which fields appear in the Fields panel?

- [x] **A. The report type** ✅
- [ ] B. The report folder
- [ ] C. The user's profile name only
- [ ] D. The report description

**Answer:** A

> [!TIP]
>
> **Why:** The available fields depend on the report type.

### Question 7

Which are ways to add a field to a report? Select all that apply.

- [x] **A. Type in the search box on the Outline or Filters tab and select a match** ✅
- [x] **B. Drag it from the Fields list to the Outline or Filters tab** ✅
- [x] **C. Drag it from the Fields list directly onto the report preview** ✅
- [ ] D. Email the field to the report

**Answer:** A, B, C

> [!TIP]
>
> **Why:** You can search and select, or drag the field to a tab or onto the preview. Emailing a field isn't an option.

### Question 8

What does clicking Run do?

- [x] **A. Executes the report and goes to the report run page** ✅
- [ ] B. Deletes the report
- [ ] C. Creates a new report type
- [ ] D. Opens the Fields panel

**Answer:** A

> [!TIP]
>
> **Why:** Run executes the report and takes you to the report run page. You click it when you're ready to leave the report builder.

### Question 9

In the hands-on challenge, which report type and folder do you use?

- [ ] A. Accounts and Private Reports
- [x] **B. Leads and Public Reports** ✅
- [ ] C. Opportunities and Public Reports
- [ ] D. Leads and Private Reports

**Answer:** B

> [!TIP]
>
> **Why:** The challenge needs a Leads report named Lead Source Report with State/Province and Lead Source fields, saved in the Public Reports folder.

### Question 10

How can you see sample records after every edit in the report builder?

- [x] **A. Turn automatic previews on** ✅
- [ ] B. Click Save repeatedly
- [ ] C. Use the Fields panel
- [ ] D. Apply a cross-filter

**Answer:** A

> [!TIP]
>
> **Why:** You can refresh the preview manually, or turn automatic previews on to see sample records after each edit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | A, B, C, D |
| 5 | B |
| 6 | A |
| 7 | A, B, C |
| 8 | A |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Reports with the Report Builder](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_using_report_builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Lightning Reports and Dashboards**](../01-get-to-know-lightning-reports-and-dashboards/README.md) · [↪️ Next **3️⃣ Filter Your Report**](../03-filter-your-report/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
