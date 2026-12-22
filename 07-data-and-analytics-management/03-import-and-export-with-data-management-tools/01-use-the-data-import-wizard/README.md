# Use the Data Import Wizard

> [!NOTE]
>
> Section 1 of 3 · Project [Import and Export with Data Management Tools](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools) · original page: [Use the Data Import Wizard](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools/use-the-data-import-wizard)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you prepare a CSV file of leads and import it into your Salesforce org with the Data Import Wizard. You clean the data (consistent city, state and Rating values), save it as `Lead Import.csv` with commas as separators, and launch the wizard from Setup. You then choose Leads, set the match and source options, map two columns, and start the import. The unit's final step is a challenge worth 100 points that checks the imported data. The unit sets up the next project step, which goes the other way and exports data.

---
---

[↩️ Back to **Import and Export with Data Management Tools**](../README.md) · [↪️ Next **2️⃣ Use Dataloader.io to Export Data**](../02-use-dataloader-io-to-export-data/README.md)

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

### 1. Why use import tools

- Entering or updating many records one by one is slow and error-prone. Import tools let you load or update many records at once, faster and with fewer typos.
- The Data Import Wizard is one of the admin's data tools. It gives a unified interface for importing accounts and contacts, leads, solutions, and custom objects.

### 2. Prepare a file for import

- Check data before importing so it meets system and custom data validation requirements.
- Remove duplicate records, blanks, and empty spaces.
- Rename column heads to match Salesforce field names if needed.
- Apply consistent standards for data formats, for example USA vs. US vs. United States. A spell check also helps.
- In this project's leads file, replace SF with San Francisco and replace Calif or Cali with CA.
- Replace inconsistent Rating values with the existing picklist values Cold, Warm, or Hot.
- Some computers turn commas into semicolons, which causes import problems. Make sure commas are used throughout the file.

### 3. Save the file as CSV

- Use File > Save As, and save to the Desktop.
- Name the file `Lead Import`.
- In the Save as type picklist, choose CSV, click Save, then close the file.
- On macOS with Apple Numbers, the CSV must use commas, not semicolons. Go to System Settings > Language & Region and set Number format to 1,234,567.89. You can change it back after the badge.

### 4. Launch the Data Import Wizard

- Click the setup gear, select Setup, enter `Data Import Wizard` in Quick Find, and select it.
- Click Launch Wizard. On the Standard Objects tab, under What kind of data are you importing?, click Leads.
- Set Match Lead by to `Email`. Set Assign New Leads to this Source to `Web`.
- Under Where is your data located?, click CSV. Click Choose File (Chrome) or Browse (Firefox or Internet Explorer), then select `Lead Import.csv` and click Open.
- If you can't see the file, select All Files in the dropdown above the Open button.
- Click Next.

### 5. Edit field mapping and start the import

- Map the `Address Line 1` column to the `Street` field. In the Edit column click Map, select the field, and click Map.
- Map the `Owner` column to the `Lead Owner` field in the same way.
- If you don't see the Map button, zoom out in your browser.
- Once all fields are mapped, click Next, then Start Import, then OK.
- You see the details of the bulk data load job and get an email when the import is complete.

### 6. Troubleshooting

- If you have verification issues, make sure the importing user has English as the language and English (United States) as the location.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data Import Wizard | A Setup tool with a unified interface for importing accounts and contacts, leads, solutions, and custom objects. |
| CSV | Comma-separated values file format. It is the file type used for the import, and it must use commas, not semicolons. |
| Match Lead by | A wizard option that decides how incoming rows are matched to existing leads to avoid duplicates. This project uses `Email`. |
| Field mapping | Linking each column in the CSV to a Salesforce field, for example `Address Line 1` to `Street`. |
| Lead Source | The source assigned to new leads in the wizard. This project uses `Web`. |
| Rating | A lead field with picklist values Cold, Warm, and Hot. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can list the checks to run on data before importing it.
- [ ] I know which values to fix in the leads file: SF, Calif or Cali, and Rating.
- [ ] I can save a file as CSV named Lead Import using commas.
- [ ] I can find and launch the Data Import Wizard from Setup.
- [ ] I know the Match Lead by and lead source settings used.
- [ ] I can map Address Line 1 to Street and Owner to Lead Owner.
- [ ] I know to click Next, Start Import, then OK, and to expect a completion email.
- [ ] I know the troubleshooting tip about English and English (United States) settings.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which tasks should you do to clean a file before importing it? Select all that apply.

