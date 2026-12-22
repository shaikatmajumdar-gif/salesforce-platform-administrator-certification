# Visualize Success with Path and Kanban

> [!NOTE]
>
> Section 4 of 4 · Module [Leads and Opportunities](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience) · original page: [Visualize Success with Path and Kanban](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/visualize-success-with-path-and-kanban)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers two tools that help you see and move deals through your sales process in Lightning Experience: Path and the Kanban view. Path shows at a glance where a lead or opportunity sits in your process, and it can show key fields and guidance for success at each step. The Kanban view turns a list view into columns of cards that you can drag, edit, filter, chart, and regroup. After this unit you should be able to update a record's stage or status with Path, update records in Kanban, and use filters and charts in Kanban. You should also know the basic steps an admin follows to create a path.

---
---

[↩️ Back to **Leads and Opportunities**](../README.md) · [⬅️ Previous **3️⃣ Sell as a Team and Split the Credit**](../03-sell-as-a-team-and-split-the-credit/README.md)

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

### 1. Track a deal with Path

- Path shows at a glance where a record is in your sales process. It appears on records such as leads and opportunities.
- Your Salesforce admin must enable and configure Path. Users can't turn it on themselves.
- Key Fields show the information you need most when you open a record. You don't have to switch tabs or scroll to find it.
- Guidance for Success is text shown at each step of a path. It helps new users get up to speed and avoid missing critical activities.
- To move a record to the next step, click Mark Status as Complete.
- To move to a different step, click that step on the path and then click Mark Current Status. You can use this to go back to an earlier status if a deal loses steam, or to skip ahead if a deal moves fast.

### 2. Create a path (admin task)

- In Setup, enter `path` in Quick Find and select Path Settings. Enable Path if you haven't already, then select New Path.
- Enter the path name, the object to base the path on, the record type, and the picklist to base the path on. Then click Next.
- For each step, select up to five key fields and enter up to 1,000 characters of guidance. Then click Next.
- Either activate the path immediately or return to Path Settings to activate it later.
- Select the picklist values and a frequency that trigger the celebration animation, then click Finish.

### 3. Open and use the Kanban view

- The Kanban view gives a big-picture view of your work. You can sort, summarize, filter, and move opportunities along your pipeline, and you can use it as a workspace.
- To open it for opportunities, select the Opportunities tab and choose the All Opportunities list view. Then use the Select list display dropdown and choose Kanban.
- You can use Kanban on almost any list view. It is available to all Salesforce users for most objects, including Leads and Tasks.
- By default, the opportunity Kanban is organized by Stage, with one column per stage.

### 4. Move and act on records in Kanban

- To move an opportunity to another stage, click and hold its card, drag it into a different column, and release the mouse button.
- Click the down arrow on a card to Edit the record within the Kanban view.
- From the same card menu you can also delete the record or change the opportunity's owner.

### 5. Charts in Kanban

- Show charts displays a chart that summarizes the list view data. If the option is grayed out, the view may have no opportunities. Select the All Opportunities list view to make sure there is data.
- Pipeline by Account shows which account you've done the most business with.
- Pipeline by Stage shows the stage of each deal. Hover over a section of the chart for details.
- Click Settings to change the format of the Pipeline by Stage chart.
- Click the X to close the Chart sidebar.

### 6. Filter the Kanban view

- Filters narrow down the records you see. Click Show filters, click Add Filter, and set the field, operator, and value. The unit's example is Account Name contains United Oil. Then click Done and Save.
- Click the X to hide the filter settings.
- You can filter in other ways too. Examples are deals created after a certain date, or deals whose Last Activity date was long ago.
- Disable the filter when you're done by clicking Remove All and then Save. A leftover filter is a common reason records seem to be missing.

### 7. Change the Kanban view settings

- By default, opportunity Kanban groups records into columns by Stage. Each column summary is the sum of the Amount of its opportunities.
- To change this, select Kanban in Select list display, click List View Controls, and select Kanban Settings.
- Change Summarize By, for example to Expected Revenue. Change Group By, for example to Type. Then click Save.
- The view then reloads with columns based on the new grouping and column summaries based on the new field.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Path | A visual indicator on a record, such as a lead or opportunity, that shows where it is in your sales process. An admin must enable and configure it. |
| Key Fields | Fields highlighted at a step on a path so you see critical information when you open a record. You can select up to five per step. |
| Guidance for Success | Text shown at each step of a path to help users know what to do. It can be up to 1,000 characters per step. |
| Mark Status as Complete | The Path button that moves the record to the next step. |
| Mark Current Status | The button you click after selecting a different step on the path. It moves the record to that step, forward or backward. |
| Kanban view | A list view display that shows records as cards in columns. You can drag cards between columns to update records. |
| Kanban Settings | Settings under List View Controls that let you change Summarize By and Group By for the Kanban view. |
| Pipeline by Stage | A Kanban chart that shows the stage of each deal. |
| Pipeline by Account | A Kanban chart that shows which account you've done the most business with. |
| Remove All | The filter-panel action that clears all filters. Click Save afterwards. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what Path shows and that an admin must enable and configure it.
- [ ] I can name the Key Fields and Guidance for Success limits: five fields and 1,000 characters per step.
- [ ] I can update a status with Mark Status as Complete, or with a step click plus Mark Current Status.
- [ ] I can list the steps to create a path in Path Settings.
- [ ] I can open the Kanban view from a list view with Select list display.
- [ ] I can drag a card to another column and use the card's down-arrow menu to edit, delete, or change the owner.
- [ ] I can say what Pipeline by Account and Pipeline by Stage show, and why Show charts might be grayed out.
- [ ] I can add a filter and then disable it with Remove All and Save.
- [ ] I can change Group By and Summarize By in Kanban Settings.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of these actions isn’t a valid way to update the status of a lead?

