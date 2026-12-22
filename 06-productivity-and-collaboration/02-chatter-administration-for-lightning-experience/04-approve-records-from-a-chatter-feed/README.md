# Approve Records from a Chatter Feed

> [!NOTE]
>
> Section 4 of 5 · Module [Chatter Administration for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter) · original page: [Approve Records from a Chatter Feed](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_approvals)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to let approvers handle approval requests as Chatter posts. Approvals in Chatter depend on both Chatter and Approvals, so setup has several steps. First, enable approval posts in Chatter Settings. Second, create a post template that standardizes the record data shown in each post. Third, create and activate an approval process, here with the Jump Start Wizard. Fourth, enable feed tracking on each object that has an approval process. The unit's example uses the Account object, and the hands-on challenge asks you to build an Opportunity post template.

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [⬅️ Previous **3️⃣ Enable Feed Tracking**](../03-enable-feed-tracking/README.md) · [↪️ Next **5️⃣ Develop a Rollout Strategy**](../05-develop-a-rollout-strategy/README.md)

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

### 1. Introduction to Approvals in Chatter

- An approval process maps the route a record takes through the people who must approve it. It can send the approval request as a Chatter post.
- A post template makes sure the same type of data appears in every approval request post.
- Approvals in Chatter rely on both Chatter and Approvals, so enabling the feature alone is not enough.
- Recommended steps: (1) enable approval requests in Chatter, (2) create an approval post template, (3) create an approval process, (4) enable feed tracking for any object the approval process is based on, (5) repeat steps 2-4 for each object you want to send through approval.
- Example: if creating an account should start an approval process, enable feed tracking on the Account object.
- Users can opt out of receiving approval requests as posts through their personal Chatter settings. They still get email notifications. Users who don't opt out get both a Chatter post and an email.

### 2. Where approval request posts appear

- In the assigned approver's Chatter feed.
- On the submitter's profile. They appear in the submitter's own feed only if the submitter follows the approval record.
- In the Chatter feed of the approval record.
- In the Chatter feed of anyone following the approval record.

### 3. Enable approval requests in Chatter

- From Setup, enter `Chatter Settings` in Quick Find and click Chatter Settings.
- Click Edit. In the Approval Posts section, select Allow Approvals, then click Save.
- Users who opt out don't see approval posts in their own feed. Anyone with access to the record can still see approval posts in the record feed.
- If you don't see the Approval Posts section, your license may not support it. Talk with your Salesforce representative.

### 4. Create a post template

- Creating a Chatter post template requires the Customize Application permission.
- From Setup, enter `Post Templates` in Quick Find, click Post Templates, then click New Template.
- Choose the object (Account in the example) and click Next. Enter a name (`Account Approval Post Template`) and a description.
- Select Default to make this the default template for all approval request posts for that object.
- Under Post Template Fields, move the fields you want in the post to the Selected Fields column. The example uses Account Number, Account Owner, Description and Account Name.
- Tip: put text-heavy fields such as Comments or Description at the bottom.
- Click Save. You associate the template with the approval process when you define it.

### 5. Create an approval process with the Jump Start Wizard

- Scenario: someone must approve all new accounts and changes to existing accounts that they don't own.
- From Setup, enter `Approval Processes` in Quick Find. For Manage Approval Processes For, select Account. Click Create New Approval Process and choose Use Jump Start Wizard.
- Approval Process Information: Name is `Account Approval Process`. Click the Unique Name field to generate a unique API name. Leave Approval Assignment Email Template blank to use the default email template.
- For Approval Post Template, use the search icon to select `Account Approval Post Template`.
- Select the option to add the Submit for Approval button and Approval History related list to all Account page layouts. This lets users submit requests and track them.
- Specify Entry Criteria: Field Account: Account Owner, Operator not equal to, Value Integration User.
- Select Approver: choose Automatically assign to approver(s), then User, then Integration User.
- When multiple approvers are selected, choose Approve or reject based on the FIRST response, or Require UNANIMOUS approval from all selected approvers.
- Click Save and OK, then View Approval Process Detail Page. Click Activate and OK. The process does nothing until it is activated.
- Result: when someone other than Integration User creates an account or changes its owner and submits it for approval, Integration User gets an approval request post in their feed and an email.

### 6. Challenge

- Create a post template with Name `Opportunity Approvals`, Unique Name `Opportunity_Approvals`, and Description `Post template for opportunity approvals`.
- Select Default.
- Post Template Fields: Opportunity Name, Opportunity Owner, Probability %.

### 7. Resources

