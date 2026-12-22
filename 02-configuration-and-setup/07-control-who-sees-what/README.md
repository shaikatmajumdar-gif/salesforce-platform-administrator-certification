# Control Who Sees What

> [!NOTE]
>
> Link · ~10 mins · original page: [Control Who Sees What](https://help.salesforce.com/articleView?id=sf.security_data_access.htm&type=5)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce controls data access in layers. Permission sets, permission set groups and profiles control object-level and field-level security. Organization-wide sharing settings, role hierarchies, territory hierarchies, sharing rules, manual sharing, user sharing, Apex managed sharing, restriction rules and scoping rules control which individual records users can see and edit. The usual order is to set object access first, then field access, then lock records down with organization-wide defaults, then open access up selectively.

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **6️⃣ Identity Basics**](../06-identity-basics/README.md) · [↪️ Next **8️⃣ Data Security**](../08-data-security/README.md)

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

### 1. Object-level security

- Object permissions are the bluntest way to control access. They decide whether a user can see, create, edit or delete any record of an object type, such as lead or opportunity.
- You can hide tabs and objects from users, so they don't know that type of data exists.
- Object permissions are set in permission sets and profiles. Both are collections of settings and permissions that determine what a user can do in the app.
- Profiles are typically defined by job function, such as Salesforce admin or sales representative. A profile can be assigned to many users, but each user has only one profile.
- Permission sets grant extra permissions and access settings. A user can have multiple permission sets.

### 2. Field-level security

- Field permissions control whether a user can see, edit and delete the value of a particular field on an object. They protect sensitive fields without hiding the whole object.
- Field permissions are set in permission sets and profiles.
- Field permissions apply everywhere in the app: related lists, list views, reports and search results.
- To make sure a user can't access a field, use field permissions. No other setting protects a field as well.
- Page layouts only control field visibility on detail and edit pages, so they are not a security tool for fields.

### 3. Record-level security basics

- Record-level security is configured after object and field access. It lets users access some records of an object but not others.
- Every record is owned by a user or a queue. The owner has full access to the record.
- Users higher in a hierarchy always have the same access as users below them. This applies to records owned by those users and records shared with them.
- The three main steps are to set organization-wide sharing settings, define a hierarchy and create sharing rules.
- Organization-wide sharing settings set the default access users have to each other's records. Use them to lock data down to the most restrictive level, then open access up with the other tools.
- Example: users have object permission to read and edit opportunities, but the organization-wide default is Read-Only. They can read all opportunities but can't edit any they don't own, unless they are granted other permissions.

### 4. Ways to open up record access

- Role hierarchy is the first way to give wider access after organization-wide defaults. Users higher in the hierarchy can always access the same data as users below them, regardless of the defaults. Roles represent the level of data access a user or group needs, not necessarily the org chart.
- A territory hierarchy can also be used to share access to records.
- Sharing rules make automatic exceptions to organization-wide defaults for sets of users. They give access to records users don't own or can't normally see. Like role hierarchies, they can only give more access and can't be stricter than the organization-wide defaults.
- Manual sharing lets record owners give read and edit access to users who have no other access. It isn't automated and is useful when no consistent group of users can be defined.
- User sharing shows or hides an internal or external user from another user. User sharing rules are based on membership of a public group, role or territory, so create those first. Each rule shares members of a source group with members of a target group.
- Apex managed sharing lets developers programmatically share custom objects when sharing rules and manual sharing aren't enough. Only users with Modify All Data can add or change the sharing on the record. The sharing access is kept when the record owner changes or is deactivated.

### 5. Restriction rules and scoping rules

- A restriction rule further limits the records a user can access, which they would otherwise read via sharing settings, to only records matching the criteria you set. It is similar to filtering a list view or report, except that it is permanent.
- Scoping rules set criteria so users see only records relevant to them. They don't restrict access users already have. Users can still open and report on all records they have access to under the sharing settings.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Object permissions | Settings in profiles and permission sets that control whether users can see, create, edit or delete records of an object type. |
| Field-level security | Field permissions that control whether a user can see, edit and delete a field's value everywhere in the app. |
| Profile | A collection of settings and permissions, typically based on job function. Each user has exactly one. |
| Permission set | A collection of settings and permissions that grants extra access. A user can have many. |
| Organization-wide sharing settings | The default level of access users have to each other's records. They set the most restrictive baseline. |
| Role hierarchy | A structure that gives users higher in the hierarchy the same record access as users below them. |
| Sharing rule | An automatic exception to organization-wide defaults that gives more users access to records. |
| Manual sharing | Record owners granting read or edit access to specific users who lack access by other means. |
| User sharing | Settings that show or hide users from other users, based on public group, role or territory membership. |
| Apex managed sharing | Programmatic sharing of custom objects by developers. |
| Restriction rule | A rule that permanently scopes the records a user can access to those matching set criteria. |
| Scoping rule | A rule that sets criteria so users see only relevant records, without removing access they already have. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain the difference between object-level, field-level and record-level security.
- [ ] State that each user has one profile but can have many permission sets.
- [ ] Explain why field permissions, not page layouts, are used to secure fields.
- [ ] Describe the order: organization-wide defaults first, then role hierarchy, sharing rules, manual sharing and Apex managed sharing.
- [ ] Remember that role hierarchies and sharing rules only grant more access.
- [ ] Explain what user sharing rules are based on (public group, role or territory).
- [ ] Distinguish restriction rules from scoping rules.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which tool provides the most protection for ensuring a user cannot access a particular field?

