# Create Support Processes

> [!NOTE]
>
> Section 1 of 3 · Project [Create a Process for Managing Support Cases](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases) · original page: [Create Support Processes](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases/create-support-processes)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces a scenario at AW Computing. The new vice president of services, Noah Larkin, wants separate processes for handling product support cases and customer inquiries. Each process should track new, working and closed cases, and agents should specify the type of case or inquiry they log. In this unit you add Noah as a user, create two support processes (Product Support Process and Inquiry Process) based on the Master support process, and add values to the standard Case Type picklist. The project's learning objectives also cover record types, picklist values per record type, and an escalation rule that pushes unresolved cases to a new queue. Those parts come in later steps. This unit covers the user, the support processes and the Type picklist values.

---
---

[↩️ Back to **Create a Process for Managing Support Cases**](../README.md) · [↪️ Next **2️⃣ Create Record Types**](../02-create-record-types/README.md)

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

### 1. Project goals and scenario

- Objectives: create processes to streamline a support team's workflow, create record types for different kinds of support cases, define picklist values for each record type, and create an escalation rule that pushes unresolved cases to a new queue after a set time.
- Noah Larkin, VP of Services at AW Computing, wants separate processes for product support cases and customer inquiries.
- Both processes should track new, working and closed cases, and agents should specify the type of case or inquiry they are logging.
- Support processes help users create, manage and resolve cases and inquiries more quickly.

### 2. Add Noah Larkin as a user

- From Setup, enter `Users` in Quick Find and select Users, then create a new user.
- Fields: First Name Noah; Last Name Larkin; Email is your own email; Username is `nlarkin@` plus your initials and favorite color plus `.com` (for example `nlarkin@APyellow.com`); Nickname `nlarkin`.
- Title: Vice President of Services. Company: AW Computing. Role: Customer Support, North America.
- User License: Salesforce Platform. Profile: Standard Platform User. Click Save.

### 3. Create the support processes

- From Setup, enter `Support Processes` in Quick Find and select Support Processes.
- Click New. Set Existing Support Process to Master, Support Process Name to `Product Support Process`, and Description to 'Process for logging product support cases'. Click Save.
- Leave the Case Status section as is and click Save.
- Create a second process the same way. Base it on Master, name it `Inquiry Process`, and use the description 'Process for logging customer inquiry cases'. Leave Case Status as is and click Save.
- Support processes control which Case Status values are available. The Master process includes the default statuses, such as New, Working and Closed.

### 4. Add values to the Case Type picklist

- From Setup, click Object Manager and select Case.
- Click Fields & Relationships, then click the standard `Type` field.
- In the Case Type Picklist Values section, click New and enter the values, each on its own line: Product Specifications, Shipping, Warranty.
- Click Save.
- Next step in the project: create record types, which let you use the processes and picklist values for different kinds of cases.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Support process | A process that defines which Case Status picklist values are available to a type of case. It is applied through a case record type. |
| Master (support process) | The default support process that new support processes are based on in this project. |
| Record type | A way to offer different processes and picklist values to different users. In this project it separates product support cases from customer inquiries. |
| Case Type field | A standard picklist field on Case that classifies the kind of case. This unit adds Product Specifications, Shipping and Warranty. |
| Escalation rule | A rule that reassigns or pushes cases, for example to a new queue, if they stay unresolved after a specified time. |
| Standard Platform User | The profile given to Noah Larkin, used with the Salesforce Platform user license. |
| Object Manager | The Setup area where you manage an object's fields, record types and other customizations. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state why Noah wants two separate processes.
- [ ] I can add a user with the Salesforce Platform license and Standard Platform User profile.
- [ ] I can create a support process based on Master from Setup.
- [ ] I know both processes are named Product Support Process and Inquiry Process, and I left Case Status as is.
- [ ] I can add picklist values to the Case Type field through Object Manager.
- [ ] I can list the three Type values: Product Specifications, Shipping, Warranty.
- [ ] I know that record types and the escalation rule come in later steps.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which existing support process do you base the new Product Support Process and Inquiry Process on?

