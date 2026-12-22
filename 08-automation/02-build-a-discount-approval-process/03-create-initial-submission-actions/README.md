# Create Initial Submission Actions

> [!NOTE]
>
> Section 3 of 4 · Project [Build a Discount Approval Process](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process) · original page: [Create Initial Submission Actions](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process/create-initial-submission-actions)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is the third stage of the Discount Approval Process project. You continue on the inactive `Discount Approval Process`. First you add an initial submission action: a field update that sets Approval Status to Pending. Then you build two approval steps. Step 1 sends larger discounts to the submitter's manager. Step 2 sends the largest discounts to Allison Wheeler. You finish by activating the process so Trailhead can check your work. The activation is premature, and you deactivate the process at the start of the next step. The source text here doesn't include the exact step names, descriptions, step numbers or discount percentage thresholds, because the tables in the page lost those values. Take them from the project's instructions in your org.

---
---

[↩️ Back to **Build a Discount Approval Process**](../README.md) · [⬅️ Previous **2️⃣ Create an Approval Process**](../02-create-an-approval-process/README.md) · [↪️ Next **4️⃣ Specify Final Approval and Rejection Actions**](../04-specify-final-approval-and-rejection-actions/README.md)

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

### 1. Initial submission actions

- An initial submission action runs when a user first submits a record for approval.
- By default the record is locked when it is submitted. The project unlocks it in a later step.
- To get here, enter `Approval Processes` in Quick Find and open `Discount Approval Process` from the Inactive Approval Processes section, unless you are still on that page from the previous step.
- In the Initial Submission Actions section, use the Add New picklist and choose Field Update.

### 2. Field update for Approval Status

- The Name and Unique Name come from the project's instructions, and the Unique Name auto-populates.
- Field to Update is Approval Status.
- Under Picklist Options, choose A specific value and set it to `Pending`.
- Click Save.

### 3. Approval step 1 (manager)

- Click New Approval Step. Enter the Name and Description, and set the Step Number as the project specifies. The Unique Name auto-populates.
- Click Next. Select the radio button for 'Enter this step if the following criteria are met, else approve record'.
- Set the criteria to Opportunity: Discount Percentage, operator greater than, with the threshold from the project instructions.
- Because of the 'else approve record' option, an opportunity that doesn't meet the criteria is approved automatically.
- Click Next. Select 'Automatically assign using the user field selected earlier. (Manager)'.
- Deselect 'The approver's delegate may also approve this request'. Then click Save.
- On the What Would You Like To Do Now? page, select 'No, I'll do this later. Take me to the approval process detail page to review what I've just created.' Then click Go!.

### 4. Approval step 2 (Allison Wheeler)

- From the Approval Steps section, click New Approval Step. Enter the Name, Description and Step Number as specified.
- Click Next. Select the radio button for 'Enter this step if the following criteria are met'.
- Set the criteria to Opportunity: Discount Percentage, operator greater than, with the higher threshold from the project instructions.
- Click Next. For Select Approver, choose 'Automatically assign to approver(s)' and set User to Allison Wheeler.
- Select 'Approve or reject based on the FIRST response'.
- Deselect 'Approver's delegate may also approve this request'.
- Set Reject Behavior to 'Perform all rejection actions for this step AND all final rejection actions (Final Rejection)'.
- Click Save. Then choose the 'No, I'll do this later...' option and click Go!.

### 5. Activation and next step

- On the approval process detail page, click Activate, then OK.
- The activation is premature because the process still needs final approval and rejection actions. It lets Trailhead verify this step.
- You deactivate the process at the beginning of the next step, which covers final approval and rejection actions.
- The unit ends with a Challenge worth 100 points, checked in your own hands-on org.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Initial submission action | An action that runs when a user first submits a record for approval. In this project it is a field update. |
| Field update | An approval action that changes a field value automatically. Here it sets Approval Status to Pending. |
| Approval step | A stage in an approval process that defines which records enter it and who approves them. |
| Step entry criteria | The condition a record must meet to enter a step. Here it is Opportunity: Discount Percentage greater than a threshold. |
| Approver's delegate | A user the approver has designated to approve requests on their behalf. It is deselected in both steps. |
| Final Rejection | The set of actions that run when a record is finally rejected. Step 2's reject behavior triggers them. |
| Approve or reject based on the FIRST response | A setting that lets the first approver's decision decide the step's outcome. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Open Discount Approval Process from Approval Processes in Setup.
- [ ] Add the initial submission Field Update: Approval Status = Pending.
- [ ] Create step 1: Discount Percentage greater than the threshold, else approve record, assigned to the Manager, delegate deselected.
- [ ] Create step 2: Discount Percentage greater than the higher threshold, assigned to Allison Wheeler, first response decides, delegate deselected, Final Rejection on reject.
- [ ] Choose 'No, I'll do this later' after each step, then click Go!.
- [ ] Click Activate, then OK, and remember to deactivate at the start of the next step.
- [ ] Complete the Challenge in your hands-on org for 100 points.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When does an initial submission action occur?