- [ ] A. Page layouts
- [x] **B. Field permissions** ✅
- [ ] C. Sharing rules
- [ ] D. Role hierarchy

**Answer:** B

> [!TIP]
>
> **Why:** Field permissions apply everywhere, including related lists, list views, reports and search. Page layouts only control detail and edit pages. Sharing rules and role hierarchy control records, not fields.

### Question 2

How many profiles can be assigned to a single user?

- [x] **A. One** ✅
- [ ] B. Two
- [ ] C. Unlimited
- [ ] D. One per object

**Answer:** A

> [!TIP]
>
> **Why:** A profile can be assigned to many users, but each user can have only one profile. Permission sets are the way to add more access.

### Question 3

Which of the following can specify object permissions?

- [x] **A. Profiles** ✅
- [x] **B. Permission sets** ✅
- [ ] C. Sharing rules
- [ ] D. Organization-wide defaults

**Answer:** A, B

> [!TIP]
>
> **Why:** Object and field permissions are set in profiles and permission sets. Sharing rules and organization-wide defaults work at the record level.

### Question 4

What is the purpose of organization-wide sharing settings?

- [ ] A. To give extra access to specific groups
- [x] **B. To set the default, most restrictive level of record access** ✅
- [ ] C. To hide tabs from users
- [ ] D. To let developers share custom objects

**Answer:** B

> [!TIP]
>
> **Why:** Organization-wide defaults lock data to the most restrictive level. Other tools such as roles and sharing rules are then used to open access up.

### Question 5

Users can read and edit opportunities through object permissions, and the organization-wide default for opportunities is Read-Only. What can they do with opportunities they don't own?

- [ ] A. Read and edit them
- [x] **B. Read them but not edit them** ✅
- [ ] C. Neither read nor edit them
- [ ] D. Edit them but not read them

**Answer:** B

> [!TIP]
>
> **Why:** The Read-Only default lets them read all opportunity records. They can't edit records they don't own unless another mechanism grants it.

### Question 6

Can a sharing rule make access stricter than the organization-wide default?

- [ ] A. Yes, always
- [ ] B. Yes, but only for custom objects
- [x] **C. No, sharing rules can only give more access** ✅
- [ ] D. Only with Modify All Data

**Answer:** C

> [!TIP]
>
> **Why:** Sharing rules, like role hierarchies, are used only to give more users access to records. They can't be stricter than the organization-wide defaults.

### Question 7

When is manual sharing most appropriate?

- [ ] A. When a consistent group of users who need access can be defined
- [x] **B. When a record owner must share with users who can't get access any other way** ✅
- [ ] C. To restrict access to a field
- [ ] D. To automate sharing for all records

**Answer:** B

> [!TIP]
>
> **Why:** Manual sharing lets owners give read and edit access to users when no consistent group can be defined. It isn't automated.

### Question 8

Which statements about Apex managed sharing are true?

- [x] **A. It lets developers programmatically share custom objects** ✅
- [x] **B. Only users with Modify All Data can add or change the sharing** ✅
- [ ] C. Sharing access is lost when the record owner changes
- [x] **D. It is used when sharing rules and manual sharing don't give enough control** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Apex managed sharing is for programmatic sharing of custom objects when other tools fall short, and it needs Modify All Data to change. The sharing access is maintained when the owner changes or is deactivated.

### Question 9

How do scoping rules differ from restriction rules?

- [ ] A. Scoping rules remove access users already have
- [x] **B. Scoping rules scope the records users see without removing their access, while restriction rules limit the records a user can access** ✅
- [ ] C. They are identical
- [ ] D. Restriction rules only give more access

**Answer:** B

> [!TIP]
>
> **Why:** Scoping rules don't restrict existing access, and users can still open and report on all records they have access to. Restriction rules further limit the accessible records to those matching the criteria.

### Question 10

Which statement about the role hierarchy is true?

- [x] **A. Users higher in the hierarchy always have the same access as users below them** ✅
- [ ] B. It must match the org chart exactly
- [ ] C. It can make access stricter than the defaults
- [ ] D. It only applies to custom objects

**Answer:** A

> [!TIP]
>
> **Why:** The hierarchy ensures higher users can access the same data as lower users, regardless of defaults. Roles can represent data access needs rather than the org chart, and they only open access up.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A, B |
| 4 | B |
| 5 | B |
| 6 | C |
| 7 | B |
| 8 | A, B, D |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Control Who Sees What](https://help.salesforce.com/articleView?id=sf.security_data_access.htm&type=5)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **6️⃣ Identity Basics**](../06-identity-basics/README.md) · [↪️ Next **8️⃣ Data Security**](../08-data-security/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
