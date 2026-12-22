# User Management

> [!NOTE]
>
> Study guide for the Trailhead module [User Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt) · 2 sections · 21 quiz questions · ~45 mins · +1,000 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **2️⃣ Prepare Your Salesforce Org for Users**](../02-prepare-your-salesforce-org-for-users/README.md) · [↪️ Next **4️⃣ View and Manage Users**](../04-view-and-manage-users/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Add New Users](01-add-new-users/README.md) · 11 questions
   - This unit explains what a Salesforce user is and how an admin adds and manages users. You learn what a user account contains (username, email, name, alias, nickname, license, profile, optional role), the key terms (username, user license, profile, role, alias), the guidelines for adding users, and how to add one user or up to 10 at a time. It also covers freezing a user to block login, deactivating a user to free the license, and using the User Access Summary to see what a user can access. The hands-on challenge has you create a user with the Salesforce license and the Minimum Access - Salesforce profile.
2. [2️⃣ Control What Your Users Can Access](02-control-what-your-users-can-access/README.md) · 10 questions
   - This unit explains how Salesforce controls what users can access. It covers the four levels of data access (organization, objects, fields, records). It then shows how to build permission sets, bundle them into permission set groups (including muting permissions and assigning the group), and set organization-wide sharing defaults. The hands-on challenge has you create an `Account_Access` permission set, a `Sales_User` permission set group with a `Sales_User_Muted` muting permission set, assign the group to a user, and set sharing defaults for Account, Contract and Opportunity.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Add New Users

- [ ] I can list the fields every user account contains and which are optional.
- [ ] I know a username must be email-formatted and unique across all Salesforce, while email addresses can repeat across orgs.
- [ ] I can add one user (New User) or up to 10 (Add Multiple Users) and explain why the license is chosen before the profile.
- [ ] I know users must change their password at first login and the login link works once.
- [ ] I can explain the difference between freezing and deactivating, and why users can't be deleted.
- [ ] I can explain why Minimum Access - Salesforce plus permission sets is recommended.
- [ ] I can describe roles and how the role hierarchy affects data visibility.
- [ ] I can find a user's permissions and what grants them with the User Access Summary.
- [ ] I can complete the challenge: Salesforce license, Minimum Access - Salesforce profile, Western Sales Team role.

### Control What Your Users Can Access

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

## 🔗 Source

- [User Management](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **2️⃣ Prepare Your Salesforce Org for Users**](../02-prepare-your-salesforce-org-for-users/README.md) · [↪️ Next **4️⃣ View and Manage Users**](../04-view-and-manage-users/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
