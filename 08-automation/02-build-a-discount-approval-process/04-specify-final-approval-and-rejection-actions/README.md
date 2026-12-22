# Specify Final Approval and Rejection Actions

> [!NOTE]
>
> Section 4 of 4 · Project [Build a Discount Approval Process](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process) · original page: [Specify Final Approval and Rejection Actions](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process/specify-final-approval-and-rejection-actions)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is the last step of the AW Computing discount approval process project. You deactivate the Discount Approval Process, add final approval actions (a field update, an email alert and a record lock change), add final rejection actions (two field updates and an email alert), and then activate the process. Final approval actions run when all required approvals are obtained. Final rejection actions run when an approver rejects the request and it reaches the final rejection state. The unit ends with a hands-on challenge worth 100 points in your own org.

---
---

[↩️ Back to **Build a Discount Approval Process**](../README.md) · [⬅️ Previous **3️⃣ Create Initial Submission Actions**](../03-create-initial-submission-actions/README.md)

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

### 1. Final approval vs final rejection actions

- Final approval actions occur when all required approvals are obtained.
- Final rejection actions occur when an approver rejects the request and it moves to the final rejection state.
- Depending on the discount percentage requested, either VP Allison Wheeler or a Manager may have actions to complete at this point.
- These are the last steps of the discount approval process.

### 2. Setting up final approval actions

- From Setup, go to Approval Processes and click Discount Approval Process, if you have navigated away from it.
- Click Deactivate at the top of the process page before you edit the actions.
- In the Final Approval Actions list, click Add New, then Field Update. Set Field to Update to Approval Status, choose Picklist Options: A specific value, and select Approved. Then click Save. The Name and Unique Name fields auto-complete.
- In the Final Approval Actions list, click Add New, then Email Alert. Choose the email template. Set Recipient Type to Owner and Selected Recipient to Opportunity Owner. The Description and Unique Name auto-populate. Click Save.
- In the Final Approval Actions section, click Edit next to Record Lock. Select Unlock the record for editing, then click Save.

### 3. Setting up final rejection actions

- In the Final Rejection Actions list, click Add New, then Field Update. Set Field to Update to Approval Status, choose A specific value, and select Not Approved. Then click Save & New.
- The second rejection field update uses Object Opportunity and Field to Update Discount Percentage. Under Number Options, choose A blank value (null). Then click Save. This clears the requested discount when the request is rejected.
- In the Final Rejection Actions section, click Add New, then Email Alert. Use the Discount Rejected email template. Set Recipient Type to Owner and Selected Recipient to Opportunity Owner. Then click Save.
- The rejection email notifies the opportunity owner of the rejection.

### 4. Activating the process

- After all actions are added, click Activate, then click OK to confirm the activation.
- The completed project gives you an automated approval process with specific criteria tied to specific approvers. It also sends auto-generated emails for approval and rejection actions.
- You complete the project in your own hands-on org and earn a badge. The unit includes a Challenge worth 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Final Approval Actions | Actions that run when all required approvals have been obtained. |
| Final Rejection Actions | Actions that run when an approver rejects the request and it moves to the final rejection state. |
| Field Update | An approval action that sets a field to a specific value, such as Approval Status to Approved, or to a blank value (null). |
| Email Alert | An approval action that sends an email using an email template to selected recipients, such as the Opportunity Owner. |
| Record Lock | A final approval setting that controls whether the record stays locked. Here it is set to Unlock the record for editing. |
| Activate | The button that turns the approval process on. The process must be deactivated before you can add actions. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain when final approval actions and final rejection actions run.
- [ ] Deactivate the Discount Approval Process before adding actions.
- [ ] Add the final approval field update: Approval Status set to Approved.
- [ ] Add the final approval email alert to the Opportunity Owner.
- [ ] Set Record Lock to Unlock the record for editing.
- [ ] Add the rejection field update: Approval Status set to Not Approved.
- [ ] Add the rejection field update: Opportunity Discount Percentage set to null.
- [ ] Add the rejection email alert using the Discount Rejected template.
- [ ] Click Activate and confirm with OK.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What must you do to the Discount Approval Process before adding final approval actions?

