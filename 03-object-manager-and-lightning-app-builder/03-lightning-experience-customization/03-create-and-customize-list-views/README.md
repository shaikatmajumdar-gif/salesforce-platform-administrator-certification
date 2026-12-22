# Create and Customize List Views

> [!NOTE]
>
> Section 3 of 7 · Module [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization) · original page: [Create and Customize List Views](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_list)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to create and customize list views in Lightning Experience, following Erin Donaghue, a sales rep at Ursa Major Solar. You create a list view, add filters, choose which columns display, sort and edit records inline, and add a list view chart to visualize data. It ends with a hands-on challenge: create an Opportunity list view named High Probability Opportunities. Users can do all of this themselves without an admin.

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **2️⃣ Create and Customize Agentforce 360 Platform Apps**](../02-create-and-customize-agentforce-360-platform-apps/README.md) · [↪️ Next **4️⃣ Customize Record Highlights with Compact Layouts**](../04-customize-record-highlights-with-compact-layouts/README.md)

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

### 1. Create a List View

- Users don't need an admin to create list views.
- Steps: open the Sales app from the App Launcher, select the Accounts tab, choose New from the list view controls, name the list (for example `Channel Customers`), select All users can see this list view, then click Save.
- A new list view first shows all records, regardless of type or location. The Filters panel becomes available after saving.
- To add a filter: click Add Filter, choose a Field (for example `Type`), choose an operator (for example equals), choose a Value (for example Customer - Channel), then click Save in the filter and Save again.
- You can stack filters. Erin added Billing State/Province equals `WA,OR,CA` to limit the list to West coast accounts. Multiple values go in one comma-separated filter.
- The new view appears in the list view dropdown, so you can open it later.
- You can collapse and expand the filter pane. You can change who can see the list view through Sharing Settings.

### 2. Customize a List View

- Use Select Fields to Display in the list view controls to choose columns. Move fields in or out of the Visible Fields area, then click Save.
- In the example, Account Site, Account Owner Alias and Phone were removed. Industry and Customer Priority were added.
- Click a column header to sort by that column. The arrow in the header shows the sort direction: from the column's first record (alphanumerically) or its last.
- You can edit record fields inline from a list view. Editable cells show a pencil icon on hover. Non-editable cells show a lock icon.

### 3. Create a List View Chart

- List view charts visualize list view data. Erin made one on the All Opportunities list view to see which accounts represent the most pipeline value.
- Steps: in the Sales app, open the Opportunities tab, select the All Opportunities list view, open the Charts panel, choose New Chart, and name it (for example `Pipeline Total Value`).
- The example chart uses Chart Type Donut Chart, Aggregate Type Sum, Aggregate Field Amount and Grouping Field Account Name.
- Aggregate type is how the data is calculated (sum, count or average). Aggregate field is the type of data to calculate. Grouping field labels the chart segments.
- A chart is associated with the object (for example Opportunities or Leads). It is available for any list view of that object that you have permission to see, except the Recently Viewed list.

### 4. Challenge

- Open the Sales app from the App Launcher and create an Opportunity list view.
- List Name: High Probability Opportunities. List API Name: `High_Probability_Opportunities`.
- Visibility: All users can see this list view.
- Filters: Stage is Proposal/Price Quote or Negotiation/Review, and Probability is greater than or equal to 50.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| List view | A filtered display of records for an object, with chosen columns, that users can create themselves. |
| Filter | A condition made of a field, an operator and a value that limits which records a list view shows. |
| Select Fields to Display | A list view control for choosing which columns appear in the Visible Fields area. |
| List view chart | A visual chart, such as a donut chart, built from list view data. |
| Aggregate type | How chart data is calculated: sum, count or average. |
| Aggregate field | The field whose data is calculated in a chart, such as Amount. |
| Grouping field | The field that labels the chart segments, such as Account Name. |
| Inline editing | Editing record fields directly in a list view. A pencil icon marks editable cells and a lock icon marks non-editable ones. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create a list view from the Accounts tab and set its visibility.
- [ ] I can add filters with a field, operator and value, and stack several filters.
- [ ] I can use Select Fields to Display to add and remove columns.
- [ ] I know how to sort by a column and what the arrow means.
- [ ] I know the pencil and lock icons for inline editing.
- [ ] I can create a list view chart and explain aggregate type, aggregate field and grouping field.
- [ ] I know a chart is tied to the object and not to one list view, and that Recently Viewed is excluded.
- [ ] I can build the High Probability Opportunities list view for the challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Who can create a custom list view in Lightning Experience?

