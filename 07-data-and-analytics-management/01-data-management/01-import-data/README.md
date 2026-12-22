# Import Data

> [!NOTE]
>
> Section 1 of 2 · Module [Data Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management) · original page: [Import Data](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management/lex_implementation_data_import)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to bring external data into Salesforce. It compares the two main tools, the Data Import Wizard and Data Loader, and says when to use each. It covers how to prepare a .csv file, the steps of the Data Import Wizard, and details on how picklists, checkboxes, dates, formula fields and validation rules behave during import. The hands-on challenge has you import Accounts and Contacts from a CSV file with the wizard, using the Cloud Kicks scenario.

---
---

[↩️ Back to **Data Management**](../README.md) · [↪️ Next **2️⃣ Export Data**](../02-export-data/README.md)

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

### 1. Import options

- Salesforce can import data from any program that can save data as comma delimited text (.csv).
- Data Import Wizard: reached from Setup. It imports common standard objects (contacts, leads, accounts, and so on) and custom objects. It imports up to 50,000 records at a time. It has a simple interface for configuration, data source and field mapping.
- Data Loader: a client application that imports up to 150 million records at a time, of any data type, from files or a database connection. It can run from the user interface or the command line. The command line uses configuration files for data sources, mappings and parameters, which allows automation through API calls.
- With both methods, how many records you can import depends on your permissions, the type of data and your org's data storage limits. The objects you can import depend on your edition.

### 2. Choosing between the Wizard and Data Loader

- Use the Data Import Wizard when you load fewer than 50,000 records, the objects are supported by the wizard, and you don't need automation.
- Use Data Loader when you load 50,000 to 150 million records, when the object isn't supported by the wizard, or when you want scheduled regular loads such as nightly imports.
- For more than 150 million records, work with a Salesforce partner or look for a partner product on AgentExchange.
- Data Loader uses the SOAP API by default. You can configure it to use the Bulk API, which is faster because of parallel processing and fewer network round-trips.

### 3. Preparing for data import

- Use your existing software to create an export file, then import from that file.
- Clean up the file: remove duplicates, delete unnecessary information, correct spelling and other errors, and enforce naming conventions.
- Compare your data fields with the Salesforce fields you can import into, and verify the mapping. You may need to fine-tune it.
- Make any needed configuration changes in Salesforce, such as creating custom fields, adding picklist values, or temporarily deactivating workflow rules.
- Import a small test file first to confirm the source data is prepared correctly.
- In the scenario, Linda (Cloud Kicks admin) chooses the wizard because there are fewer than 50,000 records.

### 4. Steps in the Data Import Wizard

- Start: in Setup, enter Data Import Wizard in Quick Find, select it, review the welcome page and click Launch Wizard!
- Choose data: Standard Objects for accounts, contacts, leads, solutions, person accounts or campaign members. Custom Objects for custom objects. Then choose whether to add new records, update existing records, or add and update at once. Specify matching and other criteria.
- Specify the CSV file by dragging it to the upload area or by selecting it. Choose a character encoding (most users accept the default), then click Next.
- Map fields: the wizard auto-maps as many fields as it can. Click Map next to an unmapped field and choose the Salesforce field. Click Change to alter an automatic mapping. Unmapped fields are not imported. You can map unmapped data to Account Note or Contact Note. Click Next.
- Review and start: check the Review page, click Previous if fields are still unmapped, then click Start Import.
- Check status: in Setup, use Bulk Data Load Jobs in Quick Find. The user who starts the import gets a status email when it completes.
- If you can't see the Map button, shrink the page with the browser zoom.

### 5. Tell Me More: how field types behave

- Unrestricted picklist: a value that doesn't match an existing one is imported as it appears in the file.
- Restricted picklist: the wizard uses the picklist's default value, or may fail if it can't find a match.
- Multi-select picklists: separate multiple values with a semicolon in the import file.
- Checkboxes: use 1 for checked and 0 for unchecked.
- If you don't map a picklist, multi-select picklist or checkbox field, its default value (if any) is inserted into the new or updated record.
- Date/time fields: the format must match how dates display in Salesforce for your locale setting.
- Formula fields are read-only and can't accept imported data.
- Validation rules run on records before import, and records that fail aren't imported. Consider deactivating relevant validation rules before the import.

### 6. Hands-on challenge settings

- Data: Accounts and Contacts. Type of import: Add new records. Match Contact by: Name.
- Data located in a CSV file, with the default character code ISO-8859-1 and values separated by comma.
- Save the file as .csv, not .txt.
- Map FNAME to Contact: First Name, LNAME to Contact: Last Name, and CELL to Contact: Mobile.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data Import Wizard | A Setup-based tool that imports up to 50,000 records of supported standard objects and custom objects from a CSV, with a simple interface for mapping. |
| Data Loader | A client application that imports up to 150 million records, from files or a database connection, through the UI or command line, so it can be automated. |
| Bulk API | An API optimized for loading large numbers of records. Data Loader can use it instead of the SOAP API for faster processing through parallel processing and fewer network round-trips. |
| CSV | Comma delimited text format, the file type supported as an import source. |
| Field mapping | Matching the field names in your import file to Salesforce fields. Unmapped fields aren't imported. |
| Bulk Data Load Jobs | The Setup page where you check the status of an import. |
| Restricted picklist | A picklist that accepts only its defined values. An unmatched imported value gets the default value or the import may fail. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] State the record limits of the Data Import Wizard (50,000) and Data Loader (150 million).
- [ ] List the situations where each tool is the right choice.
- [ ] Explain that Data Loader uses the SOAP API by default and can use the Bulk API for speed.
- [ ] List the four data preparation guidelines and recall that you should test with a small file first.
- [ ] Recall the wizard steps: start, choose data, upload CSV, map fields, review, start import, check status.
- [ ] Remember that unmapped fields aren't imported and that Account Note and Contact Note can hold them.
- [ ] Know the picklist, multi-select (semicolon), checkbox (1/0), date, formula field and validation rule behaviors.
- [ ] Recall the challenge settings: Accounts and Contacts, add new records, match Contact by Name, and the FNAME, LNAME and CELL mappings.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which tool should you use to import 2 million records on a nightly schedule?

