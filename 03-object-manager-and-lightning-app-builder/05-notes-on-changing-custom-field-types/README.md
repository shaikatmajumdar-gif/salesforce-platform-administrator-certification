# Notes on Changing Custom Field Types

> [!NOTE]
>
> Link · ~10 mins · original page: [Notes on Changing Custom Field Types](https://help.salesforce.com/articleView?id=sf.notes_on_changing_custom_field_types.htm&type=5)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers what to check before you convert a custom field from one data type to another in Salesforce. It explains which conversions can cause data loss, which fields can't be converted at all, what happens with large conversions and deployments, and the extra restrictions on relationship fields (master-detail and lookup) and on text-to-picklist conversions.

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **4️⃣ Customize a Salesforce Object**](../04-customize-a-salesforce-object/README.md) · [↪️ Next **6️⃣ Lightning App Builder**](../06-lightning-app-builder/README.md)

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

### 1. Conversions that can cause data loss

- Changing to or from Date or Date/Time can lose data.
- Changing to Number, Percent or Currency from any other type can lose data.
- Changing from Checkbox to any other type can lose data.
- Changing from Picklist (Multi-Select) to any other type can lose data.
- Changing a picklist to a multi-select picklist keeps the currently defined picklist values. If records hold values that aren't in the picklist definition, those values are deleted from the records when the data type changes.
- Changing from Auto Number to any other type can lose data.
- Changing to Auto Number from any type except Text can lose data.
- Changing from Text to Picklist can lose data.
- Changing from Text Area (Long) to any type except Email, Phone, Text, Text Area or URL can lose data.
- If data is lost, any list view based on the custom field is deleted, and assignment and escalation rules can be affected.

### 2. Considerations for changing a custom field's data type

- You can't change the data type of a custom field that is mapped for lead conversion.
- If you change the type of an external ID field to anything other than text, number or email, the field no longer acts as an external ID.
- Not every data type can be converted. An existing custom field can't be converted into an encrypted field, and an encrypted field can't be converted into another type.
- A field encrypted with Shield Platform Encryption can't have its type changed.
- In Salesforce Knowledge article types, the file field type can't be converted into other data types.
- You can't change the type of a custom field that is referenced by other items in Setup, such as Visualforce pages, Apex code, processes or flows.
- Before changing a type, make sure the field isn't the target of a workflow field update. Also make sure it isn't referenced in a field update formula that the new type would invalidate.
- Changing a type can require changing many records at once. If the request is queued, you get an email notification when the process completes.
- The source lists these conversions among the considerations: Picklist to Text, Picklist (Multi-Select) or Checkbox; Text to Picklist; Date/Time to Time; and Time to Text.

### 3. Deployment and package upgrade limits

- A type change made through the metadata `deploy()` method or a package upgrade can fail with an error related to custom field data types.
- This happens when the deployment changes the type of one or more custom fields and the objects that contain them hold a large amount of data.
- The limit is 85 million custom field type conversions.
- Example: an object with 30 million records and three text fields changed to picklists is 90 million conversions, which is over the limit.

### 4. Relationship field restrictions

- You can convert relationship fields to nonrelationship fields and vice versa, but only on external objects.
- With a large number of records, Salesforce shows a waiting page after you request a master-detail to lookup conversion, or the reverse.
- Converting between master-detail and lookup can fail if the number of affected records is very large.
- After you create a roll-up summary field on an object, you can't convert that object's master-detail relationship into a lookup.
- If any records have a null value in the lookup field, you can't convert the lookup into a master-detail.
- Converting master-detail to lookup on the detail custom object automatically sets the org-wide default to Public Read/Write.
- Converting lookup to master-detail sets the org-wide default to Controlled by Parent.

### 5. Text to picklist restrictions

- By default, an upper limit of 4,000 applies to inactive unrestricted picklist values for each field. If you exceed it when converting text to picklist, you get an error message.
- You can't convert a defined unique text field to a picklist or a multi-select picklist.
- If you deploy an object definition in `package.xml` and convert a text field to a picklist, the label of each picklist value is the value's `fullName`.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Data loss on conversion | Existing values that can't be represented in the new field type are removed. Dependent list views are deleted, and assignment and escalation rules can be affected. |
| External ID | A custom field used as an identifier from another system. After a type change it keeps working only if the new type is text, number or email. |
| Shield Platform Encryption | A feature that encrypts field data. A field encrypted with it can't have its type changed. |
| Roll-up summary field | A field on the master object. Once one exists, the master-detail relationship can't be converted to a lookup. |
| Org-wide default | The baseline sharing access for an object. It becomes Public Read/Write when a detail object's master-detail is converted to a lookup, and Controlled by Parent in the reverse conversion. |
| 85 million conversion limit | The maximum number of custom field type conversions a metadata `deploy()` or package upgrade can handle. It is calculated as records multiplied by the number of fields changed. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] List the conversions that can cause data loss.
- [ ] Remember that dependent list views are deleted when data is lost.
- [ ] Know which fields can't be converted: lead-conversion mapped, encrypted, referenced in Apex, Visualforce, flows or processes, and Knowledge file fields.
- [ ] Remember the external ID rule: it holds only for text, number or email.
- [ ] Remember the 85 million conversion limit, and how to calculate records multiplied by fields.
- [ ] Know the master-detail and lookup rules: roll-up summary, null lookups, and the org-wide default changes.
- [ ] Remember the text-to-picklist limit of 4,000 and the unique text restriction.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of these conversions can cause data loss? Select all that apply.