- [ ] A. Only administrators
- [x] **B. Users, without needing an admin** ✅
- [ ] C. Only users with the Sales Manager role
- [ ] D. Only Salesforce Support

**Answer:** B

> [!TIP]
>
> **Why:** The unit says users don't need an admin to create list views for them. Erin creates her own.

### Question 2

Which icon appears on a list view cell that is NOT editable inline?

- [ ] A. Pencil
- [x] **B. Lock** ✅
- [ ] C. Star
- [ ] D. Arrow

**Answer:** B

> [!TIP]
>
> **Why:** Editable cells show a pencil on hover. Non-editable cells show a lock.

### Question 3

Which chart settings does the Pipeline Total Value chart use?

- [x] **A. Donut Chart, Sum, Amount, grouped by Account Name** ✅
- [ ] B. Bar Chart, Count, Amount, grouped by Stage
- [ ] C. Donut Chart, Average, Probability, grouped by Owner
- [ ] D. Funnel Chart, Sum, Amount, grouped by Close Date

**Answer:** A

> [!TIP]
>
> **Why:** The example uses a Donut Chart with Aggregate Type Sum, Aggregate Field Amount and Grouping Field Account Name.

### Question 4

What does the grouping field of a list view chart do?

- [ ] A. Chooses sum, count or average
- [x] **B. Labels the chart segments** ✅
- [ ] C. Picks the data to calculate
- [ ] D. Controls who can see the chart

**Answer:** B

> [!TIP]
>
> **Why:** The grouping field labels the segments. The aggregate type sets the calculation and the aggregate field sets the data calculated.

### Question 5

A list view chart is available on which list views?

- [ ] A. Only the list view where it was created
- [x] **B. Any list view for that object that you can see, except Recently Viewed** ✅
- [ ] C. Every list view for every object
- [ ] D. Only list views shared with all users

**Answer:** B

> [!TIP]
>
> **Why:** The chart is tied to the object and works on any list view of that object you have permission to see, except Recently Viewed.

### Question 6

Which steps are part of creating the Channel Customers list view? (Select all that apply.)

- [x] **A. Select New from the list view controls** ✅
- [x] **B. Name the list Channel Customers** ✅
- [x] **C. Select All users can see this list view** ✅
- [ ] D. Create a Flow first

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Erin chooses New, names the list and sets visibility before saving. No Flow is needed.

### Question 7

How do you display different columns in a list view?

- [x] **A. Select Fields to Display from the list view controls** ✅
- [ ] B. Edit the page layout in Setup only
- [ ] C. Click the column header
- [ ] D. Use Sharing Settings

**Answer:** A

> [!TIP]
>
> **Why:** Select Fields to Display lets you move fields in and out of Visible Fields. Clicking a header sorts instead, and Sharing Settings controls who sees the list.

### Question 8

What does the arrow in a column header indicate?

- [ ] A. The column is required
- [x] **B. The sort direction of that column** ✅
- [ ] C. The column is hidden
- [ ] D. The field is editable

**Answer:** B

> [!TIP]
>
> **Why:** The arrow shows whether the list is sorted from the column's first record or its last.

### Question 9

For the challenge, which filter criteria must the High Probability Opportunities list view use?

- [x] **A. Stage is Proposal/Price Quote or Negotiation/Review, and Probability >= 50** ✅
- [ ] B. Stage is Closed Won and Probability = 100
- [ ] C. Type equals Customer - Channel
- [ ] D. Billing State equals WA,OR,CA

**Answer:** A

> [!TIP]
>
> **Why:** The challenge requires those two stages and probability greater than or equal to 50%. The other options come from other examples or are invented.

### Question 10

Where can you change who can see a list view after creating it?

- [x] **A. Sharing Settings in the list view controls** ✅
- [ ] B. The Charts panel
- [ ] C. Select Fields to Display
- [ ] D. The Recently Viewed list

**Answer:** A

> [!TIP]
>
> **Why:** The unit says you change visibility by selecting Sharing Settings from the list view controls.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A, B, C |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create and Customize List Views](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_list)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **2️⃣ Create and Customize Agentforce 360 Platform Apps**](../02-create-and-customize-agentforce-360-platform-apps/README.md) · [↪️ Next **4️⃣ Customize Record Highlights with Compact Layouts**](../04-customize-record-highlights-with-compact-layouts/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
