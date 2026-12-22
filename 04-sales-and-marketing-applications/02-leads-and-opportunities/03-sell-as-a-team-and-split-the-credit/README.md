# Sell as a Team and Split the Credit

> [!NOTE]
>
> Section 3 of 4 · Module [Leads and Opportunities](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience) · original page: [Sell as a Team and Split the Credit](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/sell-as-a-team-and-split-the-credit)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to sell as a team in Salesforce and how to give credit to everyone who helps close a deal. You will learn the difference between opportunity teams (temporary, deal-focused) and account teams (long-term customer relationships). You will also learn the two main kinds of opportunity splits, revenue splits and overlay splits, and how opportunity product splits give a per-product breakdown of credit. A short scenario (Get Cloudy Consulting, Carter MacLeod and Robin Singh) shows the steps and the report types you can use to roll up split credit. Team selling must be enabled by your Salesforce admin before you can use opportunity teams, so you can't do the scenario steps in a Trailhead playground.

---
---

[↩️ Back to **Leads and Opportunities**](../README.md) · [⬅️ Previous **2️⃣ Work Your Opportunities**](../02-work-your-opportunities/README.md) · [↪️ Next **4️⃣ Visualize Success with Path and Kanban**](../04-visualize-success-with-path-and-kanban/README.md)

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

### 1. Opportunity teams vs. account teams

- It often takes a team to close a deal. If your admin has enabled team selling, you can add an opportunity team so team members can work together and track the opportunity's progress.
- An opportunity team is a temporary group of people who help close a deal.
- Account team members are expected to form a long-term relationship with a customer. Both kinds of team relate particular people at your company to records (accounts or opportunities).
- If you often work with the same coworkers, create a default opportunity team. It is added automatically to all your new opportunities.
- If you have set up a default account team, you can add it to an opportunity instead of an opportunity team.

### 2. Adding opportunity team members

- Open the opportunity and select the Contacts tab.
- In the Opportunity Team section, select Add Opportunity Team Members.
- Enter the name and role of each team member and select that member's opportunity access.
- Click Save.
- These steps require Team Selling to be enabled by the admin, so they can't be followed in a Trailhead playground.

### 3. Who can split credit

- You can add and adjust opportunity splits if you are the opportunity owner or above the owner in the role hierarchy.
- Splits give credit to everyone who helped close the deal.
- To add a split, open the opportunity, go to the Splits tab, and click Edit Opportunity Splits.
- The opportunity owner gets 100% of the revenue by default.

### 4. Revenue splits

- Revenue splits distribute credit for the deal among team members so the total adds up to 100%.
- The sum of revenue splits cannot exceed 100%, which prevents overcompensation.
- They are often used when compensation is tied directly to revenue.
- Scenario example: the owner changes their share to 20% for overseeing and finalizing the deal, and Robin Singh gets 80% because she managed most of the sales cycle. The total is 100%.

### 5. Overlay splits

- Overlay splits allow total credit to exceed 100%.
- They are not tied to a specific revenue target. They acknowledge extra effort or expertise brought into a deal, often beyond the primary product or service.
- Use them to credit a supporting team member who was not directly responsible for the revenue.
- Example: a technical account manager with specialized software knowledge does a demo and earns extra commission on top of the primary salesperson's 100%.
- Scenario example: an overlay split of 101% tracks the business the designer helped close. Use the Overlay tab on the splits page.

### 6. Opportunity product splits

- Opportunity product splits break down credit by individual product line items in a deal. Each team member can see their portion of the entire deal.
- They can be applied to both revenue splits and overlay splits.
- Applied to a revenue split, they cannot exceed 100%. Applied to an overlay split, they can exceed 100%.
- They are useful for complex opportunities with multiple products. Team members can track their contribution to specific products, which gives transparency and accountability.

### 7. Reporting on split credit

- Team members can roll their individual sales credits into forecasts and into quota and pipeline reports for the whole team.
- Report types to use: Split Opportunities; Opportunity with Opportunity and Product Splits; Opportunity Product Schedules with Opportunity and Product Splits.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Opportunity team | A temporary group of people who help close a particular deal. Requires team selling to be enabled by the admin. |
| Account team | A group of people at your company who are expected to form a long-term relationship with a customer. |
| Default opportunity team | A team of coworkers you often work with, automatically added to all your new opportunities. |
| Revenue split | A split that distributes credit for a deal among team members. The total cannot exceed 100%. |
| Overlay split | A split that credits supporting team members for extra effort or expertise. Total credit can exceed 100%. |
| Opportunity product split | A split that breaks down credit by product line item. It can be applied to revenue splits (max 100%) and overlay splits (can exceed 100%). |
| Splits tab | The tab on an opportunity where you click Edit Opportunity Splits to adjust revenue and overlay splits. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how an opportunity team (temporary) differs from an account team (long-term).
- [ ] I know what a default opportunity team does.
- [ ] I can list the steps to add opportunity team members.
- [ ] I know who can add and adjust opportunity splits.
- [ ] I can explain that revenue splits total 100% and overlay splits can exceed 100%.
- [ ] I know when to use an overlay split, such as for a supporting expert who isn't directly responsible for the revenue.
- [ ] I can explain opportunity product splits and their 100% limit on revenue splits.
- [ ] I can name the three split report types.
- [ ] I remember that the Splits tab and Edit Opportunity Splits are used to adjust splits.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following can you expect from opportunity teams?

