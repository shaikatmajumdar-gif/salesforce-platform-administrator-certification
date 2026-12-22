# Add New Users

> [!NOTE]
>
> Section 1 of 2 · Module [User Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt) · original page: [Add New Users](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt/lex_implementation_user_setup_mgmt_adding_users-hoc)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains what a Salesforce user is and how an admin adds and manages users. You learn what a user account contains (username, email, name, alias, nickname, license, profile, optional role), the key terms (username, user license, profile, role, alias), the guidelines for adding users, and how to add one user or up to 10 at a time. It also covers freezing a user to block login, deactivating a user to free the license, and using the User Access Summary to see what a user can access. The hands-on challenge has you create a user with the Salesforce license and the Minimum Access - Salesforce profile.

---
---

[↩️ Back to **User Management**](../README.md) · [↪️ Next **2️⃣ Control What Your Users Can Access**](../02-control-what-your-users-can-access/README.md)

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

### 1. What is a user?

- A user is anyone who logs in to Salesforce. Internal users are employees such as sales reps, managers and IT specialists. External users are customers, prospects and partners who access Experience Cloud sites.
- Every user has a user account. The account identifies the user, and its settings determine which features and records the user can access.
- A user account contains at least: Username, Email Address, First Name (optional), Last Name, Alias, Nickname, License, Profile and Role (optional).
- You view and manage users from the Users page in Setup. From the list you can create one or more users, reset passwords for selected users, open a user's detail page (click the name, alias or username), edit user details, and log in as a user if the system permission is enabled or the user has granted you login access.

### 2. Key terms: username, license, profile, role, alias

- Username: formatted like an email address and unique across all of Salesforce. It can be the user's email address if that is unique. It does not have to be a real email address.
- User license: determines which features a user can access. For example, the standard Salesforce license gives access to standard Salesforce features and Chatter. A Chatter Free license gives Chatter access without letting the user see Salesforce data. The license determines which profiles are available.
- Profile: each user has exactly one profile that defines default settings. The recommended approach is to give users the Minimum Access - Salesforce profile and then grant permissions with permission sets and permission set groups.
- Permission sets hold user, object and field permissions, custom permissions, connected app access, Apex class access, Visualforce page access and tab settings. Profiles hold default record types, default assigned apps, page layout assignments, login hours and login IP ranges.
- Role: determines what a user can see based on their position in the role hierarchy. Users at the top see data owned by users below them. Lower users cannot see data owned by users above them or in other branches unless sharing rules grant access. Roles are optional, and each user can have only one. They are available only in Professional, Enterprise, Unlimited, Performance and Developer editions. You can assign roles at any time.
- Alias: a short name that identifies the user on list pages, reports and other places where the full name does not fit. By default it is the first letter of the first name plus the first four letters of the last name.

### 3. Guidelines for adding users

- Each username must be unique across all of Salesforce, and must be in email-address format (for example jdoe@domain.com).
- Users can have the same email address across organizations. Only the username must be globally unique.
- Users must change their password the first time they log in.
- The login link in the sign-in email can be used only once. If a user follows the link and does not set a password, the admin must reset the password before the user can log in.
- The maximum number of users you can add depends on your Salesforce edition and the number of user licenses you purchased.

### 4. Adding users

- From Setup, enter Users in Quick Find and select Users.
- Click New User to add one user, or Add Multiple Users to add up to 10 users at a time.
- Enter each user's name, email address and a unique username in email format. By default the username equals the email address, but you can overwrite it.
- Select the user license first, because it determines which profiles are available, then select a profile.
- Select Generate password and notify user immediately to email a login name and temporary password to each new user, then click Save.
- User management is ongoing, not a one-time task.

### 5. Freezing a user

- To freeze: Setup > Users > click the username > click Freeze. This prevents the user from logging in.
- Use it when an account may be compromised, or when a user has left and you have cleanup to do before deactivating them.
- Freezing does not free the user's license. The license stays in use in your org.

### 6. Deactivating a user

- To deactivate: Setup > Users > click Edit next to the user's name > deselect the Active checkbox > Save.
- Deactivating prevents login and makes the user license available again, so deactivate users who leave the company.
- You can deactivate users but cannot delete them. Deletion could leave orphaned records and lose critical business information, so deactivation preserves the user's records and data.

### 7. Seeing what a user can access

- On the user's detail page, click View Summary to open the User Access Summary.
- Use its tabs to see assigned permissions and the public groups or queues the user belongs to.
- To find which profile, permission set or permission set group grants a given permission, use the permission's row-level action and click Access Granted By.

### 8. Challenge steps

- Create a new Trailhead Playground for this module. Reusing an org can cause the challenge check to fail.
- Check Setup > Company Settings > Company Information > User Licenses for one remaining Salesforce license. If both are used, deactivate a user.
- Setup > Users > New User. Enter first and last name, Alias `testuser`, your email, and Username `<YourInitials>_testuser_<YYYYMMDD>@example.com`.
- Set License to Salesforce, Profile to Minimum Access - Salesforce, Role to Western Sales Team, then Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| User | Anyone who logs in to Salesforce, including employees and external users such as customers and partners. |
| User account | The record that identifies a user. Its settings determine the features and records the user can access. |
| Username | A login name in email-address format that must be unique across all of Salesforce. It need not be a real email address. |
| User license | Determines which features a user can access and which profiles are available to them. |
| Profile | Defines a user's default settings. Each user has one. The recommended starting point is Minimum Access - Salesforce, with permission sets added. |
| Permission set | A collection of permissions, such as object, field and user permissions, used to grant users extra access beyond their profile. |
| Role | An optional setting, one per user, that places the user in the role hierarchy and controls record visibility. |
| Alias | A short name that identifies a user where the full name doesn't fit. By default, the first letter of the first name plus the first four letters of the last name. |
| Freeze | Blocks a user from logging in without releasing their user license. |
| Deactivate | Deselecting Active. It blocks login and frees the user license. Users cannot be deleted. |
| User Access Summary | A view on the user detail page showing the user's permissions and the public groups and queues they belong to. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can list the fields every user account contains and which are optional.
- [ ] I know a username must be email-formatted and unique across all Salesforce, while email addresses can repeat across orgs.
- [ ] I can add one user (New User) or up to 10 (Add Multiple Users) and explain why the license is chosen before the profile.
- [ ] I know users must change their password at first login and the login link works once.
- [ ] I can explain the difference between freezing and deactivating, and why users can't be deleted.
- [ ] I can explain why Minimum Access - Salesforce plus permission sets is recommended.
- [ ] I can describe roles and how the role hierarchy affects data visibility.
- [ ] I can find a user's permissions and what grants them with the User Access Summary.
- [ ] I can complete the challenge: Salesforce license, Minimum Access - Salesforce profile, Western Sales Team role.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the maximum number of users you can add at once with Add Multiple Users?

