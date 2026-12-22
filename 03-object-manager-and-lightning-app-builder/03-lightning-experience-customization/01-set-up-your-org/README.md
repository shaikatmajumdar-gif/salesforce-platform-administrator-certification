# Set Up Your Org

> [!NOTE]
>
> Section 1 of 7 · Module [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization) · original page: [Set Up Your Org](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_custom_objects)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit follows Maria Jimenez, the admin at Ursa Major Solar, as she builds an Energy Audit custom object in Salesforce. Ursa Major Solar is a growing Southwest-based supplier of solar components and systems with about 200 employees. It is expanding into personalized energy assessments and needs somewhere to track the results. You learn the business value of custom objects and fields. You create a custom object, a custom tab and five custom fields. You then enter sample records and turn on feed tracking. The Energy Audit object is reused in later units of the badge, so the setup has to be right. The unit ends with a hands-on challenge worth 500 points. It takes about 30 minutes.

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [↪️ Next **2️⃣ Create and Customize Agentforce 360 Platform Apps**](../02-create-and-customize-agentforce-360-platform-apps/README.md)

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

### 1. Why custom objects and fields matter

- Salesforce provides standard objects and fields for common business records, such as accounts, leads and contacts.
- Every organization is unique. Custom objects and fields let a company store and manage data in the way that best fits its needs.
- Ursa Major Solar was tracking audits in a spreadsheet. A custom `Energy Audit` object gives them a proper place to track customers' energy usage and recommend a suitable solar panel installation.
- Existing custom fields can be modified at any time. For example, you can change a text-entry field to a picklist to clean up data for reports.

### 2. Preparing: Trailhead Playground

- Create a new Trailhead Playground before you begin. Scroll to the bottom of the page, click the dropdown (three dots) next to Launch, and select Create a Trailhead Playground.
- Creation typically takes 3–4 minutes.
- No special app installation is required.

### 3. Creating the custom object

- Path: Setup (gear icon) > Object Manager tab > Create > Custom Object.
- Label: `Energy Audit`. Plural label: `Energy Audits`. Select the box showing that the label starts with a vowel sound.
- In the Search Status section, select Allow Search.
- Select Launch New Custom Tab Wizard after saving this custom object.
- Leave the other values as they are and click Save. The object name (API name) is `Energy_Audit`.

### 4. Creating the custom object tab

- A custom tab makes the object easy for users to reach. Without a custom tab, you can't add a custom object to an app.
- In the wizard, the Energy Audit object is already selected. Click the Tab Style lookup and choose the Sun color scheme and icon.
- Click Next twice. Then choose which custom apps get the tab. For now, deselect Include Tab and select only Sales (`standard__LightningSales`).
- Click Save.
- A custom app is a set of fields, objects, permissions and other functions assembled to support a business process. You build one in the next unit.

### 5. Creating custom fields

- First decide which field type you need. Then go to Fields & Relationships > New.
- Type of Installation is a Picklist (API name `Type_of_Installation`). Choose Enter values, with each value separated by a new line. The values are Rooftop, Carport and Ground mounted. Select Use first value as default value. Leave field-level security as is and keep Energy Audit Layout selected.
- Account is a Lookup Relationship related to Account. It is always required.
- Average Annual Electric Cost is a Currency field (`Average_Annual_Electric_Cost`). Length is 16 and decimal places are 2. The help text is 'Annual cost per square foot.' It is always required.
- Annual Energy Usage (kWh) is a Number field (`Annual_Energy_Usage_kWh`). The help text is 'Usage per square foot.' It is always required.
- Audit Notes is a Text Area (Long) field (`Audit_Notes`) with 5 visible lines.
- Unless the Parameters column says otherwise, leave each field setting as it is.

### 6. Creating Energy Audit records

- Open the App Launcher, find Energy Audits, click New, enter the values and use Save & New for the next record.
- Sample records: Burlington evaluation (Rooftop, Burlington Textiles Corp of America, 1.86, 23), UA Spring assessment (Carport, University of Arizona, 2.19, 30), GenePoint 5-year review (Rooftop, GenePoint, 1.56, 21), and sForce Los Altos Hills campus (Ground mounted, sForce, 1.77, 25).
- The cost and usage values are per square foot, so they add up for buildings with thousands of square feet.

### 7. Enabling feed tracking

- Feed Tracking enables Chatter feeds for an object. Consultants can then follow changes to audit records and see feed updates.
- Path: Setup > Quick Find 'Feed Tracking' > Feed Tracking > click Energy Audit > select Enable Feed Tracking.
- Select all of the fields except Owner and All Related Objects, then click Save.
- The challenge requires tracking on Account, Audit Notes, Energy Audit Name, Type of Installation, Annual Energy Usage (kWh) and Average Annual Electric Cost.

### 8. Challenge checklist

