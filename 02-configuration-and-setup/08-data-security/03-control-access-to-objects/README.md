# Control Access to Objects

> [!NOTE]
>
> Section 3 of 7 · Module [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) · original page: [Control Access to Objects](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_objects)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to control which objects users can access in Salesforce. It compares profiles, permission sets and permission set groups, and recommends granting object permissions through permission sets and permission set groups on top of a minimal profile. Using the Recruiting app as the example, it covers four personas: recruiters, hiring managers, interviewers and standard employees. It walks through cloning and assigning a profile, creating a permission set (Access and Manage Reviews), creating and assigning a permission set group (Recruiters), and reviewing access with summaries. The hands-on challenge asks you to create a Manage Positions permission set and add it to the Recruiters group.

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **2️⃣ Control Access to the Org**](../02-control-access-to-the-org/README.md) · [↪️ Next **4️⃣ Control Access to Fields**](../04-control-access-to-fields/README.md)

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

### 1. Profiles, permission sets and permission set groups

- Object permissions control whether users can create, read, edit or delete records of an object. This is the simplest level of data access control.
- Permission sets assign object, field and user permissions. Organize each one around a finite task, such as working with leads. A user can have multiple permission sets.
- Permission set groups bundle several permission sets, usually to represent a persona such as Sales Rep. Users get all permissions of the included sets. A user can have multiple groups, and a permission set can be reused in different groups.
- Profiles configure a user's default settings, such as assigned apps, record types and page layouts. Each user has exactly one profile.
- Salesforce recommends setting object permissions with permission sets and permission set groups, although profiles can also hold them.

### 2. Recruiting app object requirements

- Recruiter (Mario): Read, Create and Edit on Position, Candidate, Job Application and Review. Recruiters must never be able to delete these records, because recruitment records must be kept for legal reasons.
- Hiring Manager (Ben): Position Read, Create and Edit, but only for positions he manages. Candidate is Read only, with no SSN, for candidates who applied to his positions. Job Application is Read and Edit with no lookup fields. Review is Read, Create and Edit.
- Interviewer (Melissa): Position is Read with no min/max bonus. Candidate is Read with no SSN. Job Application is Read. Review is Read, Create and Edit, only for records she owns.
- Standard Employee (Harry): can Read positions without the min/max bonus fields and has no access to other Recruiting records.
- Meeting these requirements takes security controls at three levels: objects, fields and records. This unit covers only the object level.

### 3. Setting up profiles

- Each user has one profile, tied to a user license. Standard profiles include Standard User, Marketing User, Contract Manager, System Administrator and Minimum Access - Salesforce.
- You can't edit object permissions on a standard profile. Clone a profile and adjust the clone instead.
- System Administrator has the widest access. It includes View All Data and Modify All Data, which override sharing settings, so be cautious about giving them to any other profile.
- Best practice: assign the Minimum Access - Salesforce profile (or a clone of it), then add permissions through permission sets and permission set groups.
- Configure these in profiles: default apps and record types, IP ranges, login hours and page layout assignment.

### 4. Create and assign a profile

- Enable Enhanced Profile User Interface in Setup under User Management Settings.
- In Setup, go to Profiles and click Clone next to a similar profile. Name it, save it, then edit its default settings and save again.
- To assign it, go to Users, click Edit next to the user, choose the new profile in the Profile dropdown and save.

### 5. Using permission sets and groups

- Reusable permission set building blocks help you avoid creating dozens or hundreds of profiles.
- Example: a lead management permission set (delete and transfer leads) can be included in both the Sales Reps and Marketing Specialists groups.
- Configure these in permission sets: Apex classes, connected app access, custom permissions, field permissions, object permissions, user permissions (app and system), tab settings and Visualforce pages.
- To remove a permission, remove it from the base profile and from every permission set the user has. If the user is in a permission set group, you can use a muting permission set to mute selected permissions.

### 6. Recruiting app design