- [ ] A. Delete it
- [x] **B. Deactivate it** ✅
- [ ] C. Clone it
- [ ] D. Nothing, you can add actions while it is active

**Answer:** B

> [!TIP]
>
> **Why:** The project tells you to click Deactivate at the top of the process page before adding actions. You click Activate again at the end.

### Question 2

What does the final approval field update do?

- [x] **A. Sets Approval Status to Approved** ✅
- [ ] B. Sets Approval Status to Not Approved
- [ ] C. Sets Discount Percentage to null
- [ ] D. Locks the record

**Answer:** A

> [!TIP]
>
> **Why:** The final approval field update sets Approval Status to the specific value Approved. Not Approved belongs to the rejection actions.

### Question 3

Which Record Lock option do you select in the final approval actions?

- [ ] A. Lock the record from being edited
- [x] **B. Unlock the record for editing** ✅
- [ ] C. Delete the record
- [ ] D. Leave the default and change nothing

**Answer:** B

> [!TIP]
>
> **Why:** You click Edit next to Record Lock and select Unlock the record for editing, then click Save.

### Question 4

Which are final rejection actions in this project? Select all that apply.

- [x] **A. Field update setting Approval Status to Not Approved** ✅
- [x] **B. Field update setting Discount Percentage on Opportunity to a blank value (null)** ✅
- [x] **C. Email alert using the Discount Rejected template to the Opportunity Owner** ✅
- [ ] D. Field update setting Approval Status to Approved

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Rejection actions are two field updates (Not Approved, and Discount Percentage set to null) plus a Discount Rejected email alert. Setting Approved is a final approval action.

### Question 5

When do final rejection actions occur?

- [ ] A. When the request is first submitted
- [x] **B. When an approver rejects the request and it moves to the final rejection state** ✅
- [ ] C. When all required approvals are obtained
- [ ] D. When the process is deactivated

**Answer:** B

> [!TIP]
>
> **Why:** Final rejection actions run when an approver rejects the request and it moves to the final rejection state. Option C describes final approval actions.

### Question 6

Who is the recipient of the approval and rejection email alerts?

- [ ] A. The VP, Allison Wheeler
- [x] **B. The Opportunity Owner** ✅
- [ ] C. All Managers
- [ ] D. The Account Owner

**Answer:** B

> [!TIP]
>
> **Why:** Both email alerts use Recipient Type Owner and Selected Recipient Opportunity Owner.

### Question 7

Which Number Options choice clears the Discount Percentage on rejection?

- [ ] A. A specific value of 0
- [ ] B. A formula value
- [x] **C. A blank value (null)** ✅
- [ ] D. Use the previous value

**Answer:** C

> [!TIP]
>
> **Why:** The second rejection field update sets Discount Percentage on Opportunity to A blank value (null).

### Question 8

Which button do you click in the first rejection field update to go straight to creating the second rejection action?

- [x] **A. Save & New** ✅
- [ ] B. Cancel
- [ ] C. Activate
- [ ] D. Quick Save

**Answer:** A

> [!TIP]
>
> **Why:** The first rejection field update is saved with Save & New, which opens a new rejection action form for the Discount Percentage update.

### Question 9

What is the last step in the project?

- [x] **A. Click Activate, then click OK to confirm** ✅
- [ ] B. Deactivate the process
- [ ] C. Edit Record Lock
- [ ] D. Create the email template

**Answer:** A

> [!TIP]
>
> **Why:** After adding all the rejection actions, you click Activate and then OK to confirm the activation.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | C |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Specify Final Approval and Rejection Actions](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process/specify-final-approval-and-rejection-actions)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Build a Discount Approval Process**](../README.md) · [⬅️ Previous **3️⃣ Create Initial Submission Actions**](../03-create-initial-submission-actions/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
