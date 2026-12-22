# Create a Permission Set Group

> [!NOTE]
>
> Section 2 of 3 · Module [Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups) · original page: [Create a Permission Set Group](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups/create-a-permission-set-group)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through creating your first permission set group, `Sales Processing`, for a sales orders processing job function requested by VP of sales E.J. Agarwal. You build two task-based permission sets (`Sales Orders` and `Sales Contracts`), create two users, bundle the permission sets into a group, assign a user, and see that licensing rules still apply. You also learn how to analyze your existing profiles and permission sets so you can move from a profile-based model to one that uses permission set groups. The hands-on challenge asks you to add the Edit Activated Orders app permission to the `Sales Orders` permission set.

---
---

[↩️ Back to **Permission Set Groups**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Permission Set Groups**](../01-get-started-with-permission-set-groups/README.md) · [↪️ Next **3️⃣ Mute Permissions in Permission Set Groups**](../03-mute-permissions-in-permission-set-groups/README.md)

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

### 1. Business requirements

- Some sales staff need to change orders (User Group 1). Others need to change both orders and contracts (User Group 2).
- Create permission sets based on tasks, then group them in a permission set group that matches the job function.
- Permission sets stay reusable. You can assign them individually or include them in other groups, so you avoid making a unique permission set for one person.
- Permission set `Sales Orders`: activate, read, create, edit and delete orders.
- Permission set `Sales Contracts`: read, create, edit and delete contracts.

### 2. Creating the permission sets

- In Setup, use Quick Find to open Permission Sets, click New, enter the Label, and keep License as None.
- For `Sales Orders`, open App Permissions, click Edit, and enable Activate Orders in the Sales section. On save, a Permission Changes Confirmation shows that Read Order and Edit Order are also enabled, because activating orders depends on reading and editing them.
- Then open Object Settings for Orders, click Edit, and enable Create and Delete.
- For `Sales Contracts`, open Object Settings for Contracts, click Edit, and enable Read, Create, Edit and Delete.

### 3. Creating users

- Max Jackson: title Sales Contracts Manager, license Salesforce, profile Minimum Access - Salesforce.
- Anuj Singh: title Sales Coordinator, license Force.com - Free, profile Force.com - Free User.
- Any email address works. Username and Nickname populate automatically.

### 4. Creating the permission set group and assigning users

- In Setup, open Permission Set Groups, click New Permission Set Group, enter the label `Sales Processing`, and save.
- Under Permission Sets, click Permission Sets in Group, then Add Permission Set. Select `Sales Orders` and `Sales Contracts`, click Add, then Done.
- Confirm that the group status is Updated. Under Combined Permissions, Object Settings shows the access from both permission sets for Contracts and Orders.
- To assign users, click Manage Assignments, then Add Assignments. Select the user, click Next, then Assign.
- Max Jackson is assigned successfully. Anuj Singh causes an error, because his Force.com - Free license does not permit the permissions. Licensing requirements are the same for permission set groups as for permission sets.

### 5. Analyzing your existing permissions structure

- Follow the principle of least privilege: users get the least permissions needed for their job.
- Profiles provide default settings such as default record type and IP range. Each user has only one profile. Salesforce recommends the Minimum Access - Salesforce profile as a best practice.
- Permission sets are collections of settings and permissions that allow additional tasks the profile does not enable.
- Permission set groups bundle permission sets. Users receive the combined permissions of all permission sets in the group. Groups correspond to job functions.
- Analysis steps: list the tasks in the job function, decide whether to modify existing permission sets or create new ones, then check which users perform that function and assign them.
- If a user should not have a permission, ask whether the group needs it. If it does, consider assigning the user to a different group that suits them better.
- When you create a new permission set, consider whether other job functions and groups could reuse it.
- If a job function changes, update the group by adding a permission set or by adding a permission to an existing permission set in the group.

### 6. Tools to help

- The User Access and Permissions Assistant app on AgentExchange helps you see a user's permissions and convert some profiles to permission sets.
- Click View Summary on a permission set or group detail page to see enabled object, user, field and custom permissions. It also shows which groups include a permission set, and the reverse.
- After analysis, migrate your profile-based model to the permission set and permission set group model.

### 7. Hands-on challenge

- Permission set: `Sales Orders`. App: Sales. App permission: Edit Activated Orders.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Permission set | A collection of settings and permissions that grants users access to extra tasks beyond their profile. |
| Permission set group | A bundle of permission sets. Users assigned to it receive the combined permissions of all its permission sets, and it corresponds to a job function. |
| Profile | Provides a user's default settings, such as default record type and IP range. Each user has exactly one. |
| Minimum Access - Salesforce | The profile Salesforce recommends as a best practice to assign to users, with additional access granted through permission sets. |
| Principle of least privilege | Users should have only the permissions necessary to do their job. |
| Combined Permissions | The section of a permission set group that shows the merged access from all permission sets in the group. |
| User Access and Permissions Assistant | An AgentExchange app that shows user permissions and can convert some profiles to permission sets. |
| View Summary | A button on permission set and group detail pages that shows enabled permissions and related groups or sets. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why permission sets are task-based and reusable.
- [ ] I can create the `Sales Orders` and `Sales Contracts` permission sets with the right permissions.
- [ ] I know why enabling Activate Orders also enables Read and Edit Order.
- [ ] I can create a permission set group, add permission sets to it, and confirm the Updated status.
- [ ] I can assign users with Manage Assignments and explain why a license mismatch causes an error.
- [ ] I can describe the roles of profiles, permission sets and permission set groups.
- [ ] I can state the principle of least privilege and the steps to analyze existing permissions.
- [ ] I know what the User Access and Permissions Assistant and View Summary do.
- [ ] I know the challenge: enable Edit Activated Orders in `Sales Orders`.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What happens when you enable Activate Orders in the `Sales Orders` permission set?

