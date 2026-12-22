# Data Security

> [!NOTE]
>
> Study guide for the Trailhead module [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) · 7 sections · 72 quiz questions · ~1 hr 50 mins · +3,100 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **7️⃣ Control Who Sees What**](../07-control-who-sees-what/README.md) · [↪️ Next **9️⃣ Permission Set Groups**](../09-permission-set-groups/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Overview of Data Security](01-overview-of-data-security/README.md) · 10 questions
   - This unit introduces how Salesforce controls who can see and do what with data. It explains why the right people need access to the right data, and it covers the four levels of data access control: organization, objects, fields and records. It also covers the auditing tools you use to spot problems or abuse. The running example is a recruiting app that stores sensitive data such as social security numbers, bonus amounts and applicant reviews. Different users, such as recruiters, hiring managers and interviewers, need different views of that data.
2. [2️⃣ Control Access to the Org](02-control-access-to-the-org/README.md) · 11 questions
   - This unit covers the broadest level of Salesforce data security: controlling who can get into the org at all. You learn how users are identified (username, password, one profile), how to create and deactivate (freeze) users, how to set password policies, and how to limit where and when users can log in using trusted IP ranges, profile Login IP Ranges, and Login Hours. The hands-on challenge asks you to create an inactive user with the Minimum Access - Salesforce profile and the Salesforce user license, alias testuser, and a username containing testuser.
3. [3️⃣ Control Access to Objects](03-control-access-to-objects/README.md) · 11 questions
   - This unit explains how to control which objects users can access in Salesforce. It compares profiles, permission sets and permission set groups, and recommends granting object permissions through permission sets and permission set groups on top of a minimal profile. Using the Recruiting app as the example, it covers four personas: recruiters, hiring managers, interviewers and standard employees. It walks through cloning and assigning a profile, creating a permission set (Access and Manage Reviews), creating and assigning a permission set group (Recruiters), and reviewing access with summaries. The hands-on challenge asks you to create a Manage Positions permission set and add it to the Recruiters group.
4. [4️⃣ Control Access to Fields](04-control-access-to-fields/README.md) · 10 questions
   - This unit explains field-level security (field permissions) in Salesforce. It is the second layer of the data access model, after object-level access and before record-level access. You learn why you would limit access to specific fields, how field permissions differ from page layouts, and how to set them in a single permission set. You also learn how to update one field across many permission sets in one go. The unit uses the Recruiting app example, for instance hiding a candidate's social security number from interviewers. The hands-on challenge is to create a permission set called Manage Job Applications.
5. [5️⃣ Control Access to Records](05-control-access-to-records/README.md) · 10 questions
   - This unit explains how Salesforce controls which individual records a user can see and edit. It covers the four record-level security controls (organization-wide defaults, role hierarchies, sharing rules, and manual sharing), how they layer on top of object permissions, and how to choose and set org-wide defaults. You apply this to the Recruiting app (Position is Public Read Only; Candidate, Job Application, and Review are Private). In the hands-on challenge, you create a Referral custom object and make its records visible only to the owner.
6. [6️⃣ Create a Role Hierarchy](06-create-a-role-hierarchy/README.md) · 10 questions
   - This unit explains how the Salesforce role hierarchy works with organization-wide defaults (OWD) to control record-level access. It covers how a role hierarchy differs from an org chart, how to view and create roles in Setup, how to assign users to roles, and how the example Recruiting app uses roles (CEO, VPs, managers, recruiters, engineers) so that people higher in the hierarchy can see the data of those below them. It ends with the challenge: create the Recruiting Manager and Recruiter roles. Sharing rules, which handle access between separate branches, come next.
7. [7️⃣ Define Sharing Rules](07-define-sharing-rules/README.md) · 10 questions
   - This unit explains how sharing rules extend record access beyond org-wide defaults and the role hierarchy. You learn the three components of a sharing rule (which records, which users, what access), when sharing rules are a good fit and when they are not, how public groups simplify rules, and how to build the `Reviewers` public group and the `Edit Reviews` sharing rule for the Recruiting app. The unit ends with a hands-on challenge that creates a criteria-based sharing rule.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Overview of Data Security

