# Build a Discount Approval Process

> [!NOTE]
>
> Study guide for the Trailhead project [Build a Discount Approval Process](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process) · 4 sections · 38 quiz questions · ~1 hr 5 mins · +400 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Automation**](../README.md) · [⬅️ Previous **1️⃣ Approve Records with Approval Processes**](../01-approve-records-with-approval-processes/README.md) · [↪️ Next **3️⃣ Create a Screen Flow That Checks for Duplicates**](../03-create-a-screen-flow-that-checks-for-duplicates/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Prepare Your Org](01-prepare-your-org/README.md) · 10 questions
   - This unit prepares a brand-new Trailhead Playground for building a discount approval process for AW Computing. The VP of North American Sales, Allison Wheeler, wants discounts of 15% or less to be approved automatically. Discounts above 15% need approval from a sales manager (Courtney Brown for U.S. reps). Discounts above 40% also need Allison's approval. Before the approval process can be built, you complete the prep work. You add two users (Allison and Courtney), add a new manager role under Allison's role, and set yourself to report to Courtney. You then add two custom Opportunity fields (Discount Percentage and Approval Status). Finally, you create an email template folder with two text templates, one for approved and one for rejected discount requests. The unit ends with a hands-on challenge worth 100 points.
2. [2️⃣ Create an Approval Process](02-create-an-approval-process/README.md) · 10 questions
   - This unit walks you through starting a new approval process on the Opportunity object by using the Standard Setup Wizard in Setup. Your org is already prepared: key users, custom fields and email templates exist. You set the entry criteria (a Discount Percentage condition), choose how approvers are determined (the Opportunity Owner's manager), set record editability, choose the fields shown on the approval request page, and define who can submit. You then save and go to the approval detail page. You add initial submission actions in the next step. The unit takes about 15 minutes and ends with a hands-on challenge worth 100 points. The scraped text leaves out two values: the Process Name and the Discount Percentage threshold. Use the values shown in the live project for those.
3. [3️⃣ Create Initial Submission Actions](03-create-initial-submission-actions/README.md) · 9 questions
   - This unit is the third stage of the Discount Approval Process project. You continue on the inactive `Discount Approval Process`. First you add an initial submission action: a field update that sets Approval Status to Pending. Then you build two approval steps. Step 1 sends larger discounts to the submitter's manager. Step 2 sends the largest discounts to Allison Wheeler. You finish by activating the process so Trailhead can check your work. The activation is premature, and you deactivate the process at the start of the next step. The source text here doesn't include the exact step names, descriptions, step numbers or discount percentage thresholds, because the tables in the page lost those values. Take them from the project's instructions in your org.
4. [4️⃣ Specify Final Approval and Rejection Actions](04-specify-final-approval-and-rejection-actions/README.md) · 9 questions
   - This unit is the last step of the AW Computing discount approval process project. You deactivate the Discount Approval Process, add final approval actions (a field update, an email alert and a record lock change), add final rejection actions (two field updates and an email alert), and then activate the process. Final approval actions run when all required approvals are obtained. Final rejection actions run when an approver rejects the request and it reaches the final rejection state. The unit ends with a hands-on challenge worth 100 points in your own org.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Prepare Your Org

- [ ] Explain what an approval process is and what it specifies.
- [ ] State Allison's three discount rules (15% or less, over 15%, over 40%).
- [ ] Create a brand-new Trailhead Playground for this project.
- [ ] Add Allison Wheeler as a user, with a unique username built from the formula and Generate new password unchecked.
- [ ] Add a manager role below VP, North American Sales.
- [ ] Add Courtney Brown as a user with the new manager role.
- [ ] Set Courtney Brown as your manager under Approver Settings.
- [ ] Create the Opportunity Percent field Discount Percentage with Read-Only field-level security except for Standard User and System Administrator.
- [ ] Create the Opportunity picklist field Approval Status with Pending, Approved and Not Approved, restricted to the value set.
- [ ] Create the Discount Request Responses folder with Read/Write public access, then the Discount Approved and Discount Rejected Text templates.
- [ ] Complete the +100 point challenge.

### Create an Approval Process

- [ ] I can find Approval Processes in Setup and select Opportunity.
- [ ] I can pick Use Standard Setup Wizard.
- [ ] I know the description text and that the Unique Name auto-populates.
- [ ] I can set the entry criteria on `Opportunity: Discount Percentage` using greater than.
- [ ] I know the approver is set to Manager, with the Opportunity Owner approver field used.
- [ ] I know editability is Administrators ONLY.
- [ ] I know to leave the Approval Assignment Email Template blank.
- [ ] I can list the four fields on the approval page and the display-history option.
- [ ] I know the Step 6 submitter settings and that recall is deselected.
- [ ] I know to choose I'll do this later and then click Go!.

### Create Initial Submission Actions

- [ ] Open Discount Approval Process from Approval Processes in Setup.
- [ ] Add the initial submission Field Update: Approval Status = Pending.
- [ ] Create step 1: Discount Percentage greater than the threshold, else approve record, assigned to the Manager, delegate deselected.
- [ ] Create step 2: Discount Percentage greater than the higher threshold, assigned to Allison Wheeler, first response decides, delegate deselected, Final Rejection on reject.
- [ ] Choose 'No, I'll do this later' after each step, then click Go!.
- [ ] Click Activate, then OK, and remember to deactivate at the start of the next step.
- [ ] Complete the Challenge in your hands-on org for 100 points.

### Specify Final Approval and Rejection Actions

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

## 🔗 Source

- [Build a Discount Approval Process](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Automation**](../README.md) · [⬅️ Previous **1️⃣ Approve Records with Approval Processes**](../01-approve-records-with-approval-processes/README.md) · [↪️ Next **3️⃣ Create a Screen Flow That Checks for Duplicates**](../03-create-a-screen-flow-that-checks-for-duplicates/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
