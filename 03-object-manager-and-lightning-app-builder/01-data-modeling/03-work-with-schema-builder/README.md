# Work with Schema Builder

> [!NOTE]
>
> Section 3 of 3 · Module [Data Modeling](https://trailhead.salesforce.com/content/learn/modules/data_modeling) · original page: [Work with Schema Builder](https://trailhead.salesforce.com/content/learn/modules/data_modeling/schema_builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Schema Builder, a visual tool in Setup for viewing and editing your Salesforce data model. You learn to display existing objects and their relationships on a canvas, auto-arrange them, and create a new custom object and custom fields by dragging elements onto the canvas. It is especially useful for designing and understanding complex data models, such as the DreamHouse app's Contact, Favorite, Offer and Property objects. The hands-on challenge asks you to create a Text Area field labeled Street Address (API name `Street_Address`) that is always required.

---
---

[↩️ Back to **Data Modeling**](../README.md) · [⬅️ Previous **2️⃣ Create Object Relationships**](../02-create-object-relationships/README.md)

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

### 1. What Schema Builder is and why use it

- Schema Builder is a tool that lets you visualize and edit your data model.
- It is useful for designing and understanding complex data models.
- It is handy for introducing your Salesforce customizations to a co-worker or explaining how data flows through your system.
- You can create objects and fields in this visual interface if you want to design your system and revise customizations on the spot.
- Learning objectives: describe the advantages of Schema Builder, create a schema for a given object model, add a custom object, and add a custom field.

### 2. Viewing your data model

- From Setup, search for and click Schema Builder in the Quick Find box.
- In the left panel, click Clear All to remove everything from the canvas.
- Check the objects you want to see (in the example: Contact, Favorite, Offer and Property).
- Click Auto-Layout to arrange the objects and show their relationships.
- You can drag objects around the canvas. This does not change your objects or relationships; it only helps you visualize the model.

### 3. Creating an object

- In the left sidebar, click the Elements tab.
- Click Object and drag it onto the canvas.
- Enter information about the object, then click Save.
- The new object appears in Schema Builder and also in Object Manager, just like the Property, Offer and Favorite objects.

### 4. Creating fields

- Creating fields is just like creating objects: from the Elements tab, choose a field type and drag it onto the object.
- You can create relationship fields, formula fields and normal fields in Schema Builder.
- Fill out the details of the field and click Save.

### 5. Challenge

- Data Type: Text Area.
- Field Label: Street Address; Field Name: `Street_Address`.
- Select Always require a value in this field in order to save a record.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Schema Builder | A Setup tool that lets you visualize and edit your data model, including objects, fields and relationships. |
| Elements tab | The tab in the Schema Builder left sidebar with objects and field types that you drag onto the canvas. |
| Auto-Layout | A Schema Builder button that automatically arranges the selected objects on the canvas. |
| Clear All | A Schema Builder left-panel option that removes all objects from the canvas so you can select just the ones you want. |
| Canvas | The Schema Builder area where objects and relationships are displayed and where you drop new elements. |
| Object Manager | The Setup area where you can also see objects created in Schema Builder. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what Schema Builder is and its advantages.
- [ ] I can open Schema Builder from Setup and use Clear All, object checkboxes and Auto-Layout.
- [ ] I know that dragging objects does not change relationships.
- [ ] I can create a custom object using the Elements tab.
- [ ] I can create relationship, formula and normal fields by dragging them onto an object.
- [ ] I know the challenge field: Text Area, Street Address, `Street_Address`, required.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which statement best describes Schema Builder?

- [x] **A. A tool to visualize and edit your data model** ✅
- [ ] B. A tool for writing Apex code
- [ ] C. A tool for importing data
- [ ] D. A tool for creating reports

**Answer:** A

> [!TIP]
>
> **Why:** Schema Builder lets you visualize and edit your data model. It is not for code, data import or reporting.

### Question 2

How do you open Schema Builder?

- [x] **A. From Setup, search for Schema Builder in Quick Find** ✅
- [ ] B. From the App Launcher only
- [ ] C. From the Developer Console
- [ ] D. From the Reports tab

**Answer:** A

> [!TIP]
>
> **Why:** Go to Setup and search for Schema Builder in the Quick Find box.

### Question 3

What does dragging objects around the Schema Builder canvas do?

- [ ] A. Changes the relationships between them
- [ ] B. Deletes the objects
- [x] **C. Only changes the visual layout, not the objects or relationships** ✅
- [ ] D. Moves them to another org

**Answer:** C

> [!TIP]
>
> **Why:** Moving objects only helps you visualize the model; it doesn't change objects or relationships.

### Question 4

Which steps display Contact, Favorite, Offer and Property in the example?

- [x] **A. Click Clear All, check the objects, click Auto-Layout** ✅
- [ ] B. Click Save, then Auto-Layout
- [ ] C. Drag Object from Elements, then Clear All
- [ ] D. Open Object Manager and click Auto-Layout

**Answer:** A

> [!TIP]
>
> **Why:** Clear All, check the desired objects, then Auto-Layout arranges them.

### Question 5

How do you create a custom object in Schema Builder?

- [x] **A. Elements tab, drag Object onto the canvas, enter details, Save** ✅
- [ ] B. Click Auto-Layout and type a name
- [ ] C. Use Object Manager only
- [ ] D. Drag a field onto the canvas

**Answer:** A

> [!TIP]
>
> **Why:** Use the Elements tab, drag Object onto the canvas, fill in the details and click Save.

### Question 6

Which field kinds can you create in Schema Builder?

- [x] **A. Relationship fields** ✅
- [x] **B. Formula fields** ✅
- [x] **C. Normal fields** ✅
- [ ] D. None of these

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit notes you can create relationship, formula and normal fields.

### Question 7

After creating an object in Schema Builder, where else does it appear?

- [x] **A. Object Manager** ✅
- [ ] B. Nowhere else
- [ ] C. Only in the Developer Console
- [ ] D. Only in Reports

**Answer:** A

> [!TIP]
>
> **Why:** It shows up in Object Manager just like the Property, Offer and Favorite objects.

### Question 8

Which settings does the challenge require for the new field?

- [x] **A. Text Area, label Street Address, name Street_Address, required** ✅
- [ ] B. Text, label Address, optional
- [ ] C. Number, label Street, required
- [ ] D. Text Area, label Street Address, not required

**Answer:** A

> [!TIP]
>
> **Why:** The challenge needs a Text Area field with label Street Address, name `Street_Address`, and the always-require-a-value option selected.

### Question 9

How do you add a field to an object in Schema Builder?

- [x] **A. Drag a field type from the Elements tab onto the object** ✅
- [ ] B. Click Clear All
- [ ] C. Drag the object onto another object
- [ ] D. Use Auto-Layout

**Answer:** A

> [!TIP]
>
> **Why:** Choose a field type on the Elements tab and drag it onto the object, then fill details and Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | C |
| 4 | A |
| 5 | A |
| 6 | A, B, C |
| 7 | A |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Work with Schema Builder](https://trailhead.salesforce.com/content/learn/modules/data_modeling/schema_builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Modeling**](../README.md) · [⬅️ Previous **2️⃣ Create Object Relationships**](../02-create-object-relationships/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
