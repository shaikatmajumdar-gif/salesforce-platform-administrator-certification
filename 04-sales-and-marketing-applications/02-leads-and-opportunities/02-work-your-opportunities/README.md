# Work Your Opportunities

> [!NOTE]
>
> Section 2 of 4 · Module [Leads and Opportunities](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience) · original page: [Work Your Opportunities](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/work-your-opportunities)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to use opportunities in Salesforce to track potential sales (deals). It covers how opportunities move through stages, how Pipeline Inspection gives a consolidated view of your pipeline, how to create an opportunity (Get Cloudy West - 35 Custom Sneakers scenario), and how to add contact roles so the team knows who is involved in a deal and what part they play. The unit ends with a hands-on challenge to create an opportunity and add a contact role for Get Cloudy South.

---
---

[↩️ Back to **Leads and Opportunities**](../README.md) · [⬅️ Previous **1️⃣ Create and Convert Leads as Potential Customers**](../01-create-and-convert-leads-as-potential-customers/README.md) · [↪️ Next **3️⃣ Sell as a Team and Split the Credit**](../03-sell-as-a-team-and-split-the-credit/README.md)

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

### 1. Learning objectives

- Describe how to use opportunities.
- Create an opportunity.
- Add contact roles to an opportunity.

### 2. Opportunities as deals

- Opportunities represent potential sales.
- You can create opportunities for existing accounts or by converting a qualified lead.
- Opportunities help you track deals, understand who you are selling to, and focus your team's efforts.

### 3. Opportunity stages

- Deals usually progress from tentative to firm. As a deal progresses, you grow more confident of making the sale.
- An opportunity moves through a series of stages linked to the types of tasks being performed and the likelihood of completing the sale.
- Example stages: Prospecting (identify and qualify potential customers through market research, cold-calling and networking); Qualification/needs identification (understand requirements, challenges and goals through discovery conversations); Proposal/price quote (outline products or services, features, benefits, pricing and terms); Negotiation/review (back-and-forth on terms, conditions and pricing to reach a mutually beneficial agreement); Closed/won (the prospect agreed to terms, contracts and logistics are finalized, and Salesforce is updated); Closed/lost (the deal did not happen, for example because of budget, mismatched needs or competitors).
- Every company has a different sales process, so the stages in your company, or in your Trailhead playground, may differ from this example.

### 4. Manage opportunities with Pipeline Inspection

- Pipeline Inspection gives sales teams a consolidated view of pipeline metrics, opportunities, week-to-week changes, AI-driven insights, close date predictions and activity information. It replaces tracking deals in spreadsheets, sticky notes and notebooks, where information can be lost.
- Comprehensive visibility: shows the number, value and stages of opportunities so teams and managers can assess pipeline health and find areas needing attention.
- Metrics and analytics: detailed metrics help teams analyze the KPIs that move deals forward.
- Focus on high-value activities: helps teams concentrate on high-impact activities such as coaching or strategy.
- Holistic activity tracking: shows the sales activities tied to each opportunity, so teams can see engagement levels and potential roadblocks.
- Enhanced forecast accuracy: managers can spot pipeline changes and at-risk deals, coach in time, bridge forecasting gaps and forecast more accurately.
- Gain insights with Einstein: AI-driven insights show pipeline health. If your company has Einstein Opportunity Scoring, Pipeline Inspection offers a new way to visualize opportunity scores.

### 5. Scenario: creating an opportunity

- Scenario: Lars Johnson of Get Cloudy West wants 35 sneakers. The deal is early, so you need a proposal with the type, number and price of the sneakers.
- Steps: on the Opportunities tab, click New; if the org has more than one opportunity record type, choose the one that best fits.
- Name the opportunity (Get Cloudy West - 35 Custom Sneakers) and select the related account (Get Cloudy West).
- Select a future close date.
- Select the current stage (Needs Analysis in the scenario). Salesforce fills in a probability based on the stage, and you can change it if it isn't accurate.
- Click Save.

### 6. Contact roles on opportunities

