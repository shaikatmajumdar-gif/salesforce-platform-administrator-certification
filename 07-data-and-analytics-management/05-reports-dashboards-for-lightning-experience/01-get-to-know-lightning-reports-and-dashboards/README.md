# Get to Know Lightning Reports and Dashboards

> [!NOTE]
>
> Section 1 of 5 · Module [Reports & Dashboards for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards) · original page: [Get to Know Lightning Reports and Dashboards](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_overview)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the core building blocks of Lightning Experience analytics: reports, report types, and dashboards. It shows how to turn a business question into a reporting requirement and then into report criteria, using the story of admin Maria Jimenez and CEO Sita Nagappan-Alvarez at Ursa Major Solar. You learn what each building block does and how folders control access. After this unit you should be able to phrase business needs as answerable reporting questions and explain the difference between a report, a report type, and a dashboard.

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [↪️ Next **2️⃣ Create Reports with the Report Builder**](../02-create-reports-with-the-report-builder/README.md)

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

### 1. Why reports and dashboards

- Business questions are answered by Salesforce data. Requests to build a report usually arrive as a question, such as 'Which products are my top sellers?' or 'How satisfied are my customers?'.
- Before building, take the question, ask follow-up questions, write requirements, and then map the requirements to report criteria.
- Your role as admin is to translate a person's question into the report or dashboard they need.

### 2. From question to criteria (Maria and Sita example)

- Original question: 'Which products are my top sellers?'
- Follow-up questions: Is 'top seller' defined by revenue or quantity? Group by product family? What date range? Should discontinued products show?
- Requirements: top sellers means quantity, not revenue. Group by product family. Show all Closed Won opportunities. Do not show inactive products.
- Criteria: Report Type = Opportunities with Products. Report Format = Summary. Grouping = Product Family. Show = All Opportunities. Date Field = Close Date. Range = Current FY. Filter 1 = Product equals Active. Filter 2 = Opportunity Stage equals Closed Won. Filter Logic = 1 AND 2.
- Other sample questions: Lincoln asks which prospects to contact first. Roberto asks for cases over the past year to analyze deflection rate month over month. Sita asks which cities have the most leads.

### 3. What is a report?

- A report is a list of records, such as opportunities or accounts, that meet criteria you define.
- You can filter, group, and do math on records, and display them graphically in a chart.
- Maria's report started from opportunities with products. She filtered to Closed Won opportunities for active products in the current financial year, grouped by product family, summed the quantity sold, and showed the result in a vertical bar chart.
- Every report is stored in a folder. Folders determine how reports are accessed and who can view, edit, or manage them.

### 4. What is a report type?

- A report type is like a template. It determines which records and fields are available to a report.
- Each report type has a primary object and can optionally include related objects.
- Standard report types are based on a single object (Accounts, Leads, Products) or on related objects (Opportunities with Projects, Campaigns with Contacts).
- Custom report types cover cases where standard types lack the objects or fields you need. Example: a Leads with Activities custom report type uses Leads as the primary object and Activities as the related object. It returns only leads that have activities, whereas the standard Leads report type returns all leads.

### 5. What is a dashboard?

- A dashboard is a visual display of key metrics and trends for records in your org.
- Each dashboard widget is based on a single source report. The same report can feed several widgets, for example a bar chart and a pie chart.
- Several widgets on one dashboard page give a visual display of data on a common theme, such as sales performance or customer support.
- To view the individual widgets you need access to the dashboard folder and to the underlying reports.

### 6. Running user and dynamic dashboards

- Each dashboard has a running user, and that user's security settings determine which data the dashboard displays.
- If the running user is a specific user, all viewers see data based on that user's access, regardless of their own access. Choose the running user carefully so you don't expose too much data.
- Example: make the sales manager the running user of a team leaderboard. Her team sees their own team's data but not other teams'.
- Dynamic dashboards always run as the logged-in user, so each person sees data according to their own access level. They suit cases where you worry about over-exposing data.

### 7. Organizing with folders

