# How to Update Records Using the External ID Using Data Loader

> [!NOTE]
>
> Link · ~5 mins · original page: [How to Update Records Using the External ID Using Data Loader](https://www.youtube.com/watch?v=VQ5HPBO6XCk)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a Salesforce Support video that shows how to use the Upsert operation in Data Loader to sync data from an external billing system into Salesforce. By matching on an established external ID field, the records in Salesforce are updated to reflect the status of the records in the other platform. The video is split into six chapters: introduction to external IDs, preparing Salesforce data, initiating Data Loader, mapping fields, executing the update, and verification. The source gives only the chapter outline and a short summary, not a full transcript. This guide therefore covers the outline and the standard Data Loader upsert behavior, and it does not claim detailed steps beyond that.

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **3️⃣ Import and Export with Data Management Tools**](../03-import-and-export-with-data-management-tools/README.md) · [↪️ Next **5️⃣ Reports & Dashboards for Lightning Experience**](../05-reports-dashboards-for-lightning-experience/README.md)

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

### 1. Introduction to external IDs

- An external ID is a custom field marked as `External ID`. It stores the unique identifier a record has in another system, such as a billing system.
- Using the external ID lets Salesforce match incoming rows to existing records without needing the Salesforce record ID.
- The goal in the video is to keep Salesforce records accurate and in line with the status of the same records in an external billing platform.

### 2. Preparing Salesforce data

- Before loading, confirm that the object has an external ID field and that existing Salesforce records have their external ID values populated.
- The source CSV file needs a column holding the external ID values, plus columns for the fields to be updated, such as a status field.
- Values in the external ID column must match the values stored in Salesforce, otherwise rows will not match existing records.

### 3. Initiating Data Loader

- Open Data Loader, log in to the org, and choose the `Upsert` operation. Upsert updates records that match the external ID and inserts the rows that have no match.
- Select the Salesforce object to load into, then choose the CSV file.
- In the upsert wizard, choose the external ID field that will be used to match records.

### 4. Mapping fields in Data Loader

- The mapping step links CSV column headers to Salesforce fields.
- The external ID column must be mapped to the external ID field. Map the other columns to the fields that should be updated.
- Auto-match can map columns whose names match field names, but you should review the mapping before continuing.

### 5. Executing the update and verifying

- Finish the wizard to run the upsert. Data Loader then produces success and error files.
- Check the success file for rows that were processed and the error file for failures.
- Confirm in Salesforce that the records now show the updated values, which should match the external system.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| External ID | A custom field flagged as an external ID that holds a unique record identifier from another system and can be used to match records during upsert. |
| Upsert | A Data Loader operation that updates a record if the key value matches an existing record and inserts a new record if it does not. |
| Data Loader | A Salesforce client application for bulk import, export, update, upsert and delete of records using CSV files. |
| Field mapping | The step that connects CSV columns to Salesforce fields. |
| Success and error files | CSV files that Data Loader generates after an operation, listing rows that succeeded and rows that failed. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Define an external ID and why it is used
- [ ] Explain what Upsert does for matched and unmatched rows
- [ ] List what to prepare before loading: external ID field, populated values, CSV column
- [ ] Remember to map the external ID column to the external ID field
- [ ] Know that success and error files are produced
- [ ] Verify the updated records in Salesforce afterwards

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Data Loader operation is used in the video to sync records from an external billing system by external ID?

- [ ] A. Insert
- [x] **B. Upsert** ✅
- [ ] C. Export
- [ ] D. Delete

**Answer:** B

> [!TIP]
>
> **Why:** Upsert matches rows on an external ID field and updates matching records. Insert always creates new records, Export only reads data, and Delete removes records.

### Question 2

What is the main benefit of using an external ID for the update?

- [x] **A. It lets Salesforce match rows to existing records without the Salesforce record ID** ✅
- [ ] B. It makes the CSV file load faster
- [ ] C. It removes the need for field mapping
- [ ] D. It automatically creates the fields in the object

**Answer:** A

> [!TIP]
>
> **Why:** The external ID holds the identifier from the other system, so rows can be matched without Salesforce IDs. Mapping is still required, and fields are not created automatically.

### Question 3

What happens in an upsert to a row whose external ID does not match any existing record?

- [ ] A. It is ignored silently
- [x] **B. A new record is inserted** ✅
- [ ] C. An existing record is deleted
- [ ] D. The whole job is cancelled

**Answer:** B

> [!TIP]
>
> **Why:** Upsert inserts a new record when there is no match and updates the record when there is one.

### Question 4

In the mapping step, which column must be mapped to the external ID field?

- [x] **A. The column holding the external system's unique identifier** ✅
- [ ] B. Any column with text
- [ ] C. Only the Salesforce record ID column
- [ ] D. The column with the status

**Answer:** A

> [!TIP]
>
> **Why:** The matching column, which holds the external identifiers, must be mapped to the external ID field so Data Loader can find the records.

### Question 5

Which are good preparation steps before running the upsert? Select all that apply.

- [x] **A. Make sure the object has an external ID field** ✅
- [x] **B. Make sure existing records have external ID values filled in** ✅
- [x] **C. Include a CSV column with external ID values** ✅
- [ ] D. Delete all existing records first

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The external ID field, its populated values and the CSV column are all needed for matching. Deleting records is unnecessary and would lose data.

### Question 6

After the job finishes, where do you check which rows failed?

- [x] **A. In the error file generated by Data Loader** ✅
- [ ] B. In the Setup audit trail only
- [ ] C. In the original CSV file
- [ ] D. In the Recycle Bin

**Answer:** A

> [!TIP]
>
> **Why:** Data Loader writes the failed rows and their error messages to an error file. Successful rows go to the success file.

### Question 7

What is the final step shown in the video?

- [x] **A. Verifying in Salesforce that the records were updated** ✅
- [ ] B. Uninstalling Data Loader
- [ ] C. Creating a new external ID field
- [ ] D. Exporting all data

**Answer:** A

> [!TIP]
>
> **Why:** The last chapter is verification and conclusion, which confirms that the Salesforce records match the external system.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | A, B, C |
| 6 | A |
| 7 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [How to Update Records Using the External ID Using Data Loader](https://www.youtube.com/watch?v=VQ5HPBO6XCk)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **3️⃣ Import and Export with Data Management Tools**](../03-import-and-export-with-data-management-tools/README.md) · [↪️ Next **5️⃣ Reports & Dashboards for Lightning Experience**](../05-reports-dashboards-for-lightning-experience/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
