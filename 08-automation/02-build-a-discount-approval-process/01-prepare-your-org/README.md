# Prepare Your Org

> [!NOTE]
>
> Section 1 of 4 · Project [Build a Discount Approval Process](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process) · original page: [Prepare Your Org](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process/prepare-your-org)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit prepares a brand-new Trailhead Playground for building a discount approval process for AW Computing. The VP of North American Sales, Allison Wheeler, wants discounts of 15% or less to be approved automatically. Discounts above 15% need approval from a sales manager (Courtney Brown for U.S. reps). Discounts above 40% also need Allison's approval. Before the approval process can be built, you complete the prep work. You add two users (Allison and Courtney), add a new manager role under Allison's role, and set yourself to report to Courtney. You then add two custom Opportunity fields (Discount Percentage and Approval Status). Finally, you create an email template folder with two text templates, one for approved and one for rejected discount requests. The unit ends with a hands-on challenge worth 100 points.

---
---

[↩️ Back to **Build a Discount Approval Process**](../README.md) · [↪️ Next **2️⃣ Create an Approval Process**](../02-create-an-approval-process/README.md)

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

### 1. Approval process basics and the project scenario

- An approval process is an automated process used to approve records in Salesforce. It specifies the steps needed for approval, and each step can apply to all records or only records with certain attributes.
- An approval process also specifies who approves at each step and what actions happen when a record is approved, rejected, or recalled.
- Allison Wheeler's rules: 15% or less is automatically approved. More than 15% needs approval from a sales manager (Courtney Brown for U.S. reps). More than 40% also needs Allison's approval.
- This unit only does the prep work. The approval process itself is built in the next part of the project.

### 2. Create a new Trailhead Playground

- The project requires a brand-new Trailhead Playground. Using an existing org or playground can cause problems completing the steps.
- To create one, scroll to the bottom of the page, click the playground name, then click Create Playground. It typically takes 3 to 4 minutes.

### 3. Add Allison Wheeler as a user

- Path: Setup, enter Users in Quick Find, select Users, then click New User.
- Fill in the user's name, email (your own email address), username, nickname, title, company, department, user license and role. The Alias auto-populates.
- The Username must be unique in the Salesforce ecosystem. It is built as the first initial plus last name, then @, then your initials, your favorite color and today's date (MMDDYY), then .com. Example: awheeler@APblue052419.com.
- Uncheck Generate new password and notify user immediately, then click Save.
- The reason for creating her record is so tasks (approvals) can be assigned to her later.

### 4. Create the manager role and add Courtney Brown

- Path: Setup, enter Roles in Quick Find, click Roles, click Set Up Roles, then click Expand All.
- Below VP, North American Sales, click Add Role and enter the new role's label. Role Name auto-completes. Then click Save. The new manager role reports to Allison's role in the hierarchy.
- The new role is the official discount approver in the restructured sales department.
- Add Courtney Brown as a new user (same steps as Allison, with a username such as cbrown@APblue052419.com) and assign her the newly created manager role. Uncheck Generate new password and notify user immediately.
- Make Courtney your manager. In Setup, go to Users and click Edit next to your name. Under Approver Settings, use the lookup icon on the Manager field to find Courtney Brown, then click Save.

### 5. Add custom fields on Opportunity

- Custom fields capture business-specific information. An object can have up to 800 custom fields.
- A custom field's name and label must be unique for the object, to avoid merge and display issues. For example, add a qualifier such as Email2 or Email Leads if a standard Email field exists.
- Path: Setup, Object Manager tab, Opportunity, Fields & Relationships, then New.
- Discount Percentage: choose the Percent data type, set the label to Discount Percentage, and set the length and decimal places. Field Name auto-populates. On the field-level security step, select the Read-Only column header checkbox, then deselect Read-Only for Standard User and System Administrator. Click Next, then Save & New.
- Approval Status: choose the Picklist data type, enter the values Pending, Approved and Not Approved (one per line), and keep Restrict picklist to the values defined in the value set selected. Apply the same field-level security as above (Read-Only for all profiles except Standard User and System Administrator), then Save.

### 6. Create the email template folder and templates

- You need two templates, one alerting requestors that a discount is approved and one alerting them that it is rejected. A folder is created first to hold them.
- Path: Setup, enter Classic Email Templates in Quick Find, select Classic Email Templates, then click Create New Folder.
- The folder is named Discount Request Responses. Set Public Folder access to Read/Write, select This folder is accessible by all users, and Save.
- Create each template with New Template. Select the Text radio button, then Next. Choose the folder Discount Request Responses and tick Available for Use. Set the Encoding to General US & Western Europe (ISO-8859, ISO-LATIN-1). Add a template name, description, subject and body. Template Unique Name auto-populates.
- To insert a merge field, set Select Field Type to Opportunity Fields and Select Field to Owner Full Name. Copy the auto-populated Copy Merge Field Value into the email body.
- Create the Discount Approved template first, then go back to the Classic Email Templates page and create the Discount Rejected template the same way.
- After the prep work and the +100 point challenge, you are ready to create the approval process.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Approval process | An automated process for approving records in Salesforce. It defines the approval steps, who approves each step, and the actions taken on approval, rejection or recall. |
| Role hierarchy | The structure of roles in an org. In this project the new manager role is added below VP, North American Sales. |
| Custom field | A field you add to an object to capture unique business information. Its label and name must be unique for that object, and an object can have up to 800. |
| Percent field | The data type used for the Opportunity field Discount Percentage. |
| Restrict picklist to the values defined in the value set | A picklist option that limits users to the defined values only. It is kept selected for the Approval Status field. |
| Field-level security (Read-Only) | Controls whether profiles can edit a field. Here the fields are read-only for all profiles except Standard User and System Administrator. |
| Classic Email Template | A reusable email template, here of type Text, stored in a folder. It can include merge fields such as Opportunity Owner Full Name. |
| Merge field | A placeholder in a template, such as the Opportunity Owner Full Name, that is replaced with record data when the email is sent. |
| Manager field (Approver Settings) | A user record field that identifies a user's manager. You set it to Courtney Brown on your own user record. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Under Allison Wheeler's rules, which discount request needs approval from both the sales manager and Allison?

