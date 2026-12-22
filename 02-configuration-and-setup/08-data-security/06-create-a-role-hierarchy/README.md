# Create a Role Hierarchy

> [!NOTE]
>
> Section 6 of 7 · Module [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) · original page: [Create a Role Hierarchy](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_roles)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how the Salesforce role hierarchy works with organization-wide defaults (OWD) to control record-level access. It covers how a role hierarchy differs from an org chart, how to view and create roles in Setup, how to assign users to roles, and how the example Recruiting app uses roles (CEO, VPs, managers, recruiters, engineers) so that people higher in the hierarchy can see the data of those below them. It ends with the challenge: create the Recruiting Manager and Recruiter roles. Sharing rules, which handle access between separate branches, come next.

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **5️⃣ Control Access to Records**](../05-control-access-to-records/README.md) · [↪️ Next **7️⃣ Define Sharing Rules**](../07-define-sharing-rules/README.md)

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

### 1. Role hierarchy and record access

- The role hierarchy works together with organization-wide default sharing settings to determine the level of access users have to data.
- Users can access the data of all users directly below them in the hierarchy.
- Users at a given role level can view, edit, and report on all data owned by or shared with users below them in the hierarchy.
- The only exception is custom objects. On the Organization-Wide Defaults related list, if Grant Access Using Hierarchies is disabled, only the record owner and users granted access through sharing features get access to that object's records.
- Users who need to see a lot of data (CEO, executives, management) usually sit near the top of the hierarchy.

### 2. Role hierarchy vs. org chart

- A role hierarchy does not have to match the org chart. Each role represents a level of data access that a user or group of users needs.
- Best practice: start with the company org chart, then consolidate different job titles into single roles based on record access wherever possible.
- Example: a staff software engineer and a junior software engineer can be consolidated into one Software Engineer role.

### 3. Recruiting app role hierarchy example

