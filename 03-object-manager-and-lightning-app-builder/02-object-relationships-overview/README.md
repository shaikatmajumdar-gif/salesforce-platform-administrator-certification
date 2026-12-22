# Object Relationships Overview

> [!NOTE]
>
> Link · ~10 mins · original page: [Object Relationships Overview](https://help.salesforce.com/articleView?id=sf.overview_of_custom_object_relationships.htm&type=5)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the types of object relationships in Salesforce and how each one affects data deletion, sharing, security and required fields on page layouts. You create relationships by adding custom relationship fields to an object. The types covered are master-detail, many-to-many (built on master-detail with a junction object), lookup, external lookup, indirect lookup and hierarchical. Choose the type before you build, because it determines how records behave. Examples include linking a custom Bug object to cases, Account—Expense Report—Expense Line Item, and a hierarchical field that stores each user's direct manager.

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **1️⃣ Data Modeling**](../01-data-modeling/README.md) · [↪️ Next **3️⃣ Lightning Experience Customization**](../03-lightning-experience-customization/README.md)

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

### 1. Why relationships matter

- Relationships link objects so users can see related data when they view a record. Example: a custom Bugs object linked to cases to track product defects.
- You define relationships by creating custom relationship fields on an object.
- The relationship type determines how data deletion, sharing and required fields on page layouts are handled.

### 2. Master-detail relationships

- The master record controls certain behaviors of the detail and subdetail records. Example: Account—Expense Report—Expense Line Item.
- Deleting a detail record sends it to the Recycle Bin and leaves the master intact. Deleting a master record also deletes its detail and subdetail records.
- Undeleting a detail restores it. Undeleting a master also undeletes its detail and subdetail records. If you delete a detail and later separately delete its master, you can't undelete the detail, because it has no master to relate to.
- By default records can't be reparented. Administrators can allow reparenting for child records on custom objects by selecting Allow reparenting in the master-detail relationship definition.
- The Owner field on detail and subdetail records isn't available. It is automatically set to the owner of the master record.
- Custom objects on the detail side can't have sharing rules, manual sharing or queues, because these require the Owner field.
- Detail and subdetail records inherit security settings and permissions from the master. You can't set permissions on the detail independently.
- The master-detail field is required on the page layout of the detail and subdetail records.
- The master can be a standard object (such as Account or Opportunity) or a custom object.
- Best practice: don't exceed 10,000 child records for a master-detail relationship.
- Each custom object can have up to two master-detail relationships and up to 40 total relationships.
- The Related To entry can't be changed after you save the relationship.
- Broken permission dependencies: if the child object has Modify All Records or View All Records, the parent gets View All Records. If the child has View All Records or Read, the parent gets Read. In Setup, Salesforce fixes the parent on the first save of the profile or permission set. With the API, you must fix them manually.
- Knowledge: when a draft article version is created from a published version, the Roll Up Summary field values and custom field values carry forward. Custom object records associated with the published KnowledgeArticleVersion are not carried over to the draft.

### 3. Many-to-many relationships

- You model many-to-many relationships with master-detail relationships between any two objects.
- Each record of one object can link to multiple records of the other, and vice versa. Example: a Bug can relate to many cases, and a case can relate to many bugs.
- You use a junction object to connect the two objects.

### 4. Lookup relationships

- Lookup relationships link two objects. They are similar to master-detail, but they don't support sharing or roll-up summary fields.
- You can link two different objects, or link an object to itself (except the user object, which uses the hierarchical type). Example: a Bug linked to itself to show related bugs.
- Options when you create one: make the lookup field required (it is then required on the page layout too); Clear the value of this field (the default) when the lookup record is deleted; or don't allow deletion of the lookup record that is part of the relationship. The last option protects dependencies such as a workflow rule.
- Deleting a record that has child records isn't allowed, unless the children are soft-deleted (in the Recycle Bin). If all children are soft-deleted, the parent is deleted and the soft-deleted children are permanently removed from the Recycle Bin.
- Cascade-delete and its related options aren't available for lookups to business hours, network, lead, price book, product or user objects.
- You can add the lookup field to page layouts and create a related list on the associated object's layouts. Example: a PTO Request lookup to User.
- If the parent in a lookup is deleted, field history tracking on the child doesn't record the deletion.
- You can't delete an object or record in a lookup relationship if the combined number of records in the two linked objects is more than 100,000. Delete enough child records first.
- When you delete an object used by a lookup field, delete the field too. Either delete the field first in Setup, or use the Metadata API with a delete manifest that uses `purgeOnDelete`. Otherwise the object can't be deleted.

