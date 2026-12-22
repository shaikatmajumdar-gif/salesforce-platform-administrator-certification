# Create Picklists and Field Dependencies

> [!NOTE]
>
> Section 2 of 8 · Project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · original page: [Create Picklists and Field Dependencies](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/picklists-field-dependencies)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project for AW Computing. Sales Operations wants account records identified by region and zone, and Allison Wheeler (VP of Global Sales) wants to track why opportunities are won or lost. You build a global picklist value set (Region), custom picklist fields on Lead and Account, a Zone picklist on Account, and a Close Reason multi-select picklist on Opportunity. You then connect them with field dependencies: Region controls Zone, and Stage controls Close Reason. Picklists let users choose from a list instead of typing, which cuts errors and keeps data clean. Field dependencies are filters that change the values shown in one picklist based on the value of another field.

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **1️⃣ Work with Standard and Custom Fields**](../01-work-with-standard-and-custom-fields/README.md) · [↪️ Next **3️⃣ Create Lookup Filters**](../03-create-lookup-filters/README.md)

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

### 1. Picklists and field dependencies: the concepts

- A picklist offers a list of options for a field so users select a single value instead of typing. This reduces errors and keeps data clean.
- A field dependency is a filter that changes the contents of a picklist based on the value of another field.
- The controlling field drives the choices. The dependent field shows only the values allowed for the controlling value. Example: Region controls Zone.
- In this project, Yuko Ishikawa needs accounts identified by region and zone. Allison Wheeler needs win and loss reasons, shown only when the opportunity is Closed Won or Closed Lost.

### 2. Create the global Region picklist value set

- In Setup, enter Picklist Value Sets in Quick Find and select Picklist Value Sets, then create a new set.
- Label: Region. Name: Region. Description: For use in region fields throughout AW's org.
- Values: APAC, EMEA, LATAM, US, Canada.
- A global value set can be reused by several fields, which here are the Region fields on Lead and Account.

### 3. Create the Region field on Lead and Account

- In Setup, open Object Manager, select Lead, then Fields & Relationships, then New. Choose Picklist as the data type.
- Field Label: Region. Select Use global picklist value set and choose Region.
- Description: Customer's geographical region—for sales operations use only. Help Text: In which region is the customer based?
- On the field-level security step, select the Read-Only checkbox in the column header to make the field read-only for all profiles. Then deselect Read-Only for Sales User so that only Sales Users can edit it.
- Repeat the same steps on the Account object. On the last step, click Save & New to continue to the Zone field.

### 4. Create the Zone picklist on Account

- Choose Picklist as the data type and use Zone as the Field Label.
- Select Enter values, with each value separated by a new line. This field does not use the global value set.
- The 21 values are: East Asia, Oceania, Southeast Asia, Africa, Europe, Middle East, UK + Ireland, Mexico, Caribbean, Central America, South America, Midwest US, Northeast US, Southeast US, Southwest US, West US, Northern Canada, Mountains and the West, The Prairies, Central Canada, East Coast.
- Description: Customer's zone within the selected region—for sales operations use only. Help Text: In which zone is this customer based? Depends on region.
- As with Region, set the field read-only for all and deselect Read-Only for Sales User, so it is editable by Sales Users only.

### 5. Create the Region to Zone dependency

- On the Account object, go to Fields & Relationships, click Field Dependencies, then New.
- Controlling Field: Region. Dependent Field: Zone. Click Continue.
- APAC: East Asia, Oceania, Southeast Asia.
- EMEA: Africa, Europe, Middle East, UK + Ireland.
- LATAM: Mexico, Caribbean, Central America, South America.
- US: Midwest US, Northeast US, Southeast US, Southwest US, West US.
- Canada: Northern Canada, Mountains and the West, The Prairies, Central Canada, East Coast.
- Select the zones for each region column and click Include Values. Click Preview to test different regions, click Close, then click Save.

### 6. Create the Close Reason multi-select picklist on Opportunity

- In Object Manager, select Opportunity, then Fields & Relationships, then New. Choose Picklist (Multi-Select) as the data type.
- Field Label: Close Reason. Field Name must be Close_Reason. # Visible Lines: 6.
- Values: Lost: Competitor, Lost: Price, Lost: Product Features, Lost: Project Abandoned, Lost: Company Budget Constraints, Lost: Other Reason, Won: Competitor, Won: Price, Won: Product Features, Won: Other Reason.
- Description: Created for the VP of Global Sales to track wins and losses. Help Text: When you close the opportunity, select one or more values that best describe your reason for closing.
- Make it read-only for all profiles and deselect Read-Only for Sales User, so it is editable by Sales Users only.

### 7. Create the Stage to Close Reason dependency