- [ ] A. Data Import Wizard
- [x] **B. Data Loader** ✅
- [ ] C. Object Manager
- [ ] D. Bulk Data Load Jobs page

**Answer:** B

> [!TIP]
>
> **Why:** Data Loader handles up to 150 million records and can be automated and scheduled through the command line. The wizard is limited to 50,000 records and isn't automated.

### Question 2

What is the maximum number of records the Data Import Wizard can import at a time?

- [ ] A. 5,000
- [x] **B. 50,000** ✅
- [ ] C. 150,000
- [ ] D. 150 million

**Answer:** B

> [!TIP]
>
> **Why:** The wizard imports up to 50,000 records at a time. 150 million is the Data Loader limit.

### Question 3

Which are valid reasons to choose Data Loader over the Data Import Wizard? (Select all that apply.)

- [x] **A. You need to load an object the wizard doesn't support** ✅
- [x] **B. You want to schedule regular loads** ✅
- [ ] C. You need to load fewer than 50,000 records with no automation
- [x] **D. You need to load 100 million records** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Unsupported objects, scheduled loads and very large volumes point to Data Loader. A small, non-automated import of supported objects suits the wizard.

### Question 4

What happens to fields that are left unmapped in the Data Import Wizard?

- [ ] A. They are imported into a default field
- [x] **B. They are not imported** ✅
- [ ] C. They are imported as notes automatically
- [ ] D. The import fails

**Answer:** B

> [!TIP]
>
> **Why:** Unmapped fields aren't imported. You can optionally map them to Account Note or Contact Note.

### Question 5

How do you import a checked value into a checkbox field?

- [ ] A. Y
- [ ] B. TRUE
- [x] **C. 1** ✅
- [ ] D. Checked

**Answer:** C

> [!TIP]
>
> **Why:** Use 1 for checked and 0 for unchecked.

### Question 6

How should multiple values for a multi-select picklist be written in the CSV?

- [ ] A. Separated by commas
- [x] **B. Separated by semicolons** ✅
- [ ] C. In separate rows
- [ ] D. Separated by pipes

**Answer:** B

> [!TIP]
>
> **Why:** Values are separated by a semicolon. A comma would clash with the CSV delimiter.

### Question 7

Why might some records fail to import even though the file is correctly mapped?

- [x] **A. They fail validation rules** ✅
- [ ] B. They contain formula fields only
- [ ] C. The CSV has a header row
- [ ] D. The user received a status email

**Answer:** A

> [!TIP]
>
> **Why:** Validation rules run on imported records, and records that fail aren't imported. Consider deactivating relevant rules before the import.

### Question 8

Which API does Data Loader use by default, and which can you configure it to use for faster large loads?

- [ ] A. Bulk API by default, SOAP API for speed
- [x] **B. SOAP API by default, Bulk API for speed** ✅
- [ ] C. REST API by default, Streaming API for speed
- [ ] D. Metadata API by default, Tooling API for speed

**Answer:** B

> [!TIP]
>
> **Why:** Data Loader uses the SOAP API by default. The Bulk API is faster because of parallel processing and fewer network round-trips.

### Question 9

Where do you check the status of an import started with the wizard?

- [ ] A. Object Manager
- [x] **B. Bulk Data Load Jobs in Setup** ✅
- [ ] C. Data Import Wizard welcome page
- [ ] D. Field Accessibility

**Answer:** B

> [!TIP]
>
> **Why:** Use Bulk Data Load Jobs in Setup. The user who started the import also gets a status email.

### Question 10

What happens when you import a value that doesn't match an existing value into a restricted picklist?

- [ ] A. The value is added to the picklist
- [x] **B. The default value is used, or the import may fail** ✅
- [ ] C. The field is skipped without any change
- [ ] D. The record is always imported blank

**Answer:** B

> [!TIP]
>
> **Why:** For a restricted picklist the wizard uses the default value or may fail. Only an unrestricted picklist takes the value from the file.

### Question 11

Can you import data into a formula field?

- [ ] A. Yes, if mapped
- [ ] B. Yes, if the field is a number
- [x] **C. No, formula fields are read-only** ✅
- [ ] D. Only with Data Loader

**Answer:** C

> [!TIP]
>
> **Why:** Formula fields are read-only and can't accept imported data.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A, B, D |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | B |
| 11 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Import Data](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management/lex_implementation_data_import)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Management**](../README.md) · [↪️ Next **2️⃣ Export Data**](../02-export-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