- [x] **A. Checkbox to Text** ✅
- [x] **B. Text to Picklist** ✅
- [x] **C. Picklist (Multi-Select) to Text** ✅
- [ ] D. Text to Auto Number

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Changing from Checkbox to any other type, from Text to Picklist, and from Picklist (Multi-Select) to any other type can all cause data loss. Text to Auto Number is the exception, because converting to Auto Number is only listed as lossy from types other than Text.

### Question 2

What happens to list views based on a field if the type conversion loses data?

- [ ] A. They are kept unchanged
- [x] **B. They are deleted** ✅
- [ ] C. They are converted to the new type
- [ ] D. They are archived

**Answer:** B

> [!TIP]
>
> **Why:** If data is lost, any list view based on the custom field is deleted. Assignment and escalation rules can also be affected.

### Question 3

Can you change the data type of a custom field that is mapped for lead conversion?

- [ ] A. Yes, always
- [ ] B. Yes, but only for text fields
- [x] **C. No** ✅
- [ ] D. Only with Shield Platform Encryption

**Answer:** C

> [!TIP]
>
> **Why:** A custom field that is mapped for lead conversion can't have its data type changed.

### Question 4

An external ID field is changed to a type other than text, number or email. What is the result?

- [ ] A. The conversion is blocked
- [x] **B. The field no longer acts as an external ID** ✅
- [ ] C. The field becomes encrypted
- [ ] D. The field keeps working as an external ID

**Answer:** B

> [!TIP]
>
> **Why:** The conversion is allowed, but the field stops acting as an external ID unless the new type is text, number or email.

### Question 5

Which fields can't be converted to another type? Select all that apply.

- [x] **A. A field referenced by an Apex class** ✅
- [x] **B. A field encrypted with Shield Platform Encryption** ✅
- [x] **C. A field referenced by a flow** ✅
- [ ] D. A plain text field with no references

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Fields referenced by Visualforce, Apex, processes or flows can't have their type changed. Fields encrypted with Shield Platform Encryption can't either. An unreferenced plain text field can be converted.

### Question 6

A deployment changes three text fields to picklists on an object with 30 million records. What is the likely outcome?

- [ ] A. It succeeds, because the limit is per field
- [x] **B. It can fail, because 90 million conversions exceeds the 85 million limit** ✅
- [ ] C. It succeeds but deletes the records
- [ ] D. It always succeeds when sent as a package upgrade

**Answer:** B

> [!TIP]
>
> **Why:** 30 million records multiplied by 3 fields is 90 million conversions. That is over the limit of 85 million for `deploy()` or package upgrades.

### Question 7

Which statement about master-detail and lookup conversions is true?

- [ ] A. A lookup with null values on some records can be converted to master-detail
- [ ] B. A master-detail can be converted to a lookup after a roll-up summary field is created
- [x] **C. A lookup converted to master-detail changes the org-wide default to Controlled by Parent** ✅
- [ ] D. Converting a detail object's master-detail to lookup sets the default to Private

**Answer:** C

> [!TIP]
>
> **Why:** Converting lookup to master-detail sets the org-wide default to Controlled by Parent. Null lookup values block conversion to master-detail, and an existing roll-up summary blocks conversion to lookup. Converting master-detail to lookup sets the default to Public Read/Write, not Private.

### Question 8

What is the default upper limit on inactive unrestricted picklist values per field when converting text to a picklist?

- [ ] A. 1,000
- [x] **B. 4,000** ✅
- [ ] C. 10,000
- [ ] D. 85 million

**Answer:** B

> [!TIP]
>
> **Why:** The default upper bound is 4,000. If you exceed it during text-to-picklist conversion, you get an error.

### Question 9

Can you convert a defined unique text field to a picklist?

- [ ] A. Yes
- [x] **B. No, not to a picklist or a multi-select picklist** ✅
- [ ] C. Only to a multi-select picklist
- [ ] D. Only in a sandbox

**Answer:** B

> [!TIP]
>
> **Why:** A defined unique text field can't be converted to a picklist or a multi-select picklist.

### Question 10

When you change a picklist to a multi-select picklist and a record holds a value that isn't in the picklist definition, what happens to that value?

- [ ] A. It is added to the definition
- [x] **B. It is deleted from the record** ✅
- [ ] C. It is moved to a new text field
- [ ] D. It is kept as an inactive value

**Answer:** B

> [!TIP]
>
> **Why:** Currently defined picklist values are retained. Values on records that aren't in the picklist definition are deleted when the data type changes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | C |
| 8 | B |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Notes on Changing Custom Field Types](https://help.salesforce.com/articleView?id=sf.notes_on_changing_custom_field_types.htm&type=5)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Object Manager and Lightning App Builder**](../README.md) · [⬅️ Previous **4️⃣ Customize a Salesforce Object**](../04-customize-a-salesforce-object/README.md) · [↪️ Next **6️⃣ Lightning App Builder**](../06-lightning-app-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
