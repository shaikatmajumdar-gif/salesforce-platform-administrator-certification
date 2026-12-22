# Permission Set Groups

> [!NOTE]
>
> Study guide for the Trailhead module [Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups) · 3 sections · 29 quiz questions · ~40 mins · +1,100 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **8️⃣ Data Security**](../08-data-security/README.md) · [↪️ Next **1️⃣0️⃣ Protect Your Data in Salesforce**](../10-protect-your-data-in-salesforce/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with Permission Set Groups](01-get-started-with-permission-set-groups/README.md) · 9 questions
   - This unit introduces permission set groups. A permission set group bundles permission sets based on a job function, so you can assign one group to a user instead of many individual permission sets. The unit explains the benefits (simpler assignment while keeping least privilege), how groups help with managed package development, and how permissions in a group are recalculated when its permission sets change. The unit ends with a challenge worth 100 points, and the next unit has you create a group and assign it to users.
2. [2️⃣ Create a Permission Set Group](02-create-a-permission-set-group/README.md) · 10 questions
   - This unit walks you through creating your first permission set group, `Sales Processing`, for a sales orders processing job function requested by VP of sales E.J. Agarwal. You build two task-based permission sets (`Sales Orders` and `Sales Contracts`), create two users, bundle the permission sets into a group, assign a user, and see that licensing rules still apply. You also learn how to analyze your existing profiles and permission sets so you can move from a profile-based model to one that uses permission set groups. The hands-on challenge asks you to add the Edit Activated Orders app permission to the `Sales Orders` permission set.
3. [3️⃣ Mute Permissions in Permission Set Groups](03-mute-permissions-in-permission-set-groups/README.md) · 10 questions
   - This unit explains muting permission sets, a feature of permission set groups. A muting permission set lets you disable selected permissions inside one permission set group without changing the underlying permission sets. You learn why you would mute a permission, how to create a muting permission set and mute permissions (the Sales Processing and Contracts example), how muting affects permission dependencies, and how muting helps with managed packages. The unit ends with a hands-on challenge: in the Sales Processing permission set group, use the Contracts Permissions Muted muting permission set to mute the Edit and Delete permissions on the Contracts object.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with Permission Set Groups

- [ ] I can state what a permission set group is.
- [ ] I can describe the Price Surveys use case and why a group beats one large permission set or many individual assignments.
- [ ] I can explain that a permission set can belong to multiple groups.
- [ ] I can explain how managed and local permission sets can be combined in groups.
- [ ] I can name the changes that trigger a recalculation.
- [ ] I know that users keep the last calculated permissions while a group recalculates.
- [ ] I can list the four group statuses: Updated, Outdated, Updating and Failed.

### Create a Permission Set Group

- [ ] I can explain why permission sets are task-based and reusable.
- [ ] I can create the `Sales Orders` and `Sales Contracts` permission sets with the right permissions.
- [ ] I know why enabling Activate Orders also enables Read and Edit Order.
- [ ] I can create a permission set group, add permission sets to it, and confirm the Updated status.
- [ ] I can assign users with Manage Assignments and explain why a license mismatch causes an error.
- [ ] I can describe the roles of profiles, permission sets and permission set groups.
- [ ] I can state the principle of least privilege and the steps to analyze existing permissions.
- [ ] I know what the User Access and Permissions Assistant and View Summary do.
- [ ] I know the challenge: enable Edit Activated Orders in `Sales Orders`.

### Mute Permissions in Permission Set Groups

- [ ] I can explain why you would mute a permission rather than create a new permission set.
- [ ] I know a group can have up to one muting permission set.
- [ ] I know muting affects only users in that group, and permissions granted elsewhere still apply.
- [ ] I can list the steps to create a muting permission set inside a permission set group.
- [ ] I understand that muting a permission also mutes its dependent permissions, and I know to check the confirmation message.
- [ ] I can explain how muting helps with managed package updates.
- [ ] I can complete the challenge: mute Edit and Delete on Contracts in Contracts Permissions Muted for Sales Processing.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Permission Set Groups](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **8️⃣ Data Security**](../08-data-security/README.md) · [↪️ Next **1️⃣0️⃣ Protect Your Data in Salesforce**](../10-protect-your-data-in-salesforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
