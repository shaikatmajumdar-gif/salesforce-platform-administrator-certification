# Enable Account Field History Tracking

> [!NOTE]
>
> Section 7 of 8 · Project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · original page: [Enable Account Field History Tracking](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/account-field-history-tracking)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short hands-on project (about 10 minutes, +100 points challenge). VP of Support Noah Larkin wants to know which accounts are marked as having support plans each week, and which accounts lack a support plan expiration date. You enable field history tracking on the Account object for two fields (`Has Support Plan` and `Support Plan Expiration Date`), then add the Account History related list to the Account page layout so the tracked changes show on records such as Edge Communications. It is followed by a last project step on validation rules.

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **6️⃣ Customize Record Pages**](../06-customize-record-pages/README.md) · [↪️ Next **8️⃣ Create Validation Rules**](../08-create-validation-rules/README.md)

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

### 1. What field history tracking does

- Field history tracking lets you track changes on up to 20 standard or custom fields on an object.
- For each tracked change it logs the date and time of the change, the user who made it, and the old and new values.
- You can view the history on a record's History related list or through History reports.
- In this project the business need is to see which accounts are marked as having support plans and which have no support plan expiration date.

### 2. Enable tracking on Account

- From Setup, click Object Manager and select Account.
- Select Fields & Relationships, then click Set History Tracking.
- Select Enable Account History.
- Select the two fields to track: `Has Support Plan` and `Support Plan Expiration Date`.
- Click Save.

### 3. Add the Account History related list to the page layout

- From the App Launcher, find and select Sales, click the Accounts tab, choose the All Accounts list view, and open Edge Communications.
- From the Setup menu, select Edit Object. The Account object detail page opens in a new browser tab.
- Click Page Layouts, then Account Layout.
- In the palette, click Related Lists. Drag Account History onto the layout and drop it below the Contacts related list.
- Click Save. When asked whether to overwrite users' related list customizations, click No.
- Close the current tab, go back to the Edge Communications record, and refresh. The new Account History related list appears.

### 4. Next step and resources

- The last step of the project uses validation rules to help Noah make sure the team supplies the necessary information.
- Resources: Salesforce Help articles 'Field History Tracking' and 'Track Field History for Standard Objects'.
- The project is completed in your own hands-on org, and the challenge is worth +100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Field history tracking | A feature that logs changes to up to 20 standard or custom fields on an object, recording date and time, user, and old and new values. |
| Account History related list | A related list on the account record page that shows the tracked field changes. You must add it to the page layout. |
| Set History Tracking | The button under Fields & Relationships in Object Manager where you enable history and choose the fields to track. |
| History report | A report that lets you view tracked field history data outside the record page. |
| Page layout | The configuration that controls which fields and related lists appear on a record page. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state that history tracking covers up to 20 standard or custom fields per object.
- [ ] I can list what each tracked change logs: date/time, user, old value and new value.
- [ ] I can find Set History Tracking in Object Manager > Account > Fields & Relationships.
- [ ] I know the two fields tracked: Has Support Plan and Support Plan Expiration Date.
- [ ] I know to add Account History to the Account Layout below the Contacts related list.
- [ ] I know to click No when asked about overwriting users' related list customizations.
- [ ] I know that tracked history can be viewed on the related list or in History reports.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How many standard or custom fields can you track per object with field history tracking?

- [ ] A. 5
- [ ] B. 10
- [x] **C. 20** ✅
- [ ] D. Unlimited

**Answer:** C

> [!TIP]
>
> **Why:** Field history tracking supports up to 20 standard or custom fields on an object.

### Question 2

Which information is logged for each tracked field change? (Select all that apply.)

- [x] **A. Date and time of the change** ✅
- [x] **B. The user who made the change** ✅
- [x] **C. Old and new values** ✅
- [ ] D. The user's IP address

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Tracking logs the date and time, the user, and the old and new values. IP address is not part of it.

### Question 3

Where do you click to enable history tracking for Account fields?

- [x] **A. Setup > Object Manager > Account > Fields & Relationships > Set History Tracking** ✅
- [ ] B. Setup > Process Automation > Flow
- [ ] C. Setup > Object Manager > Account > Validation Rules
- [ ] D. App Launcher > Sales > Accounts > New

**Answer:** A

> [!TIP]
>
> **Why:** Set History Tracking is in Fields & Relationships for the object in Object Manager.

### Question 4

Which two Account fields are tracked in this project?

- [ ] A. Account Name and Industry
- [x] **B. Has Support Plan and Support Plan Expiration Date** ✅
- [ ] C. Annual Revenue and Rating
- [ ] D. Phone and Website

**Answer:** B

> [!TIP]
>
> **Why:** Noah needs to see support plan status and expiration date, so those two fields are tracked.

### Question 5

After enabling tracking, why do you still need to edit the page layout?

- [ ] A. Tracking does not work until the layout is saved
- [x] **B. The Account History related list is not on the layout by default, so it must be added to be visible on records** ✅
- [ ] C. To make the fields required
- [ ] D. To increase the 20 field limit

**Answer:** B

> [!TIP]
>
> **Why:** The history data is logged once enabled, but the Account History related list must be added to the layout to see it on the record.

### Question 6

Where should you drop the Account History related list on the Account Layout in this project?

- [ ] A. Above the Highlights panel
- [x] **B. Below the Contacts related list** ✅
- [ ] C. In the Fields section
- [ ] D. Below the Opportunities field

**Answer:** B

> [!TIP]
>
> **Why:** The instructions say to drag it onto the layout and drop it below the Contacts related list.

### Question 7

When prompted to overwrite users' related list customizations after saving the layout, what do you choose?

- [ ] A. Yes
- [x] **B. No** ✅
- [ ] C. Cancel the save
- [ ] D. Delete the layout

**Answer:** B

> [!TIP]
>
> **Why:** The project instructs you to click No so users' own related list customizations are kept.

### Question 8

Besides the History related list, how else can tracked changes be viewed?

- [x] **A. History reports** ✅
- [ ] B. Debug logs
- [ ] C. Flow Builder
- [ ] D. Event Monitoring only

**Answer:** A

> [!TIP]
>
> **Why:** The unit states history can be viewed on a record's History related list or through History reports.

### Question 9

What is the final step of the larger project after this unit?

- [ ] A. Creating a Flow
- [x] **B. Working with validation rules so the team supplies necessary information** ✅
- [ ] C. Creating a report type
- [ ] D. Deploying with change sets

**Answer:** B

> [!TIP]
>
> **Why:** The unit ends by pointing to the last step, which uses validation rules.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A, B, C |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Enable Account Field History Tracking](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/account-field-history-tracking)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **6️⃣ Customize Record Pages**](../06-customize-record-pages/README.md) · [↪️ Next **8️⃣ Create Validation Rules**](../08-create-validation-rules/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
