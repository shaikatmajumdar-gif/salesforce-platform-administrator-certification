# Identify Campaign Members

> [!NOTE]
>
> Section 3 of 4 · Module [Campaign Basics](https://trailhead.salesforce.com/content/learn/modules/campaign_basics) · original page: [Identify Campaign Members](https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_3)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to add prospects to Salesforce campaigns and how to track their responses. It covers who can be a campaign member (leads, contacts, accounts, and person accounts) and the many ways to add them. It also covers how campaign member statuses show how members respond, and why you should use one consistent set of statuses for each type of campaign. The example is Margaret, a marketer who wants her campaigns to be more effective and better organized.

---
---

[↩️ Back to **Campaign Basics**](../README.md) · [⬅️ Previous **2️⃣ Organize Campaigns**](../02-organize-campaigns/README.md) · [↪️ Next **4️⃣ Report on Your Campaigns**](../04-report-on-your-campaigns/README.md)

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

### 1. Who can be a campaign member

- Leads, contacts, accounts, and person accounts can all be added to a campaign as members.
- Adding members lets you keep track of the prospects you target with each campaign.

### 2. Ways to add campaign members

- Add a lead, contact, account, or person account individually from their record detail page.
- Click Manage Campaign Members in the dropdown menu on the Campaign Members related list to add one or more members.
- Click Add Leads on a campaign's Campaign Member related list to add one or more leads.
- Click Add Contacts in the Campaign Members related list on a campaign and search for the account name to add contacts from an account.
- Add members from the Contacts related list on an account detail page.
- Add members from a lead, contact, or person account list view.
- Add members from lead or contact report results.
- Use the Data Import Wizard to import new records, or to add existing leads, contacts, accounts, and person accounts, to a campaign.

### 3. Campaign member statuses

- Member statuses show how each member is progressing through the campaign and how they responded.
- Create an appropriate set of statuses for each type of campaign. Email campaigns might use Sent, Responded, Purchased, and Did Not Purchase. Product demos might use Invited, Accepted, Declined, and Attended.
- Best practice: limit yourself and your org to one set of member statuses for each type of campaign you run.
- Consistent statuses make response-rate reporting easy. If different email campaigns use different statuses for 'sent', you can't easily build one report of all emails sent.
- Decide on the set of statuses for each kind of campaign, then add those values when you create each campaign.

### 4. Tracking responses and adding statuses

- To have Salesforce automatically count the members who responded, select the Responded checkbox next to each status that counts as a response. You can select as many statuses as needed.
- If you don't see the Campaign Member Statuses related list, ask your admin to add it to campaign detail pages.
- To add a status: open the campaign record's Related tab, click New in the Campaign Member Statuses related list, enter a name, select Responded if the status means the prospect replied, and click Save.

### 5. Bigger picture

- Parent campaigns can hold high-level strategic initiatives, with child campaigns for each individual marketing effort.
- Different record types and campaign member statuses can be used for email, demo, and customer feedback campaigns.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Campaign member | A lead, contact, account, or person account that has been added to a campaign. |
| Campaign member status | A value that shows how a campaign member is progressing or responding, such as Sent, Responded, or Attended. |
| Responded checkbox | An option on a campaign member status that makes Salesforce count members with that status as having responded to the campaign. |
| Campaign Member Statuses related list | The related list on a campaign's Related tab where you create and manage statuses. An admin may need to add it to the page layout. |
| Manage Campaign Members | A dropdown option on the Campaign Members related list for adding one or more members. |
| Data Import Wizard | A tool for importing, or adding existing, leads, contacts, accounts, and person accounts to a campaign. |
| Parent campaign | A campaign for a high-level strategic initiative. It can have child campaigns for individual marketing efforts. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the four record types that can be campaign members.
- [ ] I can list several ways to add members to a campaign.
- [ ] I can explain why one set of statuses per campaign type matters.
- [ ] I can say what the Responded checkbox does and that several statuses can use it.
- [ ] I can add a campaign member status from the Related tab.
- [ ] I know to ask an admin if the Campaign Member Statuses related list is missing.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Who can be added to campaigns as members?

- [ ] A. Salesforce users
- [ ] B. Person accounts only
- [x] **C. Leads, contacts, accounts, and person accounts** ✅
- [ ] D. Portal users

**Answer:** C

> [!TIP]
>
> **Why:** Leads, contacts, accounts, and person accounts can all be campaign members. Salesforce users and portal users are not listed, and person accounts are only one of the four types.

### Question 2

What is the best practice for defining your campaign member statuses?

- [ ] A. Use only the statuses you know you will need.
- [ ] B. Always add campaign member statuses before starting the campaign.
- [x] **C. Use the same set of values for all campaigns of the same type.** ✅
- [ ] D. Never add statuses to parent campaigns.

**Answer:** C

> [!TIP]
>
> **Why:** Using one consistent set of statuses for each campaign type makes reporting easy, for example one report of all emails sent. The other options are not the stated best practice.

### Question 3

How many campaign member statuses can count as a member response?

- [x] **A. As many as you need** ✅
- [ ] B. 1
- [ ] C. 2
- [ ] D. 5

**Answer:** A

> [!TIP]
>
> **Why:** You can select the Responded checkbox next to as many statuses as needed.

### Question 4

Where do you click to add one or more leads from within a campaign?

- [x] **A. Add Leads on the Campaign Member related list** ✅
- [ ] B. Import Leads on the Account page
- [ ] C. New on the Campaign Member Statuses related list
- [ ] D. Clone on the campaign

**Answer:** A

> [!TIP]
>
> **Why:** Add Leads on a campaign's Campaign Member related list adds leads. New on the Campaign Member Statuses related list creates statuses, not members.

### Question 5

Which of the following are valid ways to add campaign members? (Select all that apply.)

- [x] **A. From a lead, contact, or person account list view** ✅
- [x] **B. From lead or contact report results** ✅
- [x] **C. With the Data Import Wizard** ✅
- [x] **D. From the Contacts related list on an account detail page** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four methods are listed in the unit.

### Question 6

What does selecting the Responded checkbox on a campaign member status do?

- [ ] A. Sends an email to the member
- [x] **B. Makes Salesforce automatically count members with that status as responses** ✅
- [ ] C. Deletes the status after use
- [ ] D. Converts the lead to a contact

**Answer:** B

> [!TIP]
>
> **Why:** The Responded checkbox marks which statuses count as responses, so Salesforce can automatically track the number of members who responded.

### Question 7

You can't see the Campaign Member Statuses related list on a campaign. What should you do?

- [ ] A. Recreate the campaign
- [x] **B. Ask your admin to add it to campaign detail pages** ✅
- [ ] C. Use the Data Import Wizard
- [ ] D. Add the statuses to the parent campaign

**Answer:** B

> [!TIP]
>
> **Why:** The related list must be added to the campaign detail page layout, which is an admin task.

### Question 8

Why is it a problem if different email campaigns use different statuses to mean 'email sent'?

- [ ] A. Salesforce blocks the campaigns
- [ ] B. Members can't be added
- [x] **C. It's hard to build a single report of how many emails were sent across all campaigns** ✅
- [ ] D. Parent campaigns stop working

**Answer:** C

> [!TIP]
>
> **Why:** Inconsistent statuses make cross-campaign reporting on response rates and sends difficult.

### Question 9

How do you add a new campaign member status to a campaign?

- [x] **A. From the campaign's Related tab, click New in the Campaign Member Statuses related list, name the status, optionally select Responded, and save** ✅
- [ ] B. Edit the lead record and add a status
- [ ] C. Use the Data Import Wizard only
- [ ] D. Edit the parent campaign's name

**Answer:** A

> [!TIP]
>
> **Why:** Statuses are created in the Campaign Member Statuses related list on the campaign's Related tab.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | C |
| 3 | A |
| 4 | A |
| 5 | A, B, C, D |
| 6 | B |
| 7 | B |
| 8 | C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Identify Campaign Members](https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_3)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Campaign Basics**](../README.md) · [⬅️ Previous **2️⃣ Organize Campaigns**](../02-organize-campaigns/README.md) · [↪️ Next **4️⃣ Report on Your Campaigns**](../04-report-on-your-campaigns/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
