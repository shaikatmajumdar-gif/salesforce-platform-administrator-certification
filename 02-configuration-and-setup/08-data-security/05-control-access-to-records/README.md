# Control Access to Records

> [!NOTE]
>
> Section 5 of 7 · Module [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) · original page: [Control Access to Records](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_records)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce controls which individual records a user can see and edit. It covers the four record-level security controls (organization-wide defaults, role hierarchies, sharing rules, and manual sharing), how they layer on top of object permissions, and how to choose and set org-wide defaults. You apply this to the Recruiting app (Position is Public Read Only; Candidate, Job Application, and Review are Private). In the hands-on challenge, you create a Referral custom object and make its records visible only to the owner.

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **4️⃣ Control Access to Fields**](../04-control-access-to-fields/README.md) · [↪️ Next **6️⃣ Create a Role Hierarchy**](../06-create-a-role-hierarchy/README.md)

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

### 1. Record-level security basics

- Record access determines which individual records users can view and edit in each object they already have access to.
- Object permissions (from permission sets, permission set groups, and profile) set a user's baseline on an object. Record-level security controls access to records the user doesn't own.
- Having create, read, or edit permission on an object does not mean the user can read or edit every record in it.
- Record-level features add layers of increasing access, so you need to know which ones are configured to understand a user's access.

### 2. The four ways to control record access

- Organization-wide defaults: the default level of access users have to records they don't own. Use them to lock data down to the most restrictive level.
- Role hierarchies: managers get access to the same records as their subordinates. Each role represents a level of data access a user or group needs.
- Sharing rules: automatic exceptions to org-wide defaults for particular groups of users, giving access to records they don't own or can't normally see.
- Manual sharing: record owners or users with sufficient permissions give read and edit access to users who don't have access any other way, using the Share button on the record.
- The four are listed in order of increasing access. Start restrictive with org-wide defaults, then open access up with the other tools.

### 3. How the controls interact

- A user's baseline object permissions come from combined permission sets, permission set groups, and profile.
- Access to records a user doesn't own is set first by org-wide defaults.
- If org-wide defaults are anything less than Public Read/Write, the role hierarchy can open access back up for certain roles.
- Sharing rules expand access to additional groups of users.
- Each record owner can manually share individual records with other users using the Share button.

### 4. Organization-wide defaults

- Org-wide defaults set the baseline access to records a user doesn't own, and should represent the access of the most restricted user.
- Org-wide defaults can never grant more access than the user's object permissions. They only modify those permissions for records the user doesn't own.
- They can be set separately for each object and for internal vs. external users.
- Private: only the record owner and users above them in the role hierarchy can view, edit, and report on the records.
- Public Read Only: all users can view and report on records, but only the owner and users above them in the hierarchy can edit.
- Public Read/Write: all users can view, edit, and report on all records.
- Controlled by Parent: a user can view, edit, or delete a record if they can perform that action on the parent object record.
- Sharing rules and role hierarchy can only grant additional access. They can't restrict access below the org-wide default.

### 5. Choosing a default: three questions

- Who is the most restricted user of this object?
- Is there ever an instance of this object that this user shouldn't be allowed to see?
- Is there ever an instance of this object that this user shouldn't be allowed to edit?
- Recruiting example: standard employees are the most restricted users. They can see all Position records (hidden bonus fields don't matter for record access) but can't edit any, so Position is Public Read Only.
- Candidate, Job Application, and Review records exist that some employees shouldn't see, so these are Private.
- Review is the detail side of a master-detail relationship, so you can't set its default. It inherits the parent's setting, which is Private here.

### 6. Setting org-wide defaults

- From Setup, search Sharing Settings in Quick Find and select it.
- Click Edit in the Organization-Wide Defaults area.
- For each object, choose default internal access and default external access. In the example, external access is Private for all four recruiting objects.
- Custom objects offer Private, Public Read Only, or Public Read/Write. Some standard objects have different options.
- To stop the role hierarchy from automatically granting access, deselect Grant Access Using Hierarchies on a custom object that isn't Controlled by Parent. Then only the owner and users granted access through sharing features get access.
- Click Save. Saving automatically runs sharing recalculation, and you get an email when it completes. Check status in View Setup Audit Trail.

### 7. Challenge summary

- Create a custom object with Label Referral, Plural Label Referrals, Object Name Referral, Record Name Referral Name, and Record Name Data Type Text.
- Set the org-wide default for Referral to Private so records are visible only to the owner.
- Optionally deselect Grant Access Using Hierarchies so users above the owner can't see records (this isn't checked).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Record-level security | Controls that determine which individual records a user can view and edit within objects they have access to. |
| Organization-wide defaults (OWD) | The baseline level of access users have to records they don't own, set per object for internal and external users. |
| Role hierarchy | A structure that gives managers access to the same records as their subordinates. |
| Sharing rule | An automatic exception to org-wide defaults that gives particular groups of users access to records they don't own. |
| Manual sharing | Record owners or users with sufficient permissions share a single record with others via the Share button. |
| Private | Only the owner and users above them in the role hierarchy can view, edit, and report on the records. |
| Public Read Only | All users can view and report on records, but only the owner and users above them in the hierarchy can edit. |
| Public Read/Write | All users can view, edit, and report on all records. |
| Controlled by Parent | A user can view, edit, or delete a record if they can do the same on the parent record. |
| Grant Access Using Hierarchies | A checkbox on custom objects that lets the role hierarchy give access automatically. Deselect it to limit access to the owner and sharing-granted users. |
| Sharing recalculation | The process that automatically runs after org-wide defaults are updated to apply access changes to existing records. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the four record access controls in order: org-wide defaults, role hierarchies, sharing rules, manual sharing.
- [ ] Explain that org-wide defaults lock data down and the other tools open it up.
- [ ] Define Private, Public Read Only, Public Read/Write, and Controlled by Parent.
- [ ] Remember org-wide defaults can't exceed object permissions, and sharing rules can't restrict access.
- [ ] Apply the three questions to choose a default.
- [ ] Explain why Review is automatically Private.
- [ ] Know the Setup path to Sharing Settings and set internal and external defaults.
- [ ] Know what Grant Access Using Hierarchies does.
- [ ] Complete the Referral challenge with the Private default.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which are the four ways to control access to records?