- Salesforce Help articles: Set Up a Classic Approval Process, Classic Approval Processes, Sample Classic Approval Processes, and Classic Approval Process Terminology.
- Trailhead: Lightning Flow.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Approval process | The route a record takes through the people aligned to approve it. It can send approval requests as Chatter posts. |
| Approval post template | A Chatter post template that defines which record fields appear in approval request posts, so every request has the same type of data. |
| Allow Approvals | The setting in the Approval Posts section of Chatter Settings that enables approval requests as Chatter posts. |
| Jump Start Wizard | The simplified wizard for creating an approval process quickly, as opposed to the standard setup wizard. |
| Feed tracking | A setting enabled per object so record changes appear in Chatter feeds. It's needed for any object an approval process is based on. |
| Entry criteria | The conditions a record must meet to enter an approval process, for example Account Owner not equal to Integration User. |
| Unique Name | The unique API name for an approval process or template. It's generated by clicking the Unique Name field. |
| Customize Application permission | The permission required to create a Chatter post template. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can list the five recommended steps for setting up Approvals in Chatter.
- [ ] I can enable Allow Approvals in Chatter Settings.
- [ ] I know that creating a post template requires the Customize Application permission.
- [ ] I can create a post template: select the object, name it, select Default, choose fields, and put text-heavy fields at the bottom.
- [ ] I can create an approval process with the Jump Start Wizard, including the entry criteria and approver assignment.
- [ ] I know the difference between FIRST response and UNANIMOUS approval.
- [ ] I remember to activate the approval process and enable feed tracking on the object.
- [ ] I know where approval posts appear and what happens when a user opts out.
- [ ] I know the settings for the Opportunity Approvals challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Setup page contains the Allow Approvals setting for approval posts in Chatter?

- [x] **A. Chatter Settings** ✅
- [ ] B. Post Templates
- [ ] C. Approval Processes
- [ ] D. Feed Tracking

**Answer:** A

> [!TIP]
>
> **Why:** Allow Approvals is in the Approval Posts section of Chatter Settings. The other pages cover templates, approval processes and tracked objects.

### Question 2

Which permission is required to create a Chatter post template?

- [ ] A. Modify All Data
- [x] **B. Customize Application** ✅
- [ ] C. Manage Users
- [ ] D. Approve Records

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that creating a Chatter post template requires the Customize Application permission.

### Question 3

A user opts out of receiving approval requests as Chatter posts. What happens?

- [ ] A. They get no notification at all
- [x] **B. They still get an email notification** ✅
- [ ] C. They get the post but no email
- [ ] D. The approval process is deactivated

**Answer:** B

> [!TIP]
>
> **Why:** Opting out only removes the post from their personal feed. Email notifications continue. Users who don't opt out get both a post and an email.

### Question 4

Where do approval request posts appear? Select all that apply.

- [x] **A. The assigned approver's Chatter feed** ✅
- [x] **B. The Chatter feed of the approval record** ✅
- [x] **C. The feed of anyone following the approval record** ✅
- [ ] D. Every user's feed in the org

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Posts appear in the approver's feed, the record's feed, and the feed of followers of the record. They also appear on the submitter's profile. They don't go to every user.

### Question 5

You want account creation to start an approval process that posts to Chatter. Besides enabling approvals and creating the template and process, what else should you do?

- [x] **A. Enable feed tracking for the Account object** ✅
- [ ] B. Enable feed tracking for the User object
- [ ] C. Create a validation rule
- [ ] D. Add a Flow

**Answer:** A

> [!TIP]
>
> **Why:** Feed tracking should be enabled for any object the approval process is based on, here Account.

### Question 6

When you create an approval process with the Jump Start Wizard, how do you make the Chatter post use your template?

- [x] **A. Select it in the Approval Post Template field in Approval Process Information** ✅
- [ ] B. Name the template the same as the process
- [ ] C. Select it in Chatter Settings
- [ ] D. Templates attach automatically

**Answer:** A

> [!TIP]
>
> **Why:** You associate the template with the process through the Approval Post Template lookup in the Approval Process Information section.

### Question 7

The approval process is saved but nothing happens when users submit accounts. What step was most likely missed?

- [x] **A. Clicking Activate on the approval process detail page** ✅
- [ ] B. Selecting Default on the template
- [ ] C. Enabling Allow Approvals twice
- [ ] D. Leaving the email template blank

**Answer:** A

> [!TIP]
>
> **Why:** After saving, you must click Activate on the detail page. Leaving the email template blank just uses the default template, and Default on the template isn't what stops the process from running.

### Question 8

Which option should you choose to require every selected approver to approve?

- [ ] A. Approve or reject based on the FIRST response
- [x] **B. Require UNANIMOUS approval from all selected approvers** ✅
- [ ] C. Automatically assign to approver(s)
- [ ] D. Add the Submit for Approval button

**Answer:** B

> [!TIP]
>
> **Why:** The unanimous option requires all selected approvers to approve. The FIRST response option lets one approver's decision decide.

### Question 9

Which fields does the unit's challenge ask for in the Opportunity Approvals post template?

- [x] **A. Opportunity Name, Opportunity Owner, Probability %** ✅
- [ ] B. Account Number, Account Owner, Description
- [ ] C. Opportunity Name, Amount, Close Date
- [ ] D. Opportunity Owner, Stage, Description

**Answer:** A

> [!TIP]
>
> **Why:** The challenge specifies Opportunity Name, Opportunity Owner and Probability %, with Default selected and unique name `Opportunity_Approvals`.

### Question 10

Where should text-heavy fields such as Description be placed in a post template?

- [ ] A. At the top
- [x] **B. At the bottom** ✅
- [ ] C. They can't be included
- [ ] D. In a separate template

**Answer:** B

> [!TIP]
>
> **Why:** The tip says to put text-heavy fields like Comments or Description at the bottom of the selected fields.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Approve Records from a Chatter Feed](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_approvals)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [⬅️ Previous **3️⃣ Enable Feed Tracking**](../03-enable-feed-tracking/README.md) · [↪️ Next **5️⃣ Develop a Rollout Strategy**](../05-develop-a-rollout-strategy/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