- [ ] A. 5
- [x] **B. 10** ✅
- [ ] C. 25
- [ ] D. 100

**Answer:** B

> [!TIP]
>
> **Why:** Add Multiple Users lets you add up to 10 users at a time. Use New User for a single user.

### Question 2

Which statements about usernames are true?

- [x] **A. They must be unique across all of Salesforce** ✅
- [x] **B. They must be formatted like an email address** ✅
- [ ] C. They must be a real, working email address
- [ ] D. They must be unique only within your org

**Answer:** A, B

> [!TIP]
>
> **Why:** Usernames must be globally unique and in email format. They don't have to be real email addresses, and uniqueness is across all Salesforce, not just your org.

### Question 3

What is the key difference between freezing and deactivating a user?

- [ ] A. Freezing deletes the user's records
- [x] **B. Deactivating makes the user license available again, but freezing does not** ✅
- [ ] C. Freezing allows login, but deactivating does not
- [ ] D. Deactivating is only possible in Developer Edition

**Answer:** B

> [!TIP]
>
> **Why:** Both prevent login. Only deactivation frees the user license, so deactivate users who leave the company.

### Question 4

Why can't you delete a user in Salesforce?

- [ ] A. Deletion is a paid feature
- [x] **B. Deleting could cause orphaned records and loss of business information** ✅
- [ ] C. Deleted users can still log in
- [ ] D. Only Salesforce Support can delete users

**Answer:** B

> [!TIP]
>
> **Why:** Users are deactivated instead of deleted so their records and data are preserved and not orphaned.

### Question 5

A user has clicked the one-time login link in the welcome email but never set a password. What must you do?

- [ ] A. Nothing, the link works again
- [x] **B. Reset their password so they can log in** ✅
- [ ] C. Create a new username
- [ ] D. Freeze the account

**Answer:** B

> [!TIP]
>
> **Why:** The login link can be used only once. If no password was set, the admin must reset the password.

### Question 6

Which profile does Salesforce recommend you assign, with access then granted via permission sets and permission set groups?

- [ ] A. Standard User
- [ ] B. System Administrator
- [x] **C. Minimum Access - Salesforce** ✅
- [ ] D. Chatter Free User

**Answer:** C

> [!TIP]
>
> **Why:** The recommended approach is the Minimum Access - Salesforce profile plus permission sets or permission set groups for needed permissions.

### Question 7

By default, what is the alias for a user named Jane Doe?

- [x] **A. jdoe** ✅
- [ ] B. janed
- [ ] C. Jane
- [ ] D. jdo

**Answer:** A

> [!TIP]
>
> **Why:** The alias defaults to the first letter of the first name plus the first four letters of the last name, or the whole last name if shorter. For Jane Doe that is jdoe.

### Question 8

Which of these is stored in a permission set rather than a profile?

- [ ] A. Login hours
- [ ] B. Login IP ranges
- [x] **C. Apex class access** ✅
- [ ] D. Page layout assignments

**Answer:** C

> [!TIP]
>
> **Why:** Apex class access is a permission set item. Login hours, login IP ranges and page layout assignments are profile settings.

### Question 9

A user account may be compromised and you need to block login immediately. Which action do you take?

- [x] **A. Click Freeze on the user's detail page** ✅
- [ ] B. Delete the user
- [ ] C. Remove their role
- [ ] D. Change their alias

**Answer:** A

> [!TIP]
>
> **Why:** Freeze prevents the user from logging in right away. Users can't be deleted, and role or alias changes don't block login.

### Question 10

Where can you find which permission set or profile grants a specific permission to a user?

- [ ] A. Company Information page
- [x] **B. User Access Summary, using Access Granted By** ✅
- [ ] C. The Login History page
- [ ] D. The Role hierarchy

**Answer:** B

> [!TIP]
>
> **Why:** From the user's detail page, View Summary opens the User Access Summary. The row-level action Access Granted By shows what grants the permission.

### Question 11

Which statement about roles is true?

- [ ] A. Every user must have a role
- [ ] B. A user can have multiple roles
- [x] **C. Roles are optional, and each user can have only one** ✅
- [ ] D. Roles are available in all editions

**Answer:** C

> [!TIP]
>
> **Why:** Roles are optional and one per user. They are available only in Professional, Enterprise, Unlimited, Performance and Developer editions.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A, B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | C |
| 7 | A |
| 8 | C |
| 9 | A |
| 10 | B |
| 11 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Add New Users](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt/lex_implementation_user_setup_mgmt_adding_users-hoc)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **User Management**](../README.md) · [↪️ Next **2️⃣ Control What Your Users Can Access**](../02-control-what-your-users-can-access/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
