# Get Started with Permission Set Groups

> [!NOTE]
>
> Section 1 of 3 · Module [Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups) · original page: [Get Started with Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups/get-started-with-permission-set-groups)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces permission set groups. A permission set group bundles permission sets based on a job function, so you can assign one group to a user instead of many individual permission sets. The unit explains the benefits (simpler assignment while keeping least privilege), how groups help with managed package development, and how permissions in a group are recalculated when its permission sets change. The unit ends with a challenge worth 100 points, and the next unit has you create a group and assign it to users.

---
---

[↩️ Back to **Permission Set Groups**](../README.md) · [↪️ Next **2️⃣ Create a Permission Set Group**](../02-create-a-permission-set-group/README.md)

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

### 1. The basics of permission set groups

- A permission set group bundles permission sets together based on a job function.
- A permission set group includes all permissions in the permission sets it contains.
- A permission set can be included in more than one permission set group.
- Groups help simplify permission set management, because permission sets can multiply quickly, while still following the principle of least privilege.
- Permissions are granted to users based on the tasks they perform in their job functions.

### 2. Benefits and use case: Price Surveys

- Example: users under VP E.J. Agarwal need to create, edit and delete surveys; create and customize list views and reports; and create and edit price books.
- Option 1, one big permission set with all permissions, is discouraged because permission sets should stay fairly limited.
- Option 2, assigning users individually to many task-specific permission sets, is messy and hard to manage.
- Better option: create one `Price Surveys` permission set group that contains the needed permission sets, then assign the group to users. The users have different job titles (Consultant, Sales Manager, Sales Service Director), but all get the same group.
- Team changes, such as a contractor replacing a consultant or new hires, are handled by assigning the same group.
- The individual permission sets in a group can also be used outside the group.
- You can create a new permission set for a group, but limit it to a few related tasks.

### 3. Permission set groups in package development

- If you subscribe to an app that has permission set groups, you can add managed permission sets to your local group.
- You can also add a local permission set to a managed group.
- This lets you receive permission changes in a package upgrade while users keep the access they need.
- Muting is a feature that helps when you work with managed packages. A later unit covers it in detail.

### 4. Calculating permissions in a group

- Example group `Price Surveys` has three permission sets: Survey Creator Standard Permission Set, a custom permission set for list views and reports access, and a custom permission set for price book access.
- Changing a permission set, for example adding delete permission on price books, starts a recalculation. The recalculation propagates the change to every permission set group that contains that permission set.
- Changes that trigger a recalculation are changing existing permission sets, adding permission sets to the group, and removing permission sets from the group.
- While a group recalculates, assigned users keep the permissions from the last completed recalculation.
- The Status column in the Permission Set Groups list view shows the group status: Updated, Outdated, Updating or Failed.
- When you update a permission set, review the business requirements of all users assigned to that permission set and to related permission set groups.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Permission set group | A bundle of permission sets based on a job function. It includes all permissions from the permission sets it contains. |
| Permission set | A collection of settings and permissions that gives users access to specific tools and functions. It should stay limited to a few related tasks. |
| Principle of least privilege | Users get only the permissions they need to do their work. |
| Recalculation | The process that propagates a permission set change through the permission set groups that contain that permission set. |
| Status (permission set group) | Shows the state of a group's calculation. Valid values are Updated, Outdated, Updating and Failed. |
| Muting | A function that helps when working with managed packages. It is covered in a later unit. |
| Managed permission set | A permission set that comes from a managed package. A subscriber can add it to a local group. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state what a permission set group is.
- [ ] I can describe the Price Surveys use case and why a group beats one large permission set or many individual assignments.
- [ ] I can explain that a permission set can belong to multiple groups.
- [ ] I can explain how managed and local permission sets can be combined in groups.
- [ ] I can name the changes that trigger a recalculation.
- [ ] I know that users keep the last calculated permissions while a group recalculates.
- [ ] I can list the four group statuses: Updated, Outdated, Updating and Failed.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is a permission set group?

