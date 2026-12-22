# Work with Opportunities in the Kanban View

> [!NOTE]
>
> Section 3 of 3 · Project [Customize a Sales Path for Your Team](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team) · original page: [Work with Opportunities in the Kanban View](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team/work-with-opportunities-in-the-kanban-view)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short hands-on project (about 10 minutes) that closes the "Customize a Sales Path for Your Team" project. You use the Opportunity Kanban view, a visual summary of all opportunities for a sales path. Reps use it to keep deals moving, and managers use it to monitor the pipeline. You switch to the Kanban view, choose which fields show on the cards, filter by probability, add a Pipeline By Stage chart, and drag an opportunity to a new stage. The unit ends with a hands-on challenge worth 100 points.

---
---

[↩️ Back to **Customize a Sales Path for Your Team**](../README.md) · [⬅️ Previous **2️⃣ Customize Opportunity Stages**](../02-customize-opportunity-stages/README.md)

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

### 1. What the Opportunity Kanban is for

- The Opportunity Kanban is a visual summary of all the opportunities for a particular sales path.
- Sales reps can see all their deals at once and keep them moving forward.
- Sales managers can monitor the pipeline and make sure everyone stays on course.

### 2. Change the view

- Click the Opportunities tab, then choose My Opportunities from the Opportunities picklist.
- Click the Display Options button and select Kanban.
- Record Types (B2B Opportunities and Uncategorized) appear above the Sales Path. You can toggle between them, but the project keeps Uncategorized selected for testing.
- To customize card fields, click List View Controls, then Select Fields to Display.
- In the Available Fields list, use the right and left arrows to add and remove fields from the Visible Fields list. Leave only Opportunity Name, Amount, Expected Revenue and Owner Full Name.
- Use the up arrow to put the fields in that order, then click Save.

### 3. Add a filter

- Click the Filter button, then Add Filter.
- Set Field = Probability (%), Operator = greater or equal, Value = 20. This shows all opportunities with a probability of 20% or more.
- Click Done, then Save.

### 4. Add a chart

- Click the Chart button to open the chart menu.
- From the chart picklist, select Pipeline By Stage.
- Click Chart Settings under the chart and select Vertical Bar Chart.

### 5. Move an opportunity

- Reps can move an opportunity from one stage to another by dragging and dropping its card.
- First click the Charts button to hide the chart.
- In the project, drag the United Oil Plant Standby Generators card from Needs Analysis to Value Proposition.
- The dollar amounts at the top of the columns recalculate automatically.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Opportunity Kanban | A visual board that summarizes all the opportunities for a sales path, with a column for each stage. |
| Display Options | The button on the Opportunities list view that opens the menu where you select Kanban. |
| List View Controls | The button that opens the list view menu, which includes Select Fields to Display. |
| Visible Fields | The list of fields shown on the Kanban cards. You manage it with the arrows in Select Fields to Display. |
| Pipeline By Stage | The chart selected from the chart picklist in the Kanban view. Chart Settings lets you change it to a Vertical Bar Chart. |
| Probability (%) | The field used in the project filter, set to greater or equal 20. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can switch to Kanban with Opportunities tab > My Opportunities > Display Options > Kanban.
- [ ] I can name the four visible card fields in order: Opportunity Name, Amount, Expected Revenue, Owner Full Name.
- [ ] I can create the filter Probability (%) greater or equal 20.
- [ ] I can add the Pipeline By Stage chart and set it to Vertical Bar Chart.
- [ ] I can hide the chart and drag a card between stages.
- [ ] I know the column totals recalculate automatically after a move.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which view do you select from the Display Options menu to see opportunities by sales path stage?

- [ ] A. Table
- [x] **B. Kanban** ✅
- [ ] C. Split View
- [ ] D. Calendar

**Answer:** B

> [!TIP]
>
> **Why:** The project has you click Display Options and select Kanban. Kanban shows opportunities in columns by stage.

### Question 2

Which fields should remain visible on the cards in the project?

