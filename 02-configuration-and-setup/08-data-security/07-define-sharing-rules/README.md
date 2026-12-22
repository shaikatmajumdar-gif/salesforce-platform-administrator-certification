# Define Sharing Rules

> [!NOTE]
>
> Section 7 of 7 · Module [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) · original page: [Define Sharing Rules](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_sharing_rules)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how sharing rules extend record access beyond org-wide defaults and the role hierarchy. You learn the three components of a sharing rule (which records, which users, what access), when sharing rules are a good fit and when they are not, how public groups simplify rules, and how to build the `Reviewers` public group and the `Edit Reviews` sharing rule for the Recruiting app. The unit ends with a hands-on challenge that creates a criteria-based sharing rule.

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **6️⃣ Create a Role Hierarchy**](../06-create-a-role-hierarchy/README.md)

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

### 1. Extend Access with Sharing Rules

- Org-wide defaults set a relatively restrictive baseline. If an object is Public Read Only or Private, sharing rules open access back up for selected users.
- Sharing rules make automatic exceptions to org-wide sharing settings for selected sets of users.
- Like role hierarchies, sharing rules can never be stricter than org-wide defaults. They only grant greater access.
- Each sharing rule has three components: which records to share, which users to share with, and what kind of access they get.

### 2. Components of a sharing rule

- Which records: records owned by certain users, or records that meet criteria for field values.
- Which users: groups defined by role, by territory, or by a public group.
- Access level: either Read-Only or Read/Write.
- Public group members can be a combination of individual users, roles, roles and subordinates (you choose whether to include Experience Cloud site and portal users or only internal users), territories, territories and subordinates, and other public groups, depending on what is available in your org.

### 3. When sharing rules fit

- Sharing rules work best for a particular group of users that you can determine or predict in advance, not a set of users that changes frequently.
- Good fit: sharing every position, candidate, job application, and review with all recruiters, because recruiters belong to the Recruiting Manager or Recruiter roles.
- Poor fit: interviewers who need read access to candidates and job applications for people they interview. The interview team varies by position and may come from different places in the role hierarchy.
- Hiring managers' access to positions and candidates where they are the hiring manager is also too hard to predict, so handle it another way, such as manual sharing of each position record.

### 4. Sharing rules for the Recruiting app

- Recruiters need read and update on every position, candidate, job application, and review: use sharing rules.
- Hiring managers need read and update on every job application and review: use a sharing rule, since you can pick out all hiring managers in the role hierarchy.
- Hiring managers on their own positions/candidates, and interviewers on candidates/job applications: not suited to sharing rules.
- Key rules: `Edit Reviews` (Review, owned by Entire Organization, shared with Recruiters and Hiring Managers, Read/Write). `Edit Job Applications` (Job Application, same sharing). `Edit Candidates` (Candidate, Entire Organization, shared with the role and subordinates of the Recruiting Manager, Read/Write). `Edit Positions` (Position, shared with the role and subordinates of the Recruiting Manager, Read/Write).

### 5. Public groups

- A public group is an admin-defined collection of individual users, other groups, roles, or territories that share a function.
- Using a public group makes a rule easier to create and easier to understand later, especially in a large org with many rules.
- Create a public group when a rule covers more than one or two groups or roles, or any individual.
- In the Recruiting app only Job Application and Review need a public group. The `Reviewers` group includes the SW Dev Manager, Director Product Management and Director QA roles, plus the role and internal subordinates of Recruiting Manager.

### 6. Create the Reviewers public group

- From Setup, use Quick Find to open Public Groups, then click New.
- Enter `Reviewers` as the Group Label. The Group Name (unique name used by the API and managed packages) fills in automatically.
- Optionally add a description, skip members for now, and click Save.
- Open the group, click View Summary, and see the sharing rules, report and dashboard folders, list views, and other public groups where it grants access. You can also manage membership here.
- Under All Public Group Members, click Add Members and add Role: SW Dev Manager, Role: Director Product Management, Role: Director QA, and Role and Internal Subordinates: Recruiting Manager. Then Save.

### 7. Define the Edit Reviews sharing rule

- From Setup, open Sharing Settings (the same page used for org-wide defaults).
- In Manage sharing settings for, select the object (here Review) to focus on one object at a time.
- In the Sharing Rules area click New and label the rule `Edit Reviews`. The Rule Name fills in automatically.
- Rule type: Based on record owner (the alternative is based on criteria).
- Select which records to be shared: Public Groups, then All Internal Users, so all reviews are shared.
- Select users to share with: the `Reviewers` public group. Access level: Read/Write. Save.
- This opens access without changing org-wide sharing settings.

### 8. Hands-on challenge

