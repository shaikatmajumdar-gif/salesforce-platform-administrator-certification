# View and Manage Users

> [!NOTE]
>
> Link · ~10 mins · original page: [View and Manage Users](https://help.salesforce.com/articleView?id=sf.admin_users.htm&type=5)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the Users list in Salesforce Setup, where admins view and manage all users in the org and in Experience Cloud sites and portals. It explains how to reach the list, what you can do from it (create, edit, reset passwords, search, filter, inline edit, view access summaries, export to Google Apps) and gives an overview of the user-management tasks: adding single or multiple users, editing, unlocking, deactivating (users can't be fully deleted), freezing, restricting email domains and user fields. The unit is available in Contact Manager, Essentials, Group, Professional, Enterprise, Performance, Unlimited, Developer and Database.com Editions. Customer Portal and partner portals aren't available in Database.com.

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **3️⃣ User Management**](../03-user-management/README.md) · [↪️ Next **5️⃣ Customize an Org to Support a New Business Unit**](../05-customize-an-org-to-support-a-new-business-unit/README.md)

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

### 1. Accessing the user list

- From Setup, enter `Users` in the Quick Find box, then select Users.
- The user list lets you view and manage all users in your Salesforce org and in Experience Cloud sites and portals.
- To export a list of users, create a user report (see Build a Report). The list itself doesn't export users, except the Export to Google Apps option.

### 2. What you can do from the user list

- Create one user or multiple users.
- Reset passwords for selected users.
- Edit a user.
- Search for users, but only if the Enhanced User List View setting on the User Management Settings Setup page is enabled.
- View, sort and filter user records in a list format and edit user records inline, also only if Enhanced User List View is enabled.
- Click a user's name, alias or username to open the user's detail page. There, click View Summary to see the user's assigned permissions, public groups and queues.
- Click the profile name to view or edit a profile.
- If Google Apps is enabled in your org, click Export to Google Apps to export users to Google and create Google Apps accounts.

### 3. Adding users

- Guidelines for Adding Users: understand the options for adding users and what to tell users about passwords and logging in.
- Add a Single User: suited to smaller organizations or one-at-a-time onboarding. The maximum number of users you can add depends on your Salesforce edition.
- Add Multiple Users: you can add up to 10 users at a time. Your edition determines the maximum number of users.

### 4. Editing, unlocking and deactivating

- Edit Users: change details such as username, profile, role or contact information by editing the user account. See also Considerations for Editing Users.
- Unlock Users: users get locked out when they enter incorrect login credentials too many times. Unlocking them restores access.
- Delete Users: you can't completely delete a user. You can deactivate the account so the user can't log in to Salesforce.

### 5. Access summary, freezing and email domains

- View a User's Access Summary: the User Access Summary shows a consolidated view of a user's key details, assigned permissions and tabs. You can also manage the user's permission sets, permission set groups, public groups and queues from it.
- Freeze or Unfreeze User Accounts: use freezing when you can't immediately deactivate a user, for example when the user is selected in a custom hierarchy field. Freezing stops the user logging in while you complete the deactivation steps.
- Restrict User Email Domains: define an allowlist to restrict the email domains allowed in a user's Email field.
- User Fields: the fields on the Personal Information and other personal settings pages describe a user.

### 6. Enhanced User List View

- Enhanced User List View lets you build dynamic, customized lists showing records that match specific criteria.
- It also lets you edit multiple records inline.
- It's turned on with the Enhanced User List View setting on the User Management Settings Setup page.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| User list | The Setup page (Quick Find: Users) where you view and manage all users in the org and in Experience Cloud sites and portals. |
| Enhanced User List View | A setting on User Management Settings that enables searching, sorting, filtering, custom lists and inline editing of user records. |
| View Summary | A button on a user's detail page that shows the user's assigned permissions, public groups and queues. |
| User Access Summary | A consolidated view of a user's key details, permissions and tabs, from which you can manage permission sets, permission set groups, public groups and queues. |
| Deactivate | The way to stop a user logging in, since users can't be completely deleted. |
| Freeze | Temporarily prevents a user from logging in while you complete the steps needed to deactivate them. |
| Email domain allowlist | A list of the email domains allowed in a user's Email field. |
| Export to Google Apps | An option, available when Google Apps is enabled, that exports users to Google and creates Google Apps accounts. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can navigate to the user list via Quick Find.
- [ ] I know which features need Enhanced User List View: search, sort, filter, inline edit.
- [ ] I know the actions available from the user list.
- [ ] I know I can add up to 10 users at a time, within my edition's limit.
- [ ] I know users can't be deleted, only deactivated.
- [ ] I know when and why to freeze an account.
- [ ] I know how to view a user's access summary and permissions.
- [ ] I know to use reports to export user lists.
- [ ] I know how to restrict email domains with an allowlist.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How do you reach the user list in Setup?

