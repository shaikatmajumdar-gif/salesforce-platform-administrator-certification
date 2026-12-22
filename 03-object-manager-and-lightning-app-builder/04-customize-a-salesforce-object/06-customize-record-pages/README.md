# Customize Record Pages

> [!NOTE]
>
> Section 6 of 8 · Project [Customize a Salesforce Object](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object) · original page: [Customize Record Pages](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-account-page-layouts)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you customize Account record pages for AW Computing. Noah Larkin (VP of Services) wants sales-related fields removed from partner accounts. Allison Wheeler wants the new account fields organized into separate sections. You use the Lightning App Builder (with Dynamic Forms) to control fields and sections, and the page layout editor to control related lists. You then activate the Customer Account Page, clone it into a Partner Account Page, remove the sales-related fields, and assign each page to its record type.

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **5️⃣ Create Record Types**](../05-create-record-types/README.md) · [↪️ Next **7️⃣ Enable Account Field History Tracking**](../07-enable-account-field-history-tracking/README.md)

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

### 1. The Rundown: the problem and the tools

- Noah Larkin's Consulting team uses accounts for consulting partners, but sales-related fields don't apply to them, so those fields must be removed for partner accounts.
- Allison Wheeler wants the new account fields (sales region and support plan) organized into different sections instead of all sitting together in the top section of the record detail page.
- Both requests are solved by combining the Lightning App Builder and page layouts, which together control the fields, sections, related lists, and buttons users see when they view or edit a record.

### 2. Adjust the fields on the page (Lightning App Builder and Dynamic Forms)

- Open the page: App Launcher > Sales > Accounts tab > All Accounts list view > Edge Communications > Setup menu > Edit Page. This opens the Lightning App Builder.
- In page properties, set the Label to `Customer Account Page` and the API Name to `Customer_Account_Page`.
- On the Details tab, click the Record Detail component and click Upgrade Now in the property pane to upgrade to Dynamic Forms. Dynamic Forms lets you add, remove, and place individual fields instead of showing them in a single block. Click Next, select Account Layout, then click Finish.
- From the Fields tab of the palette, drag a Field Section component just above the Additional Information section and set its Custom Label to `Sales Region`. Add a second Field Section below it labeled `Support Plan Information`.
- Move fields from Account Information: Region goes in the left column and Zone in the right column of Sales Region. Has Support Plan goes in the left column and Support Plan Expiration Date in the right column of Support Plan Information.
- To make the sections more visible, drag both sections above the Activity and Chatter tabs in the right-hand region of the page.
- To make Prospect Rating required, click the field in the Account Information section and select the Required radio button in the property pane.
- Click Save, then Not Yet. Saving a page for the first time does not push the customizations to users. You must activate the page for users to see it.

### 3. Customize related lists (page layout editor)

- To make a related list available to the page in the Lightning App Builder, or to adjust related list columns, you must use the page layout editor, not the App Builder.
- Click Back in the App Builder to return to the Edge Communications record, then Setup menu > Edit Object > Page Layouts > Account Layout.
- In the Contacts related list, click the wrench on the gray bar, select Do Not Call from Available Fields, click Add, then OK.
- Move the Opportunities related list above Contacts by dragging its gray bar.
- Click Save, then Save again in the Save page layout changes? confirmation dialog.

### 4. Activate the Customer Account Page

- From Setup Home, enter App Builder in Quick Find, select Lightning App Builder, and click Edit next to Customer Account Page.
- Click Activation, then the App, Record Type, and Profile tab, then Assign to Apps, Record Types, and Profiles.
- Assign the page to the Sales app and click Next. Leave Form Factor as Desktop and phone and click Next.
- Select the Customer Account record type and click Next. Select both the Sales User and Support User profiles and click Next.
- Review the assignments, then click Save.

### 5. Create a Partner Account Page

- In the Lightning App Builder, click Back, then click Clone next to Customer Account Page.
- Set the label to `Partner Account Page` and the API Name to `Partner_Account_Page`.
- On the Details tab, delete the Sales Region section and the Support Plan Information section. This removes Region, Zone, Has Support Plan, and Support Plan Expiration Date from the page. Also delete the Prospect Rating field from the Account Information section.
- Click Save, then Activate. Use the App, Record Type, and Profile tab and Assign to Apps, Record Types, and Profiles.
- Assign to the Sales app, keep Desktop and phone, select the Partner Account record type, select both the Sales User and Support User profiles, review, and Save.
- The next step in the larger project is enabling field history tracking.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning App Builder | The point-and-click tool for building and customizing Lightning pages, including record pages. |
| Dynamic Forms | A Lightning App Builder feature that lets you add, remove, and place individual fields and sections on a record page rather than showing them in one Record Detail block. |
| Field Section component | A Dynamic Forms component with a Custom Label that groups fields into sections on the record page. |
| Page layout editor | The tool used to manage related lists, related list columns, and other layout elements; needed to make related lists available to the Lightning App Builder page. |
| Activation | The step that assigns a Lightning page to apps, record types, and profiles so users actually see it. |
| Record type | A setting that allows different pages and processes per category of record, such as Customer Account and Partner Account. |
| Clone | Copies an existing Lightning page so you can modify the copy, as done to create the Partner Account Page. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why Dynamic Forms is needed to move individual fields into sections.
- [ ] Recall the label and API name of both pages: Customer Account Page (`Customer_Account_Page`) and Partner Account Page (`Partner_Account_Page`).
- [ ] Name the fields in the Sales Region and Support Plan Information sections.
- [ ] Know that related lists and their columns are edited in the page layout editor.
- [ ] Remember that a saved page must still be activated and assigned to app, record type, and profiles.
- [ ] Recall that the Partner Account Page is cloned and then has two sections and Prospect Rating removed.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Why did you click Upgrade Now on the Record Detail component?

