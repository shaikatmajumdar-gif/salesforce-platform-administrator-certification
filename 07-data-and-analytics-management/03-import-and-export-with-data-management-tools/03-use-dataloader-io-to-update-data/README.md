# Use Dataloader.io to Update Data

> [!NOTE]
>
> Section 3 of 3 · Project [Import and Export with Data Management Tools](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools) · original page: [Use Dataloader.io to Update Data](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools/use-data-loader-to-import-data)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short hands-on project (about 15 minutes). You use Dataloader.io to update the Account records you exported in the previous step. You fill in the blank Site column of the exported CSV with data from an account-site file and save it as a new CSV named Updated Account Site Import. Then you run an Update import task on the Account object in Dataloader.io. Finally, you build a list view in Salesforce to confirm that the 11 updated accounts now have Account Sites. The unit ends with a +100 point challenge.

---
---

[↩️ Back to **Import and Export with Data Management Tools**](../README.md) · [⬅️ Previous **2️⃣ Use Dataloader.io to Export Data**](../02-use-dataloader-io-to-export-data/README.md)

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

### 1. Goal and scenario

- You update the records you exported in the previous step. The aim is to fill in site information for the companies on the list, so the sales team can identify them by region.
- The tool is Dataloader.io, a web-based data tool. You use an Update operation, not an Insert.

### 2. Prepare the CSV file

- Open the account-site file and save it to your Desktop. Keep it and the Accounts Export file (from the previous step) open.
- Copy the Account Site column from the account-site file and paste it into the blank Site column of the Accounts Export file.
- Save the Accounts Export as a CSV with a different name: Updated Account Site Import.
- Windows (Excel): File > Save As, keep the type CSV (Comma delimited) (*.csv), name the file Updated Account Site Import, save it to the desktop, and click Yes if prompted. Close both files.
- On an international computer, Excel may not use commas as the delimiter. Check the delimiter by opening the file in Notepad or an equivalent. A tab-delimited txt file is also possible.
- Mac (Numbers): File > Export To > CSV…, click Next…, set Save As to Updated Account Site Import and Where to Desktop, click Export, then close Numbers and the file.
- Google Sheets: File > Rename to Updated Account Site Import, then File > Download > Comma Separated Value (.csv), and make sure the file is on your desktop.

### 3. Run the update in Dataloader.io

- Click NEW TASK and select IMPORT. Select Update, then choose Account from the Object list and click Next.
- Click Upload CSV, choose the Updated Account Site Import file from your desktop, and click Open.
- Check that the data maps correctly to the existing fields. Any errors are prominently denoted.
- Click Next, then Save & Run, then Run.
- The update succeeded when Dataloader.io shows 11 successes, 0 errors. You can then close the Dataloader.io window.

### 4. View the results with a list view

- Open the App Launcher, select Sales, and click the Accounts tab.
- Click List View Controls and select New. Enter Accounts Modified Today as the List Name and select Only I can see this list view. Click Save.
- Add a first filter: Field Last Modified Date, Operator equals, with today as the value. Click Done.
- Click Add Filter again and set Field = Account Site, Operator = not equal to, and Value left blank. The blank value is deliberate. It filters out accounts that have no Account Site. Click Done, then Save.
- The 11 accounts you updated today should be listed, and all of them should now have Account Sites.

### 5. Wrap-up

- By the end of the project you have used the Data Import Wizard and Dataloader.io to import, export, and update records, including some field mapping.
- The unit also includes a Trail Together video that starts at 18:32, and a Challenge worth +100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Dataloader.io | A web-based data tool used here to import, export, and update Salesforce records from CSV files. |
| Update operation | An import operation that modifies existing records. It matches them by ID, so it does not create new ones. |
| CSV | Comma-separated values file format. Dataloader.io imports use this format. |
| Account Site | An Account field that records a location or region for the company. The `Site` column in the export maps to it. |
| List view | A filtered list of records in Salesforce. Here it is used to verify the update. |
| Save & Run | The Dataloader.io button that saves the task and leads to the Run step, which executes the import. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can prepare the CSV by pasting the Account Site column into the Site column and saving it as Updated Account Site Import.
- [ ] I can name the steps in Dataloader.io: NEW TASK > IMPORT > Update > Account > Upload CSV > check mapping > Next > Save & Run > Run.
- [ ] I know a successful result is 11 successes, 0 errors.
- [ ] I can build the Accounts Modified Today list view with its two filters.
- [ ] I understand why the Account Site filter value is left blank.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Dataloader.io operation do you choose when you import the Updated Account Site Import file?

