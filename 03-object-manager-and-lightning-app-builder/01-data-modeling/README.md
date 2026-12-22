# Data Modeling

> [!NOTE]
>
> Study guide for the Trailhead module [Data Modeling](https://trailhead.salesforce.com/content/learn/modules/data_modeling) · 3 sections · 28 quiz questions · ~45 mins · +1,500 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [↪️ Next **2️⃣ Object Relationships Overview**](../02-object-relationships-overview/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Optimize Customer Data with Standard and Custom Objects](01-optimize-customer-data-with-standard-and-custom-objects/README.md) · 10 questions
   - This unit introduces the Salesforce data model through DreamHouse, a realty company whose admin, D'Angelo, needs to track properties. Salesforce has no standard way to track them, so he builds a custom object. You learn that database tables map to objects, columns map to fields and rows map to records. You also learn the difference between standard and custom objects and the main kinds of fields (identity, system, name and custom). You then see common data types and the steps to create a custom object, a custom field and a record. The unit ends with best practices for customizing responsibly and a hands-on challenge to build an Offer object.
2. [2️⃣ Create Object Relationships](02-create-object-relationships/README.md) · 9 questions
   - This unit introduces object relationships in Salesforce. An object relationship is a special field type that connects two objects. You learn the two main relationship types (lookup and master-detail), plus the hierarchical relationship, which is a special lookup available only on the User object. You then apply this to the DreamHouse scenario. You create a custom `Favorite` object, add a lookup relationship from `Favorite` to Contact, and add a master-detail relationship from `Favorite` to `Property`, where `Property` is the master. Finally, you add a Favorite from a Property record's Related tab. The unit takes about 15 minutes and ends with a hands-on challenge worth 500 points.
3. [3️⃣ Work with Schema Builder](03-work-with-schema-builder/README.md) · 9 questions
   - This unit introduces Schema Builder, a visual tool in Setup for viewing and editing your Salesforce data model. You learn to display existing objects and their relationships on a canvas, auto-arrange them, and create a new custom object and custom fields by dragging elements onto the canvas. It is especially useful for designing and understanding complex data models, such as the DreamHouse app's Contact, Favorite, Offer and Property objects. The hands-on challenge asks you to create a Text Area field labeled Street Address (API name `Street_Address`) that is always required.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Optimize Customer Data with Standard and Custom Objects

- [ ] I can map tables, columns and rows to objects, fields and records.
- [ ] I can name the five object types and explain standard versus custom objects.
- [ ] I can list the four field categories: identity, system, name and custom.
- [ ] I can describe the Checkbox, Date/DateTime and Formula data types.
- [ ] I know custom field API names end in `__c`.
- [ ] I can outline the steps to create a custom object, a custom field and a record.
- [ ] I can state the customization best practices: descriptive names, descriptions and help text, and required fields.
- [ ] I can recall the Offer challenge settings.

### Create Object Relationships

- [ ] I can define lookup, master-detail and hierarchical relationships.
- [ ] I know that master-detail relationship fields are created on the detail object.
- [ ] I know that deleting a master record deletes its detail records.
- [ ] I can say when to use a lookup instead of a master-detail.
- [ ] I can create the Favorite custom object with its tab.
- [ ] I can create the Contact lookup and the Property master-detail on Favorite.
- [ ] I can add a Favorite from a Property record's Related tab.

### Work with Schema Builder

- [ ] I can explain what Schema Builder is and its advantages.
- [ ] I can open Schema Builder from Setup and use Clear All, object checkboxes and Auto-Layout.
- [ ] I know that dragging objects does not change relationships.
- [ ] I can create a custom object using the Elements tab.
- [ ] I can create relationship, formula and normal fields by dragging them onto an object.
- [ ] I know the challenge field: Text Area, Street Address, `Street_Address`, required.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Data Modeling](https://trailhead.salesforce.com/content/learn/modules/data_modeling)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [↪️ Next **2️⃣ Object Relationships Overview**](../02-object-relationships-overview/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
