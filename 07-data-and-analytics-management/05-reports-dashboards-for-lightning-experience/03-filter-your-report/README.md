# Filter Your Report

> [!NOTE]
>
> Section 3 of 5 · Module [Reports & Dashboards for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards) · original page: [Filter Your Report](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_filter_your_report)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to narrow report results with filters in the Lightning Experience report builder. You learn the five filter types (standard filters, field filters, filter logic, cross filters and row limits), how to build each one using the Ursa Major Solar examples (Lance and Erin), and how to lock a filter so people can't change it on the report run page. The unit ends with a hands-on challenge: a Cases report that combines field filters with filter logic.

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [⬅️ Previous **2️⃣ Create Reports with the Report Builder**](../02-create-reports-with-the-report-builder/README.md) · [↪️ Next **4️⃣ Format Your Report**](../04-format-your-report/README.md)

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

### 1. Filter types in the report builder

- Standard Filter: most objects include them. The common ones are Show Me (groupings such as My accounts or All accounts) and a date field filter (a field such as Created Date or Last Activity plus a range such as All Time or Last Month).
- Field Filter: you set a field, an operator and a value. Add one by using the search bar on the Filters tab or by dragging a field from the Fields list. Field filters are also used in list views, workflow rules and other areas.
- Filter Logic: Boolean conditions that control how field filters are evaluated. You must add at least 1 field filter first. It applies to field filters only, not to standard filters.
- Cross Filter: filters a report by a child object using WITH or WITHOUT conditions. You can add subfilters on fields of the child object.
- Row Limit: for ungrouped (tabular) reports. You choose the maximum number of rows, a sort field and a sort order. A tabular report can be the source report for a dashboard table or chart component only if it limits the rows it returns.

### 2. Adding a field filter (Direct Customer Accounts example)

- Open the report from Reports, click Edit, then click Filters.
- Click the Show Me standard filter, choose My accounts and click Apply.
- On the Filters tab, click Add filter and choose the Type field. Set the operator to equals, set the value to Customer - Direct and click Apply. Then click Save & Run.
- Depending on your practice org, the report may show no data at runtime.
- Be careful with the not equals operator. It can make a report run slowly or time out. See the Filter Operators Reference for the full list of operators.

### 3. Cross filters

- Cross filters extend a report to objects related to the objects in the report type. They need no code or formulas.
- The most common use case is exception reporting. Examples: Accounts with early-stage Opportunities, stale Opportunities (no activities in the past 90 days) and orphan Contacts (Contacts without Accounts).
- To build one: on the Filters tab, click the More Actions arrow and select Add Cross Filter. Choose the parent object in Show Me. The parent you choose determines which child objects are listed.
- Choose the operator with (or without) and pick the secondary (child) object, such as Opportunities. Click Apply.
- Use Add Opportunities Filter to add a subfilter. The child object determines which fields are available. The example was Stage equals Prospecting, Qualification, Needs Analysis and Value Proposition.
- You can add more subfilters to narrow the list further.

### 4. Filter logic

- Without filter logic, multiple field filters are combined with AND by default, for example 1 AND 2.
- To change this, click the More Actions arrow in the Filters pane and select Add Filter Logic. Edit the expression, for example 1 OR 2, then click Apply.
- Example: Amount greater than 100000 (1) OR Probability (%) greater than 50 (2). Set Close Date to All Time to see data.
- Probability is also a standard filter on Opportunity reports. Filter logic can't apply to standard filters, so you add a separate field filter on Probability (%).
- Adding filter 3, Stage contains Closed, and using (1 OR 2) AND NOT 3 excludes closed-stage opportunities. The number after NOT is the filter number to exclude.
- Supported operations are AND (both values), OR (either value) and NOT (excludes records matching the filter). Parentheses group conditions. You can also exclude values with not equal to or does not contain in the filter definition.

### 5. Locking filters on the report run page

- Filters set in the report builder become selectable on the report run page, so a viewer can choose different filter values.
- To stop that, select the Locked checkbox on the filter and click Apply. Example: a Lead Source filter set to Contains Partner, locked so the indirect sales team sees only partner opportunities.
- Save the report before sharing it with the locked filter applied. On the run page, the Filter icon then shows the filter as set and locked.

### 6. Challenge summary

- Create a Cases report and set the Units standard filter to Days.
- Add field filters on Industry, Status and Type: Industry equals Energy (1), Industry equals Electronics (2), Status not equal to Escalated (3) and Type equals Structural (4).
- Set the filter logic to (1 OR 2) AND 3 AND NOT 4.
- Name the report Cases by Status and save it in the Public Reports folder.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Standard filter | A built-in filter on an object, usually Show Me and a date field with a date range. Filter logic doesn't apply to it. |
| Field filter | A filter defined by a field, an operator and a value. Filter logic can be applied to it. |
| Filter logic | Boolean expression (AND, OR, NOT, parentheses) that controls how field filters are combined. |
| Cross filter | A filter that includes or excludes records based on related child records, using WITH or WITHOUT. It can have subfilters on the child object. |
| Subfilter | A filter on fields of the child object in a cross filter. |
| Row limit | Setting on tabular reports for the maximum rows shown, plus a sort field and order. |
| Locked filter | A filter whose value can't be changed by people viewing the report on the run page. |
| Exception reporting | Finding records that lack something, such as stale opportunities or contacts without accounts. Cross filters are commonly used for it. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Filter logic examples

