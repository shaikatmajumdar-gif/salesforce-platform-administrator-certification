# Overview of Data Security

> [!NOTE]
>
> Section 1 of 7 · Module [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) · original page: [Overview of Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_overview)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces how Salesforce controls who can see and do what with data. It explains why the right people need access to the right data, and it covers the four levels of data access control: organization, objects, fields and records. It also covers the auditing tools you use to spot problems or abuse. The running example is a recruiting app that stores sensitive data such as social security numbers, bonus amounts and applicant reviews. Different users, such as recruiters, hiring managers and interviewers, need different views of that data.

---
---

[↩️ Back to **Data Security**](../README.md) · [↪️ Next **2️⃣ Control Access to the Org**](../02-control-access-to-the-org/README.md)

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

### 1. Why data security matters in your data model

- Choosing which data each user or group can see is a key decision that affects the security of your org or app. Think about the tasks users do and the data they need to do them.
- The goal is to secure sensitive data without making life harder for legitimate users. In the recruiting app example, recruiters, hiring managers and interviewers need different access.
- The Salesforce Platform uses a flexible, layered sharing and permissions model. It lets you balance security and convenience and reduce the risk of stolen or misused data.
- You can control who can view, create, edit or delete any record or field. Control can apply to the whole org, a specific object, a specific field or an individual record.
- Combining controls at different levels lets you give the right access to thousands of users without setting permissions user by user.
- The security and sharing model works at the API level, even though you can configure it entirely in the UI. Permissions apply even when data is queried or updated through API calls.

### 2. Four levels of data access: organization and objects

- The four levels are organization, objects, fields and records.
- Organization level: you can maintain a list of authorized users, set password policies, and limit logins to certain hours and locations.
- Object level is the simplest to control. Object permissions can stop a group of users from creating, viewing, editing or deleting any records of that object. For example, interviewers can view positions and job applications but not edit or delete them.
- Salesforce recommends using permission sets and permission set groups to manage which objects users can access and their permissions on each object.

### 3. Four levels of data access: fields

- You can restrict access to certain fields even if the user has access to the object.
- For example, bonus fields on a position object can be hidden from interviewers but visible to hiring managers and recruiters.
- Field permissions are also set using permission sets and permission set groups.

### 4. Four levels of data access: records

- Record-level control lets a user view an object but see only some of its records. For example, an interviewer can see and edit their own reviews but not other interviewers' reviews.
- Organization-wide defaults set the default level of access users have to each other's records. Use them to lock data down to the most restrictive level, then open access up with the other tools.
- Role hierarchies give users higher in the hierarchy access to all records owned by users below them.
- Sharing rules are automatic exceptions to org-wide defaults for particular groups of users. They give access to records users don't own or can't normally see. Like role hierarchies, they only give additional access.
- Manual sharing lets record owners, and other users with sufficient privileges, share specific records with other users. It isn't automated. It is useful in cases such as a recruiter on vacation temporarily handing a job application to someone else.
- Tip: make a table of user types showing the access each type needs for each object, and for fields and records within the object. Refer to it as you set up the security model.

### 5. Auditing system use

- Auditing helps diagnose potential security issues or deal with real ones. Someone should audit regularly, looking for unexpected changes or patterns of use.
- Record modification fields: all objects have fields storing who created the record and who last modified it, which is basic auditing information.
- Login history: you can review successful and failed login attempts for the past six months.
- Field history tracking: automatically tracks changes to the values of individual fields. It is available for all custom objects but only some standard objects.
- Setup Audit Trail: logs when modifications are made to your org's configuration.
- Event Monitoring: shows granular details of user activity (events). You can view individual events or track trends to identify abnormal behavior quickly.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Organization-wide defaults | Settings that specify the default level of access users have to each other's records. Use them to lock data down to the most restrictive level. |
| Role hierarchy | A record-level tool that gives users higher in the hierarchy access to all records owned by users below them. |
| Sharing rule | An automatic exception to org-wide defaults that gives particular groups of users access to records they don't own or can't normally see. |
| Manual sharing | Sharing of specific records by the record owner or other users with sufficient privileges. It isn't automated. |
| Permission set | A collection of permissions, recommended for managing object and field access. |
| Permission set group | A group of permission sets, also recommended for managing object and field permissions. |
| Login history | A list of successful and failed login attempts for the past six months. |
| Field history tracking | Automatic tracking of changes to the values of individual fields. It is available for all custom objects and some standard objects. |
| Setup Audit Trail | A log of modifications made to your org's configuration. |
| Event Monitoring | A feature that shows granular details of user activity (events) so you can spot abnormal behavior. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why giving the right people access to the right data matters.
- [ ] I can name the four levels of data access: organization, objects, fields, records.
- [ ] I can give a typical scenario for limiting access at each level.
- [ ] I know that permission sets and permission set groups manage object and field permissions.
- [ ] I can list the four record-level tools: org-wide defaults, role hierarchies, sharing rules, manual sharing.
- [ ] I know sharing rules and role hierarchies only grant extra access.
- [ ] I can list the five auditing tools: record modification fields, login history, field history tracking, Setup Audit Trail, Event Monitoring.
- [ ] I know that security applies at the API level as well as in the UI.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of these features can you use to control access at the object level?

