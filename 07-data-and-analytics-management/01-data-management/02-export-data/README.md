# Export Data

> [!NOTE]
>
> Section 2 of 2 · Module [Data Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management) · original page: [Export Data](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management/lex_implementation_data_export)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the two ways to export data from Salesforce: the in-browser Data Export Service and the separately installed Data Loader. It focuses on the Data Export Service. You will learn how it differs from Data Loader, how to run an export manually with Export Now, and how to schedule automatic exports. Exports come as CSV files in a zip archive. You can use them as a backup or to import data into another system.

---
---

[↩️ Back to **Data Management**](../README.md) · [⬅️ Previous **1️⃣ Import Data**](../01-import-data/README.md)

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

### 1. Two methods of exporting data

- Salesforce data is exported as a set of comma-separated values (CSV) files. You can use the files as a backup or import them into a different system.
- Data Export Service is an in-browser service reached through the Setup menu. You don't install it.
- Data Loader is a client application that you must install separately. You can run it through the user interface or the command line.
- The command line option in Data Loader is useful for automating the export process or using APIs to integrate with another system.

### 2. Data Export Service frequency and edition limits

- You can export manually once every 7 days (weekly export) or once every 29 days (monthly export).
- You can also export automatically at weekly or monthly intervals.
- Weekly exports are available in Enterprise, Performance, and Unlimited Editions.
- In Professional Edition and Developer Edition, you can generate backup files only every 29 days, or automatically at monthly intervals only.

### 3. Exporting data with the Data Export Service

- From Setup, enter `Data Export` in the Quick Find box. Then select Data Export and choose Export Now or Schedule Export.
- Export Now prepares your files immediately. It is only available if enough time has passed since your last export.
- Schedule Export runs the export automatically at the intervals your org allows.
- Select the encoding for the export file.
- Choose whether to include images, documents, attachments, and similar content.
- Select Replace carriage returns with spaces to get spaces instead of carriage returns or line breaks in the export files. This is useful if you plan to use the files for importing or other integrations.
- When scheduling, select the frequency (only available for organizations with monthly exports), the start and end dates, and the time of day.
- Under Exported Data, choose the data types to include. Salesforce recommends Include all data if you are not familiar with the terminology for some data types.
- Click Start Export or Save.

### 4. After the export runs

- Salesforce creates a zip archive of CSV files and emails you when it is ready.
- Exports complete as soon as possible, but Salesforce can't guarantee the date and time of completion.
- Large exports are broken into multiple files.
- Download the zip file through the link in the email or by clicking Data Export in Setup.
- Zip files are deleted 48 hours after the email is sent, so download them promptly.

### 5. Scenario: Get Cloudy

- Salesforce admin Chinua Toure automates weekly backups with the Data Export Service. He does this because data loss can have a serious financial impact on the business.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data Export Service | An in-browser Salesforce service, accessed from Setup, that exports data manually or on a schedule as a zip archive of CSV files. |
| Data Loader | A client application you install separately. You can run it through the user interface or the command line, and it can automate exports or integrate through APIs. |
| CSV | Comma-separated values, the file format used for exported data. |
| Export Now | A Data Export option that prepares files immediately, if enough time has passed since the last export. |
| Schedule Export | A Data Export option that runs exports automatically at the allowed intervals, with start and end dates and a time of day. |
| Replace carriage returns with spaces | An export option that puts spaces in place of carriage returns or line breaks. It is useful for imports and integrations. |
| Include all data | The recommended Exported Data option if you are unfamiliar with the data type terminology. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

The Data Export service:

- [ ] A. Can be operated through a command line.
- [ ] B. Must be installed separately.
- [ ] C. Must be installed by an actual wizard.
- [x] **D. Is accessible through the Setup menu.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Data Export Service is an in-browser service reached from Setup. The command line and separate installation describe Data Loader. The wizard option is a joke.

### Question 2

To export data manually using the Data Export service:

