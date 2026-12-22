# Create New Users and Allow a User to Delete Accounts

> [!NOTE]
>
> Section 2 of 5 · Project [Protect Your Data in Salesforce](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce) · original page: [Create New Users and Allow a User to Delete Accounts](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/create-new-users-and-delete-accounts)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> In this hands-on project scenario, the CEO wants delete permission limited to Executive Users and the Support team, while Noah Larkin, VP of Services, needs temporary permission to delete Accounts. This unit walks through the steps. You enable the Enhanced Profile User Interface and clone `Standard Platform User` into a profile with no Account delete. You then enable Login Access Policies and create users with that profile. Finally, you use a permission set to grant Account delete to one user and test it by logging in as that user. The core idea is to keep the base profile restrictive and add extra access to individual users with permission sets.

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [⬅️ Previous **1️⃣ Restrict Login Hours**](../01-restrict-login-hours/README.md) · [↪️ Next **3️⃣ Set Organization-Wide Defaults and Create a Role Hierarchy**](../03-set-organization-wide-defaults-and-create-a-role-hierarchy/README.md)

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

### 1. Enable the Enhanced Profile User Interface

- In Setup, search User Management in Quick Find and select User Management Settings.
- Switch the Enhanced Profile User Interface toggle to Enabled. This gives the profile page with Object Settings in the Apps section.

### 2. Create a profile without delete permission

- In Setup, open Profiles, click S in the alphabet picker, and click Clone next to Standard Platform User.
- Name the new profile `Standard Profile - No Acct Delete` and click Save.
- From the profile overview, click Object Settings in the Apps section, click Accounts, then click Edit.
- Deselect Delete in Object Permissions. Only Read, Create and Edit should remain checked. Click Save.

### 3. Login Access Policies and creating users

- In Setup, open Login Access Policies. Select Enabled next to Administrators Can Log in as Any User and click Save. This is needed so you can later log in as another user to test.
- Create users from Setup > Users. Each user has the Salesforce Platform user license and the `Standard Profile - No Acct Delete` profile.
- Set the User License first, then the Profile. Roles then appear in the Role list, and Western Sales Team is the last option.
- Use your own email address for the Email field. The Username must be unique in the format first initial + last name + @ + your initials + favorite color + number + .com, for example `mlorette@wbyellow678.com`.
- The users are set to Time Zone Pacific Time (America/Los_Angeles), Locale English (United States) and Language English.
- Two users get the Western Sales Team role. The Noah Larkin user gets the Customer Support, International role.
- A Trailhead playground has a limited number of Salesforce and Salesforce Platform licenses. To free licenses, edit Maya Lorrette and Ted Kim, deselect Active, click OK on the warning, and Save. That frees two Salesforce Platform licenses for the new users.

### 4. Grant Delete on Accounts with a permission set

- In Setup, open Permission Sets and click New. Label: `Delete Accounts`. Add a description, which is required to associate the license. Select the user type Salesforce Platform, then Save.
- In the Apps section, click Object Settings, select Accounts, click Edit, and select Delete under Object Permissions. Read and Edit are checked automatically. Save.
- Click Manage Assignments, then Add Assignments. Check the box next to Noah Larkin, then click Next, Assign and Done.
- Permission sets add permissions on top of a user's profile. This lets you grant temporary or exceptional access without changing the profile.

### 5. Testing by logging in as the user

- In Session Settings, remove the check next to Force relogin after Login-As-User and Save.
- In Users, click Login next to Noah Larkin. Open Accounts, choose the All Accounts list view, and open GenePoint. The Delete button is visible because of the permission set.
- Click Log out as Noah Larkin to return. If you are logged out of Salesforce entirely, relaunch the Trailhead Playground.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Enhanced Profile User Interface | A User Management setting that gives the newer profile page, where object permissions are managed through Object Settings. |
| Profile | Defines the baseline object permissions, field access and settings for a user. Every user has exactly one. |
| Permission set | A collection of permissions that extends a user's access beyond their profile. A user can have several. |
| Login Access Policies | A Setup page where you can allow administrators to log in as any user. |
| Force relogin after Login-As-User | A Session Settings option. It was disabled in this project so the admin could log in as another user and log out without being logged out of Salesforce. |
| Salesforce Platform license | The user license assigned to the new users in this project. The permission set is also created for this license type. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Enable the Enhanced Profile User Interface in User Management Settings
- [ ] Clone Standard Platform User and remove Delete on Accounts
- [ ] Enable Administrators Can Log in as Any User
- [ ] Create users with the Salesforce Platform license, the new profile and the right role, and set the license before the profile
- [ ] Free licenses by deactivating users
- [ ] Create the Delete Accounts permission set with a description and the Salesforce Platform type, and assign it to Noah Larkin
- [ ] Turn off Force relogin after Login-As-User and test by logging in as Noah
- [ ] Remember that permission sets add access on top of profiles

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which profile do you clone to create `Standard Profile - No Acct Delete`?