- [ ] A. In Path, click Mark Status as Complete.
- [ ] B. Click the desired step on the Path, then click Mark Current Status. View the Lead Record, click Edit, and change the Status field.
- [ ] C. Change the Kanban settings Group By to status. Drag the record to a different column.
- [x] **D. In any list view, click Shuffle to change up every record’s status.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** There is no Shuffle feature that changes every record's status. Mark Status as Complete in Path, selecting a step and clicking Mark Current Status, editing the Status field on the record, and dragging cards in a Kanban view grouped by status are all valid ways to update a lead's status.

### Question 2

You have a dozen open opportunities from different companies. But when you check the Kanban view of your All Open Opportunities list, you only see opportunities for one account. What should you do?

- [ ] A. Panic!
- [ ] B. Select a different list view, such as Recently Viewed.
- [x] **C. Check the filter panel to see if records are being filtered out.** ✅
- [ ] D. Use the search box to search for the opportunities that went missing.
- [ ] E. Try to attract more opportunities by leaving a bowl of candy on your desk overnight.

**Answer:** C

> [!TIP]
>
> **Why:** A filter left on the list view, such as Account Name contains United Oil, hides other records. Check the filter panel and click Remove All, then Save. The other options don't address the cause.

### Question 3

Who must enable and configure Path before users can see it on records?

- [ ] A. Each individual user
- [x] **B. A Salesforce admin** ✅
- [ ] C. Salesforce Support
- [ ] D. No one, because Path is always on

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that your Salesforce admin needs to enable and configure Path.

### Question 4

How do you move a record from its current step to a different step on a path, such as skipping ahead or going back?

- [ ] A. Drag the record in the list view
- [x] **B. Click the target step on the path, then click Mark Current Status** ✅
- [ ] C. Delete the record and recreate it
- [ ] D. Click Show charts

**Answer:** B

> [!TIP]
>
> **Why:** Select the step you're moving to and click Mark Current Status. Mark Status as Complete only moves to the next step.

### Question 5

When creating a path, which limits apply to each step?

- [x] **A. Up to five key fields and up to 1,000 characters of guidance** ✅
- [ ] B. Up to ten key fields and up to 255 characters of guidance
- [ ] C. Unlimited key fields and up to 1,000 characters of guidance
- [ ] D. Up to five key fields and no guidance

**Answer:** A

> [!TIP]
>
> **Why:** For each step you can select up to five key fields and enter up to 1,000 characters of guidance.

### Question 6

By default, how is the Kanban view for opportunities organized, and what does each column summary show?

- [ ] A. By Type, summed by Expected Revenue
- [ ] B. By Owner, summed by Probability
- [x] **C. By Stage, summed by the Amount of the column's opportunities** ✅
- [ ] D. By Account, summed by Close Date

**Answer:** C

> [!TIP]
>
> **Why:** By default each column represents a Stage, and the summary is the sum of the Amounts of its opportunities.

### Question 7

You want your Kanban columns to be based on opportunity Type, with column summaries showing expected revenue. Where do you make this change?

- [ ] A. Path Settings in Setup
- [x] **B. List View Controls > Kanban Settings, then set Group By and Summarize By** ✅
- [ ] C. The Chart sidebar's Settings
- [ ] D. Show filters > Add Filter

**Answer:** B

> [!TIP]
>
> **Why:** Kanban Settings under List View Controls has Group By and Summarize By. Chart Settings only changes the format of the Pipeline by Stage chart, and filters only narrow the records shown.

### Question 8

Which tasks can you do from the down arrow on an opportunity's Kanban card?

- [x] **A. Edit the record** ✅
- [x] **B. Delete the record** ✅
- [x] **C. Change the opportunity's owner** ✅
- [ ] D. Create a new path

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The card menu lets you edit, delete, or change the owner of an opportunity. Creating a path is an admin task in Setup, not part of the card menu.

### Question 9

Show charts is grayed out in your Kanban view. What is the most likely cause, and what should you do?

- [ ] A. Path isn't enabled. Ask your admin.
- [x] **B. The view may have no opportunities. Select a list view with data, such as All Opportunities.** ✅
- [ ] C. You must first save a filter.
- [ ] D. Charts only work on leads.

**Answer:** B

> [!TIP]
>
> **Why:** The unit explains that a grayed-out Show charts option means the view may have no opportunities. Choosing All Opportunities shows data and its charts.

### Question 10

Which chart in Kanban tells you which account you've done the most business with?

- [ ] A. Pipeline by Stage
- [x] **B. Pipeline by Account** ✅
- [ ] C. Pipeline by Type
- [ ] D. Expected Revenue by Owner

**Answer:** B

> [!TIP]
>
> **Why:** Pipeline by Account shows the accounts you've done the most business with. Pipeline by Stage shows the stage of each deal.

### Question 11

After you finish reviewing filtered Kanban records, what should you do to disable the filter?

- [x] **A. Click Remove All, then Save** ✅
- [ ] B. Click the X on the Chart sidebar
- [ ] C. Delete the list view
- [ ] D. Switch to Path

**Answer:** A

> [!TIP]
>
> **Why:** Click Remove All and then Save to disable the filter. Clicking the X only hides the filter settings.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | C |
| 7 | B |
| 8 | A, B, C |
| 9 | B |
| 10 | B |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Visualize Success with Path and Kanban](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/visualize-success-with-path-and-kanban)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Leads and Opportunities**](../README.md) · [⬅️ Previous **3️⃣ Sell as a Team and Split the Credit**](../03-sell-as-a-team-and-split-the-credit/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