- Create three permission set groups: Recruiters, Hiring Managers and Interviewers.
- Create permission sets per object task (reviews, candidates, positions, job applications) and reuse them across groups where appropriate. Don't grant too many permissions.
- Recruiters, hiring managers and interviewers all need Read, Create and Edit on Review, so one permission set can be reused in all three groups.
- Create a baseline permission set with limited read access to Position and include it in the persona groups so all users get that access.
- Hiring Manager is one group because all hiring managers need the same object access whatever their department. Interviewers is a group because any employee may interview for a limited time, so you assign and remove users as needed.

### 7. Create a permission set and a group

- Permission set: Setup > Permission Sets > New. Enter a label (Access and Manage Reviews) and description, set License to --None--, and save. Search Reviews in Find Settings, click Edit, enable Read, Create and Edit, and save.
- Permission set group: Setup > Permission Set Groups > New Permission Set Group. Enter the label (Recruiters) and description, and save. Click Permission Sets in Group, then Add Permission Set, select the set, then Add and Done.
- To assign users, click Manage Assignments, then Add Assignment. Select users and click Next. Optionally set an expiration date for a temporary assignment, then click Assign.

### 8. Reviewing access with summaries

- Object Manager: select an object, then Object Access. It shows the permission sets, groups and profiles that grant access and at what level.
- User: Setup > Users > select user > View Summary. It shows all object, field and user permissions and how each is granted.
- Permission set or group: open it and click View Summary to see all included permissions.

### 9. Challenge

- Create a permission set with Label Manage Positions and API Name Manage_Positions, and License -None-.
- Enable Read, Create and Edit on the Positions object.
- Add the permission set to the Recruiters permission set group.
- Optionally verify the result in the Position object's Object Access summary.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Object permissions | Settings that control whether users can create, read, edit or delete records of a given object. |
| Profile | A one-per-user set of default settings (apps, record types, page layouts, IP ranges, login hours) tied to a user license. |
| Permission set | A collection of permissions and settings for a finite task that can be assigned to many users. A user can have several. |
| Permission set group | A group of permission sets, typically representing a persona. Users receive all permissions of the included sets. |
| Muting permission set | A permission set used inside a permission set group to mute selected permissions. |
| Minimum Access - Salesforce | A very limited standard profile, recommended as the base for users who get further access through permission sets and groups. |
| View All Data / Modify All Data | Powerful System Administrator permissions that override sharing settings. Assign them with caution. |
| Enhanced Profile User Interface | A profile UI that makes profile settings easier to find and modify. It's enabled in User Management Settings. |
| View Summary | A button on user, permission set and permission set group pages that shows the permissions granted and how. |
| Object Access | An Object Manager page showing which permission sets, groups and profiles grant access to an object. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how profiles, permission sets and permission set groups differ.
- [ ] I know a user has one profile but can have many permission sets and groups.
- [ ] I can list what is configured in profiles and what is configured in permission sets.
- [ ] I know that standard profiles can't be edited, so I clone them.
- [ ] I know that View All Data and Modify All Data override sharing settings.
- [ ] I can clone a profile and assign it to a user.
- [ ] I can create a permission set with object permissions and add it to a permission set group.
- [ ] I can assign users to a group, including an optional expiration date.
- [ ] I know how a muting permission set removes permissions inside a group.
- [ ] I can use Object Access and View Summary to review access.
- [ ] I can state the object permissions each Recruiting app persona needs.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How many profiles can a user be assigned, and how many permission sets?

- [x] **A. One profile, multiple permission sets** ✅
- [ ] B. Multiple profiles, one permission set
- [ ] C. One profile, one permission set
- [ ] D. Multiple of each

**Answer:** A

> [!TIP]
>
> **Why:** Each user has exactly one profile but can be assigned multiple permission sets and permission set groups.

### Question 2

Which are configured in profiles, as recommended in this unit?

- [x] **A. Default apps and record types** ✅
- [x] **B. Login hours** ✅
- [ ] C. Apex class access
- [x] **D. Page layout assignment** ✅
- [x] **E. IP ranges** ✅

**Answer:** A, B, D, E