- [x] **A. From Setup, open Data Export and then select Export Now.** ✅
- [ ] B. Install the Data Loader client application.
- [ ] C. Grow a long beard and find a magical staff.
- [ ] D. Open the Data Loader bin file in a command prompt and run the Extract All command.

**Answer:** A

> [!TIP]
>
> **Why:** A manual export uses Setup > Data Export > Export Now. The other options involve Data Loader or are jokes, and none of them uses the Data Export Service.

### Question 3

Data Export’s Schedule Export option can be scheduled at the following intervals:

- [ ] A. Daily
- [ ] B. Every other day
- [ ] C. On Thursdays and twice on Tuesdays
- [ ] D. Yearly
- [x] **E. Monthly** ✅

**Answer:** E

> [!TIP]
>
> **Why:** Schedule Export runs at monthly intervals. Weekly is also available in Enterprise, Performance, and Unlimited Editions, but it isn't one of the options listed. Daily, every other day, yearly, and the Tuesday option are not supported.

### Question 4

In what format does Salesforce deliver exported data?

- [x] **A. A zip archive of CSV files** ✅
- [ ] B. A single XML file
- [ ] C. An Excel workbook
- [ ] D. A PDF report

**Answer:** A

> [!TIP]
>
> **Why:** The export is a zip archive of comma-separated values (CSV) files. Large exports are split into multiple files.

### Question 5

How long after the notification email is sent are the export zip files deleted?

- [ ] A. 24 hours
- [x] **B. 48 hours** ✅
- [ ] C. 7 days
- [ ] D. 29 days

**Answer:** B

> [!TIP]
>
> **Why:** Zip files are deleted 48 hours after the email is sent. The 7 and 29 day figures are export frequency limits, not file retention.

### Question 6

Which editions can export weekly with the Data Export Service?

- [x] **A. Enterprise** ✅
- [ ] B. Professional
- [ ] C. Developer
- [x] **D. Performance** ✅
- [x] **E. Unlimited** ✅

**Answer:** A, D, E

> [!TIP]
>
> **Why:** Weekly exports are available in Enterprise, Performance, and Unlimited Editions. Professional and Developer Editions are limited to every 29 days, or automatic monthly exports.

### Question 7

What does the Replace carriage returns with spaces option do?

- [ ] A. Removes all blank rows from the CSV files
- [x] **B. Puts spaces instead of carriage returns or line breaks in the export files** ✅
- [ ] C. Compresses the zip archive
- [ ] D. Encrypts the exported data

**Answer:** B

> [!TIP]
>
> **Why:** It replaces carriage returns and line breaks with spaces. This is useful if you plan to use the files for importing or other integrations.

### Question 8

Which tool is a client application that must be installed separately and can be run from the command line to automate exports?

- [ ] A. Data Export Service
- [x] **B. Data Loader** ✅
- [ ] C. Export Now
- [ ] D. Schedule Export

**Answer:** B

> [!TIP]
>
> **Why:** Data Loader is installed separately and can run through the UI or the command line, which makes it useful for automation and API integration. The Data Export Service runs in the browser.

### Question 9

You are not familiar with the terminology for some data types in the Exported Data section. What does Salesforce recommend?

- [ ] A. Select only standard objects
- [x] **B. Select Include all data** ✅
- [ ] C. Skip the section and export nothing
- [ ] D. Use Data Loader instead

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce recommends Include all data if you are unsure about the data type terminology. That way you don't leave anything out of the backup.

### Question 10

Why might Export Now be unavailable?

- [ ] A. The browser has no Data Loader installed
- [x] **B. Not enough time has passed since your last export** ✅
- [ ] C. You have selected Include all data
- [ ] D. The zip file has already been downloaded

**Answer:** B

> [!TIP]
>
> **Why:** Export Now is only available if enough time has passed since your last export. That is 7 days for weekly exports or 29 days for monthly exports.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | A |
| 3 | E |
| 4 | A |
| 5 | B |
| 6 | A, D, E |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Export Data](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management/lex_implementation_data_export)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Management**](../README.md) · [⬅️ Previous **1️⃣ Import Data**](../01-import-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
