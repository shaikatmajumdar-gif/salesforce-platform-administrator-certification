# Create Object Relationships

> [!NOTE]
>
> Section 2 of 3 · Module [Data Modeling](https://trailhead.salesforce.com/content/learn/modules/data_modeling) · original page: [Create Object Relationships](https://trailhead.salesforce.com/content/learn/modules/data_modeling/object_relationships)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces object relationships in Salesforce. An object relationship is a special field type that connects two objects. You learn the two main relationship types (lookup and master-detail), plus the hierarchical relationship, which is a special lookup available only on the User object. You then apply this to the DreamHouse scenario. You create a custom `Favorite` object, add a lookup relationship from `Favorite` to Contact, and add a master-detail relationship from `Favorite` to `Property`, where `Property` is the master. Finally, you add a Favorite from a Property record's Related tab. The unit takes about 15 minutes and ends with a hands-on challenge worth 500 points.

---
---

[↩️ Back to **Data Modeling**](../README.md) · [⬅️ Previous **1️⃣ Optimize Customer Data with Standard and Custom Objects**](../01-optimize-customer-data-with-standard-and-custom-objects/README.md) · [↪️ Next **3️⃣ Work with Schema Builder**](../03-work-with-schema-builder/README.md)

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

### 1. What object relationships are

- An object relationship is a special field type that connects two objects together.
- Account to Contact is a standard relationship. On an account record, the Related tab shows a Contacts section and a button to add a contact quickly.
- You can also build custom relationships, just as you can build custom objects and fields.
- The goal in DreamHouse is for all offers and favorites made on a home to show up on its Property record.

### 2. Lookup relationships

- A lookup relationship links two objects so you can look up one object from the related items on another.
- Lookup relationships can be one-to-one or one-to-many. Account to Contact is one-to-many because one account can have many contacts. A one-to-one example for DreamHouse is Property to Home Seller.
- Lookups are fairly casual. Use them when objects are only related in some cases. A contact might belong to an account, or it might be just a contact.
- Objects in lookup relationships usually work as stand-alone objects and have their own tabs in the UI.

### 3. Master-detail relationships

- Master-detail relationships are tighter than lookups. One object is the master and the other is the detail.
- The master controls certain behaviors of the detail, such as who can view the detail's data.
- The detail object is highly dependent on the master and does not work as a stand-alone object.
- If a master record is deleted, all its related detail records are deleted too. Deleting a Property deletes all its associated Offers.
- You always create the master-detail relationship field on the detail object.

### 4. Hierarchical relationships and cautions

- A hierarchical relationship is a special type of lookup relationship that is available only on the User object. You can use it to create management chains between users.
- Adding relationships increases the complexity of your data model. Be extra cautious when you change or delete objects, records, or fields.
- Resources for further reading are the Salesforce Help articles Object Relationships Overview and Considerations for Object Relationships.

### 5. Hands-on: create the Favorite object

- Go to Object Manager, then Create | Custom Object.
- Set Label to `Favorite` and Plural Label to `Favorites`.
- Check Launch New Custom Tab Wizard after saving this custom object. Leave the other defaults and click Save.
- On the New Custom Object Tab page, pick a Tab Style, then click Next, Next, and Save.
- Use the new Trailhead Playground you created in the previous unit, even if you are on the Admin Beginner trail.

### 6. Hands-on: create the lookup to Contact

- Go to Object Manager | Favorite | Fields & Relationships | New.
- Choose Lookup Relationship and click Next.
- For Related To choose Contact. In DreamHouse, contacts represent potential home buyers.
- Enter the Field Name `Contact`, then click Next, Next, Next, and Save.

### 7. Hands-on: create the master-detail to Property

- On the Favorite object, go to Fields & Relationships | New.
- Select Master-Detail Relationship and click Next.
- For Related To choose Property, with Property as master and Favorite as detail.
- Enter the Field Name `Property`, then click Next, Next, Next, and Save.
- Property records now show Favorites on the Related tab.

### 8. Hands-on: add a favorite and the challenge

- From the App Launcher, select Sales. Open the Properties tab (look under More if it is hidden) and click a Property record.
- Click Related. You see Favorites (0). Click New, enter a Favorite Name, and click Save.
- Challenge: create a Master-Detail field with Related To Property, Field Label `Property` and Field Name `Property`. Also create a Lookup field with Related To Contact, Field Label `Contact` and Field Name `Contact`.
- The challenge also assumes the Property object from the previous unit exists.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Object relationship | A special field type that connects two objects together. |
| Lookup relationship | A loose relationship that links two objects so you can look up one from the other. It can be one-to-one or one-to-many, and the objects usually work as stand-alone objects. |
| Master-detail relationship | A tight relationship where the master object controls behaviors of the detail, such as visibility. The detail depends on the master and is deleted when the master record is deleted. |
| Hierarchical relationship | A special lookup relationship available only on the User object, used for things like management chains. |
| Master object | The parent in a master-detail relationship, which controls certain behaviors of the detail object. |
| Detail object | The child in a master-detail relationship. It is not stand-alone, and the relationship field is created on it. |
| Related tab | The tab on a record page that lists related records, such as Favorites on a Property. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define lookup, master-detail and hierarchical relationships.
- [ ] I know that master-detail relationship fields are created on the detail object.
- [ ] I know that deleting a master record deletes its detail records.
- [ ] I can say when to use a lookup instead of a master-detail.
- [ ] I can create the Favorite custom object with its tab.
- [ ] I can create the Contact lookup and the Property master-detail on Favorite.
- [ ] I can add a Favorite from a Property record's Related tab.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which are the two main types of object relationships in Salesforce?

- [x] **A. Lookup and master-detail** ✅
- [ ] B. Hierarchical and external
- [ ] C. Parent and sibling
- [ ] D. Standard and custom only

**Answer:** A

> [!TIP]
>
> **Why:** The unit names lookup and master-detail as the two main types. Hierarchical is a special lookup, and standard versus custom describes who creates the relationship, not its type.

### Question 2

On which object do you create the relationship field for a master-detail relationship?

- [ ] A. The master object
- [x] **B. The detail object** ✅
- [ ] C. Either object
- [ ] D. The User object

**Answer:** B

> [!TIP]
>
> **Why:** You always create the master-detail relationship field on the detail object, and you point it to the master in Related To.

### Question 3

What happens to detail records when their master record is deleted?

- [ ] A. They stay and become orphaned
- [ ] B. They are archived
- [x] **C. They are deleted as well** ✅
- [ ] D. They move to the Recycle Bin only for admins

**Answer:** C

> [!TIP]
>
> **Why:** The detail depends on the master, so deleting a master record also deletes its related detail records. For example, deleting a Property deletes its Offers.

### Question 4

Which statements about lookup relationships are true?

- [x] **A. They can be one-to-one or one-to-many** ✅
- [x] **B. Objects in them usually work as stand-alone objects** ✅
- [ ] C. The detail is always deleted with the parent
- [ ] D. They are only available on the User object

**Answer:** A, B

> [!TIP]
>
> **Why:** Lookups can be one-to-one or one-to-many, and their objects usually stand alone with their own tabs. Cascade delete is a master-detail trait, and the User-only restriction applies to hierarchical relationships.

### Question 5

Where are hierarchical relationships available?

- [ ] A. Only on the Account object
- [x] **B. Only on the User object** ✅
- [ ] C. On any custom object
- [ ] D. Only on the Contact object

**Answer:** B

> [!TIP]
>
> **Why:** Hierarchical relationships are a special type of lookup that is only available on the User object, for example to build management chains.

### Question 6

In the DreamHouse setup, which relationship connects Favorite to Property?

- [ ] A. Lookup, with Favorite as the parent
- [x] **B. Master-detail, with Property as master and Favorite as detail** ✅
- [ ] C. Hierarchical
- [ ] D. Master-detail, with Favorite as master

**Answer:** B

> [!TIP]
>
> **Why:** Property is the master and Favorite is the detail. The field is created on Favorite and is related to Property.

### Question 7

In the DreamHouse scenario, what does the Contact lookup on Favorite represent?

- [ ] A. Property owners
- [x] **B. Potential home buyers who favorite a property** ✅
- [ ] C. Brokers
- [ ] D. Offers

**Answer:** B

> [!TIP]
>
> **Why:** The unit says that for DreamHouse, contacts represent potential home buyers. The lookup lists who marked a property as a favorite.

### Question 8

Why should you be careful when adding relationships between objects?

- [ ] A. They are not allowed on custom objects
- [x] **B. They increase the complexity of your data model, so changes and deletions need extra care** ✅
- [ ] C. They make records unreadable
- [ ] D. They remove all tabs

**Answer:** B

> [!TIP]
>
> **Why:** Relationships increase data model complexity. This is not bad, but changing or deleting objects, records, or fields has more consequences.

### Question 9

After creating the master-detail field, where can you see Favorites for a Property?

- [x] **A. On the Related tab of the Property record** ✅
- [ ] B. On the Home tab only
- [ ] C. In the Favorite tab style
- [ ] D. In Setup under Users

**Answer:** A

> [!TIP]
>
> **Why:** The Related tab of a Property record lists Favorites, shown as Favorites (0) at first. You can click New there to add one.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | A, B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Object Relationships](https://trailhead.salesforce.com/content/learn/modules/data_modeling/object_relationships)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Modeling**](../README.md) · [⬅️ Previous **1️⃣ Optimize Customer Data with Standard and Custom Objects**](../01-optimize-customer-data-with-standard-and-custom-objects/README.md) · [↪️ Next **3️⃣ Work with Schema Builder**](../03-work-with-schema-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