- [x] **A. To convert the page to Dynamic Forms so individual fields and sections can be placed anywhere** ✅
- [ ] B. To activate the page for users
- [ ] C. To add related lists to the page
- [ ] D. To clone the page

**Answer:** A

> [!TIP]
>
> **Why:** Upgrading to Dynamic Forms lets you add, remove, and arrange individual fields and sections. It does not activate the page, add related lists, or clone it.

### Question 2

After saving a Lightning page for the first time, users see the changes immediately.

- [ ] A. True
- [x] **B. False** ✅

**Answer:** B

> [!TIP]
>
> **Why:** First-time saves don't push customizations to users. You must activate the page and assign it.

### Question 3

Where do you add the Do Not Call column to the Contacts related list?

- [ ] A. In the Lightning App Builder property pane
- [x] **B. In the page layout editor using the wrench on the related list's gray bar** ✅
- [ ] C. In Object Manager > Fields & Relationships
- [ ] D. In the Dynamic Forms Field Section

**Answer:** B

> [!TIP]
>
> **Why:** Related list columns and availability are managed in the page layout editor. The App Builder can't change them.

### Question 4

Which fields go in the Sales Region section?

- [x] **A. Region and Zone** ✅
- [ ] B. Has Support Plan and Support Plan Expiration Date
- [ ] C. Prospect Rating and Region
- [ ] D. Zone and Support Plan Expiration Date

**Answer:** A

> [!TIP]
>
> **Why:** Region and Zone go in Sales Region. The two support plan fields go in Support Plan Information.

### Question 5

How do you make Prospect Rating required on the page?

- [x] **A. Select the field and choose the Required radio button in the property pane** ✅
- [ ] B. Delete the field
- [ ] C. Move it to a Field Section
- [ ] D. Clone the page

**Answer:** A

> [!TIP]
>
> **Why:** In Dynamic Forms, selecting the field shows a property pane with a Required option.

### Question 6

Which assignments were chosen when activating the Customer Account Page? Select all that apply.

- [x] **A. Sales app** ✅
- [x] **B. Customer Account record type** ✅
- [x] **C. Sales User and Support User profiles** ✅
- [ ] D. Partner Account record type

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Customer page is assigned to the Sales app, the Customer Account record type, and both profiles. Partner Account is used for the cloned Partner page.

### Question 7

What is the most efficient way to create the Partner Account Page?

- [x] **A. Clone the Customer Account Page, rename it, and remove sales-related fields and sections** ✅
- [ ] B. Build it from scratch
- [ ] C. Edit the Customer Account Page directly
- [ ] D. Delete the Customer Account Page

**Answer:** A

> [!TIP]
>
> **Why:** Cloning keeps the existing layout, so you only rename it (Partner_Account_Page) and delete the sections and Prospect Rating.

### Question 8

Which items are removed from the Partner Account Page? Select all that apply.

- [x] **A. Sales Region section** ✅
- [x] **B. Support Plan Information section** ✅
- [x] **C. Prospect Rating field** ✅
- [ ] D. Opportunities related list

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The two sections (which hold Region, Zone, Has Support Plan, and Support Plan Expiration Date) and Prospect Rating are removed. The Opportunities related list is untouched.

### Question 9

Where were the new Sales Region and Support Plan Information sections moved to increase visibility?

- [x] **A. Above the Activity and Chatter tabs in the right-hand region** ✅
- [ ] B. To the bottom of the Details tab
- [ ] C. Into the page layout
- [ ] D. Into the Related tab

**Answer:** A

> [!TIP]
>
> **Why:** They were dragged above the Activity and Chatter tabs so they aren't buried in the record details.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | A, B, C |
| 7 | A |
| 8 | A, B, C |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Customize Record Pages](https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/create-account-page-layouts)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize a Salesforce Object**](../README.md) · [⬅️ Previous **5️⃣ Create Record Types**](../05-create-record-types/README.md) · [↪️ Next **7️⃣ Enable Account Field History Tracking**](../07-enable-account-field-history-tracking/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