- Contact roles show which contacts are involved in an opportunity, how they are related, and the role they play in moving the deal forward. They tell the team who to contact, when and why.
- Key fields: Contact (the contact's name), Primary (when selected, marks the person as the opportunity's primary contact) and Role (the contact's role on the record).
- Scenario: Aparna is CC'd on Lars's email and acts as an Influencer on the deal.
- Steps: in the Contact Roles related list on the opportunity, select Add Contact Roles; select the contact from the account's contacts; click Next; in the Add Contact Roles window select the role; click Save.

### 7. Challenge

- Create an opportunity named Get Cloudy South - 24 Holiday Sneakers on the account Get Cloudy South, with a close date, and Opportunity Stage Value Proposition.
- Add the contact Chantal Smith with the role Decision Maker.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Opportunity | A record that represents a potential sale (a deal). |
| Opportunity stage | A step in the sales process linked to the tasks being performed and the likelihood of completing the sale. |
| Probability | A value Salesforce fills in based on the selected stage. You can change it if it isn't accurate. |
| Close date | The date by which the opportunity is expected to close. It should be a future date when you create the opportunity. |
| Pipeline Inspection | A tool that gives a consolidated view of pipeline metrics, opportunities, changes, AI insights, close date predictions and activity information. |
| Einstein Opportunity Scoring | An AI feature whose scores Pipeline Inspection can visualize if your company has it. |
| Contact role | A link between a contact and an opportunity that shows the role the contact plays in the deal. |
| Primary (contact role) | A selection that identifies the person as the opportunity's primary contact. |
| Closed/won | The stage where the prospect agreed to terms and the lead becomes a customer. |
| Closed/lost | The stage where the deal did not materialize. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain that opportunities represent potential sales and can come from accounts or lead conversion.
- [ ] I can list the example stages in order and say what happens in each.
- [ ] I know that Salesforce sets a probability from the stage and that I can edit it.
- [ ] I can list the benefits of Pipeline Inspection, including Einstein insights.
- [ ] I can create an opportunity: name, account, future close date, stage, Save.
- [ ] I can describe the Contact, Primary and Role fields on a contact role.
- [ ] I can add a contact role from the Contact Roles related list.
- [ ] I know the challenge requirements: Get Cloudy South - 24 Holiday Sneakers, Value Proposition, Chantal Smith as Decision Maker.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What do opportunities represent in Salesforce?

- [x] **A. Potential sales** ✅
- [ ] B. Individual people at a company
- [ ] C. Customer support issues
- [ ] D. Marketing campaigns

**Answer:** A

> [!TIP]
>
> **Why:** Opportunities represent potential sales (deals). People are contacts or leads, and the other options are different record types.

### Question 2

Which are ways to create an opportunity?

- [x] **A. For an existing account** ✅
- [x] **B. By converting a qualified lead** ✅
- [ ] C. By deleting a contact role
- [ ] D. By closing a case

**Answer:** A, B

> [!TIP]
>
> **Why:** The unit says opportunities can be created for existing accounts or by converting a qualified lead. The other two options aren't ways to create one.

### Question 3

After you select a stage on a new opportunity, what does Salesforce do with the probability?

- [ ] A. Leaves it blank
- [x] **B. Adds a probability based on the stage, which you can change if it isn't accurate** ✅
- [ ] C. Locks it so it can't be edited
- [ ] D. Sets it to 100%

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce fills in a probability based on the stage, and you can change it.

### Question 4

What kind of date should you select as the close date when creating the opportunity in the scenario?

- [ ] A. A past date
- [ ] B. Today's date only
- [x] **C. A future date** ✅
- [ ] D. No date

**Answer:** C

> [!TIP]
>
> **Why:** The steps say to select a future date for the close date.

### Question 5

Which stage is where you outline the products, pricing and terms to the prospect?

- [ ] A. Prospecting
- [x] **B. Proposal/price quote** ✅
- [ ] C. Closed/lost
- [ ] D. Qualification/needs identification

**Answer:** B

> [!TIP]
>
> **Why:** Proposal/price quote is where you outline products or services, features, benefits, pricing and terms.

### Question 6

Which are benefits of Pipeline Inspection?

- [x] **A. A consolidated view of the pipeline** ✅
- [x] **B. Better forecast accuracy through spotting at-risk deals** ✅
- [x] **C. Holistic activity tracking per opportunity** ✅
- [ ] D. Automatic conversion of every lead to an account

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Pipeline Inspection offers comprehensive visibility, enhanced forecast accuracy and activity tracking. It doesn't automatically convert leads.

### Question 7

What does the Primary field on an opportunity contact role do?

- [x] **A. Marks the contact as the opportunity's primary contact** ✅
- [ ] B. Sets the opportunity stage
- [ ] C. Gives the contact edit access
- [ ] D. Deletes other contact roles

**Answer:** A

> [!TIP]
>
> **Why:** When Primary is selected, it identifies the person as the opportunity's primary contact.

### Question 8

Where do you add a contact role to an opportunity?

- [x] **A. In the Contact Roles related list, by selecting Add Contact Roles** ✅
- [ ] B. On the Leads tab
- [ ] C. In the Setup menu under Stages
- [ ] D. In the Reports tab

**Answer:** A

> [!TIP]
>
> **Why:** From the Contact Roles related list on the opportunity, select Add Contact Roles, choose the contact, click Next, select a role and Save.

### Question 9

In the scenario, what role does Aparna have on Lars's deal?

- [ ] A. Decision Maker
- [x] **B. Influencer** ✅
- [ ] C. Executive Sponsor
- [ ] D. Primary contact only

**Answer:** B

> [!TIP]
>
> **Why:** Aparna is CC'd to give a second opinion, so she is an Influencer.

### Question 10

Why might the stages in your Trailhead playground differ from those described?

- [x] **A. Every company has a different sales process** ✅
- [ ] B. Stages are random
- [ ] C. Trailhead doesn't support stages
- [ ] D. Stages can't be changed

**Answer:** A

> [!TIP]
>
> **Why:** Each company has its own sales process, so its stages may differ. The listed stages are only one example.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A, B |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | A, B, C |
| 7 | A |
| 8 | A |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Work Your Opportunities](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/work-your-opportunities)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Leads and Opportunities**](../README.md) · [⬅️ Previous **1️⃣ Create and Convert Leads as Potential Customers**](../01-create-and-convert-leads-as-potential-customers/README.md) · [↪️ Next **3️⃣ Sell as a Team and Split the Credit**](../03-sell-as-a-team-and-split-the-credit/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
