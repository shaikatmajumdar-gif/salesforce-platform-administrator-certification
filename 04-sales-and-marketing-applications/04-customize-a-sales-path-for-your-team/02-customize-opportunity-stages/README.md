# Customize Opportunity Stages

> [!NOTE]
>
> Section 2 of 3 · Project [Customize a Sales Path for Your Team](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team) · original page: [Customize Opportunity Stages](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team/customize-opportunity-stages)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project step in building a Sales Path for an opportunity team. You customize the stages of a path named North American Sales Path in Path Settings. For the Prospecting, Qualification and Need Analysis stages, you choose key fields and add Guidance for Success text. You then activate the path and enable celebrations for Closed Won. Finally, you test it in the Sales app. You change an opportunity's record type to B2B Opportunities so the guidance appears, then close it as Closed Won to see the confetti. The unit takes about 10 minutes and ends with a +100 point challenge.

---
---

[↩️ Back to **Customize a Sales Path for Your Team**](../README.md) · [⬅️ Previous **1️⃣ Customize a Sales Path**](../01-customize-a-sales-path/README.md) · [↪️ Next **3️⃣ Work with Opportunities in the Kanban View**](../03-work-with-opportunities-in-the-kanban-view/README.md)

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

### 1. Purpose of customizing stages

- Customizing qualification stages lets you give reps guidance for success at each stage of the path.
- Guidance can include tips, policy reminders, best practices, links, Chatter posts and videos, which are any material that helps reps close deals quickly.
- Key fields on each stage show the reps the data that matters at that point.

### 2. Create the path in Path Settings