- [ ] A. Authorized User Lists
- [ ] B. Sharing Rules
- [x] **C. Permission Sets** ✅
- [ ] D. Object Rules

**Answer:** C

> [!TIP]
>
> **Why:** Permission sets (and permission set groups) are the recommended way to manage object access and permissions. Authorized user lists work at the organization level. Sharing rules work at the record level. 'Object Rules' is not a Salesforce feature.

### Question 2

Which of these is a method for controlling record-level access?

- [x] **A. Organization-Wide Defaults** ✅
- [ ] B. Permission Set Groups
- [ ] C. Profiles
- [ ] D. Event Monitoring

**Answer:** A

> [!TIP]
>
> **Why:** Organization-wide defaults are one of the four record-level methods, alongside role hierarchies, sharing rules and manual sharing. Permission set groups manage object and field permissions. Event Monitoring is an auditing tool.

### Question 3

Which are the four levels at which you control data access?

- [x] **A. Organization, objects, fields, records** ✅
- [ ] B. Organization, profiles, roles, records
- [ ] C. Objects, fields, records, reports
- [ ] D. Users, groups, roles, queues

**Answer:** A

> [!TIP]
>
> **Why:** The unit names organization, objects, fields and records as the four levels.

### Question 4

Which of these are ways to manage record-level access? Select all that apply.

- [x] **A. Role hierarchies** ✅
- [x] **B. Sharing rules** ✅
- [x] **C. Manual sharing** ✅
- [ ] D. Password policies

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Role hierarchies, sharing rules and manual sharing are record-level tools, along with org-wide defaults. Password policies are set at the organization level.

### Question 5

Interviewers must see job applications but not the bonus amounts on positions. Which level of control addresses this?

- [ ] A. Organization level
- [x] **B. Field level** ✅
- [ ] C. Role hierarchy
- [ ] D. Login history

**Answer:** B

> [!TIP]
>
> **Why:** Field permissions let you hide specific fields, such as bonus fields, from users who still have access to the object.

### Question 6

What is the recommended starting point for record access, before you open it up with other tools?

- [x] **A. Set org-wide defaults to the most restrictive level** ✅
- [ ] B. Set org-wide defaults to the most open level
- [ ] C. Remove all object permissions
- [ ] D. Turn on Field History Tracking

**Answer:** A

> [!TIP]
>
> **Why:** You lock data down with org-wide defaults to the most restrictive level. Then you use role hierarchies, sharing rules and manual sharing to selectively grant more access.

### Question 7

A recruiter going on vacation needs to temporarily give someone access to one job application. Which feature fits best?

- [x] **A. Manual sharing** ✅
- [ ] B. Org-wide defaults
- [ ] C. Password policy
- [ ] D. Setup Audit Trail

**Answer:** A

> [!TIP]
>
> **Why:** Manual sharing lets owners, and users with sufficient privileges, share specific records ad hoc. It suits one-off situations like this.

### Question 8

Which auditing feature logs modifications made to your org's configuration?

- [ ] A. Login History
- [x] **B. Setup Audit Trail** ✅
- [ ] C. Field History Tracking
- [ ] D. Record modification fields

**Answer:** B

> [!TIP]
>
> **Why:** Setup Audit Trail logs configuration changes. Login history covers login attempts, field history tracking covers field value changes, and record modification fields show who created and last modified a record.

### Question 9

For how long can you review successful and failed login attempts in Login History?

- [ ] A. One week
- [ ] B. One month
- [x] **C. Six months** ✅
- [ ] D. Five years

**Answer:** C

> [!TIP]
>
> **Why:** The unit says you can review login attempts for the past six months.

### Question 10

Which statements about the Salesforce security and sharing model are true? Select all that apply.

- [x] **A. It works at the API level, so permissions apply to API queries and updates too** ✅
- [x] **B. Sharing rules and role hierarchies are used only to give additional users access** ✅
- [ ] C. Field history tracking is available for all standard objects
- [x] **D. It can be configured entirely in the UI** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The model is enforced at the API level and can be configured in the UI. Sharing rules and role hierarchies only grant additional access. Field history tracking is available for all custom objects but only some standard objects.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | C |
| 10 | A, B, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Overview of Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_overview)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Security**](../README.md) · [↪️ Next **2️⃣ Control Access to the Org**](../02-control-access-to-the-org/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
