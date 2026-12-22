# Use Dataloader.io to Export Data

> [!NOTE]
>
> Section 2 of 3 · Project [Import and Export with Data Management Tools](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools) · original page: [Use Dataloader.io to Export Data](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools/use-data-loader-to-export-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through using Dataloader.io (powered by MuleSoft) to export Account records from a Trailhead Playground. You reset your Playground password, connect Dataloader.io to the org, build an export task with a SOQL query that filters on Account Type, run it, and then open the resulting CSV, sort it by account name, and save it as Accounts Export on your desktop. The exported file is reused in the next step of the project, where you update the data. Dataloader.io has a more robust engine than the import wizards. It can insert, update, delete, export, and upsert records for standard and custom objects.

---
---

[↩️ Back to **Import and Export with Data Management Tools**](../README.md) · [⬅️ Previous **1️⃣ Use the Data Import Wizard**](../01-use-the-data-import-wizard/README.md) · [↪️ Next **3️⃣ Use Dataloader.io to Update Data**](../03-use-dataloader-io-to-update-data/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. About Dataloader.io

- Dataloader.io is powered by MuleSoft and bulk imports or exports data in a few simple steps.
- It has a more robust engine than the import wizards.
- It supports insert, update, delete, export, and upsert operations on standard and custom objects.
- The free edition allows up to 10,000 records per month and a 10MB file size limit. That is enough for this project.
- The Professional and Enterprise editions are described at dataloader.io/pricing.

### 2. Get Your Trailhead Playground credentials

- Click the App Launcher, then search for and open Playground Starter.
- Open the Get Your Login Credentials tab and note your username.
- Click Reset My Password. This sends an email to the address associated with your username.
- Click the link in the email, enter and confirm a new password, then click Change Password.

### 3. Connect Dataloader.io to your org

- From Setup, enter Dataloader.io in Quick Find, select it, and click Launch dataloader.io.
- Click Confirm, then click Login with Salesforce.
- Leave the custom domain box unchecked, keep Environment set to Production, and check I agree to the Terms and Conditions.
- Click Login. If the Salesforce login page appears, enter the Playground username and the new password, click Log In, then click Allow.

### 4. Create and run the export task

- Click NEW TASK and select EXPORT.
- Leave the Connection as is, select Account from the Object list, and click Next.
- Select the fields Account ID, Account Name, and Account Site.
- Expand SOQL Query and add the filter so the query reads: `Select Id, Name, Site FROM Account WHERE Type LIKE '%Customer%'`. Keep a single space between Account and WHERE.
- If an Oops! pop-up appears, click Close. Click Next, then Save & Run.
- If the Love your Dataloader? pop-up appears, click Not now, let me load more data.
- Click the 11 successes link next to the Task Run number to download the CSV file.

### 5. Sort and save the CSV

- Open the CSV in Excel or Numbers and leave the Dataloader.io browser tab open.
- Sort the Name column (column B) A-Z.
- In Excel, use Data > Sort. Choose Expand the selection, check My data has headers, and sort by Name.
- In Excel, save as CSV (Comma delimited) (*.csv) with the filename Accounts Export on the desktop. International Excel versions may not use commas as the delimiter. Check the file in Notepad, or save as tab-delimited txt.
- In Numbers, select column B, choose Sort Ascending, then use File > Export To > CSV. Name the file Accounts Export and save it to the Desktop.
- Leave the file open because the next step uses it. Your Id values will differ from the examples.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Dataloader.io | A MuleSoft-powered web tool for bulk inserting, updating, deleting, exporting, and upserting Salesforce records. |
| Export task | A Dataloader.io task, created with NEW TASK > EXPORT, that extracts records from an object into a CSV file. |
| SOQL query | The Salesforce Object Query Language statement that selects which fields and records to export. |
| CSV | Comma-separated values file format used for the exported data. |
| Upsert | An operation that updates existing records and inserts new ones. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Export query for customer accounts

```soql
Select Id, Name, Site FROM Account WHERE Type LIKE '%Customer%'
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Describe what Dataloader.io can do and its free edition limits.
- [ ] Reset the Playground password via Playground Starter.
- [ ] Launch Dataloader.io from Setup and log in with Production environment.
- [ ] Create an export task on Account with Id, Name, and Site.
- [ ] Write the WHERE Type LIKE '%Customer%' query.
- [ ] Download the CSV from the successes link.
- [ ] Sort by Name A-Z and save as Accounts Export CSV.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which operations does Dataloader.io support?

- [ ] A. Insert and export only
- [x] **B. Insert, update, delete, export, and upsert** ✅
- [ ] C. Only export
- [ ] D. Only import using wizards

**Answer:** B

> [!TIP]
>
> **Why:** Dataloader.io supports insert, update, delete, export, and upsert for standard and custom objects. The other options list too few operations.

### Question 2

What are the free edition limits of Dataloader.io?

- [x] **A. 10,000 records per month and 10MB files** ✅
- [ ] B. 100,000 records per month and 100MB files
- [ ] C. 1,000 records per month and 1MB files
- [ ] D. Unlimited records and 10MB files

**Answer:** A

> [!TIP]
>
> **Why:** The free edition allows up to 10,000 records per month and a 10MB file size limit.

### Question 3

Which Environment setting do you use when logging in to Dataloader.io with a Trailhead Playground?

- [ ] A. Sandbox
- [x] **B. Production** ✅
- [ ] C. Custom domain
- [ ] D. Developer

**Answer:** B

> [!TIP]
>
> **Why:** The project keeps Environment set to Production and leaves the custom domain box unchecked.

### Question 4

Which query does the export task use?

- [x] **A. Select Id, Name, Site FROM Account WHERE Type LIKE '%Customer%'** ✅
- [ ] B. Select Id, Name FROM Contact
- [ ] C. Select Id, Name, Site FROM Account
- [ ] D. Select * FROM Account WHERE Type = 'Customer'

**Answer:** A

> [!TIP]
>
> **Why:** The project selects Id, Name, and Site from Account and filters with WHERE Type LIKE '%Customer%'. SOQL does not support `SELECT *`.

### Question 5

Which fields do you select for the export?

- [x] **A. Account ID, Account Name, Account Site** ✅
- [ ] B. Account ID, Phone, Industry
- [ ] C. Contact Name, Email, Phone
- [ ] D. Account Name, Type, Owner

**Answer:** A

> [!TIP]
>
> **Why:** The export uses Account ID, Account Name, and Account Site.

### Question 6

How do you get your Trailhead Playground password?

- [x] **A. Reset it from the Get Your Login Credentials tab in Playground Starter** ✅
- [ ] B. Ask Dataloader.io support
- [ ] C. It is shown in Setup
- [ ] D. Use your Trailhead password

**Answer:** A

> [!TIP]
>
> **Why:** In Playground Starter, open Get Your Login Credentials and click Reset My Password. A link is then emailed to you.

### Question 7

After the export runs, how do you get the CSV file?

- [x] **A. Click the successes link next to the Task Run number** ✅
- [ ] B. Email it to yourself from Setup
- [ ] C. Use the Data Import Wizard
- [ ] D. Run a report

**Answer:** A

> [!TIP]
>
> **Why:** Clicking the 11 successes link next to the Task Run number downloads the CSV.

### Question 8

What must you check when sorting in Excel so the headers are not sorted with the data?

- [ ] A. Expand the selection
- [x] **B. My data has headers** ✅
- [ ] C. Case sensitive
- [ ] D. Sort left to right

**Answer:** B

> [!TIP]
>
> **Why:** Checking My data has headers keeps the column headings out of the sort. Expand the selection keeps the other columns aligned with the sorted column.

### Question 9

What is the name of the saved file?

- [x] **A. Accounts Export** ✅
- [ ] B. Account Data
- [ ] C. Export1
- [ ] D. Customers

**Answer:** A

> [!TIP]
>
> **Why:** The file is saved as Accounts Export on the desktop and is used in the next step.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use Dataloader.io to Export Data](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools/use-data-loader-to-export-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Import and Export with Data Management Tools**](../README.md) · [⬅️ Previous **1️⃣ Use the Data Import Wizard**](../01-use-the-data-import-wizard/README.md) · [↪️ Next **3️⃣ Use Dataloader.io to Update Data**](../03-use-dataloader-io-to-update-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