> [!TIP]
>
> **Why:** Default apps and record types, IP ranges, login hours and page layout assignment belong in profiles. Apex classes are configured in permission sets.

### Question 3

How do you change object permissions that a standard profile grants?

- [ ] A. Edit the standard profile directly
- [x] **B. Clone the profile and modify the clone** ✅
- [ ] C. Delete the profile
- [ ] D. Use Object Manager to edit the profile

**Answer:** B

> [!TIP]
>
> **Why:** You can't edit object permissions on standard profiles. Clone one and adjust the clone, or use permission sets.

### Question 4

Which profile is recommended as a base when you grant access through permission sets and groups?

- [ ] A. System Administrator
- [ ] B. Standard User
- [x] **C. Minimum Access - Salesforce** ✅
- [ ] D. Contract Manager

**Answer:** C

> [!TIP]
>
> **Why:** Minimum Access - Salesforce grants very limited permissions, so users get only what permission sets add.

### Question 5

What is a permission set group best described as?

- [ ] A. A single user's profile
- [x] **B. A bundle of permission sets, usually representing a persona** ✅
- [ ] C. A list of users sharing a role
- [ ] D. A sharing rule

**Answer:** B

> [!TIP]
>
> **Why:** Groups combine permission sets, such as the Recruiters persona, and users get all included permissions.

### Question 6

Reviews need Read, Create and Edit for recruiters, hiring managers and interviewers. What is the best approach?

- [ ] A. Create three separate permission sets
- [ ] B. Put it in each profile
- [x] **C. Create one permission set (Access and Manage Reviews) and reuse it in all three groups** ✅
- [ ] D. Give all users Modify All Data

**Answer:** C

> [!TIP]
>
> **Why:** Permission sets are reusable across groups, which reduces effort and keeps access consistent.

### Question 7

Which permissions override all sharing settings and should be given with caution?

- [ ] A. Read and Create
- [x] **B. View All Data and Modify All Data** ✅
- [ ] C. Edit and Delete on Reviews
- [ ] D. Tab settings

**Answer:** B

> [!TIP]
>
> **Why:** View All Data and Modify All Data are included in the System Administrator profile and override sharing.

### Question 8

A user is in a permission set group and you need to take away one permission granted by an included permission set. What can you use?

- [x] **A. A muting permission set** ✅
- [ ] B. A new profile only
- [ ] C. A sharing rule
- [ ] D. Nothing; you must delete the group

**Answer:** A

> [!TIP]
>
> **Why:** A muting permission set in the group mutes selected permissions. Without a group you must remove the permission from the profile and every permission set.

### Question 9

Which recruiter permissions does the Recruiting app require for Position, Candidate, Job Application and Review?

- [ ] A. Read, Create, Edit and Delete
- [x] **B. Read, Create and Edit, with no Delete** ✅
- [ ] C. Read only
- [ ] D. Read and Delete

**Answer:** B

> [!TIP]
>
> **Why:** Recruiters need Read, Create and Edit on these objects. Delete is withheld because recruitment records must be retained for legal reasons.

### Question 10

Where can you see which permission sets, groups and profiles grant access to the Position object?

- [x] **A. Object Manager > Position > Object Access** ✅
- [ ] B. Setup > Login History
- [ ] C. Profiles > Clone
- [ ] D. Setup > Sharing Settings

**Answer:** A

> [!TIP]
>
> **Why:** The Object Access page in Object Manager lists these and the level of access granted.

### Question 11

Which options can you set when assigning users to a permission set group?

- [x] **A. An expiration date for the assignment** ✅
- [ ] B. A different profile for the group
- [ ] C. An IP range
- [ ] D. Nothing; assignment is permanent

**Answer:** A

> [!TIP]
>
> **Why:** An expiration date is optional, so access can be temporary. This suits interviewers.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A, B, D, E |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | C |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | A |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Control Access to Objects](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_objects)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **2️⃣ Control Access to the Org**](../02-control-access-to-the-org/README.md) · [↪️ Next **4️⃣ Control Access to Fields**](../04-control-access-to-fields/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