- [ ] A. System Administrator
- [x] **B. Standard Platform User** ✅
- [ ] C. Standard User
- [ ] D. Read Only

**Answer:** B

> [!TIP]
>
> **Why:** The project clones Standard Platform User and then removes the Delete permission on Accounts.

### Question 2

After editing the Account object permissions in the new profile, which permissions should remain checked?

- [x] **A. Read, Create, Edit** ✅
- [ ] B. Read, Edit, Delete
- [ ] C. Create, Delete only
- [ ] D. Read only

**Answer:** A

> [!TIP]
>
> **Why:** Only Delete is deselected, so Read, Create and Edit remain.

### Question 3

Why do you enable Administrators Can Log in as Any User in Login Access Policies?

- [ ] A. To let users reset their own passwords
- [x] **B. To let you log in as Noah Larkin and test his access** ✅
- [ ] C. To remove license limits
- [ ] D. To enable the enhanced profile UI

**Answer:** B

> [!TIP]
>
> **Why:** This policy allows the admin to use the Login action on a user, which is used to test the permission set.

### Question 4

When creating a user, in what order should you set the License, Profile and Role?

- [ ] A. Role, then Profile, then License
- [ ] B. Profile, then License, then Role
- [x] **C. License first, then Profile, then Role** ✅
- [ ] D. The order does not matter

**Answer:** C

> [!TIP]
>
> **Why:** Available profiles depend on the license, and the Role list is easiest to use once license and profile are set. The Western Sales Team role is then the last option.

### Question 5

Why are Maya Lorrette and Ted Kim deactivated?

- [ ] A. They are being deleted permanently
- [x] **B. To free Salesforce Platform licenses for the new users** ✅
- [ ] C. To change their profiles
- [ ] D. To test the permission set

**Answer:** B

> [!TIP]
>
> **Why:** The playground has limited licenses. Deactivating users frees two Salesforce Platform licenses.

### Question 6

Which are required or automatically applied when creating the `Delete Accounts` permission set?

- [x] **A. A description is required to associate the license** ✅
- [x] **B. Selecting the Salesforce Platform user type** ✅
- [x] **C. Read and Edit are automatically checked when Delete is selected** ✅
- [ ] D. A role must be chosen

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The description is required to associate the license, the user type is Salesforce Platform, and selecting Delete auto-checks Read and Edit. Permission sets have no role.

### Question 7

How do you give Noah Larkin the permission set after saving it?

- [x] **A. Manage Assignments > Add Assignments > select Noah > Next > Assign > Done** ✅
- [ ] B. Edit his profile to Standard User
- [ ] C. Add him to a public group
- [ ] D. Clone the permission set

**Answer:** A

> [!TIP]
>
> **Why:** Permission sets are assigned to users from Manage Assignments.

### Question 8

Why is the Force relogin after Login-As-User setting unchecked in Session Settings?

- [ ] A. So Noah can reset his password
- [x] **B. So logging out of the Login-As session returns you to the admin session instead of requiring a fresh login** ✅
- [ ] C. To enable the Delete button
- [ ] D. To enable the enhanced profile UI

**Answer:** B

> [!TIP]
>
> **Why:** With it off, clicking Log out as Noah Larkin returns you to your admin session.

### Question 9

When logged in as Noah and viewing the GenePoint account, what shows that the permission set works?

- [x] **A. The Delete button appears on the Account detail page** ✅
- [ ] B. The Clone button disappears
- [ ] C. The Account is deleted automatically
- [ ] D. A new tab named Delete appears

**Answer:** A

> [!TIP]
>
> **Why:** His profile has no Account delete, so the Delete button appears because of the permission set.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | A, B, C |
| 7 | A |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create New Users and Allow a User to Delete Accounts](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/create-new-users-and-delete-accounts)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [⬅️ Previous **1️⃣ Restrict Login Hours**](../01-restrict-login-hours/README.md) · [↪️ Next **3️⃣ Set Organization-Wide Defaults and Create a Role Hierarchy**](../03-set-organization-wide-defaults-and-create-a-role-hierarchy/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