- The CEO (Cynthia) can view and update every record that anyone else in the organization can view and update.
- The VP of Development (Andrew) can view and update any record his managers or his managers' employees can view or update.
- The VP of Human Resources (Megan) can view and update any record that Phil (recruiting manager) or Mario (Phil's recruiter) can view and update.
- The Recruiting Manager (Phil) can view and update any record owned by or shared with Mario, his recruiter.
- The Software Development manager (Ben) can view and update records owned by or shared with his software engineers Melissa, Tom, or Craig.
- The director of QA (Clark) can view and update records owned by or shared with his QA engineers Flash or Harry.
- OWD in the example let hiring managers view (not create or update) all position, job posting, and employment website records, and view and update other recruiting records they own. The role hierarchy opens up more access for those who need it.

### 4. Creating a role and assigning users

- From Setup, enter Roles in Quick Find and select Roles. If an Understanding Roles splash page appears, click Set Up Roles.
- The default view is the tree view (dropdown at the right of the Role Hierarchy title bar). Tree view and list view make it easy to see how roles fit together. The sorted list view is best when you know a role name but not where it sits, or you don't want to open all tree nodes.
- When you first define a hierarchy, the tree shows a single placeholder node with your org name. You must add the highest role first (here, the CEO). Click Expand All to see the whole hierarchy.
- Click Add Role under the role it should report to (e.g., VP Human Resources). Clicking Add Role directly under the parent role auto-fills the This role reports to field.
- Enter a Label (e.g., Onboarding Manager); Role Name autopopulates (Onboarding_Manager).
- Role Name as displayed on reports is optional. It appears in report columns, so use a short, readable abbreviation.
- Leave options like Contact Access and Opportunity Access at their defaults. They don't affect the Recruiting app; normally they configure access to child records of accounts the role owns.
- Click Save, then click the role and click Assign Users to Role. Choose All Unassigned in the Available Users dropdown, select a user, click Add, then save.

### 5. Challenge and next steps

- Challenge role 1: Label Recruiting Manager, Role Name Recruiting_Manager, reports to VP Human Resources.
- Challenge role 2: Label Recruiter, Role Name Recruiter, reports to Recruiting Manager.
- After OWD and the role hierarchy, the remaining step is to share records between groups in separate branches of the hierarchy using sharing rules.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Role hierarchy | A structure of roles that determines data access: users can access data owned by or shared with users below them. |
| Organization-wide defaults (OWD) | Baseline sharing settings that, together with the role hierarchy, determine users' access to records. |
| Grant Access Using Hierarchies | Option on the OWD related list for custom objects; if disabled, only the owner and users granted access via sharing features can access the records. |
| Role Name | The API-style unique name auto-populated from the Label (e.g., Onboarding_Manager). |
| Role Name as displayed on reports | Optional short text used to show the role in report columns. |
| Tree view | Default Roles page view showing how roles nest in the hierarchy. |
| Sharing rules | Feature used to share records between groups in separate branches of the role hierarchy. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how a role hierarchy differs from an org chart.
- [ ] State that users can view, edit, and report on data owned by or shared with users below them.
- [ ] Remember the custom-object exception: Grant Access Using Hierarchies disabled.
- [ ] Describe consolidating job titles into roles based on record access.
- [ ] Navigate to Setup > Roles and know the tree, list, and sorted list views.
- [ ] Create a role using Add Role, Label, This role reports to, and Save.
- [ ] Assign users to a role via Assign Users to Role > All Unassigned > Add > Save.
- [ ] Know the challenge: Recruiting_Manager reports to VP Human Resources; Recruiter reports to Recruiting Manager.
- [ ] Know that sharing rules handle access across separate hierarchy branches.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How does a Salesforce role hierarchy differ from an org chart?

- [ ] A. It must match the org chart exactly
- [x] **B. Each role represents a level of data access needed, so job titles can be consolidated** ✅
- [ ] C. It controls login hours
- [ ] D. It only applies to executives

**Answer:** B

> [!TIP]
>
> **Why:** Roles represent data-access levels, not job titles, so they need not mirror the org chart. Several titles can be consolidated into one role.

### Question 2

What can users at a given role level do with data owned by users below them in the hierarchy?

- [ ] A. Only view it
- [x] **B. View, edit, and report on it** ✅
- [ ] C. Delete it only
- [ ] D. Nothing unless a sharing rule exists

**Answer:** B

> [!TIP]
>
> **Why:** Users can view, edit, and report on all data owned by or shared with users below them (subject to the custom object exception).

### Question 3

For a custom object, what happens if Grant Access Using Hierarchies is disabled?

- [ ] A. Everyone can see all records
- [x] **B. Only the record owner and users granted access through sharing features get access** ✅
- [ ] C. Only the CEO role can see records
- [ ] D. Records are deleted

**Answer:** B

> [!TIP]
>
> **Why:** Disabling it prevents hierarchy-based access, leaving only the owner and users granted access through sharing features.

### Question 4

Which are good practices when designing a role hierarchy? (Select all that apply.)

- [x] **A. Start with the company org chart** ✅
- [x] **B. Consolidate job titles into single roles based on record access** ✅
- [ ] C. Create one role per individual employee
- [x] **D. Treat each role as a level of data access** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Start from the org chart, consolidate titles by access need, and think of roles as access levels. One role per employee is unnecessary.

### Question 5

In the Recruiting app, whose records can Phil, the Recruiting Manager, view and update?

- [ ] A. Every record in the org
- [x] **B. Records owned by or shared with Mario, his recruiter** ✅
- [ ] C. Records of Ben's engineers
- [ ] D. Only his own records

**Answer:** B

> [!TIP]
>
> **Why:** Phil is directly above Mario in the hierarchy, so he gets access to Mario's records. Cynthia (CEO) sees everything.

### Question 6

When creating the Onboarding Manager role, what does the Role Name field do after you enter the Label?

- [ ] A. It must be typed manually
- [x] **B. It autopopulates as Onboarding_Manager** ✅
- [ ] C. It is left blank
- [ ] D. It is the report display name

**Answer:** B

> [!TIP]
>
> **Why:** Role Name autopopulates from the Label, with underscores replacing spaces.

### Question 7

What is the fastest way to add a role so the This role reports to field is pre-filled?

- [ ] A. Use the sorted list view
- [x] **B. Click Add Role directly under the parent role** ✅
- [ ] C. Assign users first
- [ ] D. Use Expand All

**Answer:** B

> [!TIP]
>
> **Why:** Clicking Add Role under the parent role automatically fills in the reports-to field.

### Question 8

Which role setup is required in the challenge for the Recruiter role?

- [ ] A. Reports to VP Human Resources
- [x] **B. Reports to Recruiting Manager** ✅
- [ ] C. Reports to CEO
- [ ] D. Role Name Recruiting_Manager

**Answer:** B

> [!TIP]
>
> **Why:** Recruiter (Role Name Recruiter) reports to Recruiting Manager, who reports to VP Human Resources.

### Question 9

How do you share records between groups in separate branches of the role hierarchy?

- [ ] A. Add more roles
- [x] **B. Use sharing rules** ✅
- [ ] C. Disable OWD
- [ ] D. Rename roles

**Answer:** B

> [!TIP]
>
> **Why:** The unit says sharing rules handle sharing between separate branches.

### Question 10

After saving a new role, how do you assign a user to it?

- [x] **A. Click the role, then Assign Users to Role, choose a user, Add, and save** ✅
- [ ] B. Edit the user's profile
- [ ] C. Use Expand All
- [ ] D. Change OWD

**Answer:** A

> [!TIP]
>
> **Why:** Open the role, click Assign Users to Role, pick users (e.g., All Unassigned), click Add, and save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | A, B, D |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Role Hierarchy](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_roles)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **5️⃣ Control Access to Records**](../05-control-access-to-records/README.md) · [↪️ Next **7️⃣ Define Sharing Rules**](../07-define-sharing-rules/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
