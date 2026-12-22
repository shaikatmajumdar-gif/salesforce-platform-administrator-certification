# Create a Process for Managing Support Cases

> [!NOTE]
>
> Study guide for the Trailhead project [Create a Process for Managing Support Cases](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases) · 3 sections · 27 quiz questions · ~35 mins · +300 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Service and Support Applications**](../README.md) · [⬅️ Previous **1️⃣ Service Cloud Administration**](../01-service-cloud-administration/README.md) · [↪️ Next **3️⃣ Set Up Case Escalation and Entitlements**](../03-set-up-case-escalation-and-entitlements/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Create Support Processes](01-create-support-processes/README.md) · 9 questions
   - This unit introduces a scenario at AW Computing. The new vice president of services, Noah Larkin, wants separate processes for handling product support cases and customer inquiries. Each process should track new, working and closed cases, and agents should specify the type of case or inquiry they log. In this unit you add Noah as a user, create two support processes (Product Support Process and Inquiry Process) based on the Master support process, and add values to the standard Case Type picklist. The project's learning objectives also cover record types, picklist values per record type, and an escalation rule that pushes unresolved cases to a new queue. Those parts come in later steps. This unit covers the user, the support processes and the Type picklist values.
2. [2️⃣ Create Record Types](02-create-record-types/README.md) · 9 questions
   - This unit is a hands-on project in which you create two Case record types for AW Computing: Product Support and Inquiry. Each record type is tied to one of the support processes built in the previous step. Record types determine the business processes, page layouts, and picklist values that agents use. You make both record types available to all profiles, so any support agent can create a case of either type. You also trim the Type picklist for each record type so agents only see relevant values. The project ends with a hint at the next step: an escalation rule for product support cases, so Noah's support team meets its service level agreement.
3. [3️⃣ Create an Escalation Rule](03-create-an-escalation-rule/README.md) · 9 questions
   - This unit is a hands-on project in which you build an escalation rule for a support team. Noah Larkin, the VP of services, wants product support tier 2 agents to take ownership of cases that stay unresolved after 4 hours. He also wants to be notified automatically when that happens. You create two case queues (Product Support Tier 1 and Product Support Tier 2), build a standard case escalation rule called Case Escalation with a rule entry and an escalation action, and then test it by creating a Product Support case and checking the Case Escalations page for the Escalate At time.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Create Support Processes

- [ ] I can state why Noah wants two separate processes.
- [ ] I can add a user with the Salesforce Platform license and Standard Platform User profile.
- [ ] I can create a support process based on Master from Setup.
- [ ] I know both processes are named Product Support Process and Inquiry Process, and I left Case Status as is.
- [ ] I can add picklist values to the Case Type field through Object Manager.
- [ ] I can list the three Type values: Product Specifications, Shipping, Warranty.
- [ ] I know that record types and the escalation rule come in later steps.

### Create Record Types

- [ ] Record types determine business processes, page layouts, and picklist values.
- [ ] Create two Case record types, Product Support and Inquiry, both from Master.
- [ ] Product Support uses Product Support Process, and Inquiry uses Inquiry Process.
- [ ] Make both active and available to all profiles.
- [ ] Use one layout for all profiles: Case Layout.
- [ ] For Product Support, remove Mechanical, Electrical, and Structural from Type.
- [ ] For Inquiry, remove Product Specifications, Shipping, and Warranty from Type.
- [ ] Next step: an escalation rule for product support cases.

### Create an Escalation Rule

- [ ] Explain what an escalation rule does.
- [ ] Create the Product Support Tier 1 and Product Support Tier 2 queues for Case.
- [ ] Create the Case Escalation rule and keep it active.
- [ ] Configure the rule entry: Sort Order 1, Case Record Type equals Product Support, Default business hours, When case is created.
- [ ] Configure the escalation action: Age Over 4, reassign to the Product Support Tier 2 queue, and set the templates.
- [ ] Notify Noah Larkin and the case owner.
- [ ] Test by creating a Product Support case and checking Escalate At in Case Escalations.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Create a Process for Managing Support Cases](https://trailhead.salesforce.com/content/learn/projects/create-a-process-for-managing-support-cases)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Service and Support Applications**](../README.md) · [⬅️ Previous **1️⃣ Service Cloud Administration**](../01-service-cloud-administration/README.md) · [↪️ Next **3️⃣ Set Up Case Escalation and Entitlements**](../03-set-up-case-escalation-and-entitlements/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