- Create a custom picklist field on the object with Field Label `Type` and Field Name `Type`, with values Campus Outreach, Development, and Research.
- On the field-level security page, make it Visible for all profiles (or Read Access for all permission sets) so the challenge passes.
- Create a sharing rule with Label `Campus Outreach Programs`, Rule Name `Campus_Outreach_Programs`, Rule Type Based on criteria, Field `Type`, Operator equals, Value `Campus Outreach`.
- Share with the role Recruiter, with Read/Write access.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Sharing rule | An automatic exception to org-wide defaults that grants additional access to selected users. It defines which records, which users, and what access level. |
| Public group | An admin-defined collection of users, roles, roles and subordinates, territories, or other public groups that simplifies sharing rule creation. |
| Org-wide defaults | The baseline access level for each object. Sharing rules and role hierarchies can only open access up from it. |
| Based on record owner | A sharing rule type that shares records owned by specified users, roles, or groups. |
| Based on criteria | A sharing rule type that shares records whose field values match specified criteria. |
| Manual sharing | Sharing an individual record with specific users, useful when the recipients are hard to predict in advance. |
| Group Name | The unique name used by the API and managed packages, auto-populated from the Group Label. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

Which are the three components of a sharing rule?

- [x] **A. Which records to share** ✅
- [x] **B. Which users to share with** ✅
- [x] **C. What kind of access they get** ✅
- [ ] D. Which profile owns the record

**Answer:** A, B, C

> [!TIP]
>
> **Why:** A sharing rule defines which records are shared, with which users, and with what access level. Profile ownership is not a component.

### Question 2

Can a sharing rule make access stricter than the org-wide default?

- [ ] A. Yes, it can restrict access for selected users
- [x] **B. No, it can only grant greater access** ✅
- [ ] C. Yes, but only for Private objects
- [ ] D. Only when based on criteria

**Answer:** B

> [!TIP]
>
> **Why:** Like role hierarchies, sharing rules can never be stricter than org-wide defaults. They only open access up.

### Question 3

Which access levels can a sharing rule grant?

- [x] **A. Read-Only** ✅
- [x] **B. Read/Write** ✅
- [ ] C. Full Access
- [ ] D. Transfer

**Answer:** A, B

> [!TIP]
>
> **Why:** Sharing rules grant either Read-Only or Read/Write access.

### Question 4

Which Recruiting app requirement is NOT well suited to a sharing rule?

- [ ] A. Recruiters need read/update on every review
- [ ] B. Hiring managers need read/update on every job application
- [x] **C. Interviewers need read access to candidates they interview** ✅
- [ ] D. Recruiting Manager role needs access to positions

**Answer:** C

> [!TIP]
>
> **Why:** Interview teams vary by position and come from different parts of the role hierarchy, so they are too hard to predict in advance. The other groups are predictable.

### Question 5

How might you handle hiring managers needing access only to positions where they are the hiring manager?

- [ ] A. A sharing rule on all positions
- [x] **B. Manual sharing of each position record** ✅
- [ ] C. Change the org-wide default to Public Read/Write
- [ ] D. A public group of all users

**Answer:** B

> [!TIP]
>
> **Why:** The assignment of positions to hiring managers is unpredictable, so manual sharing of each record is suggested.

### Question 6

When should you create a public group for a sharing rule?

- [ ] A. Only when sharing with a single user
- [x] **B. When the rule covers more than one or two groups or roles, or any individual** ✅
- [ ] C. Never; roles are always enough
- [ ] D. Only for territories

**Answer:** B

> [!TIP]
>
> **Why:** A public group makes rules easier to create and understand when the audience is more than one or two groups or roles, or any individual.

### Question 7

Which can be members of a public group?

- [x] **A. Individual users** ✅
- [x] **B. Roles and subordinates** ✅
- [x] **C. Territories** ✅
- [x] **D. Other public groups** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** Public groups can combine users, roles, roles and subordinates, territories, territories and subordinates, and other public groups, depending on the org.

### Question 8

Where in Setup do you create a sharing rule?

- [ ] A. Public Groups
- [x] **B. Sharing Settings** ✅
- [ ] C. Profiles
- [ ] D. Role Hierarchy

**Answer:** B

> [!TIP]
>
> **Why:** Sharing rules are defined on the Sharing Settings page, the same page used for org-wide defaults. Public Groups is where groups are created.

### Question 9

For the `Edit Reviews` rule, which settings are used?

- [x] **A. Based on record owner; Public Groups > All Internal Users; share with `Reviewers`; Read/Write** ✅
- [ ] B. Based on criteria; share with Interviewers; Read-Only
- [ ] C. Based on record owner; share with Recruiter profile; Read-Only
- [ ] D. Based on criteria; Type equals Campus Outreach; Read/Write

**Answer:** A

> [!TIP]
>
> **Why:** The rule shares all review records (owned by All Internal Users) with the `Reviewers` public group at Read/Write. The last option is the challenge rule.

### Question 10

In the challenge, which settings define the `Campus_Outreach_Programs` rule?

- [ ] A. Based on record owner, share with Recruiter, Read-Only
- [x] **B. Based on criteria, `Type` equals `Campus Outreach`, share with role Recruiter, Read/Write** ✅
- [ ] C. Based on criteria, `Type` equals `Research`, share with Reviewers, Read-Only
- [ ] D. Based on record owner, All Internal Users, Read/Write

**Answer:** B

> [!TIP]
>
> **Why:** The challenge uses a criteria-based rule on the `Type` picklist equal to `Campus Outreach`, shared with the Recruiter role at Read/Write.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C |
| 2 | B |
| 3 | A, B |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A, B, C, D |
| 8 | B |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Define Sharing Rules](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_sharing_rules)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **6️⃣ Create a Role Hierarchy**](../06-create-a-role-hierarchy/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