### 5. External and indirect lookups

- External lookup: links a child standard, custom or external object to a parent external object. The standard External ID field on the parent is matched against the values of the child's external lookup field.
- Indirect lookup: links a child external object to a parent standard or custom object. You pick a custom, unique, external ID field on the parent to match against the child's indirect lookup field, whose values come from an external data source.

### 6. Hierarchical relationships

- A special lookup relationship available only for the user object.
- It associates one user with another, and the chain must not refer to itself directly or indirectly.
- Example: a custom hierarchical field that stores each user's direct manager.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Master-detail relationship | A tight relationship in which the master record controls the detail and subdetail records' deletion, ownership, sharing and security. |
| Junction object | A custom object with two master-detail relationships, used to model a many-to-many relationship between two objects. |
| Lookup relationship | A looser link between two objects. It doesn't support sharing or roll-up summary fields. |
| External lookup | A relationship from a child standard, custom or external object to a parent external object, matched on the parent's External ID field. |
| Indirect lookup | A relationship from a child external object to a parent standard or custom object, matched on a unique external ID field on the parent. |
| Hierarchical relationship | A special lookup available only on the user object, for example to store a user's manager. |
| Reparenting | Changing a child record's parent. It is off by default in master-detail relationships and enabled with Allow reparenting on custom objects. |
| Broken permission dependency | A case where the child object has permissions that the parent object must also have, such as View All Records or Read. |
| `purgeOnDelete` | A Metadata API delete manifest option used to delete an object and its lookup field together. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Name the six relationship types and what each one links.
- [ ] Describe the delete and undelete behavior in master-detail, including the case where you delete a detail and then its master.
- [ ] Remember that detail records inherit the master's owner, security and sharing, and have no Owner field.
- [ ] Remember the limits: 2 master-detail relationships and 40 total relationships per custom object, and the 10,000 child record best practice.
- [ ] Know how to model a many-to-many relationship with a junction object.
- [ ] Know what lookups don't support (sharing and roll-up summary fields) and the lookup options (required, clear the value, don't allow deletion).
- [ ] Know the 100,000-record deletion limit for lookups and the `purgeOnDelete` approach.
- [ ] Distinguish external lookup, indirect lookup and hierarchical relationships.
- [ ] Know the broken permission dependency mapping between child and parent.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What happens to detail records when their master record is deleted in a master-detail relationship?

- [x] **A. They are also deleted** ✅
- [ ] B. They are left orphaned
- [ ] C. Their lookup field is cleared
- [ ] D. They are reassigned to the record owner

**Answer:** A

> [!TIP]
>
> **Why:** Deleting a master record also deletes its related detail and subdetail records. Detail records can't be orphaned in master-detail.

### Question 2

Which are true of the Owner field on detail records in a master-detail relationship?

- [x] **A. It isn't available** ✅
- [x] **B. It is automatically set to the master record's owner** ✅
- [ ] C. It can be set independently
- [ ] D. Sharing rules can be created on the detail custom object

**Answer:** A, B

> [!TIP]
>
> **Why:** The Owner field isn't available and takes the master's owner. Because sharing rules, manual sharing and queues need Owner, they aren't available on the detail side.

### Question 3

How many master-detail relationships can a custom object have, and how many relationships in total?

- [ ] A. 1 and 25
- [x] **B. 2 and 40** ✅
- [ ] C. 2 and 25
- [ ] D. 5 and 40

