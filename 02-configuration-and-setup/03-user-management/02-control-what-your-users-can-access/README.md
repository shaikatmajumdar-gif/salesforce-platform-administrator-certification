# Control What Your Users Can Access

> [!NOTE]
>
> Section 2 of 2 · Module [User Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt) · original page: [Control What Your Users Can Access](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt/lex_implementation_user_setup_mgmt_configure_user_access-hoc)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce controls what users can access. It covers the four levels of data access (organization, objects, fields, records). It then shows how to build permission sets, bundle them into permission set groups (including muting permissions and assigning the group), and set organization-wide sharing defaults. The hands-on challenge has you create an `Account_Access` permission set, a `Sales_User` permission set group with a `Sales_User_Muted` muting permission set, assign the group to a user, and set sharing defaults for Account, Contract and Opportunity.

---
---

[↩️ Back to **User Management**](../README.md) · [⬅️ Previous **1️⃣ Add New Users**](../01-add-new-users/README.md)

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

### 1. Levels of data access

- Salesforce lets you configure access at four main levels: organization, objects, fields and records.
- Organization level: maintain a list of authorized users, set password policies, and limit login access to certain hours and locations.
- Object level: the simplest way to control access. Permissions on an object can stop a group of users from creating, viewing, editing or deleting any records of that object. Salesforce recommends configuring object permissions with permission sets and permission set groups.
- Field level: restricts access to certain fields even on objects a user can access (for example, hiding a salary field from interviewers but showing it to hiring managers). Field permissions are also configured in permission sets.
- Record level: lets users see an object but only certain records. Set the baseline with organization-wide defaults, then open up access with the role hierarchy, sharing rules, manual sharing and other sharing features.
- Combining controls at different levels gives the right access for thousands of users without setting permissions for each user individually.

### 2. Permission sets

- Permission sets are collections of settings and permissions that determine what users can do. They grant access to objects, fields, tabs and other features, and extend access without changing users' profiles.
- Reusable, smaller permission sets help you avoid creating dozens or hundreds of profiles for each user and job function.
- Recommended approach: assign users the Minimum Access - Salesforce profile, then use permission sets and permission set groups to manage access.
- When you create a permission set, include all permissions needed for a job or task.
- To create one: Setup > Quick Find `Permission Sets` > New > enter label and description > optionally limit by license > Save.
- Object and field permissions are set under Object Settings (select an object, click Edit, then Save). User permissions are under App Permissions and System Permissions (Edit, check the box, Save).

### 3. Permission set groups and muting

- A permission set group bundles permission sets by job persona or role. Assign the group to users instead of tracking many individual permission set assignments.
- Users assigned a group receive the combined permissions of all permission sets in it.
- A permission set can belong to more than one group.
- You can mute specific permissions within a group so assigned users don't get them, without changing the underlying permission set.
- To create a group: Setup > `Permission Set Groups` > New Permission Set Group > label and description > Save > Permission Sets in Group > Add Permission Set > select sets > Add > Done.
- To mute: on the group's overview page click Muting Permission Set in Group > New > keep the default name > Save > open the muting set > Edit > check the boxes in the Muted column > Save.
- To assign: on the group's overview page click Manage Assignments > Add Assignments > select users > Next > optionally set an expiration date (useful for temporary access) > Assign.

### 4. Organization-wide sharing defaults

- Organization-wide defaults (OWD) set the baseline level of access users have to records they don't own.
- To decide the default for an object, ask: Who is the most restricted user? Is there ever an instance they shouldn't see? Is there ever an instance they shouldn't edit?
- Private: only the record owner and users above them in the role hierarchy can view, edit and report on the records.
- Public Read Only: all users can view and report on records but not edit them. Only the owner and users above in the hierarchy can edit.
- Public Read/Write: all users can view, edit and report on all records.
- Controlled by Parent: a user can perform an action on a record if they can perform that action on the associated parent record.
- With Private or Public Read Only, you can grant more access using the role hierarchy, sharing rules or other sharing features. These can only grant more access. They can't restrict access below the OWD.
- To set: Setup > `Sharing Settings` > Edit in the Organization-Wide Defaults area > choose Default Internal Access for each object. Select Grant Access Using Hierarchies for any custom object that doesn't have Controlled by Parent, so higher roles get automatic access.

### 5. Challenge summary

- Create permission set `Account_Access` (label Account Access, license None). Enable Account object permissions Read, Create, Edit, Delete, View All Records and Modify All Records, plus Read and Edit access for all Account fields.
- Create permission set group `Sales_User` (label Sales User) that includes `Account_Access`.
- In the group, create the muting permission set `Sales_User_Muted` (name Sales User Muted). Mute the Account object permissions Delete, View All Records and Modify All Records. Mute Edit Access on the Annual Revenue and Customer Priority fields.
- Assign the permission set group to the user created in the previous unit.
- Set OWD: Account and Contract to Public Read Only (visible but not editable for all users). Opportunity to Private (visible only to owners and users higher in the role hierarchy).
- Wait for sharing updates to finish processing before checking the challenge.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Permission set | A collection of settings and permissions that determine what users can do. It extends access without changing profiles. |
| Permission set group | A bundle of permission sets based on a job persona or role. Users assigned it get the combined permissions of its permission sets. |
| Muting permission set | A permission set within a permission set group that mutes selected permissions so users assigned the group don't receive them. |
| Minimum Access - Salesforce profile | The recommended baseline profile. Additional access is granted through permission sets and permission set groups. |
| Organization-wide defaults (OWD) | The baseline level of access users have to records they don't own. |
| Private | OWD setting where only the record owner and users above them in the role hierarchy can view, edit and report on records. |
| Public Read Only | OWD setting where all users can view and report on records, but only the owner and users above can edit. |
| Public Read/Write | OWD setting where all users can view, edit and report on all records. |
| Controlled by Parent | OWD setting where access to a record depends on the user's access to the associated parent record. |
| Field-level security | Restricts access to specific fields even when users can access the object. |
| Grant Access Using Hierarchies | Sharing setting that gives higher roles in the role hierarchy automatic access to records. It applies to custom objects not Controlled by Parent. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the four levels of data access and give an example of each.
- [ ] Explain why to use Minimum Access - Salesforce plus permission sets instead of many profiles.
- [ ] Describe the steps to create a permission set and set object, field and user permissions.
- [ ] Describe how to create a permission set group, mute permissions and assign it with an optional expiration.
- [ ] Define Private, Public Read Only, Public Read/Write and Controlled by Parent.
- [ ] State that sharing features can only grant more access than the OWD.
- [ ] Recall the challenge names: Account_Access, Sales_User, Sales_User_Muted.
- [ ] Recall the challenge OWDs: Account and Contract Public Read Only, Opportunity Private.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which are the four main levels at which you can configure data access in Salesforce?