- [ ] A. Only Activate Orders is enabled
- [x] **B. Read Order and Edit Order are also enabled, because activation depends on them** ✅
- [ ] C. Create Order and Delete Order are also enabled
- [ ] D. The save fails until you enable Read Order manually

**Answer:** B

> [!TIP]
>
> **Why:** A Permission Changes Confirmation shows that Read Order and Edit Order are enabled too, since order activation depends on reading and editing orders. Create and Delete are not included and had to be enabled separately in Object Settings.

### Question 2

Why did adding Anuj Singh to the `Sales Processing` group produce an error?

- [ ] A. The group was still in Outdated status
- [ ] B. Anuj has the wrong title
- [x] **C. His Force.com - Free license does not permit the permissions in the group** ✅
- [ ] D. Only one user can be assigned to a group

**Answer:** C

> [!TIP]
>
> **Why:** Licensing rules are the same as for permission sets. A user can't be assigned a group whose permissions their license doesn't allow. Title and the number of assignees are not the cause.

### Question 3

How many profiles can each user have?

- [x] **A. One** ✅
- [ ] B. Two
- [ ] C. Unlimited
- [ ] D. One per permission set

**Answer:** A

> [!TIP]
>
> **Why:** Each user has only one profile. Permission sets and groups add further access.

### Question 4

Which statements about permission set groups are true?

- [x] **A. They correspond to job functions** ✅
- [x] **B. Users receive the combined permissions of all permission sets in the group** ✅
- [ ] C. Permission sets in a group cannot be assigned to users individually
- [x] **D. They can be updated if a job function changes** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Groups map to job functions, combine permissions, and are easy to adjust by adding permission sets or permissions. Permission sets stay reusable and can still be assigned individually or used in other groups.

### Question 5

Which profile does Salesforce recommend as a best practice to assign to users?

- [ ] A. Standard User
- [x] **B. Minimum Access - Salesforce** ✅
- [ ] C. System Administrator
- [ ] D. Force.com - Free User

**Answer:** B

> [!TIP]
>
> **Why:** Minimum Access - Salesforce is recommended, and access is then granted through permission sets and groups.

### Question 6

After creating the group, which status should you confirm before checking Combined Permissions?

- [ ] A. Active
- [x] **B. Updated** ✅
- [ ] C. Assigned
- [ ] D. Muted

**Answer:** B

> [!TIP]
>
> **Why:** The group status should be Updated, which shows the combined permissions have been calculated.

### Question 7

Which permission set contains Create and Delete on Orders in this unit?

- [ ] A. `Sales Contracts`
- [ ] B. `Sales Processing`
- [x] **C. `Sales Orders`** ✅
- [ ] D. Minimum Access - Salesforce

**Answer:** C

> [!TIP]
>
> **Why:** `Sales Orders` holds the order permissions. `Sales Contracts` holds contract permissions, and `Sales Processing` is the group that contains both.

### Question 8

A user in the `Sales Processing` group should not have Activate Orders. What does the unit suggest?

- [ ] A. Ignore it
- [x] **B. Check whether the group needs the permission. If it does, see whether the user fits a different, better-suited group** ✅
- [ ] C. Delete the user
- [ ] D. Change the user's license to Salesforce Platform

**Answer:** B

> [!TIP]
>
> **Why:** Permissions in the group must align with the job function's tasks. Review the function's goals, and consider a different group for the user if needed.

### Question 9

What does View Summary on a permission set or group show?

- [ ] A. Login history
- [x] **B. Enabled object, user, field and custom permissions, and which groups include the permission set and vice versa** ✅
- [ ] C. Only the assigned users
- [ ] D. Only the license type

**Answer:** B

> [!TIP]
>
> **Why:** The summaries show enabled permissions and the relationships between groups and permission sets.

### Question 10

What is the app permission requirement of the hands-on challenge?

- [x] **A. Enable Edit Activated Orders in the Sales app permissions of `Sales Orders`** ✅
- [ ] B. Delete the `Sales Contracts` set
- [ ] C. Assign Anuj Singh to the group
- [ ] D. Create a new profile

**Answer:** A

> [!TIP]
>
> **Why:** The challenge checks that the `Sales Orders` permission set has the Edit Activated Orders app permission in the Sales section.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | A, B, D |
| 5 | B |
| 6 | B |
| 7 | C |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Permission Set Group](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups/create-a-permission-set-group)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Permission Set Groups**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Permission Set Groups**](../01-get-started-with-permission-set-groups/README.md) · [↪️ Next **3️⃣ Mute Permissions in Permission Set Groups**](../03-mute-permissions-in-permission-set-groups/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