**Answer:** B

> [!TIP]
>
> **Why:** Each custom object can have up to two master-detail relationships and up to 40 total relationships.

### Question 4

How do you model a many-to-many relationship between two objects?

- [ ] A. With a hierarchical relationship
- [ ] B. With two lookup fields on one object
- [x] **C. With a junction object that has two master-detail relationships** ✅
- [ ] D. With an indirect lookup

**Answer:** C

> [!TIP]
>
> **Why:** Many-to-many relationships are modeled with master-detail relationships through a junction object that connects the two objects.

### Question 5

Which feature is NOT supported by lookup relationships?

- [ ] A. Linking an object to itself
- [x] **B. Roll-up summary fields** ✅
- [ ] C. Making the field required
- [ ] D. Linking to the user object

**Answer:** B

> [!TIP]
>
> **Why:** Lookups don't support sharing or roll-up summary fields, unlike master-detail. The other options are supported.

### Question 6

By default, can a child record in a master-detail relationship be reparented?

- [ ] A. Yes, always
- [x] **B. No, but admins can allow it on custom objects by selecting Allow reparenting** ✅
- [ ] C. No, and it can never be allowed
- [ ] D. Only for standard objects

**Answer:** B

> [!TIP]
>
> **Why:** Reparenting is off by default. Administrators can enable it for child records on custom objects with Allow reparenting.

### Question 7

Which relationship type is available only for the user object?

- [x] **A. Hierarchical** ✅
- [ ] B. Indirect lookup
- [ ] C. External lookup
- [ ] D. Many-to-many

**Answer:** A

> [!TIP]
>
> **Why:** A hierarchical relationship is a special lookup available only on the user object, for example to store each user's manager.

### Question 8

What does an indirect lookup relationship link?

- [ ] A. A child standard object to a parent external object
- [x] **B. A child external object to a parent standard or custom object** ✅
- [ ] C. Two custom objects
- [ ] D. A user to a user

**Answer:** B

> [!TIP]
>
> **Why:** An indirect lookup links a child external object to a parent standard or custom object, matching on a custom unique external ID field on the parent. An external lookup is the one that has an external parent.

### Question 9

What is the default behavior of a lookup field when the associated lookup record is deleted?

- [ ] A. Block the deletion
- [x] **B. Clear the value of this field** ✅
- [ ] C. Cascade-delete the child
- [ ] D. Reassign to the owner

**Answer:** B

> [!TIP]
>
> **Why:** Clearing the field's value is the default option. The alternative is to disallow deletion of the lookup record.

### Question 10

Which permission is enabled on the parent object when the child object has Modify All Records?

- [x] **A. View All Records** ✅
- [ ] B. Modify All Records only
- [ ] C. Delete
- [ ] D. Read only

**Answer:** A

> [!TIP]
>
> **Why:** If the child has Modify All Records or View All Records, the parent gets View All Records. If the child has Read, the parent gets Read.

### Question 11

Which are true about deleting an object that is used by a lookup field?

- [x] **A. Delete the field first in Setup, or use the Metadata API with `purgeOnDelete`** ✅
- [ ] B. The object can be deleted without handling the field
- [x] **C. A lookup relationship with more than 100,000 combined records across the two objects blocks deletion** ✅
- [ ] D. The Related To entry can be edited to avoid the problem

**Answer:** A, C

> [!TIP]
>
> **Why:** You must delete the field too, either first in Setup or with `purgeOnDelete`. Deletion is also blocked if the combined record count is over 100,000. Deleting the object alone fails, and the Related To entry is about master-detail and can't be changed anyway.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A, B |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | A |
| 11 | A, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Object Relationships Overview](https://help.salesforce.com/articleView?id=sf.overview_of_custom_object_relationships.htm&type=5)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **1️⃣ Data Modeling**](../01-data-modeling/README.md) · [↪️ Next **3️⃣ Lightning Experience Customization**](../03-lightning-experience-customization/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