- [ ] A. They form long-term relationships with customers
- [x] **B. They share information, tips, or contacts that help close the deal** ✅
- [ ] C. They split credit equally on opportunities
- [ ] D. B and C

**Answer:** B

> [!TIP]
>
> **Why:** An opportunity team is a temporary group that helps close a deal, so members share information, tips, or contacts. Long-term customer relationships are expected of account team members, not opportunity teams. Credit is not automatically split equally. The owner or a user above them in the role hierarchy sets split percentages, such as 20% and 80%. Because C is wrong, 'B and C' is wrong too.

### Question 2

What type of split do you use to credit a supporting team member who wasn’t directly responsible for the revenue on an opportunity?

- [ ] A. None
- [ ] B. A revenue split
- [x] **C. An overlay split** ✅
- [ ] D. An opportunity product split

**Answer:** C

> [!TIP]
>
> **Why:** Overlay splits recognize extra effort or expertise, such as a technical demo, and can total more than 100%. Revenue splits are for team members directly responsible for the revenue and must total 100%. Product splits only break credit down by product line item.

### Question 3

What is the maximum total for revenue splits on an opportunity?

- [ ] A. 50%
- [x] **B. 100%** ✅
- [ ] C. Any value above 100%
- [ ] D. There is no limit

**Answer:** B

> [!TIP]
>
> **Why:** Revenue splits must add up to 100% and cannot exceed it, which prevents overcompensation. Overlay splits are the ones that can exceed 100%.

### Question 4

Which statements about overlay splits are true? Select all that apply.

- [x] **A. Total credit can exceed 100%** ✅
- [ ] B. They are tied to a specific revenue target
- [x] **C. They acknowledge additional effort or expertise** ✅
- [ ] D. They must total exactly 100%

**Answer:** A, C

> [!TIP]
>
> **Why:** Overlay splits can go above 100% and recognize extra effort or expertise. They are not tied to a specific revenue target and have no 100% requirement.

### Question 5

Who can add and adjust opportunity splits?

- [ ] A. Any user who can view the opportunity
- [ ] B. Only the account owner
- [x] **C. The opportunity owner or someone above the owner in the role hierarchy** ✅
- [ ] D. Only the opportunity team members

**Answer:** C

> [!TIP]
>
> **Why:** Splits can be managed by the opportunity owner or anyone above the owner in the role hierarchy.

### Question 6

Which statements about opportunity product splits are true? Select all that apply.

- [x] **A. They can be applied to both revenue and overlay splits** ✅
- [x] **B. When applied to a revenue split they cannot exceed 100%** ✅
- [ ] C. When applied to an overlay split they cannot exceed 100%
- [x] **D. They break down credit by individual product line items** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Product splits give a per-product breakdown and work with both split types. Revenue-based ones are capped at 100%. Overlay-based ones can exceed 100%, so the third option is false.

### Question 7

In the scenario, the owner sets their revenue split to 20% and gives Robin Singh 80%. Why is this valid?

- [x] **A. Revenue splits must total 100% and 20% + 80% = 100%** ✅
- [ ] B. Overlay splits must total 100%
- [ ] C. Owners are limited to 20%
- [ ] D. Robin is an account team member

**Answer:** A

> [!TIP]
>
> **Why:** Revenue splits are distributed among team members and must add up to 100%. The owner starts with 100% by default and shares it with Robin, who managed most of the sales cycle.

### Question 8

Which are report types you can use to roll split credit into team quota and pipeline reports? Select all that apply.

- [x] **A. Split Opportunities** ✅
- [x] **B. Opportunity with Opportunity and Product Splits** ✅
- [x] **C. Opportunity Product Schedules with Opportunity and Product Splits** ✅
- [ ] D. Account Team Contacts

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The first three are the split-related report types named in the unit. Account Team Contacts is not one of them.

### Question 9

What must be true before you can add an opportunity team to an opportunity?

- [ ] A. The opportunity must be Closed Won
- [x] **B. Your admin must have enabled team selling** ✅
- [ ] C. You must be an account team member
- [ ] D. You must first create an overlay split

**Answer:** B

> [!TIP]
>
> **Why:** Opportunity teams need team selling to be enabled by the admin. This is why the scenario steps can't be followed in a Trailhead playground.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A, C |
| 5 | C |
| 6 | A, B, D |
| 7 | A |
| 8 | A, B, C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Sell as a Team and Split the Credit](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/sell-as-a-team-and-split-the-credit)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Leads and Opportunities**](../README.md) · [⬅️ Previous **2️⃣ Work Your Opportunities**](../02-work-your-opportunities/README.md) · [↪️ Next **4️⃣ Visualize Success with Path and Kanban**](../04-visualize-success-with-path-and-kanban/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
