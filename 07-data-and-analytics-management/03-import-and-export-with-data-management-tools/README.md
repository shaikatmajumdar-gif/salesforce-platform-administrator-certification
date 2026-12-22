# Import and Export with Data Management Tools

> [!NOTE]
>
> Study guide for the Trailhead project [Import and Export with Data Management Tools](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools) · 3 sections · 28 quiz questions · ~45 mins · +300 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **2️⃣ Duplicate Management**](../02-duplicate-management/README.md) · [↪️ Next **4️⃣ How to Update Records Using the External ID Using Data Loader**](../04-how-to-update-records-using-the-external-id-using-data-loade/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Use the Data Import Wizard](01-use-the-data-import-wizard/README.md) · 10 questions
   - This unit is a hands-on project in which you prepare a CSV file of leads and import it into your Salesforce org with the Data Import Wizard. You clean the data (consistent city, state and Rating values), save it as `Lead Import.csv` with commas as separators, and launch the wizard from Setup. You then choose Leads, set the match and source options, map two columns, and start the import. The unit's final step is a challenge worth 100 points that checks the imported data. The unit sets up the next project step, which goes the other way and exports data.
2. [2️⃣ Use Dataloader.io to Export Data](02-use-dataloader-io-to-export-data/README.md) · 9 questions
   - This unit walks you through using Dataloader.io (powered by MuleSoft) to export Account records from a Trailhead Playground. You reset your Playground password, connect Dataloader.io to the org, build an export task with a SOQL query that filters on Account Type, run it, and then open the resulting CSV, sort it by account name, and save it as Accounts Export on your desktop. The exported file is reused in the next step of the project, where you update the data. Dataloader.io has a more robust engine than the import wizards. It can insert, update, delete, export, and upsert records for standard and custom objects.
3. [3️⃣ Use Dataloader.io to Update Data](03-use-dataloader-io-to-update-data/README.md) · 9 questions
   - This unit is a short hands-on project (about 15 minutes). You use Dataloader.io to update the Account records you exported in the previous step. You fill in the blank Site column of the exported CSV with data from an account-site file and save it as a new CSV named Updated Account Site Import. Then you run an Update import task on the Account object in Dataloader.io. Finally, you build a list view in Salesforce to confirm that the 11 updated accounts now have Account Sites. The unit ends with a +100 point challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Use the Data Import Wizard

- [ ] I can list the checks to run on data before importing it.
- [ ] I know which values to fix in the leads file: SF, Calif or Cali, and Rating.
- [ ] I can save a file as CSV named Lead Import using commas.
- [ ] I can find and launch the Data Import Wizard from Setup.
- [ ] I know the Match Lead by and lead source settings used.
- [ ] I can map Address Line 1 to Street and Owner to Lead Owner.
- [ ] I know to click Next, Start Import, then OK, and to expect a completion email.
- [ ] I know the troubleshooting tip about English and English (United States) settings.

### Use Dataloader.io to Export Data

- [ ] Describe what Dataloader.io can do and its free edition limits.
- [ ] Reset the Playground password via Playground Starter.
- [ ] Launch Dataloader.io from Setup and log in with Production environment.
- [ ] Create an export task on Account with Id, Name, and Site.
- [ ] Write the WHERE Type LIKE '%Customer%' query.
- [ ] Download the CSV from the successes link.
- [ ] Sort by Name A-Z and save as Accounts Export CSV.

### Use Dataloader.io to Update Data

- [ ] I can prepare the CSV by pasting the Account Site column into the Site column and saving it as Updated Account Site Import.
- [ ] I can name the steps in Dataloader.io: NEW TASK > IMPORT > Update > Account > Upload CSV > check mapping > Next > Save & Run > Run.
- [ ] I know a successful result is 11 successes, 0 errors.
- [ ] I can build the Accounts Modified Today list view with its two filters.
- [ ] I understand why the Account Site filter value is left blank.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Import and Export with Data Management Tools](https://trailhead.salesforce.com/content/learn/projects/import-and-export-with-data-management-tools)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data and Analytics Management**](../README.md) · [⬅️ Previous **2️⃣ Duplicate Management**](../02-duplicate-management/README.md) · [↪️ Next **4️⃣ How to Update Records Using the External ID Using Data Loader**](../04-how-to-update-records-using-the-external-id-using-data-loade/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