- Every report and dashboard lives in a report or dashboard folder.
- Folders determine how content is organized and who can access it.
- Folders can be public, hidden, or shared.
- Access can be controlled by roles, permissions, public groups, territories, and license types.
- A folder can be available to the whole org, or private so only the owner has access.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Report | A list of records that meet criteria you define. You can filter, group, summarize, and chart it. |
| Report type | A template that determines which records and fields are available when you build a report. It has a primary object and optional related objects. |
| Standard report type | A Salesforce-provided report type based on one object or on related objects, such as Accounts or Opportunities with Products. |
| Custom report type | An admin-defined report type used when standard types lack the needed objects or fields, such as Leads with Activities. |
| Dashboard | A visual display of key metrics and trends for records in your org, made of widgets. |
| Dashboard widget | A component on a dashboard. Each widget is based on a single source report. |
| Running user | The user whose security settings determine what data a dashboard displays to all viewers. |
| Dynamic dashboard | A dashboard whose running user is always the logged-in user, so each person sees data per their own access. |
| Folder | A container for reports or dashboards that controls organization and access. It can be public, hidden, or shared. |
| Primary object | The main object of a report type, which determines the core records returned. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can turn a business question into follow-up questions, requirements, and criteria.
- [ ] I can define a report, a report type, and a dashboard and say how they differ.
- [ ] I know a report type has a primary object and optional related objects.
- [ ] I know when to use a custom report type rather than a standard one.
- [ ] I know each dashboard widget uses one source report.
- [ ] I can explain the running user and dynamic dashboards.
- [ ] I know folders can be public, hidden, or shared, and which factors control access.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a dashboard?

- [ ] A. A list of records that meet the criteria you define.
- [x] **B. A visual display of key metrics and trends for records in your org.** ✅
- [ ] C. A list of key tasks to be completed in your org.
- [ ] D. A view of your computer's memory usage.

**Answer:** B

> [!TIP]
>
> **Why:** A dashboard is a visual display of key metrics and trends. The first option describes a report. The other two are unrelated to Salesforce dashboards.

### Question 2

What does a report type determine?

- [x] **A. Which fields and records are available for use when creating a report.** ✅
- [ ] B. Who can access the report.
- [ ] C. The date range used for the report.
- [ ] D. The colors available in a dashboard.

**Answer:** A

> [!TIP]
>
> **Why:** A report type works like a template and selects the records and fields available. Access is controlled by folders. Date range is a report criterion. Colors are unrelated.

### Question 3

Which approach does the unit recommend before building a report from a business question?

- [ ] A. Pick a chart type first
- [x] **B. Ask follow-up questions, write requirements, then map them to report criteria** ✅
- [ ] C. Create a custom report type right away
- [ ] D. Set the dashboard running user first

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to take the question, ask follow-up questions, write requirements, and then map those to criteria.

### Question 4

In the Ursa Major Solar example, what did 'top sellers' mean?

- [ ] A. Highest revenue
- [x] **B. Highest quantity** ✅
- [ ] C. Most leads
- [ ] D. Most cases

**Answer:** B

> [!TIP]
>
> **Why:** Follow-up questions clarified that top sellers meant quantity rather than revenue.

### Question 5

Erin wants only leads that have associated activities. What is the best solution?

- [ ] A. Use the standard Leads report type
- [x] **B. Use a custom report type such as Leads with Activities** ✅
- [ ] C. Use a dynamic dashboard
- [ ] D. Put the report in a hidden folder

**Answer:** B

> [!TIP]
>
> **Why:** The standard Leads type returns all leads. A custom report type with Leads as the primary object and Activities as the related object returns only leads with activities.

### Question 6

Which statements about dashboard widgets are true?

- [x] **A. Each widget is based on a single source report** ✅
- [x] **B. The same source report can be used for several widgets** ✅
- [ ] C. A widget can combine several source reports
- [x] **D. Viewers need access to the underlying reports to see the widgets** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Each widget uses one source report, and one report can feed multiple widgets. Viewing widgets requires access to the underlying reports. A single widget cannot combine multiple reports.

### Question 7

A dashboard's running user is a specific sales manager. What do viewers see?

- [ ] A. Data based on each viewer's own access
- [x] **B. Data based on the sales manager's access** ✅
- [ ] C. No data
- [ ] D. Only data they own

**Answer:** B

> [!TIP]
>
> **Why:** With a specific running user, all viewers see data according to that user's security settings, regardless of their own.

### Question 8

Which dashboard type shows each viewer data according to their own access level?

- [ ] A. A dashboard with a specific running user
- [x] **B. A dynamic dashboard** ✅
- [ ] C. A hidden-folder dashboard
- [ ] D. A dashboard with a pie chart

**Answer:** B

> [!TIP]
>
> **Why:** In a dynamic dashboard the running user is always the logged-in user.

### Question 9

What controls who can view, edit, or manage reports and dashboards?

- [x] **A. Folders** ✅
- [ ] B. Chart types
- [ ] C. Report formats
- [ ] D. Filter logic

**Answer:** A

> [!TIP]
>
> **Why:** Folders, which can be public, hidden, or shared, determine access. Access can be based on roles, permissions, public groups, territories, and license types.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, B, D |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Lightning Reports and Dashboards](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_overview)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Reports & Dashboards for Lightning Experience**](../README.md) · [↪️ Next **2️⃣ Create Reports with the Report Builder**](../02-create-reports-with-the-report-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
