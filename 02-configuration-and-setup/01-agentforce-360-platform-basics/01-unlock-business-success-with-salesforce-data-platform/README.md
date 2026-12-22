# Unlock Business Success with Salesforce Data Platform

> [!NOTE]
>
> Section 1 of 5 · Module [Agentforce 360 Platform Basics](https://trailhead.salesforce.com/content/learn/modules/starting_force_com) · original page: [Unlock Business Success with Salesforce Data Platform](https://trailhead.salesforce.com/content/learn/modules/starting_force_com/starting_intro)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Salesforce platform as more than CRM software. Standard features (sales, service, marketing, automation, data and AI) are like a model house, and the platform lets you customize and build what makes your company unique. You meet the fictional Dreamhouse Realty scenario, learn core terms (database, app, object, record, field, org), set up a Trailhead Playground, install the Dreamhouse app with a package, and add a custom field to the Contact object using no-code (declarative) tools. The hands-on challenge asks you to create a Currency field called Loan Amount on Contact.

---
---

[↩️ Back to **Agentforce 360 Platform Basics**](../README.md) · [↪️ Next **2️⃣ Discover Use Cases for the Platform**](../02-discover-use-cases-for-the-platform/README.md)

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

### 1. Learning objectives

- Define the Salesforce platform.
- Describe the Dreamhouse scenario.
- Create a Trailhead Playground.
- Explain the difference between no-code (declarative) and programmatic development.

### 2. What the Salesforce platform is

- Salesforce is not just CRM software. It stores customer data, gives you processes to nurture prospects and provides ways to collaborate.
- It comes with standard functionality: Leads and Opportunities (sell), Cases and Communities (service), the customizable Salesforce mobile app (work on the go), Slack and Communities (collaborate), Marketing Cloud Engagement (market), Flow Builder (automate), Data 360 (bring in, normalize and surface insights from current and legacy data) and Salesforce Einstein (predictive and generative AI).
- The standard features are like a model house a real estate agent shows off. You could live there, but it lacks the unique things that make it yours.
- The platform lets you customize and build whatever makes your company unique, so everyone is more successful.

### 3. Dreamhouse Realty scenario

- Dreamhouse Realty is a fictional company with a fresh approach to real estate. It uses Salesforce to connect employees and make home sales more efficient.
- Michelle is the lead real estate broker. She finds potential buyers through web and mobile apps, where customers set filters to see properties and contact brokers to set up showings.
- D'Angelo is the Salesforce administrator. He builds custom functionality on the platform so Michelle can edit and view property information and track potential buyers.
- Standard objects like Accounts, Contacts and Leads exist, but a realty firm has industry-specific needs, such as a custom Property object.

### 4. Key terms

- Database: think of a giant spreadsheet where information you enter is stored so you can access it later.
- App: a set of objects, fields and other functionality that supports a business process. Switch apps with the App Launcher.
- Object: a table in the database that stores a particular kind of information. Standard objects include Accounts and Contacts. Custom objects include Property.
- Record: a row in an object table, the actual data. For example, the Contemporary City Living property is a record.
- Field: a column in an object table. Standard and custom objects both have fields, such as Address and Price on Property.
- Org: short for organization, a specific instance of Salesforce. A company can have one or multiple orgs.

### 5. Trailhead Playground

- A Trailhead Playground is a safe hands-on environment for practicing skills before using them in real work.
- It includes the standard app building and customization tools. It is a special type of Developer Edition (DE) org.
- A playground is created automatically when you sign up for Trailhead.
- Playgrounds are free, and you can have up to 10 at a time. To create one, click the three dots next to Launch and choose +Create Playground. Manage or delete playgrounds from your Trailhead profile.
- This module needs a brand new playground, not an old or expired one.

### 6. Installing the Dreamhouse app

- Launch the playground. A new one shows Playground Starter, or you can find it in the App Launcher.
- Use the Get Your Login Credentials tab to reset your password.
- In Playground Starter, open the Install a Package tab, paste package ID `04tKY000000LOv6YAG` and click Install.
- Select Install for All Users, then Install. Approve Third-party access (Yes, then Continue), which supplies updated information to the map. Click Done when it finishes.
- Open the Dreamhouse app from the App Launcher, click the Settings tab, then Import Data to load sample properties, contacts and brokers.
- Refresh the browser if property images or maps do not appear.

### 7. No-code vs. programmatic development

- No-code (declarative) development uses forms and drag-and-drop tools to do powerful customization without writing code.
- Programmatic development uses things like Lightning components.
- You can build much on the platform without being a programmer.

### 8. Adding a custom field (Prequalified?)

- Michelle wants to flag whether a buyer is prequalified for a loan. D'Angelo adds a custom field to the standard Contact object.
- Steps: Setup, then the Object Manager tab, then Contact, then Fields & Relationships, then New.
- Choose the data type Checkbox, since the data type says what kind of information the field holds. Click Next.
- Enter the Field Label `Prequalified?`. Pressing Tab auto-populates the Field Name. Click Next.
- Click Next again to accept the default field-level security.
- Check the Contact Page Layouts to add the field to, then Save.
- The field appears on the Details tab of a contact in the Dreamhouse app, and sometimes takes a few minutes.
- The platform also makes the field available in reports and dashboards and in the Salesforce mobile app, with no extra work.

### 9. Hands-on challenge

- Create a field on the Contact object with data type Currency, field label `Loan Amount` and field name `Loan_Amount`.
- The challenge is worth 500 points and runs in your own hands-on org, which should have the Dreamhouse package installed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Salesforce platform | The foundation for customizing and building business applications unique to your company, beyond standard CRM functionality. |
| Database | Where Salesforce stores your information, like a giant spreadsheet. |
| App | A set of objects, fields and other functionality that supports a business process. |
| App Launcher | The tool used to see which app you're using and switch between apps. |
| Object | A table in the Salesforce database that stores a particular kind of information (standard or custom). |
| Record | A row in an object table; the actual data. |
| Field | A column in an object table, such as Address or Price. |
| Org | Short for organization; a specific instance of Salesforce. |
| Trailhead Playground | A free, safe hands-on environment for practicing; a special type of Developer Edition org. |
| No-code (declarative) development | Customizing using forms and drag-and-drop tools without writing code. |
| Programmatic development | Development that uses code-based tools such as Lightning components. |
| Data type | Indicates what kind of information a field holds, such as Checkbox or Currency. |
| Field Label | The name users see for a field on the page. |
| Setup | The area where you configure and customize Salesforce, including the Object Manager. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why Salesforce is more than CRM, using the model house analogy.
- [ ] I can describe Dreamhouse Realty, Michelle and D'Angelo.
- [ ] I can define database, app, object, record, field and org.
- [ ] I can create a Trailhead Playground (free, up to 10).
- [ ] I can install the Dreamhouse package and import the sample data.
- [ ] I can explain no-code (declarative) versus programmatic development.
- [ ] I can add a custom field to Contact through Setup and the Object Manager.
- [ ] I know the challenge: Currency field, label Loan Amount, name Loan_Amount on Contact.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which statement best describes the Salesforce platform?

- [ ] A. Only CRM software that stores customer data
- [x] **B. A foundation to customize and build whatever makes your company unique, on top of standard functionality** ✅
- [ ] C. A tool that only works with code
- [ ] D. A spreadsheet application

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce is more than CRM. Standard features are like a model house, and the platform lets you customize and build what is unique to your company.

### Question 2

In the Salesforce database, what is a record?

- [ ] A. A column in an object table
- [x] **B. A row in an object table** ✅
- [ ] C. A specific instance of Salesforce
- [ ] D. A set of objects supporting a business process

**Answer:** B

> [!TIP]
>
> **Why:** Records are rows in object tables. Columns are fields, an org is an instance of Salesforce, and an app is a set of objects and functionality.

### Question 3

What is a field in Salesforce?

- [ ] A. A row in an object table
- [x] **B. A column in an object table** ✅
- [ ] C. A Salesforce instance
- [ ] D. A playground

**Answer:** B

> [!TIP]
>
> **Why:** Fields are columns in object tables, such as Address and Price on Property.

### Question 4

What is an org?

- [ ] A. A table in the database
- [x] **B. A specific instance of Salesforce** ✅
- [ ] C. A type of field
- [ ] D. A package

**Answer:** B

> [!TIP]
>
> **Why:** Org is short for organization, a specific instance of Salesforce. A company can have one or more.

### Question 5

Which are true of a Trailhead Playground? Select all that apply.

- [x] **A. It is a special type of Developer Edition org** ✅
- [x] **B. It is free** ✅
- [x] **C. You can have up to 10 at a time** ✅
- [ ] D. You can only have one

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Playgrounds are free, are a type of Developer Edition org, and you can have up to 10. Having only one is wrong.

### Question 6

What is no-code (declarative) development?

- [x] **A. Customizing using forms and drag-and-drop tools without writing code** ✅
- [ ] B. Building with Lightning components
- [ ] C. Writing Apex only
- [ ] D. Installing packages only

**Answer:** A

> [!TIP]
>
> **Why:** No-code development uses forms and drag-and-drop tools. Lightning components are programmatic development.

### Question 7

How do you add the Dreamhouse app to your playground?

- [ ] A. Create a custom object manually
- [x] **B. Install a package using the package ID in the Playground Starter app's Install a Package tab** ✅
- [ ] C. Use the App Launcher to download it from the web
- [ ] D. Import a CSV in Setup

**Answer:** B

> [!TIP]
>
> **Why:** You paste the package ID `04tKY000000LOv6YAG` into the Install a Package tab, then import sample data from the Dreamhouse Settings tab.

### Question 8

When D'Angelo creates the Prequalified? field, which data type does he choose?

- [ ] A. Text
- [ ] B. Currency
- [x] **C. Checkbox** ✅
- [ ] D. Date

**Answer:** C

> [!TIP]
>
> **Why:** Prequalified? is a yes/no flag, so Checkbox is chosen. Currency is used in the challenge for Loan Amount.

### Question 9

After you create a custom field, what else does the platform do for you automatically? Select all that apply.

- [x] **A. Adds it to the user interface** ✅
- [x] **B. Makes it usable in reports and dashboards** ✅
- [x] **C. Makes it ready in the Salesforce mobile app** ✅
- [ ] D. Writes Apex tests for it

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The field appears in the UI, reports and dashboards, and the mobile app. No Apex tests are generated.

### Question 10

Where do you start creating a custom field on the Contact object?

- [x] **A. Setup, then Object Manager, then Contact, then Fields & Relationships, then New** ✅
- [ ] B. App Launcher, then Reports
- [ ] C. Dreamhouse Settings tab, then Import Data
- [ ] D. Profile, then Playgrounds

**Answer:** A

> [!TIP]
>
> **Why:** Fields are created from Setup > Object Manager > Contact > Fields & Relationships > New.

### Question 11

In the hands-on challenge, what field should you create?

- [ ] A. Checkbox named Prequalified
- [x] **B. Currency field with label Loan Amount and name Loan_Amount on Contact** ✅
- [ ] C. Text field named Loan on Property
- [ ] D. Currency field on Account

**Answer:** B

> [!TIP]
>
> **Why:** The challenge requires a Currency field on the Contact object with label Loan Amount and field name Loan_Amount.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | A |
| 7 | B |
| 8 | C |
| 9 | A, B, C |
| 10 | A |
| 11 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Unlock Business Success with Salesforce Data Platform](https://trailhead.salesforce.com/content/learn/modules/starting_force_com/starting_intro)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce 360 Platform Basics**](../README.md) · [↪️ Next **2️⃣ Discover Use Cases for the Platform**](../02-discover-use-cases-for-the-platform/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