- In Setup, click the Home tab, enter `Path Settings` in the Quick Find box, then select Path Settings.
- Path Name: `North American Sales Path`. The API Reference Name auto-populates.
- Object: `Opportunity`. Record Type: B2B Opportunities (the unit's text spells it 'Opportunitues'). Picklist: `Stage`. Then click Next.

### 3. Configure each stage

- For each stage, click its tab, click Add/Update Fields under Fields, drag fields from Available Fields to Selected Fields, click Done, then enter text under Guidance for Success.
- Prospecting: add Account Name, Expected Revenue, Lead Source and Next Step. The guidance is a link to the trail Optimize Sales Features for Lightning Experience: https://trailhead.salesforce.com/trails/sales_admin.
- Qualification: add Close Date and Amount. The guidance asks the rep to qualify the opportunity and confirm budget (what problems are they solving, how does solving them help, what is their budget).
- Need Analysis: add Expected Revenue, Forecast Category and Main Competitors. The guidance is a link to the Salesforce video '3 Steps to Reduce Time to Close': https://www.youtube.com/watch?v=6KgdZZ5wOzM.
- After the last stage, click Next.

### 4. Activate the path and enable celebrations

- Toggle Activate Your Path to ON.
- Toggle Enable Celebrations to ON.
- Select Closed Won from the Available list and click the arrow to move it to Selected for Celebration.
- Set Celebration Frequency to Always, then click Finish.

### 5. Test the path in the Sales app

- Open the App Launcher, select Sales, click the Opportunities tab and choose the My Opportunities list view. Open United Oil Office Portable Generators.
- At first the stages show no guidance, because the opportunity does not have the record type the path was built for.
- Click the arrow next to the action buttons, select Change Record Type, make sure B2B Opportunities is selected, click Next, then Save. The guidance for success now appears on the applicable stages.
- If you move the stage around to test the guidance, set it back to Negotiation/Review before progressing.
- Click Select Closed Stage, choose Closed Won and click Save to see the confetti celebration.
- The next step in the project covers the Kanban view.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Path | A visual guide on a record that shows the stages a record moves through, with key fields and guidance for each stage. |
| Path Settings | The Setup page where you create and manage paths. Find it with Quick Find. |
| Guidance for Success | Text on a stage that helps reps, such as tips, policy reminders, best practices, links or videos. |
| Key fields | Fields added to a stage with Add/Update Fields so reps see them while working in that stage. |
| Record Type | Determines which path applies to a record. Here the path is tied to B2B Opportunities. |
| Celebrations | A path option that shows virtual confetti when a chosen stage, such as Closed Won, is selected. |
| Celebration Frequency | Setting that controls how often the celebration appears. Always shows it every time. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Open Path Settings from the Setup Home tab using Quick Find.
- [ ] Recall the path name, object (Opportunity), record type (B2B Opportunities) and picklist (Stage).
- [ ] Remember the fields for Prospecting, Qualification and Need Analysis.
- [ ] Remember what guidance goes in each of those three stages.
- [ ] Activate the path and enable celebrations for Closed Won with a frequency of Always.
- [ ] Change the record type of the test opportunity to B2B Opportunities so guidance shows.
- [ ] Close the opportunity as Closed Won to see the confetti.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you create the North American Sales Path?

- [x] **A. Setup > Path Settings** ✅
- [ ] B. Setup > Object Manager > Opportunity > Fields
- [ ] C. App Launcher > Opportunities
- [ ] D. Setup > Flow Builder

**Answer:** A

> [!TIP]
>
> **Why:** From the Home tab in Setup, enter Path Settings in Quick Find and select Path Settings. The other locations are not used to create a path.

### Question 2

Which object and picklist is the path built on?

- [ ] A. Lead / Status
- [x] **B. Opportunity / Stage** ✅
- [ ] C. Case / Status
- [ ] D. Account / Type

**Answer:** B

> [!TIP]
>
> **Why:** The path uses the Opportunity object and the Stage picklist.

### Question 3

Which fields are added to the Prospecting stage?

- [x] **A. Account Name, Expected Revenue, Lead Source, Next Step** ✅
- [ ] B. Close Date, Amount
- [ ] C. Expected Revenue, Forecast Category, Main Competitors
- [ ] D. Account Name, Amount

**Answer:** A

> [!TIP]
>
> **Why:** Prospecting gets Account Name, Expected Revenue, Lead Source and Next Step. Close Date and Amount belong to Qualification. The third option's fields belong to Need Analysis.

### Question 4

Which fields are added to the Qualification stage?

- [ ] A. Lead Source and Next Step
- [x] **B. Close Date and Amount** ✅
- [ ] C. Forecast Category and Main Competitors
- [ ] D. Account Name and Expected Revenue

**Answer:** B

> [!TIP]
>
> **Why:** Qualification uses Close Date and Amount.

### Question 5

After enabling celebrations, which stage is moved to Selected for Celebration?

- [ ] A. Prospecting
- [ ] B. Qualification
- [x] **C. Closed Won** ✅
- [ ] D. Need Analysis

**Answer:** C

> [!TIP]
>
> **Why:** Closed Won is selected, so the confetti appears when a rep closes a deal as won.

### Question 6

Why does United Oil Office Portable Generators show no guidance at first?

- [ ] A. The path has not been saved
- [x] **B. It is not the B2B Opportunities record type that the path was built for** ✅
- [ ] C. Guidance only appears in Salesforce Classic
- [ ] D. The stage is Closed Won

**Answer:** B

> [!TIP]
>
> **Why:** The path is tied to the B2B Opportunities record type. Changing the record type makes the guidance visible.

### Question 7

Which steps are required to make the path live and show confetti? Select all that apply.

- [x] **A. Toggle Activate Your Path to ON** ✅
- [x] **B. Toggle Enable Celebrations to ON** ✅
- [x] **C. Add Closed Won to Selected for Celebration** ✅
- [ ] D. Delete the Stage picklist

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The path must be activated, celebrations enabled and a stage chosen for celebration. Deleting the Stage picklist is not part of the process and would break the path.

### Question 8

What Celebration Frequency does the project use?

- [ ] A. Rarely
- [ ] B. Sometimes
- [x] **C. Always** ✅
- [ ] D. Once

**Answer:** C

> [!TIP]
>
> **Why:** The project sets the frequency to Always.

### Question 9

What should you do before progressing the test opportunity to a closed stage?

- [ ] A. Delete the guidance
- [x] **B. Set the stage back to Negotiation/Review if you changed it while testing** ✅
- [ ] C. Switch to Salesforce Classic
- [ ] D. Deactivate the path

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to adjust the stage back to Negotiation/Review before progressing, then use Select Closed Stage to choose Closed Won.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | A, B, C |
| 8 | C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize Opportunity Stages](https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team/customize-opportunity-stages)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Sales Path for Your Team**](../README.md) · [⬅️ Previous **1️⃣ Customize a Sales Path**](../01-customize-a-sales-path/README.md) · [↪️ Next **3️⃣ Work with Opportunities in the Kanban View**](../03-work-with-opportunities-in-the-kanban-view/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
