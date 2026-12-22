# Customize a Salesforce Object

> [!NOTE]
>
> Study guide for the Trailhead project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · 8 sections · 73 quiz questions · ~1 hr 45 mins · +800 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **3️⃣ Lightning Experience Customization**](../03-lightning-experience-customization/README.md) · [↪️ Next **5️⃣ Notes on Changing Custom Field Types**](../05-notes-on-changing-custom-field-types/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Work with Standard and Custom Fields](01-work-with-standard-and-custom-fields/README.md) · 9 questions
   - This unit is a hands-on project for AW Computing. Head of Sales Operations Yuko Ishikawa says her team uses the Account Rating field for sales prospecting, but account owners don't understand what it is for. As the admin, you clone profiles, relabel the standard Rating field, add help text and a picklist value, restrict who can edit the field with field-level security, and create two new custom fields on Account: a checkbox (`Has_Support_Plan`) and a date field (`Support_Plan_Expiration_Date`). The wider project objectives cover custom fields (formulas, picklists, lookups), page layouts, record types and business processes, history tracking and validation. This unit covers the first steps of that work.
2. [2️⃣ Create Picklists and Field Dependencies](02-create-picklists-and-field-dependencies/README.md) · 10 questions
   - This unit is a hands-on project for AW Computing. Sales Operations wants account records identified by region and zone, and Allison Wheeler (VP of Global Sales) wants to track why opportunities are won or lost. You build a global picklist value set (Region), custom picklist fields on Lead and Account, a Zone picklist on Account, and a Close Reason multi-select picklist on Opportunity. You then connect them with field dependencies: Region controls Zone, and Stage controls Close Reason. Picklists let users choose from a list instead of typing, which cuts errors and keeps data clean. Field dependencies are filters that change the values shown in one picklist based on the value of another field.
3. [3️⃣ Create Lookup Filters](03-create-lookup-filters/README.md) · 8 questions
   - This unit is a hands-on project in which you create lookup filters for AW Computing. Noah Larkin, VP of Services, wants reps to record a backup rep on a case when they are away. He also wants new cases to be linked only to contacts from the same account. You do two things on the Case object. First, you create a `Backup Agent` lookup field to User that only Support Users can edit. Second, you add a required lookup filter to the standard Contact Name field so it only offers contacts from the case's account.
4. [4️⃣ Create Formula Fields](04-create-formula-fields/README.md) · 10 questions
   - In this unit, you act on a request from VP of Sales Allison Wheeler by creating custom formula fields on the Opportunity object. A formula field calculates its value from other fields. It can return a number, currency, text, date or checkbox value. You build three things. The first is a `Commission` currency field that pays 10 percent of `Amount`, but only when the opportunity is Closed Won. The second is a `Region/Zone` text field that pulls the Region and Zone values from the related account. The third is a `Discount Percentage` percent field plus an `Amount After Discount` currency formula that uses it. You work in Setup > Object Manager > Opportunity > Fields & Relationships.
5. [5️⃣ Create Record Types](05-create-record-types/README.md) · 9 questions
   - In this unit you create two account record types, Customer Account and Partner Account, in the Account object. You then restrict the Industry and Type picklist values for each record type. Record types control which business processes, page layouts, and picklist values users can access. Noah Larkin's Consulting Team should see only customer accounts, and partner users should pick Consulting or Education instead of scrolling a long Industry list. This unit also lays the groundwork for custom record pages in the next step of the project.
6. [6️⃣ Customize Record Pages](06-customize-record-pages/README.md) · 9 questions
   - This unit is a hands-on project in which you customize Account record pages for AW Computing. Noah Larkin (VP of Services) wants sales-related fields removed from partner accounts. Allison Wheeler wants the new account fields organized into separate sections. You use the Lightning App Builder (with Dynamic Forms) to control fields and sections, and the page layout editor to control related lists. You then activate the Customer Account Page, clone it into a Partner Account Page, remove the sales-related fields, and assign each page to its record type.
7. [7️⃣ Enable Account Field History Tracking](07-enable-account-field-history-tracking/README.md) · 9 questions
   - This unit is a short hands-on project (about 10 minutes, +100 points challenge). VP of Support Noah Larkin wants to know which accounts are marked as having support plans each week, and which accounts lack a support plan expiration date. You enable field history tracking on the Account object for two fields (`Has Support Plan` and `Support Plan Expiration Date`), then add the Account History related list to the Account page layout so the tracked changes show on records such as Edge Communications. It is followed by a last project step on validation rules.
8. [8️⃣ Create Validation Rules](08-create-validation-rules/README.md) · 9 questions
   - This unit is a hands-on project in which you create two validation rules to meet requests from Noah Larkin and Allison Wheeler. Validation rules let you specify your own criteria that prevent users from saving invalid data in one or more fields. The first rule is on Account. It requires a Support Plan Expiration Date when Has Support Plan is selected. The second rule is on Opportunity. It requires a Close Reason when the Stage is Closed Lost. An important point is that validation rules apply to both future and current data. An admin may need to populate data on existing records so that future integrations aren't blocked.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Work with Standard and Custom Fields

