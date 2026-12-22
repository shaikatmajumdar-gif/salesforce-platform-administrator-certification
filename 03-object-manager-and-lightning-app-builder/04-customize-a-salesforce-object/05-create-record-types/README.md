# Create Record Types

> [!NOTE]
>
> Section 5 of 8 · Project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · original page: [Create Record Types](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-record-types)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> In this unit you create two account record types, Customer Account and Partner Account, in the Account object. You then restrict the Industry and Type picklist values for each record type. Record types control which business processes, page layouts, and picklist values users can access. Noah Larkin's Consulting Team should see only customer accounts, and partner users should pick Consulting or Education instead of scrolling a long Industry list. This unit also lays the groundwork for custom record pages in the next step of the project.

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **4️⃣ Create Formula Fields**](../04-create-formula-fields/README.md) · [↪️ Next **6️⃣ Customize Record Pages**](../06-customize-record-pages/README.md)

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

### 1. Why record types matter

- Record types determine the business processes, page layouts, and picklist values that users have access to.
- In this scenario they keep customer accounts and partner accounts separate for Noah's Consulting Team.
- They also shorten the Industry picklist so partners can simply choose Consulting or Education.

### 2. Create the Customer Account record type

- In Setup, click Object Manager, select Account, then go to Record Types and click New.
- Existing Record Type: `Master`. Record Type Label: `Customer Account`. Record Type Name: `Customer_Account`. Description: `For customers and prospects`. Active is selected.
- In the Make Available column header, deselect the checkbox so no profile is selected. Then select only Sales User and System Administrator.
- Click Next, keep Apply one layout to all profiles selected, choose `Account Layout` from the Select Page Layout list, and click Save.

### 3. Edit Industry for Customer Account

- In the Industry field's Action column, click Edit.
- In Selected Values, hold Ctrl/Command and select Consulting and Education.
- Click the Remove arrow, then Save. Customer accounts no longer offer Consulting or Education.

### 4. Create the Partner Account record type

- While still on the Account object in Object Manager, select Record Types and click New.
- Existing Record Type: `Master`. Record Type Label: `Partner Account`. Record Type Name: `Partner_Account`. Description: `For consulting partners`. Active is selected.
- In Make Available, select Partner App Subscription User, Partner Community Login User, and Partner Community User.
- Click Next, keep Apply one layout to all profiles, choose `Account Layout`, and click Save.

### 5. Edit Industry and Type for Partner Account

- For Industry, click Edit. Hold Shift and select the first and last values to select everything. Then hold Ctrl/Command and click Consulting and Education to deselect them.
- Click the Remove arrow so Consulting and Education are the only Selected Values left, then Save.
- For Type, click Edit and remove Prospect, Customer - Direct, and Customer - Channel using Ctrl/Command-click and Remove, then Save.
- The remaining Type values are Channel Partner/Reseller, Installation Partner, Technology Partner, and Other.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Record type | A configuration that determines the business processes, page layouts, and picklist values available to users. |
| Master | The existing record type used as the base when creating a new record type, giving access to all picklist values. |
| Make Available | The column on the record type setup page where you choose which profiles can use the record type. |
| Page layout | The arrangement of fields and related lists on a record. Here both record types use `Account Layout`. |
| Picklist values | The selectable options in a picklist field such as Industry or Type. These can be limited per record type. |
| Object Manager | The Setup area for customizing objects, including their fields, record types, and layouts. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can create the Customer Account record type with the correct label, name, description, and profiles.
- [ ] I can create the Partner Account record type with the three partner profiles.
- [ ] I can assign `Account Layout` to all profiles for both record types.
- [ ] I can remove Consulting and Education from Industry for Customer Account.
- [ ] I can limit Industry to Consulting and Education for Partner Account.
- [ ] I can remove Prospect, Customer - Direct, and Customer - Channel from Type for Partner Account.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What do record types determine for users?

- [x] **A. Business processes, page layouts, and picklist values** ✅
- [ ] B. Only the object's API name
- [ ] C. Only the sharing rules
- [ ] D. Only the user's login hours

**Answer:** A

> [!TIP]
>
> **Why:** Record types control the business processes, page layouts, and picklist values users can access.

### Question 2

Which profiles are made available for the Customer Account record type?

- [x] **A. Sales User and System Administrator** ✅
- [ ] B. Partner Community User and Partner Community Login User
- [ ] C. Partner App Subscription User only
- [ ] D. All profiles

**Answer:** A

> [!TIP]
>
> **Why:** You first deselect the header checkbox to clear all profiles, then select only Sales User and System Administrator. The partner profiles belong to Partner Account.

### Question 3

Which Industry values are removed for Customer Account?

- [x] **A. Consulting and Education** ✅
- [ ] B. All values except Consulting and Education
- [ ] C. Prospect and Customer - Direct
- [ ] D. None

**Answer:** A

> [!TIP]
>
> **Why:** Customer Account users shouldn't see the partner-specific Consulting and Education values.

### Question 4

What should the Partner Account Industry picklist contain?

- [x] **A. Only Consulting and Education** ✅
- [ ] B. Every value except Consulting and Education
- [ ] C. Only Prospect
- [ ] D. Only Other

**Answer:** A

> [!TIP]
>
> **Why:** All other values are removed so partners simply choose Consulting or Education.

### Question 5

Which Type values should remain for Partner Account?

- [x] **A. Channel Partner/Reseller** ✅
- [x] **B. Installation Partner** ✅
- [x] **C. Technology Partner** ✅
- [ ] D. Customer - Direct
- [x] **E. Other** ✅

**Answer:** A, B, C, E

> [!TIP]
>
> **Why:** Prospect, Customer - Direct, and Customer - Channel are removed. The partner-related values and Other remain.

### Question 6

Which Record Type Name (API name) is used for the partner record type?

- [x] **A. Partner_Account** ✅
- [ ] B. Partner Account
- [ ] C. PartnerAccount__c
- [ ] D. Partner-Account

**Answer:** A

> [!TIP]
>
> **Why:** The name is `Partner_Account`. API names use underscores instead of spaces.

### Question 7

Which page layout is assigned to both new record types?

- [x] **A. Account Layout** ✅
- [ ] B. Contact Layout
- [ ] C. Opportunity Layout
- [ ] D. A new blank layout

**Answer:** A

> [!TIP]
>
> **Why:** Both use Apply one layout to all profiles with `Account Layout` selected.

### Question 8

How do you select all Industry values and then keep only Consulting and Education for Partner Account?

- [x] **A. Shift-select first and last values, Ctrl/Command-click Consulting and Education to deselect them, then click Remove** ✅
- [ ] B. Ctrl-click Consulting and Education, then click Remove
- [ ] C. Delete the Industry field
- [ ] D. Click Save without changes

**Answer:** A

> [!TIP]
>
> **Why:** Shift selects the whole range. Deselecting Consulting and Education means Remove takes out everything else.

### Question 9

Why do you deselect the checkbox in the Make Available column header for Customer Account?

- [x] **A. To clear all pre-selected profiles before choosing only the required ones** ✅
- [ ] B. To make the record type inactive
- [ ] C. To delete the Master record type
- [ ] D. To apply a different page layout

**Answer:** A

> [!TIP]
>
> **Why:** Deselecting the header clears every profile so you can select just Sales User and System Administrator.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A, B, C, E |
| 6 | A |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Record Types](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-record-types)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **4️⃣ Create Formula Fields**](../04-create-formula-fields/README.md) · [↪️ Next **6️⃣ Customize Record Pages**](../06-customize-record-pages/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