- Create the object: label `Energy Audit`, plural `Energy Audits`, object name `Energy_Audit`, Allow Search, plus the custom tab.
- Create the five custom fields described above.
- Enable feed tracking on the six fields listed above.
- The challenge is worth 500 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Standard object | An object Salesforce provides for common business records, such as Account, Lead and Contact. |
| Custom object | An object an admin creates to store data specific to the organization, such as Energy Audit. |
| Custom field | A field an admin adds to an object to capture information the organization needs. |
| Custom tab | A tab that gives users access to a custom object. It is required before the object can be added to an app. |
| Custom app | A set of fields, objects, permissions and other functions assembled to support a business process. |
| Picklist | A field type that lets users choose from a predefined list of values. |
| Lookup Relationship | A field type that links a record to a record of another object, such as Account. |
| Feed Tracking | A setting that enables Chatter feeds for an object so that changes to tracked fields appear in feed updates. |
| Object Manager | The Setup area where you create and manage standard and custom objects. |
| Trailhead Playground | A hands-on org for completing Trailhead challenges. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain the business value of custom objects and fields.
- [ ] I can create the Energy Audit custom object with the right labels and Allow Search.
- [ ] I know a custom tab is needed before an object can be added to an app.
- [ ] I can create the five custom fields with the right types and settings.
- [ ] I can enter Energy Audit records from the App Launcher.
- [ ] I can enable feed tracking on the Energy Audit object and choose its fields.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why does Ursa Major Solar need a custom object?

- [ ] A. Standard objects can't be used in Salesforce
- [x] **B. It needs a place to track energy audit results that standard objects don't fit** ✅
- [ ] C. Custom objects are the only objects that support search
- [ ] D. Custom objects replace the need for accounts

**Answer:** B

> [!TIP]
>
> **Why:** Standard objects cover common record types. Custom objects let a company store data that fits its own needs, such as energy audits. Standard objects can still be used, and accounts are still needed because the audit is related to them.

### Question 2

What happens if you don't create a custom tab for a custom object?

- [x] **A. You can't add the custom object to an app** ✅
- [ ] B. You can't create fields on the object
- [ ] C. The object can't be created
- [ ] D. Records are deleted automatically

**Answer:** A

> [!TIP]
>
> **Why:** The unit states that without a custom tab you can't add a custom object to an app.

### Question 3

Which field type is used for Type of Installation?

- [ ] A. Text
- [x] **B. Picklist** ✅
- [ ] C. Lookup Relationship
- [ ] D. Number

**Answer:** B

> [!TIP]
>
> **Why:** A picklist lets consultants choose from Rooftop, Carport and Ground mounted.

### Question 4

Which field type connects an Energy Audit to an Account?

- [x] **A. Lookup Relationship** ✅
- [ ] B. Picklist
- [ ] C. Currency
- [ ] D. Text Area (Long)

**Answer:** A

> [!TIP]
>
> **Why:** The Account field is a Lookup Relationship related to Account.

### Question 5

Which settings apply to Average Annual Electric Cost? Select all that apply.

- [x] **A. Currency field type** ✅
- [x] **B. Length 16** ✅
- [x] **C. Decimal places 2** ✅
- [ ] D. Visible lines 5

**Answer:** A, B, C

> [!TIP]
>
> **Why:** It is a Currency field with length 16 and 2 decimal places. Visible lines apply to the Text Area (Long) Audit Notes field.

### Question 6

In the custom tab wizard, which app is the tab made visible in?

- [ ] A. Service only
- [x] **B. Sales (standard__LightningSales) only** ✅
- [ ] C. All apps
- [ ] D. No apps

**Answer:** B

> [!TIP]
>
> **Why:** You deselect Include Tab and select only Sales (`standard__LightningSales`).

### Question 7

What does enabling Feed Tracking on Energy Audit do?

- [x] **A. Enables Chatter feeds so users can follow changes to audit records** ✅
- [ ] B. Deletes old records
- [ ] C. Adds the object to every app
- [ ] D. Makes all fields required

**Answer:** A

> [!TIP]
>
> **Why:** Feed Tracking enables Chatter feeds for the object so consultants can see feed updates when records change.

### Question 8

Which are required parts of the challenge? Select all that apply.

- [x] **A. Object name Energy_Audit** ✅
- [x] **B. Allow Search** ✅
- [x] **C. Five custom fields** ✅
- [ ] D. Feed tracking on Owner and All Related Objects

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The object needs name `Energy_Audit`, Allow Search and five fields. You select all fields except Owner and All Related Objects for feed tracking, so option 3 is wrong.

### Question 9

Where do you start creating a custom object?

- [x] **A. Setup > Object Manager > Create > Custom Object** ✅
- [ ] B. App Launcher > Energy Audits
- [ ] C. Setup > Feed Tracking
- [ ] D. Developer Console

**Answer:** A

> [!TIP]
>
> **Why:** In Setup, open the Object Manager tab, then click Create | Custom Object.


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
| 6 | B |
| 7 | A |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Set Up Your Org](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_custom_objects)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [↪️ Next **2️⃣ Create and Customize Agentforce 360 Platform Apps**](../02-create-and-customize-agentforce-360-platform-apps/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
