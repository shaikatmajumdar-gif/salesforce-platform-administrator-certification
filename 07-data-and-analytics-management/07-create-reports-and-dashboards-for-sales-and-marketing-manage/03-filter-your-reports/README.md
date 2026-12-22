# Filter Your Reports

> [!NOTE]
>
> Section 3 of 7 · Project [Create Reports and Dashboards for Sales and Marketing Managers](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers) · original page: [Filter Your Reports](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/filter-your-reports)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in Report Builder. You build two reports for stakeholders. First, a Central and Eastern Target Accounts report for the VP of Marketing. It uses standard filters plus custom filter logic. Second, a Users Not Logged in Last 7 Days report for the CEO. It uses a relative date filter. You can add up to 20 additional filters in the Filters pane. You can combine them with AND, OR and NOT logic. Relative dates such as `LAST 7 DAYS` or `THIS YEAR` replace fixed calendar dates, so the report stays current. The project takes about 15 minutes and ends with a challenge worth 100 points.

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **2️⃣ Create a Simple Custom Report**](../02-create-a-simple-custom-report/README.md) · [↪️ Next **4️⃣ Group and Categorize Your Data**](../04-group-and-categorize-your-data/README.md)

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

### 1. Use Report Filters

- You can add up to 20 additional filters in the Filters pane. Use the Add button, or drag fields in from the Preview pane.
- Filter logic supports the operators AND, OR and NOT.
- Scenario: the VP of Marketing wants customer accounts in TX, NC, IL and NY. The accounts must have a Rating of Hot or Warm, or an Annual Revenue of $2 million or more.
- Start with the Accounts report type. Make sure Update Preview Automatically is on.
- In the Filters pane, set Show Me to All accounts. Set the Created Date range to All Time.
- In the Outline pane, remove the Last Activity and Last Modified Date columns. Add Annual Revenue and drag it between Account Name and Billing State/Province.
- Filter 1: Type contains customer.
- Filter 2: Billing State/Province equals TX,NC,IL,NY.
- Filter 3: Rating equals Hot, Warm.
- Filter 4: Annual Revenue greater or equal 2000000. That is two million, with six zeros.
- Open the arrow next to Filters and click Add Filter Logic. Enter `1 AND 2 AND (3 OR 4)`, then click Apply.
- Save as Central and Eastern Target Accounts in the Marketing Reports folder. The folder is inside Global Sales Reports. The description is 'Who are our important customers in the Central and Eastern states?'. Click in the Report Unique Name box to auto-populate it.

### 2. Use Relative Dates

- A relative date filter replaces a fixed calendar date. For example, use Close Date = THIS YEAR instead of Close Date > Jan 1, 2020.
- Scenario: the CEO wants a weekly report of users who have not logged in during the last seven days. It must also show when their login access expires.
- Use the Users report type. In the Outline pane, add the Login Access Exp. Date column.
- In the Filters pane, open the default Last Login date filter. Change the date field to Login Access Exp. Date and leave the Range as All Time.
- Add a new filter on Last Login. Set the operator to not equal to. Click Use relative date and enter `LAST 7 DAYS`.
- Save as Users Not Logged in Last 7 Days. Use the description 'Who hasn't logged in the last 7 days?'. Store it in the Adoption Reports folder inside Global Sales Reports.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Filters pane | The Report Builder pane where you set Show Me, the date range and additional filters, and where you edit filter logic. |
| Filter logic | An expression that combines numbered filters with AND, OR and NOT, for example `1 AND 2 AND (3 OR 4)`. |
| Relative date | A date value such as `LAST 7 DAYS` or `THIS YEAR` that Salesforce evaluates against the current date. |
| Update Preview Automatically | A Report Builder setting that refreshes the preview as you change the report. |
| Report Unique Name | The API-style name for a report. It is auto-populated when you click its text box. |
| Login Access Exp. Date | A column in the Users report type that shows when a user's login access expires. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Filter logic for the target accounts report