- [x] **A. Organization, objects, fields, records** ✅
- [ ] B. Profiles, roles, groups, queues
- [ ] C. Organization, apps, tabs, reports
- [ ] D. Objects, fields, workflows, flows

**Answer:** A

> [!TIP]
>
> **Why:** Access is configured at the organization, object, field and record levels. The other options mix in unrelated features.

### Question 2

What is the recommended way to manage user access, according to this unit?

- [ ] A. Clone a profile for each job function
- [x] **B. Assign the Minimum Access - Salesforce profile and use permission sets and permission set groups** ✅
- [ ] C. Give everyone the System Administrator profile
- [ ] D. Set permissions on each user individually

**Answer:** B

> [!TIP]
>
> **Why:** Reusable permission set building blocks avoid creating dozens or hundreds of profiles. Cloning profiles is what this approach avoids.

### Question 3

What happens when a user is assigned a permission set group?

- [ ] A. They get only the first permission set in the group
- [x] **B. They get the combined permissions of all permission sets in the group, minus any muted permissions** ✅
- [ ] C. They lose their profile
- [ ] D. They get access to all records

**Answer:** B

> [!TIP]
>
> **Why:** A group combines the permissions of its permission sets, and muting removes selected permissions from that combined set.

### Question 4

Which statements about permission set groups are true? (Select all that apply.)

- [x] **A. A permission set can be in more than one group** ✅
- [x] **B. You can mute specific permissions within a group** ✅
- [x] **C. Assignments can have an expiration date** ✅
- [ ] D. Groups can only be assigned to profiles, not users

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Reuse across groups, muting and optional assignment expiration are all supported. Groups are assigned to users.

### Question 5

Which OWD setting lets only the record owner and users above them in the role hierarchy view the records?

- [ ] A. Public Read Only
- [ ] B. Public Read/Write
- [x] **C. Private** ✅
- [ ] D. Controlled by Parent

**Answer:** C

> [!TIP]
>
> **Why:** Private limits view, edit and reporting to the owner and users above in the hierarchy. Public Read Only lets all users view.

### Question 6

Which OWD setting should you use so all users can view Account records but only owners can edit them?

- [ ] A. Private
- [x] **B. Public Read Only** ✅
- [ ] C. Public Read/Write
- [ ] D. Controlled by Parent

**Answer:** B

> [!TIP]
>
> **Why:** Public Read Only allows all users to view and report but not edit. Only the owner and users above can edit.

### Question 7

An object's OWD is Private. Can a sharing rule be used to restrict access further than that?

- [ ] A. Yes, sharing rules can remove access
- [x] **B. No, sharing features can only grant more access than the OWD** ✅
- [ ] C. Yes, but only with manual sharing
- [ ] D. Only if the role hierarchy is disabled

**Answer:** B

> [!TIP]
>
> **Why:** OWD sets the most restrictive baseline. The role hierarchy, sharing rules and other features can only open access up.

### Question 8

Where do you set organization-wide defaults in Setup?

- [ ] A. Permission Sets
- [x] **B. Sharing Settings** ✅
- [ ] C. Profiles
- [ ] D. Users

**Answer:** B

> [!TIP]
>
> **Why:** Setup > Sharing Settings > Edit in the Organization-Wide Defaults area, then pick the Default Internal Access for each object.

### Question 9

In the challenge, which OWD should Opportunity have?

- [ ] A. Public Read/Write
- [ ] B. Public Read Only
- [x] **C. Private** ✅
- [ ] D. Controlled by Parent

**Answer:** C

> [!TIP]
>
> **Why:** Opportunity should be visible only to record owners and users higher in the role hierarchy, which is Private. Account and Contract are Public Read Only.

### Question 10

How do you stop users in a permission set group from deleting accounts, even though the included permission set grants Delete?

- [ ] A. Edit the Account_Access permission set
- [x] **B. Mute the Delete object permission in the group's muting permission set** ✅
- [ ] C. Remove the group from the user
- [ ] D. Change the OWD to Private

**Answer:** B

> [!TIP]
>
> **Why:** Muting in the group's muting permission set removes the permission only for users assigned that group. The underlying permission set stays unchanged so other groups can reuse it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | C |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Control What Your Users Can Access](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt/lex_implementation_user_setup_mgmt_configure_user_access-hoc)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **User Management**](../README.md) · [⬅️ Previous **1️⃣ Add New Users**](../01-add-new-users/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