- [x] **A. Opportunity Name, Amount, Expected Revenue, Owner Full Name** ✅
- [ ] B. Opportunity Name, Account Name, Close Date, Stage
- [ ] C. Amount, Probability, Type, Lead Source
- [ ] D. Opportunity Name, Amount, Close Date, Created Date

**Answer:** A

> [!TIP]
>
> **Why:** In Select Fields to Display, the Visible Fields list is trimmed to Opportunity Name, Amount, Expected Revenue and Owner Full Name.

### Question 3

Which parameters create the filter used in the project?

- [ ] A. Stage equals Closed Won
- [x] **B. Probability (%) greater or equal 20** ✅
- [ ] C. Amount less than 20
- [ ] D. Probability (%) equals 20

**Answer:** B

> [!TIP]
>
> **Why:** The filter shows opportunities with a probability of 20% or more, so the field is Probability (%), the operator is greater or equal, and the value is 20.

### Question 4

Which button opens the menu where you choose Select Fields to Display?

- [ ] A. Display Options
- [ ] B. Filter
- [x] **C. List View Controls** ✅
- [ ] D. Chart

**Answer:** C

> [!TIP]
>
> **Why:** List View Controls opens the list view menu that contains Select Fields to Display. Display Options is used to switch to Kanban.

### Question 5

Which chart is selected from the chart picklist, and which chart type is set in Chart Settings?

- [x] **A. Pipeline By Stage; Vertical Bar Chart** ✅
- [ ] B. Opportunities By Owner; Donut Chart
- [ ] C. Pipeline By Stage; Funnel Chart
- [ ] D. Closed Won By Month; Vertical Bar Chart

**Answer:** A

> [!TIP]
>
> **Why:** The project selects Pipeline By Stage and then picks Vertical Bar Chart under Chart Settings.

### Question 6

What happens to the column totals when you drag a card to another stage?

- [ ] A. They stay the same until you refresh the page
- [x] **B. They recalculate automatically** ✅
- [ ] C. You must edit them manually
- [ ] D. They are hidden

**Answer:** B

> [!TIP]
>
> **Why:** The dollar amounts at the top of the columns recalculate automatically after you move an opportunity.

### Question 7

In the project, which stage move do you demonstrate?

- [ ] A. Prospecting to Qualification
- [x] **B. Needs Analysis to Value Proposition** ✅
- [ ] C. Value Proposition to Closed Won
- [ ] D. Qualification to Needs Analysis

**Answer:** B

> [!TIP]
>
> **Why:** You drag the United Oil Plant Standby Generators card from Needs Analysis to Value Proposition.

### Question 8

Who benefits from the Opportunity Kanban, according to the unit?

- [ ] A. Only sales managers
- [ ] B. Only administrators
- [x] **C. Sales reps, who keep deals moving, and managers, who monitor the pipeline** ✅
- [ ] D. Only marketing users

**Answer:** C

> [!TIP]
>
> **Why:** The unit says reps can keep deals moving forward and managers can monitor the pipeline and keep everyone on course.

### Question 9

Which Record Type stays selected in the project for testing?

- [ ] A. B2B Opportunities
- [x] **B. Uncategorized** ✅
- [ ] C. Master
- [ ] D. Both at once

**Answer:** B

> [!TIP]
>
> **Why:** You can toggle between B2B Opportunities and Uncategorized, but the project keeps Uncategorized selected.

### Question 10

Why do you click the Charts button before dragging the card in the project?

- [x] **A. To hide the chart** ✅
- [ ] B. To save the filter
- [ ] C. To delete the chart
- [ ] D. To switch to Kanban

**Answer:** A

> [!TIP]
>
> **Why:** The step tells you to click the Charts button to hide the chart before you drag the card.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | C |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Work with Opportunities in the Kanban View](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team/work-with-opportunities-in-the-kanban-view)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Sales Path for Your Team**](../README.md) · [⬅️ Previous **2️⃣ Customize Opportunity Stages**](../02-customize-opportunity-stages/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