- [x] **A. Organization-wide defaults** ✅
- [x] **B. Role hierarchies** ✅
- [x] **C. Sharing rules** ✅
- [x] **D. Manual sharing** ✅
- [ ] E. Field-level security

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The four record-level controls are org-wide defaults, role hierarchies, sharing rules, and manual sharing. Field-level security controls field visibility, not record access.

### Question 2

What should the org-wide default for an object represent?

- [ ] A. The access of the most privileged user
- [x] **B. The access of the most restricted user** ✅
- [ ] C. The access of the record owner
- [ ] D. The access of administrators

**Answer:** B

> [!TIP]
>
> **Why:** Org-wide defaults lock data down to the most restrictive level needed. Other tools then open access up.

### Question 3

Can an org-wide default give a user more access than their object permissions allow?

- [ ] A. Yes, Public Read/Write always lets users edit
- [x] **B. No, org-wide defaults can never grant more than object permissions** ✅
- [ ] C. Yes, but only for external users
- [ ] D. Only for custom objects

**Answer:** B

> [!TIP]
>
> **Why:** Object permissions are the baseline. Org-wide defaults only modify them for records the user doesn't own and can't exceed them.

### Question 4

Which org-wide default fits the Position object, where standard employees can view all positions but not edit any?

- [ ] A. Private
- [x] **B. Public Read Only** ✅
- [ ] C. Public Read/Write
- [ ] D. Controlled by Parent

**Answer:** B

> [!TIP]
>
> **Why:** Everyone may see every position, but no standard employee may edit one, so Public Read Only is right.

### Question 5

Why can't you set the org-wide default for the Review object?

- [ ] A. It's a standard object
- [x] **B. It's the detail side of a master-detail relationship and inherits its parent's sharing setting** ✅
- [ ] C. It has no owner
- [ ] D. It's external only

**Answer:** B

> [!TIP]
>
> **Why:** A detail record in a master-detail relationship automatically inherits its parent's sharing setting, so Review is Private.

### Question 6

Which statements about sharing rules are true?

- [x] **A. They can only grant additional access** ✅
- [ ] B. They can restrict access below the org-wide default
- [x] **C. They are automatic exceptions to org-wide defaults for groups of users** ✅
- [ ] D. They are created by record owners using the Share button

**Answer:** A, C

> [!TIP]
>
> **Why:** Sharing rules are automatic exceptions that expand access. They can't restrict access, and the Share button is manual sharing.

### Question 7

Which setting makes a user able to view, edit, or delete a record only if they can do so on the parent record?

- [ ] A. Private
- [ ] B. Public Read Only
- [ ] C. Public Read/Write
- [x] **D. Controlled by Parent** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Controlled by Parent ties access to the parent object's record access.

### Question 8

A custom object's org-wide default is Private, but you don't want managers above the owner to see records. What do you do?

- [x] **A. Deselect Grant Access Using Hierarchies** ✅
- [ ] B. Create a sharing rule
- [ ] C. Set it to Controlled by Parent
- [ ] D. Use manual sharing

**Answer:** A

> [!TIP]
>
> **Why:** Deselecting Grant Access Using Hierarchies stops the role hierarchy giving automatic access. Only the owner and users granted access through sharing features then see the records.

### Question 9

Where do you configure org-wide defaults?

- [x] **A. Setup > Sharing Settings > Edit in Organization-Wide Defaults** ✅
- [ ] B. Setup > Profiles
- [ ] C. Setup > Object Manager > Fields
- [ ] D. Setup > Permission Set Groups

**Answer:** A

> [!TIP]
>
> **Why:** Search Sharing Settings in Setup and click Edit in the Organization-Wide Defaults area.

### Question 10

What happens after you save changes to org-wide defaults?

- [ ] A. Nothing until you run a batch job
- [x] **B. Sharing recalculation runs automatically and you get an email when it's done** ✅
- [ ] C. Users must log out and back in
- [ ] D. All sharing rules are deleted

**Answer:** B

> [!TIP]
>
> **Why:** Updating org-wide defaults automatically runs sharing recalculation, and you're emailed when it completes. You can check status in View Setup Audit Trail.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C, D |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, C |
| 7 | D |
| 8 | A |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Control Access to Records](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_records)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **4️⃣ Control Access to Fields**](../04-control-access-to-fields/README.md) · [↪️ Next **6️⃣ Create a Role Hierarchy**](../06-create-a-role-hierarchy/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