- [ ] Clone Standard User to create Sales User and Support User
- [ ] Rename Rating to Prospect Rating using Rename Tabs and Labels
- [ ] Add help text and the Not Known picklist value to Prospect Rating
- [ ] Make Prospect Rating read-only except for Sales User
- [ ] Create the Has_Support_Plan checkbox with description, help text and an unchecked default
- [ ] Create the Support_Plan_Expiration_Date date field
- [ ] Set both new fields editable only for Sales User and Support User
- [ ] Click Verify step in the playground challenge

### Create Picklists and Field Dependencies

- [ ] Explain what picklists and field dependencies do, and name the controlling and dependent field in each dependency.
- [ ] Create the global value set Region with values APAC, EMEA, LATAM, US and Canada.
- [ ] Create Region on Lead and Account using the global value set.
- [ ] Create Zone on Account with its 21 manually entered values.
- [ ] Make fields Read-Only for all profiles and deselect Read-Only for Sales User.
- [ ] Build the Region to Zone dependency with the correct zones for each region.
- [ ] Create Close Reason as a Picklist (Multi-Select) with 6 visible lines and the field name Close_Reason.
- [ ] Build the Stage to Close Reason dependency for Closed Won and Closed Lost, and accept the warning.
- [ ] Use Preview to test each dependency before saving.

### Create Lookup Filters

- [ ] Define a lookup filter and list what it can reference.
- [ ] Create the `Backup_Agent` lookup to User on Case, with its description and help text.
- [ ] Set the filter User: Profile: Name equals Support User.
- [ ] Make the field read-only for all profiles except Support User.
- [ ] Deselect the Close Case Layout before saving.
- [ ] Edit Contact Name on Case with the filter Contact Name: Account ID equals Field / Case: Account ID.
- [ ] Confirm the filter type is Required.

### Create Formula Fields

- [ ] I can open the formula field wizard from Object Manager > Opportunity > Fields & Relationships > New.
- [ ] I know to pick the return type before writing the formula.
- [ ] I can write `Amount * 0.1` and then wrap it in `IF( ISPICKVAL( StageName , "Closed Won") , Amount * 0.1, 0)`.
- [ ] I know why `ISPICKVAL` is used with Stage.
- [ ] I can build `TEXT( Account.Region__c ) & "/" & TEXT( Account.Zone__c )`.
- [ ] I can create the `Discount Percentage` percent field with Length 3.
- [ ] I can write `Amount * ( 1 - Discount_Percentage__c )`.
- [ ] I remember to click Check Syntax and to set field-level security to Sales User and System Administrator where required.

### Create Record Types

- [ ] I can create the Customer Account record type with the correct label, name, description, and profiles.
- [ ] I can create the Partner Account record type with the three partner profiles.
- [ ] I can assign `Account Layout` to all profiles for both record types.
- [ ] I can remove Consulting and Education from Industry for Customer Account.
- [ ] I can limit Industry to Consulting and Education for Partner Account.
- [ ] I can remove Prospect, Customer - Direct, and Customer - Channel from Type for Partner Account.

### Customize Record Pages

- [ ] Explain why Dynamic Forms is needed to move individual fields into sections.
- [ ] Recall the label and API name of both pages: Customer Account Page (`Customer_Account_Page`) and Partner Account Page (`Partner_Account_Page`).
- [ ] Name the fields in the Sales Region and Support Plan Information sections.
- [ ] Know that related lists and their columns are edited in the page layout editor.
- [ ] Remember that a saved page must still be activated and assigned to app, record type, and profiles.
- [ ] Recall that the Partner Account Page is cloned and then has two sections and Prospect Rating removed.

### Enable Account Field History Tracking

- [ ] I can state that history tracking covers up to 20 standard or custom fields per object.
- [ ] I can list what each tracked change logs: date/time, user, old value and new value.
- [ ] I can find Set History Tracking in Object Manager > Account > Fields & Relationships.
- [ ] I know the two fields tracked: Has Support Plan and Support Plan Expiration Date.
- [ ] I know to add Account History to the Account Layout below the Contacts related list.
- [ ] I know to click No when asked about overwriting users' related list customizations.
- [ ] I know that tracked history can be viewed on the related list or in History reports.

### Create Validation Rules

- [ ] Explain what a validation rule does.
- [ ] Know that validation rules affect existing and future data.
- [ ] Recall the account rule name and formula.
- [ ] Recall the opportunity rule name and formula.
- [ ] Explain why `ISPICKVAL` is used for `StageName`.
- [ ] Know the Error Location is Field for both rules.
- [ ] Use Check Syntax before saving.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **3️⃣ Lightning Experience Customization**](../03-lightning-experience-customization/README.md) · [↪️ Next **5️⃣ Notes on Changing Custom Field Types**](../05-notes-on-changing-custom-field-types/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
