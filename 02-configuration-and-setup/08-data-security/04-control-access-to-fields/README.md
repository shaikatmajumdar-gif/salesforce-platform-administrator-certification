# Control Access to Fields

> [!NOTE]
>
> Section 4 of 7 · Module [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) · original page: [Control Access to Fields](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_fields)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains field-level security (field permissions) in Salesforce. It is the second layer of the data access model, after object-level access and before record-level access. You learn why you would limit access to specific fields, how field permissions differ from page layouts, and how to set them in a single permission set. You also learn how to update one field across many permission sets in one go. The unit uses the Recruiting app example, for instance hiding a candidate's social security number from interviewers. The hands-on challenge is to create a permission set called Manage Job Applications.

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **3️⃣ Control Access to Objects**](../03-control-access-to-objects/README.md) · [↪️ Next **5️⃣ Control Access to Records**](../05-control-access-to-records/README.md)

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

### 1. Why limit access to fields

- Field permissions (field-level security) control whether a user can see and edit the value of a particular field on an object.
- They let you give users access to an object while restricting individual sensitive fields, such as a candidate's social security number, without hiding the whole object.
- Field-level security is the second piece of the security puzzle, after object-level access. Record-level access is the final piece.
- Recruiting app examples: on Position, hide minimum and maximum bonus from standard employees and interviewers. On Candidate, hide social security numbers from hiring managers and interviewers. On Job Application, make the Position and Candidate lookup fields read-only for hiring managers.

### 2. Field permissions vs. page layouts

- Page layouts only control field visibility on detail and edit pages.
- Field permissions control field visibility everywhere in the app, including related lists, list views, reports and search results.
- To be sure a user can't access a field, restrict it with field permissions for that object. No other shortcut gives the same level of protection.

### 3. Where and how to set field permissions

- You can apply field settings by modifying profiles or permission sets, or from the Field Accessibility menu in Setup.
- Salesforce recommends permission sets and permission set groups for managing field permissions, as with object permissions.
- Some field permissions are always enabled and can't be modified in permission sets or profiles.
- After setting field-level security you can create page layouts to organize fields, verify users' access by checking field accessibility, and customize search layouts. Search layouts set the fields shown in search results, in lookup dialog search results, and in the key lists on tab home pages.

### 4. Set field permissions in one permission set

- From Setup, search for and select Permission Sets in Quick Find, then click New.
- Enter a label and description (the example is Update Candidate Records) and select –None– for the license. Click Save.
- In Find Settings, search for and select the object (Candidates) and click Edit.
- Under Object Permissions, enable Read. Under Field Permissions, enable the needed field permissions, then click Save.
- In the example, interviewers get Read and Edit on the Apex and C# checkboxes. They get Read only on Hire By date and hiring manager. They get no Read or Edit on SSN, email or phone.
- You can then add the permission set to a permission set group or assign it directly to users.

### 5. Set field permissions for multiple permission sets

- Use this approach when you add a new field, or change access to existing fields, across many permission sets.
- From Setup, open User Management Settings and enable Field-Level Security for Permission Sets during Field Creation if it isn't already enabled.
- In Object Manager, select the object (Candidate), click Fields & Relationships, select the field (Job Category), and click Set Field-Level Security.
- Update the field permissions for the available custom permission sets. You can select Permission sets with object permissions to show only sets with Create, Read, Edit or Delete access on the object. Then click Save.
- Combining object, field and record-level controls gives a secure but flexible data access model.

### 6. Challenge summary

- Create a permission set with the label Manage Job Applications and API name `Manage_Job_Applications`, with license –None–.
- Enable Read and Edit object permissions on Job Application.
- Enable field permissions so assigned users can view all fields and edit all fields except Position and Candidate.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Field-level security (field permissions) | Settings that control whether a user can see and edit the value of a particular field on an object. |
| Permission set | A collection of settings and permissions that extends users' access. It is the recommended way to manage object and field permissions. |
| Permission set group | A group of permission sets that can be assigned together to users. |
| Page layout | Controls the organization and visibility of fields on detail and edit pages only. It does not secure fields elsewhere. |
| Field Accessibility | A Setup menu where you can view and apply field access settings and verify users' access to fields. |
| Search layout | Defines the fields that display in search results, lookup dialog search results, and the key lists on tab home pages. |
| Set Field-Level Security | A button on a field in Object Manager that updates the field's permissions across many permission sets at once. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why you would limit access to specific fields.
- [ ] I can explain how field permissions differ from page layouts.
- [ ] I know field settings can be set in profiles, permission sets, or Field Accessibility, and that permission sets are recommended.
- [ ] I can create a permission set and set object and field permissions.
- [ ] I can update field permissions across multiple permission sets using Set Field-Level Security.
- [ ] I know which User Management Settings option must be enabled for that.
- [ ] I know the requirements of the Manage Job Applications challenge.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which statement best describes the difference between page layouts and field permissions?