- [x] **A. Remove duplicate records, blanks, and empty spaces** ✅
- [x] **B. Rename column heads to match Salesforce field names if needed** ✅
- [x] **C. Apply consistent data formats, such as USA vs. US** ✅
- [ ] D. Add extra semicolons between values

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Clean, consistent data matches the validation requirements and field names. Semicolons break CSV parsing, because commas are required.

### Question 2

What should you replace inconsistent Rating values with?

- [ ] A. Any free-text value
- [x] **B. Hot, Warm, or Cold picklist values already in Salesforce** ✅
- [ ] C. Numbers from 1 to 5
- [ ] D. Leave them blank

**Answer:** B

> [!TIP]
>
> **Why:** Rating is a picklist, so the file must use the existing values Cold, Warm, and Hot.

### Question 3

What file format and name should the leads file be saved as?

- [ ] A. XLSX named Leads
- [x] **B. CSV named Lead Import** ✅
- [ ] C. PDF named Lead Import
- [ ] D. CSV using semicolons

**Answer:** B

> [!TIP]
>
> **Why:** The project asks for a CSV file named `Lead Import`, and the CSV must be comma-separated.

### Question 4

A Mac user's CSV from Apple Numbers fails to import. What is the likely fix?

- [x] **A. Change the Number format in Language & Region to 1,234,567.89 so the CSV uses commas** ✅
- [ ] B. Rename the file
- [ ] C. Use the Data Loader instead
- [ ] D. Delete the Rating column

**Answer:** A

> [!TIP]
>
> **Why:** Apple Numbers can export with semicolons depending on the number format. Setting 1,234,567.89 makes it use commas.

### Question 5

Where do you find the Data Import Wizard?

- [x] **A. Setup > Quick Find > Data Import Wizard** ✅
- [ ] B. App Launcher > Reports
- [ ] C. Developer Console
- [ ] D. Object Manager > Lead > Fields

**Answer:** A

> [!TIP]
>
> **Why:** Open Setup from the gear icon, enter Data Import Wizard in Quick Find, and select it.

### Question 6

Which settings does the project use on the first wizard screen?

- [x] **A. Match Lead by Email; Assign New Leads to this Source: Web** ✅
- [ ] B. Match Lead by Name; Source: Phone
- [ ] C. Match Lead by Id; Source: Partner
- [ ] D. No matching; Source: Other

**Answer:** A

> [!TIP]
>
> **Why:** The project sets Match Lead by to Email and the lead source to Web.

### Question 7

Which standard objects can the Data Import Wizard import?

- [x] **A. Accounts and contacts, leads, solutions, and custom objects** ✅
- [ ] B. Only leads
- [ ] C. Only custom objects
- [ ] D. Cases and opportunities only

**Answer:** A

> [!TIP]
>
> **Why:** The unit describes the wizard as a unified interface for accounts and contacts, leads, solutions, and custom objects.

### Question 8

Which two manual mappings are made in this project?

- [x] **A. Address Line 1 to Street, and Owner to Lead Owner** ✅
- [ ] B. Email to Phone, and Rating to Status
- [ ] C. Company to Name, and City to State
- [ ] D. Owner to Street, and Address Line 1 to Lead Owner

**Answer:** A

> [!TIP]
>
> **Why:** The columns `Address Line 1` and `Owner` are not auto-matched, so you map them to `Street` and `Lead Owner`.

### Question 9

You can't see the Lead Import.csv file in the file dialog. What should you try?

- [x] **A. Select All Files in the dropdown above the Open button** ✅
- [ ] B. Rename it to .xlsx
- [ ] C. Restart the org
- [ ] D. Use a different object

**Answer:** A

> [!TIP]
>
> **Why:** The file dialog may be filtering file types. Selecting All Files shows the CSV.

### Question 10

After you click Start Import and OK, what do you see?

- [x] **A. Details of the bulk data load job and an email when the import is complete** ✅
- [ ] B. Nothing until you refresh
- [ ] C. A prompt to run Data Loader
- [ ] D. An automatic export

**Answer:** A

> [!TIP]
>
> **Why:** The import runs as a bulk data load job, and you get an email when it completes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use the Data Import Wizard](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools/use-the-data-import-wizard)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Import and Export with Data Management Tools**](../README.md) · [↪️ Next **2️⃣ Use Dataloader.io to Export Data**](../02-use-dataloader-io-to-export-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
