# Mute Permissions in Permission Set Groups

> [!NOTE]
>
> Section 3 of 3 · Module [Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups) · original page: [Mute Permissions in Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups/mute-permissions-in-permission-set-groups)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains muting permission sets, a feature of permission set groups. A muting permission set lets you disable selected permissions inside one permission set group without changing the underlying permission sets. You learn why you would mute a permission, how to create a muting permission set and mute permissions (the Sales Processing and Contracts example), how muting affects permission dependencies, and how muting helps with managed packages. The unit ends with a hands-on challenge: in the Sales Processing permission set group, use the Contracts Permissions Muted muting permission set to mute the Edit and Delete permissions on the Contracts object.

---
---

[↩️ Back to **Permission Set Groups**](../README.md) · [⬅️ Previous **2️⃣ Create a Permission Set Group**](../02-create-a-permission-set-group/README.md)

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

### 1. What Is Muting?

- A permission set group includes all permissions of its included permission sets, and one permission set can be included in more than one group.
- A muting permission set disables (mutes) selected permissions within a permission set group. It can mute object, field, and user permissions and other access settings.
- You can have up to one muting permission set per permission set group.
- Muting improves reusability. Put all permissions for a task or feature in one permission set, then mute what a given persona-based group should not have. This avoids many near-duplicate permission sets.
- Example: a Service Reps group needs the Case Management permission set, but that set includes Delete on Cases. Create a muting permission set that mutes only Delete on Cases. You don't edit the shared permission set, which could affect other users, and you don't create a new permission set, which would be harder to manage.

### 2. Muting Permission Set Considerations

- Muting affects only users assigned to the permission set group that contains the muting permission set.
- Users assigned directly to the permission set outside the group aren't affected.
- If a user gets the same permission through a profile, another permission set, or a different permission set group, the user keeps it despite the muting permission set.
- The User Access Summary and Permission Set Group Summary both take muting permission sets into account when showing which permissions are enabled.

### 3. Try Muting Out: the scenario and plan

- The Sales Processing group contains Sales Orders (activate orders; read, create, edit, delete orders) and Sales Contracts (read, create, edit, delete contracts).
- Alyssa's team needs to read, create, edit, delete, view all, and modify all contracts. It also needs to activate contracts and delete activated contracts.
- Adding those permissions to Sales Contracts would give Sales Processing users permissions they don't need.
- Plan: (1) Create the muting permission set first, so Sales Processing users never get the broader permissions, even temporarily. (2) Add Alyssa's permissions to the Sales Contracts permission set. (3) Create a Contracts Processing permission set group for Alyssa's team and add the updated Sales Contracts permission set.

### 4. Try Muting Out: steps

- Create the muting permission set. In Setup, go to Permission Set Groups and open Sales Processing. Under Permission Sets click Muting Permission Set in Group, then New. Use label `Contracts Permissions Muted` and API name `Contracts_Permissions_Muted`, then save.
- Open the muting permission set. In Find Settings, search Contracts and select Contracts, then click Edit. Mute the View All Records and Modify All Records object permissions, then save.
- In Find Settings, search Contracts and select Activate Contracts, then click Edit. Under Sales, mute Activate Contracts and Delete Activated Contracts, then save.
- Then enable these in the Sales Contracts permission set: the Activate Contracts and Delete Activated Contracts app (user) permissions, and View All Records and Modify All Records on Contracts. They stay muted in Sales Processing, but members of Contracts Processing get them.

### 5. Muting and Permission Dependencies

- Muting a permission also mutes the permissions that depend on it.
- Example: if a user has Create, Read, Edit, Delete, View All Records, and Modify All Records on an object and you mute Read, then all the others are muted too, because users can't do those tasks without Read.
- Dependencies can be tricky. Read the permission change confirmation message when you save. For example, muting Activate Orders also mutes Edit Activated Orders.
- Keep dependencies in mind so you don't remove permissions from users who need them. See Salesforce Help for the muting dependencies.

### 6. Muting in Installed Packages

- If you add a managed permission set from an installed managed package to a permission set group, you can mute permissions for features you aren't ready to adopt.
- Example: an ISV update adds a new field to the managed permission set. You take the update but mute that field permission until you're ready to use it.

### 7. Challenge

- Permission set group: Sales Processing. Muting permission set: Contracts Permissions Muted. Object: Contracts. Permissions to mute: Edit and Delete.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Permission set group | A bundle of permission sets, usually based on a job function. It grants all permissions of its included permission sets. |
| Muting permission set | A permission set in a permission set group that disables selected permissions for that group's users. Each group can have up to one. |
| Mute | To disable a permission within a permission set group without changing the underlying permission set. |
| Permission dependency | A relationship where one permission requires another. Muting the required permission also mutes the dependent ones. |
| Managed permission set | A permission set installed from a managed package. An ISV can update it, and you can mute parts of it in your groups. |
| User Access Summary / Permission Set Group Summary | Views that show the permissions users or groups have. Both account for muting permission sets. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain why you would mute a permission rather than create a new permission set.
- [ ] I know a group can have up to one muting permission set.
- [ ] I know muting affects only users in that group, and permissions granted elsewhere still apply.
- [ ] I can list the steps to create a muting permission set inside a permission set group.
- [ ] I understand that muting a permission also mutes its dependent permissions, and I know to check the confirmation message.
- [ ] I can explain how muting helps with managed package updates.
- [ ] I can complete the challenge: mute Edit and Delete on Contracts in Contracts Permissions Muted for Sales Processing.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the main purpose of a muting permission set?