- [ ] A. When the approval process is activated
- [x] **B. When a user first submits a record for approval** ✅
- [ ] C. When the final approver approves the record
- [ ] D. When the record is unlocked

**Answer:** B

> [!TIP]
>
> **Why:** Initial submission actions run when a record is first submitted for approval. Activation, final approval and unlocking are separate events.

### Question 2

Which field update does this unit configure as the initial submission action?

- [x] **A. Approval Status set to Pending** ✅
- [ ] B. Approval Status set to Approved
- [ ] C. Discount Percentage set to 0
- [ ] D. Stage set to Closed Lost

**Answer:** A

> [!TIP]
>
> **Why:** Field to Update is Approval Status, with the picklist option 'A specific value' set to Pending. Approved comes later, in the final approval actions.

### Question 3

What is the effect of choosing 'Enter this step if the following criteria are met, else approve record' on step 1?

- [ ] A. Records that don't meet the criteria are rejected
- [x] **B. Records that don't meet the criteria are approved automatically** ✅
- [ ] C. Records that don't meet the criteria are sent to Allison Wheeler
- [ ] D. The process is deactivated

**Answer:** B

> [!TIP]
>
> **Why:** The 'else approve record' option approves a record automatically if it doesn't meet the step criteria.

### Question 4

Who is the approver in step 1?

- [ ] A. Allison Wheeler
- [ ] B. A queue
- [x] **C. The manager, using the user field selected earlier** ✅
- [ ] D. The record owner

**Answer:** C

> [!TIP]
>
> **Why:** Step 1 uses 'Automatically assign using the user field selected earlier. (Manager)'. Allison Wheeler is the approver in step 2.

### Question 5

Which settings apply to step 2? Select all that apply.

- [x] **A. Approver is the user Allison Wheeler** ✅
- [x] **B. Approve or reject based on the FIRST response is selected** ✅
- [ ] C. Delegate approval is allowed
- [x] **D. Reject Behavior performs all rejection actions for this step AND all final rejection actions** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Step 2 assigns Allison Wheeler, uses the first response, and triggers Final Rejection on rejection. The delegate checkbox is deselected, so delegate approval is not allowed.

### Question 6

Which filter criteria field is used for both approval steps?

- [ ] A. Opportunity: Amount
- [x] **B. Opportunity: Discount Percentage** ✅
- [ ] C. Opportunity: Stage
- [ ] D. Account: Rating

**Answer:** B

> [!TIP]
>
> **Why:** Both steps use Opportunity: Discount Percentage with the operator 'greater than'. Only the threshold differs between the steps.

### Question 7

What should you select on the What Would You Like To Do Now? page after saving each step?

- [ ] A. Yes, I'd like to define a step now
- [x] **B. No, I'll do this later. Take me to the approval process detail page...** ✅
- [ ] C. Activate immediately
- [ ] D. Delete the step

**Answer:** B

> [!TIP]
>
> **Why:** The project has you return to the approval process detail page, so you can add the next step or activate.

### Question 8

Why is activating the approval process at the end of this unit described as premature?

- [x] **A. Activation isn't allowed for Opportunities** ✅
- [ ] B. The final approval and rejection actions still aren't configured
- [ ] C. The record would stay unlocked
- [ ] D. Step 2 isn't saved yet

**Answer:** A

> [!TIP]
>
> **Why:** The activation lets Trailhead verify this step. The process still needs final approval and rejection actions, and you deactivate it at the start of the next step.

### Question 9

What happens to a record by default when it is submitted for approval?

- [ ] A. It is deleted
- [x] **B. It is locked** ✅
- [ ] C. It is cloned
- [ ] D. It is archived

**Answer:** B

> [!TIP]
>
> **Why:** Records are locked by default on submission. The project unlocks the record in a later step.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | A, B, D |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Initial Submission Actions](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process/create-initial-submission-actions)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Build a Discount Approval Process**](../README.md) · [⬅️ Previous **2️⃣ Create an Approval Process**](../02-create-an-approval-process/README.md) · [↪️ Next **4️⃣ Specify Final Approval and Rejection Actions**](../04-specify-final-approval-and-rejection-actions/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