- [ ] A. Page layouts control field visibility everywhere, while field permissions only affect detail pages
- [x] **B. Page layouts only control field visibility on detail and edit pages, while field permissions control it across the whole app, including reports and search** ✅
- [ ] C. They are identical and interchangeable
- [ ] D. Field permissions only affect reports

**Answer:** B

> [!TIP]
>
> **Why:** Page layouts only affect detail and edit pages. Field permissions also apply to related lists, list views, reports and search results. The other options reverse or distort this.

### Question 2

What is the most reliable way to ensure a user cannot access a particular field?

- [ ] A. Remove it from the page layout
- [x] **B. Restrict it using field permissions** ✅
- [ ] C. Hide it from the search layout
- [ ] D. Rename the field

**Answer:** B

> [!TIP]
>
> **Why:** The unit says there are no other shortcuts that provide the same level of protection as field permissions. Removing a field from a layout still leaves it visible in reports, list views and so on.

### Question 3

Where can field-level security be set? (Select all that apply.)

- [x] **A. Profiles** ✅
- [x] **B. Permission sets** ✅
- [x] **C. The Field Accessibility menu in Setup** ✅
- [ ] D. Email templates

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Field settings can be applied by modifying profiles or permission sets, or from the Field Accessibility menu. Email templates have no role in field security.

### Question 4

What does Salesforce recommend for managing field permissions?

- [ ] A. Profiles only
- [x] **B. Permission sets and permission set groups** ✅
- [ ] C. Page layouts
- [ ] D. Manual sharing

**Answer:** B

> [!TIP]
>
> **Why:** As with object permissions, permission sets and permission set groups are recommended.

### Question 5

When creating the Update Candidate Records permission set, which license option is selected?

- [ ] A. Salesforce
- [ ] B. Salesforce Platform
- [x] **C. –None–** ✅
- [ ] D. Chatter Free

**Answer:** C

> [!TIP]
>
> **Why:** The steps say to select –None– for the license, which keeps the permission set usable with any user license.

### Question 6

In the Update Candidate Records example, which access do interviewers get on the Hire By date field?

- [ ] A. Read and Edit
- [x] **B. Read only** ✅
- [ ] C. No access
- [ ] D. Edit only

**Answer:** B

> [!TIP]
>
> **Why:** Interviewers can see Hire By date and the hiring manager name but not change them, so they get Read only.

### Question 7

Which setting must be enabled in User Management Settings so you can set field-level security on permission sets when creating a field?

- [ ] A. Enhanced Profile List Views
- [x] **B. Field-Level Security for Permission Sets during Field Creation** ✅
- [ ] C. Enable Field History
- [ ] D. Restrict Field Access

**Answer:** B

> [!TIP]
>
> **Why:** The unit instructs you to enable Field-Level Security for Permission Sets during Field Creation if it isn't already enabled.

### Question 8

You added a new field and want to update many permission sets at once. What do you do?

- [ ] A. Edit each permission set one by one
- [x] **B. In Object Manager, open the field's Fields & Relationships entry and click Set Field-Level Security** ✅
- [ ] C. Edit the page layout
- [ ] D. Create a new profile

**Answer:** B

> [!TIP]
>
> **Why:** The Set Field-Level Security button on a field lets you update field permissions for multiple permission sets in one go.

### Question 9

For the Manage Job Applications challenge, which field permissions must be set?

- [ ] A. Read and edit all fields
- [x] **B. Read all fields and edit all fields except Position and Candidate** ✅
- [ ] C. Read only on all fields
- [ ] D. Edit only Position and Candidate

**Answer:** B

> [!TIP]
>
> **Why:** Assigned users can view all fields and edit all fields, except they can't edit Position and Candidate.

### Question 10

What is the final piece of the data access model after object and field-level security?

- [ ] A. Page layouts
- [x] **B. Record-level access, specifying the individual records each user needs** ✅
- [ ] C. Search layouts
- [ ] D. Tab visibility

**Answer:** B

> [!TIP]
>
> **Why:** The unit closes by saying the final piece is specifying the individual records each user needs access to.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A, B, C |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Control Access to Fields](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_fields)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **3️⃣ Control Access to Objects**](../03-control-access-to-objects/README.md) · [↪️ Next **5️⃣ Control Access to Records**](../05-control-access-to-records/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