- [x] **A. To disable selected permissions for users within a specific permission set group** ✅
- [ ] B. To permanently remove permissions from a permission set for all users
- [ ] C. To grant additional permissions to a profile
- [ ] D. To delete a permission set group

**Answer:** A

> [!TIP]
>
> **Why:** A muting permission set disables selected permissions only within the group that contains it. It doesn't change the underlying permission set or affect users outside the group.

### Question 2

How many muting permission sets can a permission set group have?

- [ ] A. None
- [x] **B. Up to one** ✅
- [ ] C. Up to five
- [ ] D. Unlimited

**Answer:** B

> [!TIP]
>
> **Why:** Each permission set group can have up to one muting permission set.

### Question 3

A user is assigned a permission set group that mutes Delete on Cases. The user also has Delete on Cases through their profile. What happens?

- [ ] A. The user loses Delete because muting always wins
- [x] **B. The user keeps Delete because it is granted through the profile** ✅
- [ ] C. The user can delete only their own cases
- [ ] D. An error is shown on assignment

**Answer:** B

> [!TIP]
>
> **Why:** Muting applies only to permissions granted via the group. If the same permission comes from a profile, another permission set, or another group, the user still has it.

### Question 4

Which kinds of permissions can a muting permission set mute?

- [ ] A. Only object permissions
- [ ] B. Only field permissions
- [x] **C. Object, field, and user permissions and other access settings** ✅
- [ ] D. Only user permissions

**Answer:** C

> [!TIP]
>
> **Why:** Muting permission sets can mute object, field, and user permissions and other access settings.

### Question 5

In the Contracts scenario, why should you create the muting permission set BEFORE updating the Sales Contracts permission set?

- [ ] A. Salesforce requires it alphabetically
- [x] **B. So Sales Processing users never receive the broader contract permissions, even temporarily** ✅
- [ ] C. Because permission sets can't be edited after a group is created
- [ ] D. To make the permission set group inactive

**Answer:** B

> [!TIP]
>
> **Why:** Muting first keeps the Sales Processing group's integrity. Users there never get View All, Modify All, Activate Contracts, or Delete Activated Contracts.

### Question 6

You mute the Read permission on an object in a permission set group where users also have Create, Edit, Delete, View All Records, and Modify All Records. What is the result?

- [ ] A. Only Read is muted
- [ ] B. Read and Create are muted
- [x] **C. All of those permissions are muted because they depend on Read** ✅
- [ ] D. Nothing changes until users log in again

**Answer:** C

> [!TIP]
>
> **Why:** Dependent permissions are also muted, because users can't create, edit, delete, view all, or modify all without Read.

### Question 7

Which statements about muting are true? (Select all that apply.)

- [x] **A. Users assigned directly to the permission set outside the group are not affected** ✅
- [x] **B. User Access Summary takes muting permission sets into account** ✅
- [ ] C. Muting changes the original permission set for all users
- [x] **D. Permission Set Group Summary takes muting permission sets into account** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Muting only affects users via the group. Both the User Access Summary and the Permission Set Group Summary reflect muting. The original permission set is not modified.

### Question 8

How can muting help with a managed package permission set added to a group after an ISV update adds a new field?

- [ ] A. It prevents the package from updating
- [x] **B. You can receive the update but mute the new field permission until you're ready** ✅
- [ ] C. It uninstalls the package
- [ ] D. It converts the managed permission set into an unmanaged one

**Answer:** B

> [!TIP]
>
> **Why:** You still get the update's benefits but can mute the new field permission until you want to adopt it.

### Question 9

In the Sales Processing example, which permissions did the muting permission set mute?

- [x] **A. View All Records and Modify All Records on Contracts, plus Activate Contracts and Delete Activated Contracts** ✅
- [ ] B. Read and Create on Orders
- [ ] C. Activate Orders only
- [ ] D. Delete on Cases

**Answer:** A

> [!TIP]
>
> **Why:** Contracts Permissions Muted mutes View All Records and Modify All Records on Contracts, plus the Activate Contracts and Delete Activated Contracts user permissions.

### Question 10

If you mute Activate Orders, what other permission is muted?

- [x] **A. Edit Activated Orders** ✅
- [ ] B. Read Orders
- [ ] C. Delete Contracts
- [ ] D. Create Contracts

**Answer:** A

> [!TIP]
>
> **Why:** The unit says muting Activate Orders also mutes Edit Activated Orders because of the dependency.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | C |
| 7 | A, B, D |
| 8 | B |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Mute Permissions in Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups/mute-permissions-in-permission-set-groups)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Permission Set Groups**](../README.md) · [⬅️ Previous **2️⃣ Create a Permission Set Group**](../02-create-a-permission-set-group/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