```text
1. Type contains customer
2. Billing State/Province equals TX,NC,IL,NY
3. Rating equals Hot, Warm
4. Annual Revenue greater or equal 2000000

Filter Logic: 1 AND 2 AND (3 OR 4)
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Remember the limit of 20 additional filters.
- [ ] Create the four account filters and write `1 AND 2 AND (3 OR 4)`.
- [ ] Save Central and Eastern Target Accounts in Marketing Reports.
- [ ] Use a relative date filter, Last Login not equal to `LAST 7 DAYS`, in the Users report.
- [ ] Add the Login Access Exp. Date column.
- [ ] Save Users Not Logged in Last 7 Days in Adoption Reports.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the maximum number of additional filters you can add to a report in the Filters pane?

- [ ] A. 5
- [ ] B. 10
- [x] **C. 20** ✅
- [ ] D. 50

**Answer:** C

> [!TIP]
>
> **Why:** The project states you can add up to 20 additional filters.

### Question 2

Which filter logic matches: Type contains customer, in one of four states, AND (Rating Hot/Warm OR Annual Revenue >= $2M)?

- [ ] A. `1 AND 2 AND 3 OR 4`
- [x] **B. `1 AND 2 AND (3 OR 4)`** ✅
- [ ] C. `1 OR 2 OR (3 AND 4)`
- [ ] D. `(1 AND 2 AND 3) AND 4`

**Answer:** B

> [!TIP]
>
> **Why:** Filters 3 and 4 are alternatives, so they must be grouped with OR in parentheses. The first two filters are both required. Without the parentheses, the AND/OR grouping is ambiguous and the result is wrong.

### Question 3

Which operators can be used in filter logic?

- [x] **A. AND** ✅
- [x] **B. OR** ✅
- [x] **C. NOT** ✅
- [ ] D. XOR

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Filter logic supports AND, OR and NOT. XOR is not mentioned.

### Question 4

What value should the Annual Revenue filter use for $2 million and up?

- [x] **A. Annual Revenue greater or equal 2000000** ✅
- [ ] B. Annual Revenue equals 2000000
- [ ] C. Annual Revenue greater or equal 200000
- [ ] D. Annual Revenue less than 2000000

**Answer:** A

> [!TIP]
>
> **Why:** Two million has six zeros, and 'and up' means greater or equal.

### Question 5

Which filter on the Last Login field finds users who have not logged in during the last seven days?

- [ ] A. equals `LAST 7 DAYS`
- [x] **B. not equal to `LAST 7 DAYS` (relative date)** ✅
- [ ] C. greater than 7
- [ ] D. contains 7

**Answer:** B

> [!TIP]
>
> **Why:** Use the operator 'not equal to' with Use relative date set to `LAST 7 DAYS`.

### Question 6

What is the benefit of a relative date such as THIS YEAR over a calendar date?

- [x] **A. It is evaluated against the current date, so the report stays current** ✅
- [ ] B. It is faster to run
- [ ] C. It lets you exceed 20 filters
- [ ] D. It hides the date column

**Answer:** A

> [!TIP]
>
> **Why:** Relative dates are evaluated each time the report runs, so you do not need to edit fixed dates.

### Question 7

Which report type is used for the CEO's login adoption report?

- [ ] A. Accounts
- [x] **B. Users** ✅
- [ ] C. Opportunities
- [ ] D. Leads

**Answer:** B

> [!TIP]
>
> **Why:** The report uses the Users report type, which has Last Login and Login Access Exp. Date.

### Question 8

In which folder is the Central and Eastern Target Accounts report saved?

- [ ] A. Adoption Reports
- [x] **B. Marketing Reports** ✅
- [ ] C. Public Reports
- [ ] D. Private Reports

**Answer:** B

> [!TIP]
>
> **Why:** The VP of Marketing report goes in Marketing Reports. Adoption Reports is for the users login report.

### Question 9

Where do you add the Annual Revenue column to the report?

- [x] **A. Outline pane or Fields pane, by double-clicking the field** ✅
- [ ] B. Filters pane only
- [ ] C. Report properties
- [ ] D. Dashboard editor

**Answer:** A

> [!TIP]
>
> **Why:** The project double-clicks Annual Revenue in the Fields pane to add it. You can also add columns in the Outline pane.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A, B, C |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Filter Your Reports](https://trailhead.salesforce.com/content/learn/projects/create-reports-and-dashboards-for-sales-and-marketing-managers/filter-your-reports)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create Reports and Dashboards for Sales and Marketing Managers**](../README.md) · [⬅️ Previous **2️⃣ Create a Simple Custom Report**](../02-create-a-simple-custom-report/README.md) · [↪️ Next **4️⃣ Group and Categorize Your Data**](../04-group-and-categorize-your-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
