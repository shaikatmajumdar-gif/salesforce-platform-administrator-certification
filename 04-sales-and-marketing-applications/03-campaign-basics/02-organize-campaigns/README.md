# Organize Campaigns

> [!NOTE]
>
> Section 2 of 4 · Module [Campaign Basics](https://trailhead.salesforce.com/content/learn/modules/campaign_basics) · original page: [Organize Campaigns](https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_2)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to keep Salesforce campaigns organized. You learn how the Parent Campaign field builds campaign hierarchies of up to five levels (three is common), which Campaign Results fields roll up the hierarchy, and how campaign record types let you track different details for different kinds of marketing efforts. The running example is Margaret at All-Seasons, who is launching a new wood-fired grill and wants to group her campaigns and see overall results.

---
---

[↩️ Back to **Campaign Basics**](../README.md) · [⬅️ Previous **1️⃣ Meet Salesforce Campaigns**](../01-meet-salesforce-campaigns/README.md) · [↪️ Next **3️⃣ Identify Campaign Members**](../03-identify-campaign-members/README.md)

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

### 1. Organize campaigns with hierarchies

- A campaign hierarchy relates campaigns to each other by using the Parent Campaign field on the campaign record.
- A hierarchy can have as many as five levels, but three levels works well for many companies.
- To make a campaign a child of another: first create the parent campaign, then create the child campaign and enter the parent campaign name in its Parent Campaign field.
- There is no separate hierarchy record, no Hierarchy button and no Setup step to build it. The relationship comes only from the Parent Campaign field.

### 2. Ways to structure a hierarchy

- By marketing strategy: the top level is an overall strategic focus (such as selling a new product or building brand awareness). The second level covers aspects of that focus (product launch, getting purchaser feedback, upselling previous customers). The third level holds individual efforts (an email, an online ad, an invitation to a demo, or the demo itself).
- By time period: the top level is the entire year, the second level is each fiscal quarter, and the third level is the individual campaigns in each quarter.
- By large event: the top level is the event (such as an annual conference), the second level is supporting efforts like registration and emails, and the third level is individual sessions at the conference.

### 3. What a hierarchy looks like and what rolls up

- Example: for the new wood-fired grill, the top level is a rollup of all product marketing efforts, the second level has big initiatives like the product launch and getting customer feedback, and the third level has individual programs such as emails and demos.
- Fields from the Campaign Results section of a campaign record, such as responses and converted leads, roll up to parent campaigns throughout the hierarchy.
- This lets Margaret see overall results for the whole product launch and for the whole new product strategy.
- In the Product Launch campaign she can also see the opportunities and revenue of the email and demo campaigns beneath it.

### 4. Campaign record types

- Record types let you create customized campaign records for each type of campaign you run, so you can track different details for different kinds of marketing efforts.
- Example: an email campaign record type can include a field for the email template used. A demo event record type can have custom fields such as venue (location), timing, equipment needed, and number of staff.
- The more fields you track, the more detailed your results.
- Resources for further reading: Salesforce Help topics on creating record types, considerations for creating and updating record types and picklists, and assigning page layouts to profiles or record types.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Campaign hierarchy | A set of campaigns related to each other through the Parent Campaign field, with up to five levels. |
| Parent Campaign field | The field on a campaign record where you enter the name of the campaign above it in the hierarchy. |
| Child campaign | A campaign that has another campaign entered in its Parent Campaign field. |
| Campaign Results | A section of the campaign record with fields such as responses and converted leads. These roll up to parent campaigns. |
| Campaign record type | A configuration that lets you track different fields and details for different kinds of campaigns, such as email or demo events. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain that the Parent Campaign field creates the hierarchy.
- [ ] I know a hierarchy has up to five levels and three is common.
- [ ] I can describe the three ways to structure a hierarchy: strategy, time period and event.
- [ ] I know that Campaign Results fields such as responses and converted leads roll up to parent campaigns.
- [ ] I can explain that record types track different details for different kinds of campaigns, with examples.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Name two campaign record fields that roll up to a parent campaign.

- [ ] A. Campaign member and engagement score
- [ ] B. Number of opportunities and owner names
- [ ] C. Hours of video and number of emails
- [x] **D. Responses and converted leads** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Fields from the Campaign Results section, such as responses and converted leads, roll up to parent campaigns. The other pairs include items like owner names, engagement score and hours of video that are not rolled-up results fields.

### Question 2

What is the most common number of levels in a campaign hierarchy?

- [ ] A. 2
- [x] **B. 3** ✅
- [ ] C. 4
- [ ] D. 5

**Answer:** B

> [!TIP]
>
> **Why:** A hierarchy can have up to five levels, but three levels works well for many companies. Five is the maximum, not the most common.

### Question 3

How do you create a campaign hierarchy?

- [ ] A. Click the Hierarchy option on the campaign record.
- [x] **B. Enter a campaign name in the Parent Campaign field on a campaign record.** ✅
- [ ] C. Create the hierarchy in Setup.
- [ ] D. Create a hierarchy record and then add campaigns to the record.

**Answer:** B

> [!TIP]
>
> **Why:** You build a hierarchy by creating the parent campaign, then entering its name in the Parent Campaign field of the child campaign. There is no hierarchy record, button or Setup step for this.

### Question 4

What can you do with campaign record types?

- [ ] A. Add marketing assets to campaigns.
- [ ] B. Track campaign member responses.
- [x] **C. Track different details for different kinds of campaigns.** ✅
- [ ] D. Report on campaign expenses.

**Answer:** C

> [!TIP]
>
> **Why:** Record types let you customize campaign records for each kind of campaign, such as an email template field for emails and venue and staffing fields for demo events.

### Question 5

What is the maximum number of levels a campaign hierarchy can have?

- [ ] A. 3
- [ ] B. 4
- [x] **C. 5** ✅
- [ ] D. 10

**Answer:** C

> [!TIP]
>
> **Why:** A hierarchy can have as many as five levels.

### Question 6

Which approach is a valid way to organize a campaign hierarchy?

- [ ] A. By marketing strategy
- [ ] B. By time period such as year, quarter, and individual campaigns
- [ ] C. By a large event such as an annual conference
- [x] **D. All of the above** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The unit describes all three: grouping by marketing strategy, by time period, and by large event.

### Question 7

In a time-period hierarchy, what does the second level typically represent?

- [ ] A. The entire year
- [x] **B. Each fiscal quarter** ✅
- [ ] C. Individual campaigns
- [ ] D. Conference sessions

**Answer:** B

> [!TIP]
>
> **Why:** The top level is the entire year, the second level is each fiscal quarter, and the third level is the individual campaigns per quarter.

### Question 8

Which steps make one campaign a child of another?

- [x] **A. Create the parent campaign.** ✅
- [x] **B. Create the child campaign and enter the parent campaign name in the Parent Campaign field.** ✅
- [ ] C. Create a hierarchy record in Setup.
- [ ] D. Click Hierarchy on the parent campaign.

**Answer:** A, B

> [!TIP]
>
> **Why:** Creating the parent first and then naming it in the child's Parent Campaign field is the process. Setup hierarchy records and Hierarchy buttons are not part of it.

### Question 9

Margaret wants to track the venue and number of staff for demo events but an email template for email campaigns. What should she use?

- [x] **A. A separate campaign record type for each kind of campaign** ✅
- [ ] B. A deeper hierarchy
- [ ] C. Only one record type for all campaigns
- [ ] D. Parent Campaign fields

**Answer:** A

> [!TIP]
>
> **Why:** Record types let her give each kind of campaign its own fields, like Venue and Number of Staff for demo events. A hierarchy groups campaigns but does not change which fields they track.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | C |
| 6 | D |
| 7 | B |
| 8 | A, B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Organize Campaigns](https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_2)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Campaign Basics**](../README.md) · [⬅️ Previous **1️⃣ Meet Salesforce Campaigns**](../01-meet-salesforce-campaigns/README.md) · [↪️ Next **3️⃣ Identify Campaign Members**](../03-identify-campaign-members/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
