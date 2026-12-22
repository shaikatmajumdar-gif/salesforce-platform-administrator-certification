# Create Sharing Rules

> [!NOTE]
>
> Section 4 of 5 · Project [Protect Your Data in Salesforce](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce) · original page: [Create Sharing Rules](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/create-opportunity-sharing-rules)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you create sharing rules in Setup so that users who are not the record owner (or above the owner in the role hierarchy) can still get access to records. You build an criteria-based Opportunity rule for Accounts Receivable, owner-based rules for the Recruiter role on the Applicant, Interviewer and Position objects, a public group called VPs, and a criteria-based rule giving VPs Read Only access to open Positions. The project is not checked by Trailhead (you click Verify Step to proceed), and the next step sets up account teams.

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [⬅️ Previous **3️⃣ Set Organization-Wide Defaults and Create a Role Hierarchy**](../03-set-organization-wide-defaults-and-create-a-role-hierarchy/README.md) · [↪️ Next **5️⃣ Set Up Account Teams**](../05-set-up-account-teams/README.md)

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

### 1. Why sharing rules are needed

- At the start of the project, records are visible only to their owners and to users above them in the role hierarchy.
- Sharing rules open up access to other users who also need it, without changing the organization-wide default.
- For confidentiality, the Applicant, Interviewer and Position objects have been made Private. The recruitment team still needs to collaborate on each other's records, and VPs need Read access to all open Positions.

### 2. Opening Sharing Settings

- Every rule starts the same way. From Setup, enter `Sharing Settings` in the Quick Find box and select Sharing Settings.
- Use the `Manage sharing settings for:` picklist to choose the object (Opportunities, Applicant, Interviewer or Position), then create the rule in that object's sharing rules list.
- After you click Save, click OK on the confirmation message.

### 3. Opportunity rule: criteria-based

- Object: Opportunities.
- Rule Type: Based on criteria.
- Criteria: Field `Won`, Operator `Equals`, Value `True`.
- Share with: Roles, Accounts Receivable.
- Access Level: Read/Write.

### 4. Recruiting rules: owner-based

- Applicant: Based on record owner. Owned by members of Roles: Recruiter. Share with Roles: Recruiter. Access Level: Read Only.
- Interviewer: Based on record owner. Owned by members of Roles: Recruiter. Share with Roles: Recruiter. Access Level: Read Only.
- Position: Based on record owner. Owned by members of Roles: Recruiter. Share with Roles: Recruiter. Access Level: Read/Write.
- Pick the object from the `Manage sharing settings for:` picklist before creating each rule.

### 5. VPs public group and open Positions rule

- Create the public group first. From Setup, enter `Public Groups` in Quick Find, select Public Groups and click New.
- Set Label `VPs` and Group Name `VPs`. In the search picklist select Roles, select all the VPs in the list, click the Add arrow to move them to Selected Members, then click Save.
- Then create a Position sharing rule. Rule Type: Based on criteria. Criteria: Field `Status`, Operator `equals`, Value `Open`. Share with Public Groups: VPs. Access Level: Read Only.
- A public group is needed because the rule shares with the group, which contains the VP roles.

### 6. Choosing the rule type

- Based on record owner: shares records owned by a defined set of users (here, members of the Recruiter role) with another set of users.
- Based on criteria: shares records whose field values match the criteria (such as `Won` = True or `Status` = Open), whoever owns them.
- Sharing rules only grant additional access; they cannot make access more restrictive than the organization-wide default.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Sharing rule | A Setup rule that automatically grants additional access to records for groups of users, beyond the org-wide default and role hierarchy. |
| Based on record owner | A rule type that shares records owned by members of a specified role, group or similar set of users. |
| Based on criteria | A rule type that shares records that meet field criteria, such as Status equals Open. |
| Public group | A collection of users, roles or other groups that can be used as the target of a sharing rule. In this project, `VPs`. |
| Access Level | The permission a sharing rule grants on the shared records, such as Read Only or Read/Write. |
| Sharing Settings | The Setup page where you set org-wide defaults and manage sharing rules for each object. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can navigate to Sharing Settings and switch objects with the Manage sharing settings for picklist.
- [ ] I can configure the Opportunity rule: Won = True, Accounts Receivable, Read/Write.
- [ ] I can configure the Applicant and Interviewer rules: owned by Recruiter, share with Recruiter, Read Only.
- [ ] I can configure the Position rule: owned by Recruiter, share with Recruiter, Read/Write.
- [ ] I can create the VPs public group by selecting Roles and adding the VP roles.
- [ ] I can configure the open Positions rule: Status equals Open, share with VPs group, Read Only.
- [ ] I know the difference between owner-based and criteria-based rules.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Before any sharing rules are created in this project, who can see a given record?