- [ ] A. A group of permissions in a permission set used for job functions
- [x] **B. A group of permission sets bundled together based on job function** ✅
- [ ] C. A permission set for Chatter group users
- [ ] D. A set of permissions and profiles

**Answer:** B

> [!TIP]
>
> **Why:** A permission set group bundles permission sets together based on a job function. It is a group of permission sets, not a group of permissions inside one set. It is unrelated to Chatter groups and does not include profiles.

### Question 2

What are the benefits of using permission set groups?

- [x] **A. Simplified user assignments of permissions based on job functions** ✅
- [ ] B. Automatic assignment of permissions to users
- [ ] C. Improved user group collaboration
- [ ] D. Ability to grant more permissions than what users need to perform their work

**Answer:** A

> [!TIP]
>
> **Why:** Groups simplify assigning permissions by job function while keeping least privilege. They do not assign permissions automatically, they are not about collaboration, and they do not exist to over-grant access.

### Question 3

Can a single permission set be included in more than one permission set group?

- [x] **A. Yes** ✅
- [ ] B. No, only one group at a time

**Answer:** A

> [!TIP]
>
> **Why:** A permission set can be included in more than one permission set group. It can also be used outside any group.

### Question 4

Which changes trigger a recalculation of a permission set group? Select all that apply.

- [x] **A. Changing an existing permission set in the group** ✅
- [x] **B. Adding a permission set to the group** ✅
- [x] **C. Removing a permission set from the group** ✅
- [ ] D. Viewing the group's list view

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Changing, adding or removing permission sets triggers a recalculation. Viewing a list view changes nothing.

### Question 5

While a permission set group is recalculating, what permissions do assigned users have?

- [ ] A. No permissions
- [x] **B. Permissions as of the last completed recalculation** ✅
- [ ] C. Only the new permissions
- [ ] D. All permissions in the org

**Answer:** B

> [!TIP]
>
> **Why:** Assigned users keep the permissions from the last completed recalculation until the new one finishes.

### Question 6

Which are valid permission set group statuses? Select all that apply.

- [x] **A. Updated** ✅
- [x] **B. Outdated** ✅
- [x] **C. Updating** ✅
- [x] **D. Failed** ✅
- [ ] E. Deleted

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The valid statuses are Updated, Outdated, Updating and Failed. Deleted is not a status.

### Question 7

You subscribe to a managed package app that has permission set groups. What can you do?

- [x] **A. Add managed permission sets to your local group, or add a local permission set to a managed group** ✅
- [ ] B. Nothing, managed groups cannot be touched
- [ ] C. Only edit the managed permission sets directly
- [ ] D. Convert the managed group into a profile

**Answer:** A

> [!TIP]
>
> **Why:** Both options are supported. This lets you receive package upgrade changes while users keep the access they need.

### Question 8

Many users do price survey work but have different job titles. What is the recommended approach?

- [ ] A. Create one large permission set with every permission
- [ ] B. Assign each user to many individual task permission sets
- [x] **C. Create a `Price Surveys` permission set group and assign it to the users** ✅
- [ ] D. Give them all the same profile with extra permissions

**Answer:** C

> [!TIP]
>
> **Why:** A single group around the job function makes assignment easy and scales as the team changes. A large permission set goes against keeping permission sets limited, and individual assignment is messy.

### Question 9

You add delete permission to a permission set used in a permission set group. What happens?

- [ ] A. Nothing until you reassign users
- [x] **B. A recalculation propagates the change to the groups containing that permission set** ✅
- [ ] C. The permission set is removed from the group
- [ ] D. The group is deleted

**Answer:** B

> [!TIP]
>
> **Why:** Changing a permission set starts a recalculation that propagates the change to the groups containing it. You should also review the business requirements of all users affected.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | A, B, C |
| 5 | B |
| 6 | A, B, C, D |
| 7 | A |
| 8 | C |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups/get-started-with-permission-set-groups)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Permission Set Groups**](../README.md) · [↪️ Next **2️⃣ Create a Permission Set Group**](../02-create-a-permission-set-group/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