- On Opportunity Fields & Relationships, click Field Dependencies, then New.
- Controlling Field: Stage. Dependent Field: Close Reason. Click Continue.
- Click Next at the top of the table until the Closed Won and Closed Lost columns appear. Double-click cells to select values.
- Closed Won gets all the values starting with Won. Closed Lost gets all the values starting with Lost.
- Not all Stage values have dependent Close Reason values. Click Preview to test, then Close, then Save. Click OK to accept the warning that not all dependent values have been included.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Picklist | A field that lets users choose a value from a predefined list instead of typing, which reduces errors and keeps data clean. |
| Global picklist value set | A reusable set of picklist values, created under Picklist Value Sets in Setup, that multiple fields can share. |
| Field dependency | A filter that changes the values available in one picklist based on the value selected in another field. |
| Controlling field | The field whose value determines which values appear in the dependent field, such as Region or Stage. |
| Dependent field | The picklist whose available values are filtered by the controlling field, such as Zone or Close Reason. |
| Picklist (Multi-Select) | A picklist data type that lets users choose more than one value. It has a # Visible Lines setting. |
| Read-Only (field-level security) | A field-level security setting that stops users from editing a field. It is deselected here for Sales User so that only Sales Users can edit. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain what picklists and field dependencies do, and name the controlling and dependent field in each dependency.
- [ ] Create the global value set Region with values APAC, EMEA, LATAM, US and Canada.
- [ ] Create Region on Lead and Account using the global value set.
- [ ] Create Zone on Account with its 21 manually entered values.
- [ ] Make fields Read-Only for all profiles and deselect Read-Only for Sales User.
- [ ] Build the Region to Zone dependency with the correct zones for each region.
- [ ] Create Close Reason as a Picklist (Multi-Select) with 6 visible lines and the field name Close_Reason.
- [ ] Build the Stage to Close Reason dependency for Closed Won and Closed Lost, and accept the warning.
- [ ] Use Preview to test each dependency before saving.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a field dependency?

- [x] **A. A filter that changes the contents of a picklist based on the value of another field** ✅
- [ ] B. A rule that makes a field required
- [ ] C. A relationship between two objects
- [ ] D. A formula that calculates a value

**Answer:** A

> [!TIP]
>
> **Why:** Field dependencies are filters that control which picklist values are available depending on another field's value. They are not required-field rules, relationships or formulas.

### Question 2

Which field is the controlling field when you link Region and Zone on Account?

- [ ] A. Zone
- [x] **B. Region** ✅
- [ ] C. Stage
- [ ] D. Close Reason

**Answer:** B

> [!TIP]
>
> **Why:** Region is the controlling field, and Zone is the dependent field whose values are filtered.

### Question 3

How is the Region field on Lead and Account populated?

- [ ] A. By entering values separately on each field
- [x] **B. By using the global picklist value set Region** ✅
- [ ] C. By a formula
- [ ] D. By a lookup to the Region object

**Answer:** B

> [!TIP]
>
> **Why:** The project creates a global value set called Region (APAC, EMEA, LATAM, US, Canada) and both fields use it.

### Question 4

How do you make a new field editable by Sales Users only in this project?

- [x] **A. Select the Read-Only checkbox in the column header, then deselect Read-Only for Sales User** ✅
- [ ] B. Leave the field-level security defaults
- [ ] C. Make the field required on the page layout
- [ ] D. Deselect Read-Only for all profiles

**Answer:** A

> [!TIP]
>
> **Why:** Setting Read-Only for all profiles and then deselecting it for Sales User means only Sales Users can edit the field.

### Question 5

Which data type is Close Reason on Opportunity?

- [ ] A. Picklist
- [x] **B. Picklist (Multi-Select)** ✅
- [ ] C. Text
- [ ] D. Lookup

**Answer:** B

> [!TIP]
>
> **Why:** Close Reason is a Picklist (Multi-Select) with 6 visible lines, so users can select one or more reasons.

### Question 6

Which Zone values belong to the EMEA region?

- [x] **A. Africa, Europe, Middle East, UK + Ireland** ✅
- [ ] B. East Asia, Oceania, Southeast Asia
- [ ] C. Mexico, Caribbean, Central America, South America
- [ ] D. Midwest US, Northeast US, West US

**Answer:** A

> [!TIP]
>
> **Why:** EMEA includes Africa, Europe, Middle East and UK + Ireland. The other options belong to APAC, LATAM and US.

### Question 7

In the Stage to Close Reason dependency, which Close Reason values go with Closed Lost?

- [ ] A. All values starting with Won
- [x] **B. All values starting with Lost** ✅
- [ ] C. All values
- [ ] D. None

**Answer:** B

> [!TIP]
>
> **Why:** Closed Lost gets the Lost: values and Closed Won gets the Won: values.

### Question 8

Why do you see a warning when saving the Stage to Close Reason dependency?

- [ ] A. Close Reason is read-only
- [x] **B. Not all dependent values have been included for every Stage** ✅
- [ ] C. The field name is invalid
- [ ] D. The controlling field is a multi-select

**Answer:** B

> [!TIP]
>
> **Why:** Only Closed Won and Closed Lost have dependent values. The other Stage values have none, so Salesforce warns you, and you click OK.

### Question 9

Which are true about creating the Zone picklist? Select all that apply.

- [x] **A. It uses Enter values, with each value on a new line** ✅
- [ ] B. It uses the global Region value set
- [x] **C. It is created on the Account object** ✅
- [x] **D. It has 21 values** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** Zone is created on Account with 21 values entered manually. It does not use the global Region value set.

### Question 10

Which button do you click after selecting values in the dependency matrix, before previewing?

- [x] **A. Include Values** ✅
- [ ] B. Activate
- [ ] C. Deploy
- [ ] D. Clone

**Answer:** A

> [!TIP]
>
> **Why:** After selecting values for each controlling value, click Include Values, then Preview to test, then Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A, C, D |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Picklists and Field Dependencies](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/picklists-field-dependencies)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **1️⃣ Work with Standard and Custom Fields**](../01-work-with-standard-and-custom-fields/README.md) · [↪️ Next **3️⃣ Create Lookup Filters**](../03-create-lookup-filters/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