- [ ] A. A discount of 10%
- [ ] B. A discount of 15%
- [ ] C. A discount of 25%
- [x] **D. A discount of 45%** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Discounts over 40% need Allison's approval in addition to the manager's. 10% and 15% (15% or less) are auto-approved. 25% needs only the manager, because it is over 15% but not over 40%.

### Question 2

Why does this project require a brand-new Trailhead Playground?

- [ ] A. Existing orgs cannot create approval processes
- [x] **B. Using an existing org or playground can cause problems completing the steps** ✅
- [ ] C. Only new playgrounds support custom fields
- [ ] D. Email templates only work in new playgrounds

**Answer:** B

> [!TIP]
>
> **Why:** The project warns that an existing org or playground can run into problems completing the steps. The other statements are not true.

### Question 3

Where in the role hierarchy should the new manager role be added?

- [ ] A. Above VP, North American Sales
- [x] **B. Below VP, North American Sales** ✅
- [ ] C. As a separate top-level role
- [ ] D. Below the System Administrator profile

**Answer:** B

> [!TIP]
>
> **Why:** The role is added with Add Role below VP, North American Sales, so the new manager reports to Allison.

### Question 4

Which steps are part of adding the users Allison Wheeler and Courtney Brown?

- [x] **A. Uncheck Generate new password and notify user immediately** ✅
- [x] **B. Replace the auto-populated username with a unique one built from a formula** ✅
- [x] **C. Assign Courtney the newly created manager role** ✅
- [ ] D. Check Generate new password and notify user immediately

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The notify-user box is unchecked, not checked. The username must be made unique with the given formula, and Courtney gets the new manager role.

### Question 5

How do you make Courtney Brown your manager?

- [x] **A. Edit your own user record and use the Manager lookup under Approver Settings** ✅
- [ ] B. Add her to a public group
- [ ] C. Create a queue with her as a member
- [ ] D. Change your profile to hers

**Answer:** A

> [!TIP]
>
> **Why:** In Setup, go to Users, click Edit next to your name, and under Approver Settings use the lookup on the Manager field to select Courtney Brown.

### Question 6

Which data type and values are used for the Approval Status field on Opportunity?

- [ ] A. Text field with free-form entries
- [ ] B. Percent field with 2 decimal places
- [x] **C. Picklist with Pending, Approved and Not Approved** ✅
- [ ] D. Checkbox with Approved only

**Answer:** C

> [!TIP]
>
> **Why:** Approval Status is a picklist with the values Pending, Approved and Not Approved. It is restricted to the values defined in the value set.

### Question 7

For the Discount Percentage and Approval Status fields, what field-level security is set?

- [ ] A. Visible only to System Administrators
- [x] **B. Read-Only is selected for all profiles, then deselected for Standard User and System Administrator** ✅
- [ ] C. Read-Only is deselected for every profile
- [ ] D. The fields are hidden from all profiles

**Answer:** B

> [!TIP]
>
> **Why:** You select the Read-Only column header checkbox, then deselect Read-Only for Standard User and System Administrator.

### Question 8

What is the purpose of the folder Discount Request Responses?

- [ ] A. It stores approval process definitions
- [x] **B. It houses the Discount Approved and Discount Rejected email templates** ✅
- [ ] C. It stores the Discount Percentage field
- [ ] D. It holds user records for Allison and Courtney

**Answer:** B

> [!TIP]
>
> **Why:** The folder is created first to hold the two Classic Email Templates for approved and rejected discount requests.

### Question 9

Which settings are used when creating the Text email templates?

- [x] **A. Select the Text radio button** ✅
- [x] **B. Folder Discount Request Responses with Available for Use selected** ✅
- [x] **C. Encoding General US & Western Europe (ISO-8859, ISO-LATIN-1)** ✅
- [ ] D. Select the HTML (using Classic Letterhead) radio button

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The templates are Text type, stored in the new folder, marked Available for Use, and use ISO-8859-1 encoding. The HTML letterhead type is not used.

### Question 10

What is true about naming custom fields?

- [x] **A. The label and name must be unique for that object to avoid merge and display issues** ✅
- [ ] B. Custom fields can duplicate standard field labels freely
- [ ] C. An object can have an unlimited number of custom fields
- [ ] D. Custom fields cannot be added to Opportunity

**Answer:** A

> [!TIP]
>
> **Why:** A label such as Email that clashes with a standard field can cause merge and display issues, so add a qualifier like Email2. The unit also states a limit of 800 custom fields.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | A |
| 6 | C |
| 7 | B |
| 8 | B |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Prepare Your Org](https://trailhead.salesforce.com/content/learn/projects/build-a-discount-approval-process/prepare-your-org)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Build a Discount Approval Process**](../README.md) · [↪️ Next **2️⃣ Create an Approval Process**](../02-create-an-approval-process/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