- [ ] A. Insert
- [x] **B. Update** ✅
- [ ] C. Delete
- [ ] D. Export

**Answer:** B

> [!TIP]
>
> **Why:** The records already exist because you exported them earlier. You are changing their Site values, so you select Update. Insert would create duplicates.

### Question 2

Which object do you select from the Object list for this task?

- [ ] A. Contact
- [ ] B. Lead
- [x] **C. Account** ✅
- [ ] D. Opportunity

**Answer:** C

> [!TIP]
>
> **Why:** The exported records are Accounts, and the Site information is stored on the Account.

### Question 3

What result shows that the update ran successfully?

- [ ] A. 0 successes, 11 errors
- [x] **B. 11 successes, 0 errors** ✅
- [ ] C. 5 successes, 6 errors
- [ ] D. The window closes by itself

**Answer:** B

> [!TIP]
>
> **Why:** The project states that the data has been updated when 11 successes, 0 errors is displayed.

### Question 4

What do you do with the Accounts Export file before importing it?

- [ ] A. Delete the Id column
- [x] **B. Paste the Account Site column from the account-site file into the blank Site column, and save it as a CSV with a new name** ✅
- [ ] C. Convert it to XML
- [ ] D. Upload it unchanged

**Answer:** B

> [!TIP]
>
> **Why:** The Site column is blank in the export. You fill it from the account-site file and save the result as Updated Account Site Import in CSV format.

### Question 5

Why is the Value left blank in the Account Site "not equal to" filter?

- [ ] A. It is a mistake in the instructions
- [x] **B. So the list shows only accounts that have an Account Site, because blank ones are filtered out** ✅
- [ ] C. So all accounts are deleted
- [ ] D. So that the filter is ignored

**Answer:** B

> [!TIP]
>
> **Why:** "Not equal to" blank excludes accounts with no Account Site. This leaves only the accounts that now have one.

### Question 6

Which filters make up the Accounts Modified Today list view? Select all that apply.

- [x] **A. Last Modified Date equals today** ✅
- [x] **B. Account Site not equal to (blank)** ✅
- [ ] C. Industry equals Technology
- [ ] D. Created By equals Admin

**Answer:** A, B

> [!TIP]
>
> **Why:** The list uses two filters: Last Modified Date equals today, and Account Site not equal to a blank value.

### Question 7

What should you check if an international computer's Excel CSV does not import properly?

- [x] **A. Whether the file is delimited by commas, for example by opening it in Notepad** ✅
- [ ] B. The screen resolution
- [ ] C. Whether the file is read-only
- [ ] D. The browser zoom level

**Answer:** A

> [!TIP]
>
> **Why:** Excel on international computers may use a different delimiter than commas. Open the file in Notepad to check, or save it as tab-delimited txt.

### Question 8

What visibility setting is chosen for the Accounts Modified Today list view?

- [ ] A. All users can see this list view
- [x] **B. Only I can see this list view** ✅
- [ ] C. Share with selected groups
- [ ] D. Public read-only

**Answer:** B

> [!TIP]
>
> **Why:** The steps say to select Only I can see this list view, because it is only a personal check.

### Question 9

After choosing Update and the Account object and uploading the CSV, what should you do before clicking Next?

- [x] **A. Ensure the data is mapping correctly to the existing data** ✅
- [ ] B. Delete the CSV
- [ ] C. Disable the org
- [ ] D. Reset your password

**Answer:** A

> [!TIP]
>
> **Why:** You confirm the field mapping. Errors are prominently denoted. Then you click Next, Save & Run, and Run.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, B |
| 7 | A |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Use Dataloader.io to Update Data](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools/use-data-loader-to-import-data)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Import and Export with Data Management Tools**](../README.md) · [⬅️ Previous **2️⃣ Use Dataloader.io to Export Data**](../02-use-dataloader-io-to-export-data/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