- [x] **A. Master** ✅
- [ ] B. Standard
- [ ] C. Escalation
- [ ] D. Default Case Process

**Answer:** A

> [!TIP]
>
> **Why:** Both new processes are created with Existing Support Process set to Master. The other options are not the choices used in the project.

### Question 2

Where in Setup do you create a support process?

- [x] **A. Support Processes (found via Quick Find)** ✅
- [ ] B. Object Manager > Case > Page Layouts
- [ ] C. Queues
- [ ] D. Escalation Rules

**Answer:** A

> [!TIP]
>
> **Why:** Enter Support Processes in Quick Find and select it, then click New. Page layouts, queues and escalation rules serve other purposes.

### Question 3

What did you do with the Case Status section when saving each new support process?

- [x] **A. Left it as is and clicked Save** ✅
- [ ] B. Deleted all statuses
- [ ] C. Added a Spam status
- [ ] D. Reordered it alphabetically

**Answer:** A

> [!TIP]
>
> **Why:** The project says to leave the Case Status section as is. The Master statuses already cover new, working and closed cases.

### Question 4

Which values are added to the standard Case Type field in this unit? Select all that apply.

- [x] **A. Product Specifications** ✅
- [x] **B. Shipping** ✅
- [x] **C. Warranty** ✅
- [ ] D. Billing

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The three values are Product Specifications, Shipping and Warranty. Billing is not part of the project.

### Question 5

Which user license and profile does Noah Larkin get?

- [x] **A. Salesforce Platform license and Standard Platform User profile** ✅
- [ ] B. Salesforce license and System Administrator profile
- [ ] C. Customer Community license and Read Only profile
- [ ] D. Salesforce Platform license and Standard User profile

**Answer:** A

> [!TIP]
>
> **Why:** Noah is created with the Salesforce Platform license and the Standard Platform User profile.

### Question 6

What is Noah Larkin's role in the new user record?

- [x] **A. Customer Support, North America** ✅
- [ ] B. Vice President, Sales
- [ ] C. System Administrator
- [ ] D. CEO

**Answer:** A

> [!TIP]
>
> **Why:** His Role is Customer Support, North America. His Title is Vice President of Services.

### Question 7

Where do you go to add picklist values to the standard Type field on Case?

- [x] **A. Setup > Object Manager > Case > Fields & Relationships > Type** ✅
- [ ] B. Setup > Users > Type
- [ ] C. Setup > Support Processes > Type
- [ ] D. Setup > Queues > Case

**Answer:** A

> [!TIP]
>
> **Why:** Standard field picklist values are managed from the object's Fields & Relationships in Object Manager. The Type field has a Case Type Picklist Values section with a New button.

### Question 8

Why does Noah want two separate processes?

- [x] **A. To handle product support cases and customer inquiries differently, each tracking new, working and closed cases** ✅
- [ ] B. To remove the Case object
- [ ] C. To give all agents administrator access
- [ ] D. To replace the Type field with a text field

**Answer:** A

> [!TIP]
>
> **Why:** He wants separate processes for product support and customer inquiries, both tracking new, working and closed cases. Agents also specify the type of case through the Type picklist.

### Question 9

Which of these is a learning objective of the full project but is NOT completed in this unit?

- [x] **A. Creating an escalation rule that pushes unresolved cases to a new queue** ✅
- [ ] B. Adding the Noah Larkin user
- [ ] C. Creating the Inquiry Process
- [ ] D. Adding Case Type picklist values

**Answer:** A

> [!TIP]
>
> **Why:** This unit covers the user, the two support processes and the Type values. Record types and the escalation rule come in later steps.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A, B, C |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Support Processes](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases/create-support-processes)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create a Process for Managing Support Cases**](../README.md) · [↪️ Next **2️⃣ Create Record Types**](../02-create-record-types/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
