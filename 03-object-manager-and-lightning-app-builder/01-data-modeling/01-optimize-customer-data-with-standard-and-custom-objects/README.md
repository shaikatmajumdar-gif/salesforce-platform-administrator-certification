# Optimize Customer Data with Standard and Custom Objects

> [!NOTE]
>
> Section 1 of 3 · Module [Data Modeling](https://trailhead.salesforce.com/content/learn/modules/data_modeling) · original page: [Optimize Customer Data with Standard and Custom Objects](https://trailhead.salesforce.com/content/learn/modules/data_modeling/objects_intro)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Salesforce data model through DreamHouse, a realty company whose admin, D'Angelo, needs to track properties. Salesforce has no standard way to track them, so he builds a custom object. You learn that database tables map to objects, columns map to fields and rows map to records. You also learn the difference between standard and custom objects and the main kinds of fields (identity, system, name and custom). You then see common data types and the steps to create a custom object, a custom field and a record. The unit ends with best practices for customizing responsibly and a hands-on challenge to build an Offer object.

---
---

[↩️ Back to **Data Modeling**](../README.md) · [↪️ Next **2️⃣ Create Object Relationships**](../02-create-object-relationships/README.md)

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

### 1. Data model basics

- A data model is a way to model database tables so they make sense to humans. A spreadsheet is a useful analogy.
- In Salesforce, a database table is an object, a column is a field and a row is a record.
- For example, instead of an account spreadsheet you have an Account object with fields and many identically structured records.
- The data model is the collection of objects and fields in an app.

### 2. Types of objects

- Salesforce supports standard objects, custom objects, external objects, platform events and BigObjects. This unit focuses on standard and custom objects.
- Standard objects are included with Salesforce. Examples are Account, Contact, Lead and Opportunity.
- Custom objects are objects you create to store information specific to your company or industry, such as a custom Property object for DreamHouse.
- Objects are containers for information and also provide functionality. For example, creating a custom object makes the platform automatically build things like the page layout for the user interface.

### 3. Creating a custom object

- Create a fresh Trailhead Playground, launch it, open Setup (gear icon) and go to the Object Manager tab.
- Click Create | Custom Object.
- Enter the Label (Property) and Plural Label (Properties). The Object Name and Record Name auto-fill.
- Select Launch New Custom Tab Wizard after saving this custom object, then click Save.
- On the New Custom Object Tab page, choose a Tab Style, which sets the icon shown in the UI. Then click Next, Next and Save.

### 4. Field types

- Identity field: an 18-character, case-insensitive ID that is generated automatically for every record and appears in its URL. Records also have a 15-character case-sensitive version. An example account ID is 0015000000Gv7qJAAN.
- System fields: read-only fields with system information, such as CreatedDate, LastModifiedById and LastModifiedDate.
- Name field: every record needs a name. It can be text (Julie Bean) or auto-numbered (case CA-1024).
- Custom fields: fields you create on standard or custom objects, such as a birthday on Contact.
- Identity, system and name fields are standard on every object. Standard objects also have prebuilt standard fields.

### 5. Data types

- Every field has a data type that says what kind of information it stores. Choose the type based on the data you want to store.
- Checkbox: a simple yes/no value.
- Date and DateTime: dates or date/time combinations, such as birthdays or sales milestones.
- Formula: a value calculated automatically from a formula you write, such as an agent's commission on a home sale.
- Currency is used for the Price field in this unit, and Auto Number is used for record names in the challenge.

### 6. Creating a custom field and a record

- Go to Object Manager | Property | Fields & Relationships and click New. Select a data type (Currency), click Next, then enter the Field Label (Price), a Description and check Required. Click Next, Next, Save.
- The new object already has a name field and system fields.
- Custom fields have an API name ending in `__c`, such as `Price__c`.
- To create a record, open the App Launcher, select Sales, open the Properties tab (check the More dropdown if you don't see it), click New, enter a name and price and click Save.

### 7. Customize responsibly

- Use descriptive, unique names. Avoid lazy names like Property2 when Condominium is clearer.
- Add descriptions to custom objects and fields. Use help text for specialized or complicated customizations.
- Make important fields required to avoid incomplete data.

### 8. Challenge

- Create a custom object with Label Offer, Object Name Offer and Record Name Offer Name. The Record Name Data Type is Auto Number, with Display Format OF-{0000} and Starting Number 1.
- Add a Currency field with Field Label Offer Amount and Field Name Offer_Amount.
- Add a Date field with Field Label Target Close Date and Field Name Target_Close_Date.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data model | The collection of objects and fields in an app, describing how data is structured. |
| Object | A Salesforce database table that is a container for information. It also provides functionality such as an auto-generated page layout. |
| Field | A column on an object that stores one kind of information about a record. |
| Record | A row in an object, holding the data for one item, such as one property. |
| Standard object | An object included with Salesforce, such as Account, Contact, Lead or Opportunity. |
| Custom object | An object you create to store information specific to your company or industry. |
| Custom field | A field you create on a standard or custom object. Its API name ends in `__c`. |
| Identity field | An automatically generated, 18-character case-insensitive ID for each record. A 15-character case-sensitive version also exists. |
| System field | A read-only field that provides system information, such as `CreatedDate` or `LastModifiedDate`. |
| Formula field | A field whose value is calculated automatically from a formula you write. |
| Auto Number | A name data type that increments automatically for each new record, such as OF-0001. |
| Help text | Extra explanation shown to users about a field, useful for specialized or complicated customizations. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can map tables, columns and rows to objects, fields and records.
- [ ] I can name the five object types and explain standard versus custom objects.
- [ ] I can list the four field categories: identity, system, name and custom.
- [ ] I can describe the Checkbox, Date/DateTime and Formula data types.
- [ ] I know custom field API names end in `__c`.
- [ ] I can outline the steps to create a custom object, a custom field and a record.
- [ ] I can state the customization best practices: descriptive names, descriptions and help text, and required fields.
- [ ] I can recall the Offer challenge settings.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

In the Salesforce data model, what do database rows correspond to?

- [ ] A. Objects
- [ ] B. Fields
- [x] **C. Records** ✅
- [ ] D. Tabs

**Answer:** C

> [!TIP]
>
> **Why:** Tables are objects, columns are fields and rows are records. Objects are the tables and fields are the columns.

### Question 2

Which of these are standard objects?

- [x] **A. Account** ✅
- [x] **B. Contact** ✅
- [ ] C. Property (created by D'Angelo)
- [x] **D. Opportunity** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Account, Contact and Opportunity ship with Salesforce. Property is a custom object that D'Angelo creates.

### Question 3

What is the main reason DreamHouse needs a custom Property object?

- [x] **A. Salesforce has no standard way to track properties** ✅
- [ ] B. Standard objects cannot have fields
- [ ] C. Custom objects are free
- [ ] D. Contacts cannot be stored in Salesforce

**Answer:** A

> [!TIP]
>
> **Why:** Salesforce doesn't include a standard way to track properties. Custom objects store information specific to a company or industry.

### Question 4

What does a custom field's API name end with?

- [ ] A. __x
- [x] **B. __c** ✅
- [ ] C. __e
- [ ] D. __r

**Answer:** B

> [!TIP]
>
> **Why:** The `__c` suffix marks a custom field, such as `Price__c`.

### Question 5

Which describes the Identity field on a record?

- [ ] A. A read-only date field
- [x] **B. An 18-character, case-insensitive value generated automatically** ✅
- [ ] C. A text name entered by the user
- [ ] D. A formula field

**Answer:** B

> [!TIP]
>
> **Why:** The record ID is generated automatically and is 18 characters and case-insensitive. A 15-character case-sensitive version also exists.

### Question 6

Which are examples of system fields?

- [x] **A. CreatedDate** ✅
- [x] **B. LastModifiedDate** ✅
- [x] **C. LastModifiedById** ✅
- [ ] D. Price__c

**Answer:** A, B, C

> [!TIP]
>
> **Why:** System fields are read-only and give information about the record. `Price__c` is a custom field.

### Question 7

Which field data type automatically calculates a value, such as an agent's commission?

- [ ] A. Checkbox
- [ ] B. Date
- [x] **C. Formula** ✅
- [ ] D. Currency

**Answer:** C

> [!TIP]
>
> **Why:** A formula field is calculated automatically from a formula you write. A checkbox is yes/no and a date stores dates.

### Question 8

Which data type fits a simple yes/no value?

- [x] **A. Checkbox** ✅
- [ ] B. DateTime
- [ ] C. Formula
- [ ] D. Auto Number

**Answer:** A

> [!TIP]
>
> **Why:** A checkbox field holds a yes/no value.

### Question 9

Which are recommended best practices when customizing?

- [x] **A. Use descriptive, unique names such as Condominium instead of Property2** ✅
- [x] **B. Add descriptions and help text** ✅
- [x] **C. Make important fields required** ✅
- [ ] D. Give objects short, lazy names

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Descriptive names, descriptions and help text, and required fields improve clarity and data quality. Lazy names cause confusion.

### Question 10

In the challenge, what Display Format and Starting Number does the Offer object's Offer Name use?

- [x] **A. OF-{0000} and 1** ✅
- [ ] B. Offer-{00} and 0
- [ ] C. OF-{0000} and 100
- [ ] D. Text and 1

**Answer:** A

> [!TIP]
>
> **Why:** The Offer Name uses the Auto Number data type with Display Format OF-{0000} and Starting Number 1.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A, B, D |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | A, B, C |
| 7 | C |
| 8 | A |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Optimize Customer Data with Standard and Custom Objects](https://trailhead.salesforce.com/content/learn/modules/data_modeling/objects_intro)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Modeling**](../README.md) · [↪️ Next **2️⃣ Create Object Relationships**](../02-create-object-relationships/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