- [x] **A. Enter Users in the Quick Find box and select Users** ✅
- [ ] B. Enter Profiles in Quick Find and select Users
- [ ] C. Open App Launcher and search Users
- [ ] D. Go to Reports and select Users

**Answer:** A

> [!TIP]
>
> **Why:** From Setup you enter Users in the Quick Find box, then select Users.

### Question 2

Which capabilities require the Enhanced User List View setting to be enabled? (Select all that apply.)

- [x] **A. Searching for users** ✅
- [x] **B. Sorting and filtering user records in a list** ✅
- [x] **C. Editing user records inline** ✅
- [ ] D. Creating a single user

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Search, list view sort/filter and inline editing depend on Enhanced User List View. Creating users is available regardless.

### Question 3

Can you completely delete a user in Salesforce?

- [ ] A. Yes, from the user list with Delete
- [ ] B. Yes, but only in Developer Edition
- [x] **C. No, you can only deactivate the user** ✅
- [ ] D. No, you can only freeze the user permanently

**Answer:** C

> [!TIP]
>
> **Why:** Users can't be completely deleted. Deactivating the account stops them logging in.

### Question 4

What is the maximum number of users you can add at one time with Add Multiple Users?

- [ ] A. 1
- [x] **B. 10** ✅
- [ ] C. 50
- [ ] D. 100

**Answer:** B

> [!TIP]
>
> **Why:** You can quickly add up to 10 users at a time, subject to the maximum your edition allows.

### Question 5

Why would you freeze a user account?

- [ ] A. To delete the user's data
- [x] **B. To block login while you complete steps to deactivate, for example when the user is in a custom hierarchy field** ✅
- [ ] C. To reset the user's password
- [ ] D. To change the user's profile

**Answer:** B

> [!TIP]
>
> **Why:** Freezing prevents login when you can't immediately deactivate, such as when the user is selected in a custom hierarchy field.

### Question 6

Where can you see a user's assigned permissions, public groups and queues from the user list?

- [ ] A. Click the profile name
- [x] **B. Open the user's detail page and click View Summary** ✅
- [ ] C. Click Export to Google Apps
- [ ] D. Run the Enhanced User List View

**Answer:** B

> [!TIP]
>
> **Why:** Click the name, alias or username to open the detail page, then click View Summary.

### Question 7

What is the recommended way to export a list of users?

- [x] **A. Create a user report** ✅
- [ ] B. Click Export to Google Apps
- [ ] C. Use the Unlock Users page
- [ ] D. Freeze the accounts

**Answer:** A

> [!TIP]
>
> **Why:** To export a list of users, you create user reports. Export to Google Apps is only for creating Google accounts.

### Question 8

Why might a user be unable to log in and need to be unlocked?

- [ ] A. They were added with Add Multiple Users
- [x] **B. They entered incorrect login credentials too many times** ✅
- [ ] C. Their email domain was added to the allowlist
- [ ] D. Their profile was viewed

**Answer:** B

> [!TIP]
>
> **Why:** Too many incorrect login attempts lock users out. Unlocking restores access.

### Question 9

What does the Restrict User Email Domains feature do?

- [ ] A. Blocks all emails from Salesforce
- [x] **B. Defines an allowlist of email domains permitted in a user's Email field** ✅
- [ ] C. Deletes users with external emails
- [ ] D. Freezes users from other domains

**Answer:** B

> [!TIP]
>
> **Why:** You define an allowlist to restrict the domains allowed in the Email field.

### Question 10

Which of these can you manage from the User Access Summary? (Select all that apply.)

- [x] **A. Permission sets** ✅
- [x] **B. Permission set groups** ✅
- [x] **C. Public groups** ✅
- [x] **D. Queues** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The summary shows key details, permissions and tabs, and lets you manage permission sets, permission set groups, public groups and queues.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A, B, C |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A, B, C, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [View and Manage Users](https://help.salesforce.com/articleView?id=sf.admin_users.htm&type=5)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **3️⃣ User Management**](../03-user-management/README.md) · [↪️ Next **5️⃣ Customize an Org to Support a New Business Unit**](../05-customize-an-org-to-support-a-new-business-unit/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