```text
Filters:
1. Amount greater than 100000
2. Probability (%) greater than 50
3. Stage contains Closed

Default:          1 AND 2
Either/or:        1 OR 2
Exclude closed:   (1 OR 2) AND NOT 3

Challenge:        (1 OR 2) AND 3 AND NOT 4
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the five filter types and what each does.
- [ ] Know that filter logic works only on field filters and needs at least 1 field filter.
- [ ] Know the default combination (AND) and how to write OR and NOT with parentheses.
- [ ] Know the steps to add a cross filter and subfilter, and that the child object determines the subfilter fields.
- [ ] Remember the not equals performance warning.
- [ ] Know how to lock a filter and that you save the report before sharing it.
- [ ] Recall the challenge: Cases report, Units = Days, logic (1 OR 2) AND 3 AND NOT 4, name Cases by Status, folder Public Reports.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which filter type can NOT be used in filter logic?

- [ ] A. Field filter
- [x] **B. Standard filter** ✅
- [ ] C. Both field and standard filters
- [ ] D. Cross filter subfilters only

**Answer:** B

> [!TIP]
>
> **Why:** Filter logic applies to field filters, not standard filters. That's why Probability needs a separate field filter in the Opportunity example.

### Question 2

Which operator can cause a report to run slowly or time out?

- [ ] A. equals
- [ ] B. contains
- [x] **C. not equals** ✅
- [ ] D. greater than

**Answer:** C

> [!TIP]
>
> **Why:** The unit warns that not equals can hurt performance or cause timeouts.

### Question 3

What do cross filters use to filter a report by a child object?

- [ ] A. GROUP BY and HAVING
- [x] **B. WITH or WITHOUT conditions** ✅
- [ ] C. Formula fields
- [ ] D. Apex triggers

**Answer:** B

> [!TIP]
>
> **Why:** Cross filters use WITH or WITHOUT, such as Accounts with Opportunities. They need no code or formulas.

### Question 4

Which of these are common cross filter use cases (exception reporting)?

- [x] **A. Accounts with early-stage Opportunities** ✅
- [x] **B. Opportunities without activities in the past 90 days** ✅
- [x] **C. Contacts without Accounts** ✅
- [ ] D. Changing a report's folder

**Answer:** A, B, C

> [!TIP]
>
> **Why:** These are the three examples in the unit. Changing a folder isn't a filtering use case.

### Question 5

You have filters 1 (Amount > 100000), 2 (Probability > 50) and 3 (Stage contains Closed). Which logic gives records meeting 1 or 2 but not closed stages?

- [ ] A. 1 AND 2 AND 3
- [ ] B. 1 OR 2 OR 3
- [x] **C. (1 OR 2) AND NOT 3** ✅
- [ ] D. 1 OR (2 AND 3)

**Answer:** C

> [!TIP]
>
> **Why:** Parentheses group the OR. NOT 3 excludes records matching filter 3.

### Question 6

What must exist before you can add filter logic?

- [ ] A. A cross filter
- [x] **B. At least 1 field filter** ✅
- [ ] C. A row limit
- [ ] D. A locked filter

**Answer:** B

> [!TIP]
>
> **Why:** The unit states you must add at least 1 field filter before applying filter logic.

### Question 7

How do you prevent viewers from changing a filter value on the report run page?

- [x] **A. Select the Locked checkbox on the filter and save the report** ✅
- [ ] B. Delete the filter
- [ ] C. Move the report to a private folder
- [ ] D. Use the NOT operator

**Answer:** A

> [!TIP]
>
> **Why:** Locking the filter keeps its value fixed on the run page. Save the report before sharing it.

### Question 8

In a cross filter built from Show Me = Accounts with Opportunities, which fields are available for the subfilter?

- [ ] A. Account fields
- [x] **B. Opportunity fields** ✅
- [ ] C. User fields only
- [ ] D. Report type fields

**Answer:** B

> [!TIP]
>
> **Why:** The child object in the cross filter determines the available subfilter fields.

### Question 9

Row limit is available for which type of report?

- [ ] A. Matrix
- [ ] B. Summary
- [x] **C. Ungrouped (tabular)** ✅
- [ ] D. Joined

**Answer:** C

> [!TIP]
>
> **Why:** Row Limit applies to ungrouped (tabular) reports. Such a report can be a dashboard table or chart source if it limits the rows it returns.

### Question 10

In the challenge, what filter logic is required?

- [ ] A. 1 OR 2 OR 3 OR 4
- [x] **B. (1 OR 2) AND 3 AND NOT 4** ✅
- [ ] C. 1 AND 2 AND 3 AND 4
- [ ] D. (1 AND 2) OR 3 OR 4

**Answer:** B

> [!TIP]
>
> **Why:** The challenge needs Industry to be Energy or Electronics, Status not Escalated, and Type Structural excluded.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A, B, C |
| 5 | C |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Filter Your Report](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_filter_your_report)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [⬅️ Previous **2️⃣ Create Reports with the Report Builder**](../02-create-reports-with-the-report-builder/README.md) · [↪️ Next **4️⃣ Format Your Report**](../04-format-your-report/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
