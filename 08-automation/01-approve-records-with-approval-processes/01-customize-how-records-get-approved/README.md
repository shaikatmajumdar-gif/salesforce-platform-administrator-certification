# Customize How Records Get Approved

> [!NOTE]
>
> Section 1 of 2 · Module [Approve Records with Approval Processes](https://trailhead.salesforce.com/content/learn/modules/business_process_automation) · original page: [Customize How Records Get Approved](https://trailhead.salesforce.com/content/learn/modules/business_process_automation/approvals)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces approval processes in Salesforce. An approval process automates how records are approved in your org. You define the steps a record must go through, who approves at each step, and the actions that run based on what happens. The unit walks through an example (a request for a new position) and then shows how to plan an approval process for opportunities discounted more than 40%. The main lesson is to plan the business process before you automate it.

---
---

[↩️ Back to **Approve Records with Approval Processes**](../README.md) · [↪️ Next **2️⃣ Build an Approval Process**](../02-build-an-approval-process/README.md)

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

### 1. What an approval process is

- An approval process automates how Salesforce records are approved in your org.
- You specify the steps needed for a record to be approved and who approves at each step. Example: when an employee creates a time-off request, Salesforce automatically sends an approval request to the employee's manager.
- You also specify the actions to take based on what happens during the process. Example: if a time-off request is approved, update fields on the employee's record. If it is rejected, send a notification to the employee.

### 2. Key components and how a record moves through them

- Initial submission actions occur when a user first requests approval. The default initial submission action locks the record, so other users (except approvers and admins) can't change it while it is pending approval.
- Other possible submission actions: send an email alert, update a field on a record, create a task, send an outbound message, and run a flow.
- Approval steps assign approval requests to users and define the chain of approval. In the new-position example, step 1 goes to the submitter's direct manager.
- If the direct manager rejects, the final rejection actions run and set the position's approval status to Rejected.
- If the direct manager approves, the record moves to the next step, approval from the CEO. A CEO rejection triggers the same final rejection actions.
- If the CEO approves, the final approval actions run. They set the approval status to Approved, unlock the record for future updates, and notify the employee who requested the position.
- Final approval actions occur only when a record is approved and there are no further approval steps.

### 3. Preplanning the discount approval scenario

- Scenario: a manager must approve opportunities discounted more than 40%, and the opportunity should show its approval status as Approved or Not Approved.
- Plan the business process before you automate it. Doing so makes it much easier to configure in an automation tool.
- To track each opportunity's discount percent, you need a custom field on Opportunity.
- To track each opportunity's approval status, you need a custom field on Opportunity.
- To request manager approval when the discount is more than 40%, you need an approval process on Opportunity.
- To notify managers when a discount needs approval, you need an email template.
- To update the opportunity's approval status when managers respond, you need approval actions (Field Update).
- The scenario is simplified for the challenge. In the real world, you can use the standard discount field on an opportunity product and a roll-up summary field to add that value to the opportunity record.

### 4. Resources

- Salesforce Help: Prepare to Create a Classic Approval Process.
- Salesforce Help: Limits and Considerations for Classic Approval Processes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Approval process | An automation that defines the steps needed for a record to be approved, who approves at each step, and the actions to take based on the outcome. |
| Initial submission actions | Actions that occur when a user first submits a record for approval. The default action locks the record. Others include email alerts, field updates, tasks, outbound messages, and flows. |
| Approval step | A step that assigns approval requests to users and defines the chain of approval. |
| Final approval actions | Actions that run when a record is approved and no further steps remain, such as setting status to Approved, unlocking the record, and notifying the requester. |
| Final rejection actions | Actions that run when an approver rejects the record, such as setting the approval status to Rejected. |
| Record lock | The default submission action. It prevents users other than approvers and admins from changing a record while it is pending approval. |
| Field Update | An approval action used to update a field, such as the opportunity's approval status, when managers respond. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define an approval process.
- [ ] I can name its parts: steps, approvers, and actions.
- [ ] I can explain what the default initial submission action does.
- [ ] I can list other submission actions.
- [ ] I can describe what happens on rejection and on final approval.
- [ ] I know final approval actions run only when there are no further steps.
- [ ] I can list what is needed to plan the 40% discount approval scenario.
- [ ] I know to plan the process before building it.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

In an approval process, the parts you define are:

- [x] **A. Steps, approvers, and actions** ✅
- [ ] B. Requests, approvers, and approvees
- [ ] C. Submission actions and CEO approvals
- [ ] D. Submissions, authorizations, and Lightning actions

**Answer:** A

> [!TIP]
>
> **Why:** You specify the steps needed for approval, who approves at each step, and the actions taken based on what happens. The other options use terms that aren't the defined components. CEO approval is only one example step.

### Question 2

True or false: there’s no reason to plan an approval process before you start creating it.

- [ ] A. True
- [x] **B. False** ✅

**Answer:** B

> [!TIP]
>
> **Why:** False. Planning the business process first makes it much easier to configure with an automation tool.

### Question 3

What does the default initial submission action do?

- [ ] A. Sends an email to the CEO
- [x] **B. Locks the record so others (except approvers and admins) can't change it** ✅
- [ ] C. Sets the status to Approved
- [ ] D. Deletes the record

**Answer:** B

> [!TIP]
>
> **Why:** The default submission action locks the record while it is pending approval. Approvers and admins can still change it.

### Question 4

Which are possible initial submission actions? Select all that apply.

- [x] **A. Send an email alert** ✅
- [x] **B. Update a field on a record** ✅
- [x] **C. Create a task** ✅
- [x] **D. Run a flow** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists email alerts, field updates, tasks, outbound messages, and running a flow as possible submission actions.

### Question 5

When do final approval actions occur?

- [ ] A. As soon as the first approver approves
- [x] **B. Only when the record is approved and there are no further approval steps** ✅
- [ ] C. When the record is submitted
- [ ] D. Only when a record is rejected

**Answer:** B

> [!TIP]
>
> **Why:** Final approval actions run only after approval with no remaining steps. Earlier approvals just move the record to the next step.

### Question 6

In the new-position example, what happens if the CEO rejects the request?

- [ ] A. The request goes back to the direct manager as a new step
- [x] **B. The final rejection actions run, setting the approval status to Rejected** ✅
- [ ] C. The final approval actions run
- [ ] D. The record is deleted

**Answer:** B

> [!TIP]
>
> **Why:** A rejection at any step triggers the same final rejection actions, which set the status to Rejected.

### Question 7

In the discount scenario, what is needed to request manager approval when the discount is more than 40%?

- [ ] A. An email template
- [ ] B. A custom field (Opportunity)
- [x] **C. An approval process (Opportunity)** ✅
- [ ] D. A roll-up summary field

**Answer:** C

> [!TIP]
>
> **Why:** An approval process on Opportunity requests the approval. The email template only notifies managers, and the custom fields only track discount percent and approval status.

### Question 8

Which approval action updates the opportunity's approval status when managers respond?

- [x] **A. Field Update** ✅
- [ ] B. Email template
- [ ] C. Record lock
- [ ] D. Roll-up summary

**Answer:** A

> [!TIP]
>
> **Why:** The plan uses approval actions (Field Update) to update the approval status. Email templates are for notifying managers.

### Question 9

Which are final approval actions in the new-position example? Select all that apply.

- [x] **A. Set the approval status to Approved** ✅
- [x] **B. Unlock the record for future updates** ✅
- [x] **C. Notify the employee who requested the position** ✅
- [ ] D. Set the approval status to Rejected

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Final approval sets the status to Approved, unlocks the record, and notifies the requester. Setting Rejected is a final rejection action.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A, B, C, D |
| 5 | B |
| 6 | B |
| 7 | C |
| 8 | A |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize How Records Get Approved](https://trailhead.salesforce.com/content/learn/modules/business_process_automation/approvals)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Approve Records with Approval Processes**](../README.md) · [↪️ Next **2️⃣ Build an Approval Process**](../02-build-an-approval-process/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