- [ ] A. Everyone in the org
- [x] **B. Only the record owner and users above them in the role hierarchy** ✅
- [ ] C. Only System Administrators
- [ ] D. Only users in the same role

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that information is visible only to its owners and users above them in the role hierarchy. Sharing rules extend access beyond that.

### Question 2

Which settings define the Opportunity sharing rule for Accounts Receivable?

- [ ] A. Based on record owner, Read Only
- [x] **B. Based on criteria, `Won` Equals `True`, share with role Accounts Receivable, Read/Write** ✅
- [ ] C. Based on criteria, `Status` equals Open, share with VPs, Read Only
- [ ] D. Based on record owner, share with VPs, Read/Write

**Answer:** B

> [!TIP]
>
> **Why:** The Opportunity rule is criteria-based on Won = True, shared with the Accounts Receivable role at Read/Write.

### Question 3

What access level does the Applicant sharing rule for Recruiters grant?

- [x] **A. Read Only** ✅
- [ ] B. Read/Write
- [ ] C. Full Access
- [ ] D. No access

**Answer:** A

> [!TIP]
>
> **Why:** Recruiters get Read Only access to each other's Applicant records.

### Question 4

Which objects get Read Only sharing for Recruiters, and which get Read/Write? Select all correct statements.

- [x] **A. Applicant is Read Only** ✅
- [x] **B. Interviewer is Read Only** ✅
- [x] **C. Position is Read/Write** ✅
- [ ] D. Position is Read Only

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Applicant and Interviewer rules are Read Only, while the Position owner-based rule is Read/Write. Read Only for Position applies only to the VPs rule for open positions.

### Question 5

Why do you create the `VPs` public group before the open Positions rule?

- [ ] A. Sharing rules cannot use roles
- [x] **B. The rule shares with the Public Groups: VPs target, so the group must exist first** ✅
- [ ] C. Public groups are needed to create the Recruiter rules
- [ ] D. The group sets the criteria Status = Open

**Answer:** B

> [!TIP]
>
> **Why:** The VPs rule specifies Public Groups: VPs in Share with, so the group has to exist. The group only holds members; the criteria are in the rule.

### Question 6

How do you populate the VPs public group?

- [x] **A. Search by Roles, select all VP roles and add them to Selected Members** ✅
- [ ] B. Search by Profiles and add the Standard profile
- [ ] C. Import users from a CSV file
- [ ] D. Add the group to the Position page layout

**Answer:** A

> [!TIP]
>
> **Why:** The project chooses Roles from the search picklist, selects all the VPs and clicks the Add arrow.

### Question 7

Which criteria define the rule that gives VPs access to open positions?

- [ ] A. `Won` Equals `True`
- [x] **B. `Status` equals `Open`** ✅
- [ ] C. Owner is Recruiter
- [ ] D. `Stage` equals Closed

**Answer:** B

> [!TIP]
>
> **Why:** The Position rule is criteria-based on Status equals Open, shared with the VPs group at Read Only.

### Question 8

Where do you choose which object a sharing rule applies to?

- [x] **A. The `Manage sharing settings for:` picklist in Sharing Settings** ✅
- [ ] B. Object Manager > Fields
- [ ] C. Public Groups page
- [ ] D. Profiles

**Answer:** A

> [!TIP]
>
> **Why:** On the Sharing Settings page, the Manage sharing settings for picklist selects the object whose rules you manage.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Sharing Rules](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/create-opportunity-sharing-rules)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [⬅️ Previous **3️⃣ Set Organization-Wide Defaults and Create a Role Hierarchy**](../03-set-organization-wide-defaults-and-create-a-role-hierarchy/README.md) · [↪️ Next **5️⃣ Set Up Account Teams**](../05-set-up-account-teams/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
