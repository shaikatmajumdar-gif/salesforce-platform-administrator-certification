# Create an Approval Process

> [!NOTE]
>
> Section 2 of 4 · Project [Build a Discount Approval Process](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process) · original page: [Create an Approval Process](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process/create-an-approval-process)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through starting a new approval process on the Opportunity object by using the Standard Setup Wizard in Setup. Your org is already prepared: key users, custom fields and email templates exist. You set the entry criteria (a Discount Percentage condition), choose how approvers are determined (the Opportunity Owner's manager), set record editability, choose the fields shown on the approval request page, and define who can submit. You then save and go to the approval detail page. You add initial submission actions in the next step. The unit takes about 15 minutes and ends with a hands-on challenge worth 100 points. The scraped text leaves out two values: the Process Name and the Discount Percentage threshold. Use the values shown in the live project for those.

---
---

[↩️ Back to **Build a Discount Approval Process**](../README.md) · [⬅️ Previous **1️⃣ Prepare Your Org**](../01-prepare-your-org/README.md) · [↪️ Next **3️⃣ Create Initial Submission Actions**](../03-create-initial-submission-actions/README.md)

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

### 1. Starting the process

- In Setup, enter `Approval Processes` in Quick Find and select Approval Processes.
- In the Manage Approval Process For picklist, select `Opportunity`.
- In the Create New Approval Process picklist, select Use Standard Setup Wizard.
- Step 1 asks for Process Name, Unique Name and Description. The Unique Name auto-populates from the Process Name. The Description is `Automates opportunity discount approvals`. Click Next.

### 2. Step 2: Entry criteria

- In the Use this approval process if the following picklist, select criteria are met.
- The criteria row uses the field `Opportunity: Discount Percentage` with the operator greater than and a threshold value. The threshold is given in the live project.
- Only opportunities that meet the criteria enter the approval process. Click Next.

### 3. Step 3: Approver and editability

- Set Next Automated Approver Determined By to Manager.
- Select Use Approver Field of Opportunity Owner.
- Set Record Editability Properties to Administrators ONLY can edit records during the approval process. This locks the record for non-admins while it awaits approval.
- Click Next.

### 4. Step 4: Email template

- Leave the Approval Assignment Email Template field blank in Step 4.
- Click Next.

### 5. Step 5: Approval page fields

- Selected Fields for the approval request page: Opportunity Name, Opportunity Owner, Amount and Discount Percentage.
- Select Display approval history information in addition to the fields selected above.
- Keep the recommended option, Allow approvers to access the approval page only from within the Salesforce application.
- If you let approvers use the approval page from a wireless-enabled mobile device, you cannot create approval steps that let users manually choose the approver.

### 6. Step 6: Submitters and finishing

- Set Submitter Type to Owner and Allowed Submitters to Opportunity Owner.
- Deselect Allow submitters to recall approval requests.
- Click Save.
- On the What Would You Like To Do Now? page, select I'll do this later, take me to the approval detail page to review what I've just created, then click Go!.
- The next step in the project is to specify initial submission actions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Approval process | An automated process that defines the steps and approvers a record must go through to be approved. Here it is used for opportunity discounts. |
| Standard Setup Wizard | The guided, step-by-step option for creating an approval process. It is chosen from the Create New Approval Process picklist. |
| Entry criteria | Conditions a record must meet to enter the approval process. Here, `Opportunity: Discount Percentage` is greater than a set value. |
| Next Automated Approver Determined By | The setting that decides who approves automatically. Here it is set to Manager, using the Opportunity Owner's approver (manager) field. |
| Record Editability Properties | Setting that controls who can edit a record while it is in approval. Here, administrators only. |
| Approval Assignment Email Template | The template for the email sent to approvers when a request is assigned. It is left blank in this unit. |
| Allowed Submitters | The users or roles who can submit a record for approval. Here, the Opportunity Owner. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you begin creating the approval process in Salesforce?

- [x] **A. Setup > Approval Processes, with Manage Approval Process For set to Opportunity** ✅
- [ ] B. Setup > Flows
- [ ] C. App Launcher > Opportunities > New
- [ ] D. Setup > Email Templates

**Answer:** A

> [!TIP]
>
> **Why:** You enter Approval Processes in Quick Find in Setup, then pick Opportunity in the Manage Approval Process For picklist. Flows and email templates are separate features.

### Question 2

Which option do you choose from Create New Approval Process?

- [ ] A. Use Jump Start Wizard
- [x] **B. Use Standard Setup Wizard** ✅
- [ ] C. Use Flow Builder
- [ ] D. Import from Change Set

**Answer:** B

> [!TIP]
>
> **Why:** The project uses the Standard Setup Wizard, which has the step-by-step screens covered in this unit. The Jump Start Wizard is a different, shortened option.

### Question 3

Which field is used in the entry criteria?

- [ ] A. Opportunity: Amount
- [ ] B. Opportunity: Stage
- [x] **C. Opportunity: Discount Percentage** ✅
- [ ] D. Opportunity: Close Date

**Answer:** C

> [!TIP]
>
> **Why:** The criteria use `Opportunity: Discount Percentage` with the operator greater than.

### Question 4

How is the next automated approver determined in this process?

- [ ] A. Queue
- [x] **B. Manager, using the Approver Field of Opportunity Owner** ✅
- [ ] C. A manually chosen user
- [ ] D. A public group

**Answer:** B

> [!TIP]
>
> **Why:** The next automated approver is determined by Manager, and Use Approver Field of Opportunity Owner is selected.

### Question 5

What is the Record Editability Property for this process?

- [ ] A. Administrators OR the current approver can edit records
- [x] **B. Administrators ONLY can edit records during the approval process** ✅
- [ ] C. Anyone with edit access can edit
- [ ] D. Nobody can edit

**Answer:** B

> [!TIP]
>
> **Why:** The project selects Administrators ONLY can edit records during the approval process.

### Question 6

What should you do with the Approval Assignment Email Template field in Step 4?

- [ ] A. Select the discount template
- [x] **B. Leave it blank** ✅
- [ ] C. Select a Visualforce template
- [ ] D. Enter the template's API name

**Answer:** B

> [!TIP]
>
> **Why:** The instructions say to leave the Approval Assignment Email Template field blank.

### Question 7

Which fields are selected for display on the approval request page? Select all that apply.

- [x] **A. Opportunity Name** ✅
- [x] **B. Opportunity Owner** ✅
- [x] **C. Amount** ✅
- [x] **D. Discount Percentage** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four fields are selected: Opportunity Name, Opportunity Owner, Amount and Discount Percentage.

### Question 8

Why keep the recommended option that lets approvers access the approval page only from within Salesforce?

- [ ] A. Mobile access is not available in Salesforce
- [x] **B. If mobile access is enabled, you can't create approval steps that let users manually choose the approver** ✅
- [ ] C. It is required to save the process
- [ ] D. It makes emails send faster

**Answer:** B

> [!TIP]
>
> **Why:** Per the note, allowing wireless-enabled mobile access blocks later approval steps that let users manually choose the approver. The other claims are false.

### Question 9

Which Step 6 settings are used? Select all that apply.

- [x] **A. Submitter Type: Owner** ✅
- [x] **B. Allowed Submitters: Opportunity Owner** ✅
- [ ] C. Allow submitters to recall approval requests: selected
- [x] **D. Allow submitters to recall approval requests: deselected** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Submitter Type is Owner, Allowed Submitters is Opportunity Owner, and the recall option is deselected.

### Question 10

After clicking Save, what do you select on the What Would You Like To Do Now? page?

- [ ] A. Go to the approval step wizard now
- [ ] B. Activate the process
- [x] **C. I'll do this later, take me to the approval detail page to review what I've just created** ✅
- [ ] D. Clone the process

**Answer:** C

> [!TIP]
>
> **Why:** You choose to do the rest later and go to the approval detail page, then click Go!. The initial submission actions come in the next step.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A, B, C, D |
| 8 | B |
| 9 | A, B, D |
| 10 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create an Approval Process](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process/create-an-approval-process)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Build a Discount Approval Process**](../README.md) · [⬅️ Previous **1️⃣ Prepare Your Org**](../01-prepare-your-org/README.md) · [↪️ Next **3️⃣ Create Initial Submission Actions**](../03-create-initial-submission-actions/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