- [ ] I can explain why giving the right people access to the right data matters.
- [ ] I can name the four levels of data access: organization, objects, fields, records.
- [ ] I can give a typical scenario for limiting access at each level.
- [ ] I know that permission sets and permission set groups manage object and field permissions.
- [ ] I can list the four record-level tools: org-wide defaults, role hierarchies, sharing rules, manual sharing.
- [ ] I know sharing rules and role hierarchies only grant extra access.
- [ ] I can list the five auditing tools: record modification fields, login history, field history tracking, Setup Audit Trail, Event Monitoring.
- [ ] I know that security applies at the API level as well as in the UI.

### Control Access to the Org

- [ ] I can state that a user has a username, a password and a single profile, plus permission sets and permission set groups.
- [ ] I can create a user and use Add Multiple Users (up to ten).
- [ ] I know users can't be deleted, only frozen or deactivated, and what deactivation does to record access.
- [ ] I can name the password policy options and know profile policies override org-wide ones.
- [ ] I can explain the difference between trusted IP ranges (Network Access, verification code) and profile Login IP Ranges (hard block).
- [ ] I can set Login Hours and know what happens to users logged in when hours end.
- [ ] I know the challenge requirements: Minimum Access - Salesforce profile, Salesforce license, alias testuser, username containing testuser, inactive user.

### Control Access to Objects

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

### Control Access to Fields

- [ ] I can explain why you would limit access to specific fields.
- [ ] I can explain how field permissions differ from page layouts.
- [ ] I know field settings can be set in profiles, permission sets, or Field Accessibility, and that permission sets are recommended.
- [ ] I can create a permission set and set object and field permissions.
- [ ] I can update field permissions across multiple permission sets using Set Field-Level Security.
- [ ] I know which User Management Settings option must be enabled for that.
- [ ] I know the requirements of the Manage Job Applications challenge.

### Control Access to Records

- [ ] List the four record access controls in order: org-wide defaults, role hierarchies, sharing rules, manual sharing.
- [ ] Explain that org-wide defaults lock data down and the other tools open it up.
- [ ] Define Private, Public Read Only, Public Read/Write, and Controlled by Parent.
- [ ] Remember org-wide defaults can't exceed object permissions, and sharing rules can't restrict access.
- [ ] Apply the three questions to choose a default.
- [ ] Explain why Review is automatically Private.
- [ ] Know the Setup path to Sharing Settings and set internal and external defaults.
- [ ] Know what Grant Access Using Hierarchies does.
- [ ] Complete the Referral challenge with the Private default.

### Create a Role Hierarchy

- [ ] Explain how a role hierarchy differs from an org chart.
- [ ] State that users can view, edit, and report on data owned by or shared with users below them.
- [ ] Remember the custom-object exception: Grant Access Using Hierarchies disabled.
- [ ] Describe consolidating job titles into roles based on record access.
- [ ] Navigate to Setup > Roles and know the tree, list, and sorted list views.
- [ ] Create a role using Add Role, Label, This role reports to, and Save.
- [ ] Assign users to a role via Assign Users to Role > All Unassigned > Add > Save.
- [ ] Know the challenge: Recruiting_Manager reports to VP Human Resources; Recruiter reports to Recruiting Manager.
- [ ] Know that sharing rules handle access across separate hierarchy branches.

### Define Sharing Rules

- [ ] Explain why sharing rules can only extend, never restrict, access beyond org-wide defaults.
- [ ] Name the three components of a sharing rule.
- [ ] List ways to define the user set: role, territory, public group.
- [ ] Decide whether a use case suits a sharing rule (predictable users) or not (use manual sharing).
- [ ] Recall the four Recruiting app rules and who they share with.
- [ ] Describe what a public group is and when to create one.
- [ ] Create the `Reviewers` public group and add its four members.
- [ ] Define the `Edit Reviews` rule from Sharing Settings.
- [ ] Distinguish based on record owner from based on criteria.
- [ ] Remember the challenge settings: `Type` picklist, `Campus_Outreach_Programs` rule, Recruiter role, Read/Write.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **7️⃣ Control Who Sees What**](../07-control-who-sees-what/README.md) · [↪️ Next **9️⃣ Permission Set Groups**](../09-permission-set-groups/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
