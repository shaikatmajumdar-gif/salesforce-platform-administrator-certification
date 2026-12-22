# Enable Entitlements and Set Up Service Contracts

> [!NOTE]
>
> Section 5 of 7 · Project [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements) · original page: [Enable Entitlements and Set Up Service Contracts](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/enable-entitlements-set-up-service-contracts)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to turn on Entitlement Management in a Service Cloud org for Ursa Major Solar and set up the pieces reps need to see a customer's support level. You enable entitlements and set the lookup filters. You then add the Entitlements and Service Contracts tabs to the Service app. Next you update the page layouts for Service Contract, Account, Contact and Case, and set field-level security on the new case fields. Last, you create an entitlement for Edge Communications and open a case to check that the Remaining Cases count goes down by one. The unit takes about 15 minutes and ends with a hands-on challenge worth 100 points.

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **4️⃣ Create an Automation with Flow Builder**](../04-create-an-automation-with-flow-builder/README.md) · [↪️ Next **6️⃣ Create an Entitlement Process**](../06-create-an-entitlement-process/README.md)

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

### 1. Why entitlements matter

- Entitlements tell customer service reps what level of support a customer is entitled to, based on their service level agreements (SLAs).
- Service contracts represent the SLAs. Entitlements detail the level of support each customer should receive.
- Setting up entitlements is a prerequisite for the next step in the project, creating an Entitlement Process.

### 2. Enable Entitlement Management

- Go to Setup, enter `Entitlement Settings` in Quick Find, and select Entitlement Settings.
- Select the Enable Entitlement Management checkbox and click Save. If it is already selected, skip ahead to the lookup settings.
- Under Limit the Asset lookup field to only return assets with, select Same account on the case.
- Under Limit the Entitlement lookup field to only return entitlements with, select Active Status.
- Click Save. You stay on the same Entitlement Management Settings page, and the setting is still saved.
- Refresh the page so entitlements are loaded and available.

### 3. Add tabs to the Service app

- In Setup, open App Manager. Click the dropdown next to Service and click Edit.
- In the Available tabs list, select Entitlements and Service Contracts and click Add.
- Select Overwrite Users' Personal Custom App Customizations and click Save.
- Verify that the Entitlements and Service Contracts tabs are visible in the Service app.

### 4. Modify page layouts

- Service Contract (Object Manager > Service Contract > Page Layouts > Service Contract Layout > Edit): from Related Lists, select Entitlements, Notes & Attachments and Approval History using CTRL/command-click. Drop them just below the Contract Line Items related list, then Save and click Yes.
- Account Layout: drag the Entitlements related list above the Cases related list. Save and click Yes to overwrite users' related list customizations.
- Contact Layout: do the same as for Account, adding the Entitlements related list.
- Case (Product Support Case Layout): drag Entitlement Name, Sla Policy Start Time and Sla End Time into the right column of the Case Details section. Drag the Case Milestones related list into the related lists section. Save and click Yes.

### 5. Set field-level security

- Go to the Case object, Fields & Relationships, select Entitlement Name, and click Set Field-Level Security.
- Click the checkbox in the Visible column header to select all profiles, then Save.
- Click Back to Case Fields and repeat for Sla Policy End Time and Sla Policy Start Time.

### 6. Create an entitlement

- In the App Launcher, select Service, open the Entitlements tab, and click New.
- Enter an Entitlement Name. Set Account Name to Edge Communications, Start Date to today and End Date to one year from today.
- Select Per Incident. Set Cases Per Entitlement to a number, which becomes the Remaining Cases count.
- Click Save.

### 7. Create a case using the entitlement

- On the entitlement record, click the Related tab. In the Cases related list, click New.
- Select the Product Support record type and click Next.
- Fill in Type = Problem, Case Reason = Performance, Account Name = Edge Communications, Case Origin = Phone, a Subject and Description, and Product = Batteries. Click Save.
- Click the Details tab and refresh the browser. The Remaining Cases number has decreased by one.

### 8. Further resources

- The Service Level Agreements and Entitlements Setup badge covers a faster, simplified way to set up entitlements with milestones built in.
- See the Salesforce Help articles Entitlements and Set Up Entitlements.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Entitlement | A record that defines the support a customer is entitled to, such as the number of cases allowed and the dates it is valid. |
| Service Contract | A record representing a service level agreement (SLA) between the company and a customer. |
| Entitlement Management | The Service Cloud feature, enabled in Entitlement Settings, that lets you track and enforce customer support levels. |
| Per Incident | An entitlement option that limits support by the number of cases. Remaining Cases goes down as cases are created. |
| Remaining Cases | The count of cases left on a per-incident entitlement. It decreases by one when a case is created against it. |
| Case Milestones | A related list on the case that shows milestones tied to the entitlement process. |
| Field-Level Security | A setting that controls which profiles can see or edit a field. Here the case entitlement fields are made Visible for all profiles. |
| App Manager | The Setup tool for editing apps. It is used here to add the Entitlements and Service Contracts tabs to the Service app. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can enable Entitlement Management and set the Asset and Entitlement lookup limits.
- [ ] I can add the Entitlements and Service Contracts tabs to the Service app in App Manager.
- [ ] I know which related lists go on the Service Contract, Account and Contact layouts.
- [ ] I know which fields and related list go on the Case layout.
- [ ] I can set field-level security to Visible for the Entitlement Name and SLA policy fields.
- [ ] I can create a Per Incident entitlement for Edge Communications.
- [ ] I can create a case and verify that Remaining Cases decreases by one.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you enable Entitlement Management?

