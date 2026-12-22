# Build an Approval Process

> [!NOTE]
>
> Section 2 of 2 · Module [Approve Records with Approval Processes](https://trailhead.salesforce.com/content/learn/modules/business_process_automation) · original page: [Build an Approval Process](https://trailhead.salesforce.com/content/learn/modules/business_process_automation/build-an-approval-process)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to build a classic approval process on the Opportunity object. You create a Classic Email Template to notify approvers, add custom fields (`Discount Percent` and `Discount Percent Status`) to track the discount and approval state, and build an approval process with the Jump Start Wizard. The process starts when an opportunity's discount is greater than 40%. You then make sure records actually get submitted, either by adding the Submit for Approval button to the page layout or by using a record-triggered flow with the Submit for Approval action. The hands-on challenge has you build a similar approval process for Accounts.

---
---

[↩️ Back to **Approve Records with Approval Processes**](../README.md) · [⬅️ Previous **1️⃣ Customize How Records Get Approved**](../01-customize-how-records-get-approved/README.md)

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

- Set up an approval process that emails the initial approvers.
- Set up an approval process that lets users approve or reject opportunity records.
- The unit takes about 25 minutes and ends with a hands-on challenge worth 500 points.

### 2. Create an Email Template

- In Setup, search Templates in Quick Find and select Classic Email Templates, then click New Template.
- Choose Text as the template type.
- Settings used: Folder `Unfiled Public Classic Email Templates`, Available for Use selected, Name `Approve Opportunity Discount`, Encoding `General US & Western Europe`, Subject `Please approve this discounted opportunity`.
- Body: `{!User.Manager}, the {!Opportunity.Name} has been discounted. Please approve this discount. Thank you.`
- Including the merge field `{!Opportunity.Name}` gives the approver a link to the opportunity record, so they can review it before responding.
- The template notifies the record owner's manager that an opportunity was discounted more than 40%.

### 3. Add Custom Fields

- In Setup, open Object Manager, click Opportunity, then Fields & Relationships, then New.
- Create a Percent field with the label `Discount Percent`. Leave Length and Decimal Places at their defaults and mark the field Required.
- Click Save & New, then create a Picklist field with the label `Discount Percent Status`. Enter the values Approved and Not Approved, each on its own line.
- These fields track the discount percentage and the approval status of each opportunity.

### 4. Create an Approval Process

- In Setup, search Approval in Quick Find and select Approval Processes. Under Manage Approval Processes For, select Opportunity.
- Click Create New Approval Process, then Use Jump Start Wizard. The wizard creates a simple approval process by making some decisions for you.
- Name it `Approve Opportunity Discount` and use the email template `Approve Opportunity Discount` as the Approval Assignment Email Template.
- Entry criteria: field `Opportunity: Discount Percent`, operator greater than, value 40.
- Select Approver: Let the submitter choose the approver manually. Save, then click View Approval Process Detail Page.
- Add field update actions. The action named `Approved` sets `Discount Percent Status` to the specific value Approved. The action named `Not Approved` sets it to Not Approved.
- Activate the approval process so that it starts evaluating discounted opportunities.

### 5. Make Sure That Records Are Submitted

- To let users start the process, go to Object Manager, then Opportunity, then Page Layouts, then Opportunity Layout. In the layout editor, select Buttons in the header bar and drag Submit for Approval to the Standard Buttons section. Click Save.
- If your org uses Lightning Record Pages upgraded to Dynamic Actions, add the Submit for Approval action to the Lightning record page's highlights panel instead.
- Users may forget to click the button. To avoid this, build a record-triggered flow. Flow Builder's Action element includes Submit for Approval.
- Example flow: triggered when an opportunity is edited, checks whether `Discount Percent` is greater than 40%, and if so runs the Submit for Approval action.

### 6. Tell Me More

- Add the Items to Approve component to users' Home page so they can see open approval requests.
- Users can also respond to approval requests directly from email or Chatter. See Prepare Your Org for Classic Approval Processes.

### 7. Hands-on challenge (Account approval process)

- Manage Approval Processes For: Account. Name `Approve New Account`, unique name `Approve_New_Account`. Choose any email template.
- Entry criteria: Account Type equals Prospect AND Account Employees is greater than 500.
- Select Automatically assign to approver(s), and assign the approver to yourself (User).
- Final approval action: field update named `Account Type To Customer` (unique name `Account_Type_To_Customer`) sets Type to Customer.
- Final rejection actions: field update `Account Type To Prospect` (unique name `Account_Type_To_Prospect`) sets Type to Prospect.
- Initial submission actions: field update `Account Type To Pending` (unique name `Account_Type_To_Pending`) sets Type to Pending. The `Record Lock` action unlocks the record for editing.
- Activate the approval process.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Approval process | An automated process that routes records to approvers for approval or rejection, with actions run at each step. |
| Jump Start Wizard | A wizard for creating a simple approval process that makes some decisions for you. The Standard Wizard gives more control. |
| Classic Email Template | A template (here Text type) used for the approval assignment email sent to approvers. |
| Merge field | A placeholder such as `{!Opportunity.Name}` that is replaced with record data. In this unit it also provides a link to the record. |
| Field update | An approval action that changes a field value, such as setting `Discount Percent Status` to Approved. |
| Submit for Approval button/action | The page layout button, or Lightning page action, that users click to start an approval process on a record. |
| Record-triggered flow | A flow that runs when a record is created or edited. It can use the Submit for Approval action to submit records automatically. |
| Items to Approve | A Home page component that shows a user's open approval requests. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create a Text Classic Email Template with a merge field for the record name.
- [ ] I can add a Percent field and a Picklist field to Opportunity.
- [ ] I can create an approval process with the Jump Start Wizard and set entry criteria (Discount Percent greater than 40).
- [ ] I know how to let the submitter choose the approver manually, and how to automatically assign an approver.
- [ ] I can add field update actions for approval and rejection.
- [ ] I remember to activate the approval process.
- [ ] I can add the Submit for Approval button to a page layout, or the action to a Lightning page highlights panel.
- [ ] I can explain how a record-triggered flow can submit records automatically.
- [ ] I know the Account challenge criteria, the field updates, and the unique names.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why include the merge field `{!Opportunity.Name}` in the approval email template?

- [x] **A. It provides a link to the opportunity so the approver can review it before responding** ✅
- [ ] B. It automatically approves the opportunity
- [ ] C. It assigns the approver
- [ ] D. It locks the record

**Answer:** A

> [!TIP]
>
> **Why:** The unit says the merge field gives the approver a link to the opportunity record, so they can review it before responding. It does not approve, assign or lock anything.

### Question 2

Which data types are used for the two custom Opportunity fields in this unit?

- [x] **A. Percent for Discount Percent and Picklist for Discount Percent Status** ✅
- [ ] B. Number for both
- [ ] C. Text for Discount Percent and Checkbox for status
- [ ] D. Currency and Picklist

**Answer:** A

> [!TIP]
>
> **Why:** Discount Percent is a Percent field. Discount Percent Status is a Picklist with the values Approved and Not Approved.

### Question 3

What entry criteria does the opportunity approval process use?

- [x] **A. Discount Percent greater than 40** ✅
- [ ] B. Discount Percent less than 40
- [ ] C. Amount greater than 40
- [ ] D. Stage equals Closed Won

**Answer:** A

> [!TIP]
>
> **Why:** The wizard criteria are field `Opportunity: Discount Percent`, operator greater than, value 40.

### Question 4

How is the approver chosen in the opportunity approval process?

- [x] **A. The submitter chooses the approver manually** ✅
- [ ] B. It is automatically assigned to a queue
- [ ] C. It is assigned to the Account owner
- [ ] D. It is assigned to the System Administrator

**Answer:** A

> [!TIP]
>
> **Why:** The wizard option 'Let the submitter choose the approver manually' is selected.

### Question 5

Which approach lets users manually start the approval process in a classic page layout?

- [x] **A. Drag the Submit for Approval button into Standard Buttons on the Opportunity Layout** ✅
- [ ] B. Add a validation rule
- [ ] C. Create a new profile
- [ ] D. Add the Items to Approve component

**Answer:** A

> [!TIP]
>
> **Why:** Under Buttons in the layout editor, the Submit for Approval button is dragged to the Standard Buttons section. Items to Approve only shows pending requests.

### Question 6

Your org uses Lightning Record Pages with Dynamic Actions. What should you do instead of editing the page layout button?

- [x] **A. Add the Submit for Approval action to the Lightning record page's highlights panel** ✅
- [ ] B. Nothing, it appears automatically
- [ ] C. Create a Visualforce page
- [ ] D. Use a Classic Email Template

**Answer:** A

> [!TIP]
>
> **Why:** With Dynamic Actions, the Submit for Approval action must be added to the highlights panel of the Lightning record page.

### Question 7

How can you ensure users don't forget to submit opportunities for approval?

- [x] **A. Build a record-triggered flow that uses the Submit for Approval action** ✅
- [ ] B. Add the Items to Approve component
- [ ] C. Make the picklist required
- [ ] D. Send a Chatter post

**Answer:** A

> [!TIP]
>
> **Why:** The Flow Builder Action element includes Submit for Approval. A record-triggered flow can check Discount Percent greater than 40% and submit the record automatically.

### Question 8

In the hands-on challenge, what are the entry criteria for the Approve New Account process? Select all that apply.

- [x] **A. Account: Type equals Prospect** ✅
- [x] **B. Account: Employees is greater than 500** ✅
- [ ] C. Account: Industry equals Banking
- [ ] D. Account: Type equals Customer

**Answer:** A, B

> [!TIP]
>
> **Why:** The challenge requires Type equals Prospect and Employees greater than 500.

### Question 9

Which field update is used in the challenge for the Account Type To Pending action?

- [x] **A. Update Type to Pending** ✅
- [ ] B. Update Type to Customer
- [ ] C. Update Type to Prospect
- [ ] D. Unlock the record

**Answer:** A

> [!TIP]
>
> **Why:** Account Type To Pending updates the Type field to Pending. Customer and Prospect belong to the other two field updates, and unlocking is the Record Lock action.

### Question 10

Which Home page component helps users see their open approval requests?

- [x] **A. Items to Approve** ✅
- [ ] B. Recent Records
- [ ] C. Assistant
- [ ] D. Key Deals

**Answer:** A

> [!TIP]
>
> **Why:** The 'Tell Me More' section recommends adding Items to Approve to the Home page.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A, B |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Build an Approval Process](https://trailhead.salesforce.com/content/learn/modules/business_process_automation/build-an-approval-process)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Approve Records with Approval Processes**](../README.md) · [⬅️ Previous **1️⃣ Customize How Records Get Approved**](../01-customize-how-records-get-approved/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
