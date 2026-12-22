# Data Management

> [!NOTE]
>
> Study guide for the Trailhead module [Data Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management) · 2 sections · 21 quiz questions · ~35 mins · +600 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [↪️ Next **2️⃣ Duplicate Management**](../02-duplicate-management/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Import Data](01-import-data/README.md) · 11 questions
   - This unit explains how to bring external data into Salesforce. It compares the two main tools, the Data Import Wizard and Data Loader, and says when to use each. It covers how to prepare a .csv file, the steps of the Data Import Wizard, and details on how picklists, checkboxes, dates, formula fields and validation rules behave during import. The hands-on challenge has you import Accounts and Contacts from a CSV file with the wizard, using the Cloud Kicks scenario.
2. [2️⃣ Export Data](02-export-data/README.md) · 10 questions
   - This unit covers the two ways to export data from Salesforce: the in-browser Data Export Service and the separately installed Data Loader. It focuses on the Data Export Service. You will learn how it differs from Data Loader, how to run an export manually with Export Now, and how to schedule automatic exports. Exports come as CSV files in a zip archive. You can use them as a backup or to import data into another system.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Import Data

- [ ] State the record limits of the Data Import Wizard (50,000) and Data Loader (150 million).
- [ ] List the situations where each tool is the right choice.
- [ ] Explain that Data Loader uses the SOAP API by default and can use the Bulk API for speed.
- [ ] List the four data preparation guidelines and recall that you should test with a small file first.
- [ ] Recall the wizard steps: start, choose data, upload CSV, map fields, review, start import, check status.
- [ ] Remember that unmapped fields aren't imported and that Account Note and Contact Note can hold them.
- [ ] Know the picklist, multi-select (semicolon), checkbox (1/0), date, formula field and validation rule behaviors.
- [ ] Recall the challenge settings: Accounts and Contacts, add new records, match Contact by Name, and the FNAME, LNAME and CELL mappings.

### Export Data

- [ ] Name the two export methods and say which one needs installing (Data Loader).
- [ ] Recall the manual export gaps: 7 days for weekly, 29 days for monthly.
- [ ] Know which editions get weekly exports: Enterprise, Performance, Unlimited.
- [ ] Know that Professional and Developer Editions only get monthly intervals.
- [ ] Follow the path: Setup > Quick Find `Data Export` > Export Now or Schedule Export.
- [ ] Know the options to set: encoding, include images, documents and attachments, replace carriage returns, schedule details, and exported data types.
- [ ] Remember that the result is a zip of CSV files and an email notification, and that the zip is deleted 48 hours after the email.
- [ ] Remember that Salesforce can't guarantee when an export will complete.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [↪️ Next **2️⃣ Duplicate Management**](../02-duplicate-management/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