- [x] **A. Setup > Entitlement Settings** ✅
- [ ] B. Setup > Case Settings
- [ ] C. App Manager > Service > Edit
- [ ] D. Object Manager > Entitlement

**Answer:** A

> [!TIP]
>
> **Why:** Entitlement Management is enabled with the Enable Entitlement Management checkbox on the Entitlement Settings page in Setup. The other locations don't hold that setting.

### Question 2

Which Asset lookup limit does this unit select in Entitlement Settings?

- [x] **A. Same account on the case** ✅
- [ ] B. Same contact on the case
- [ ] C. Active status
- [ ] D. No limit

**Answer:** A

> [!TIP]
>
> **Why:** The Asset lookup is limited to assets with Same account on the case. Active Status is the choice for the Entitlement lookup.

### Question 3

Which Entitlement lookup limit is selected?

- [ ] A. Same account on the case
- [x] **B. Active Status** ✅
- [ ] C. Same contact
- [ ] D. Per Incident

**Answer:** B

> [!TIP]
>
> **Why:** The Entitlement lookup field is limited to entitlements with Active Status, so only active entitlements can be chosen on cases.

### Question 4

Which tool adds the Entitlements and Service Contracts tabs to the Service app?

- [ ] A. Object Manager
- [x] **B. App Manager** ✅
- [ ] C. Tab Settings in Profiles
- [ ] D. Flow Builder

**Answer:** B

> [!TIP]
>
> **Why:** The tabs are added by editing the Service app in App Manager and moving them from Available tabs to Selected tabs.

### Question 5

Which related lists are added to the Service Contract page layout? Select all that apply.

- [x] **A. Entitlements** ✅
- [x] **B. Notes & Attachments** ✅
- [x] **C. Approval History** ✅
- [ ] D. Case Milestones

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Service Contract layout gets Entitlements, Notes & Attachments and Approval History. Case Milestones is added to the Case layout.

### Question 6

Where is the Entitlements related list placed on the Account layout?

- [ ] A. Below Contract Line Items
- [x] **B. Above the Cases related list** ✅
- [ ] C. At the top of the layout
- [ ] D. In the Case Details section

**Answer:** B

> [!TIP]
>
> **Why:** On the Account layout, Entitlements is dropped above the Cases related list. Below Contract Line Items is the placement on the Service Contract layout.

### Question 7

Which fields are added to the Product Support Case Layout?

- [x] **A. Entitlement Name, Sla Policy Start Time, Sla End Time** ✅
- [ ] B. Asset, Product, Case Origin
- [ ] C. Milestone Status, Priority, Owner
- [ ] D. Service Contract, Account, Contact

**Answer:** A

> [!TIP]
>
> **Why:** Entitlement Name and the SLA policy start and end time fields are dragged into the right column of Case Details. The Case Milestones related list is added as well.

### Question 8

How do you make the new case fields visible to all profiles?

- [x] **A. Select the Visible column header checkbox in Set Field-Level Security** ✅
- [ ] B. Edit each profile's tab settings
- [ ] C. Add them to a permission set only
- [ ] D. Mark them as required

**Answer:** A

> [!TIP]
>
> **Why:** On each field, click Set Field-Level Security, select the Visible header checkbox to select all profiles, and Save.

### Question 9

After saving a Product Support case for Edge Communications, what should you see on the entitlement's Details tab after a refresh?

- [ ] A. Remaining Cases is unchanged
- [x] **B. Remaining Cases has decreased by one** ✅
- [ ] C. The entitlement is deleted
- [ ] D. End Date has moved forward by a day

**Answer:** B

> [!TIP]
>
> **Why:** The entitlement is Per Incident, so each case created against it uses up one incident and the Remaining Cases number goes down by one.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Enable Entitlements and Set Up Service Contracts](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/enable-entitlements-set-up-service-contracts)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **4️⃣ Create an Automation with Flow Builder**](../04-create-an-automation-with-flow-builder/README.md) · [↪️ Next **6️⃣ Create an Entitlement Process**](../06-create-an-entitlement-process/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
