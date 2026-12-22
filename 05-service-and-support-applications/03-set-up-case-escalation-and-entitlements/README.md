# Set Up Case Escalation and Entitlements

> [!NOTE]
>
> Study guide for the Trailhead project [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements) · 7 sections · 66 quiz questions · ~1 hr 50 mins · +700 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Service and Support Applications**](../README.md) · [⬅️ Previous **2️⃣ Create a Process for Managing Support Cases**](../02-create-a-process-for-managing-support-cases/README.md)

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
   - This unit is a hands-on project in which you act as admin for Ursa Major Solar, Inc., a Southwest-based supplier of solar components and systems. You change how the company handles support cases. You add a support user, extend the Case `Status`, `Product` and `Type` picklists, and build two support processes: Product Support Process and Inquiry Process. You then build two feed-based case page layouts and two record types that tie the processes, layouts and picklist values together. You finish by logging a test Inquiry case for the contact Pat Stumuller. Use a brand-new Trailhead Playground, because an existing org can cause problems with the challenge. The project takes about 20 minutes. Later projects in the series cover queues, assignment rules, escalation rules and entitlements.
2. [2️⃣ Create Case Queues and Assignment Rules](02-create-case-queues-and-assignment-rules/README.md) · 10 questions
   - This unit is a hands-on project for Ursa Major Solar. You create three case queues (Product Support Tier 1, Product Support Tier 2 and Inquiry). You then build and activate a case assignment rule named Standard Case Assignment with two rule entries that route cases by record type. You rename the Automated Case User to System. Finally, you test the rule by creating a Product Support case from a contact and checking that the Case Owner is the Product Support Tier 1 queue. The next step in the series is an escalation rule that sends higher priority cases to Tier 2.
3. [3️⃣ Create a Case Escalation Rule](03-create-a-case-escalation-rule/README.md) · 10 questions
   - In this unit, you set up a standard case escalation rule for Ursa Major Solar. The rule catches Product Support cases that stay open too long. After four hours, it reassigns them to the Product Support Tier 2 queue and notifies Ada Balewa, who handles escalated cases, and the case owner. You then test the rule by creating a Product Support case and checking the Case Escalations page for its Escalate At time. The unit ends with a hands-on challenge worth 100 points.
4. [4️⃣ Create an Automation with Flow Builder](04-create-an-automation-with-flow-builder/README.md) · 9 questions
   - This unit is a hands-on project at Ursa Major Solar. You build a record-triggered flow in Flow Builder that emails product support specialist Ada Balewa (and you) whenever a new case is created for a large account. First you create a Classic Email Template and an Email Alert on the Case object. Then you build a record-triggered flow on Case, run when a record is created, with a Decision element that checks whether the account is large. The Yes outcome sends the email alert. Finally you save and activate the flow, then test it by creating a Product Support case on the United Oil & Gas Corp account.
5. [5️⃣ Enable Entitlements and Set Up Service Contracts](05-enable-entitlements-and-set-up-service-contracts/README.md) · 9 questions
   - This unit shows how to turn on Entitlement Management in a Service Cloud org for Ursa Major Solar and set up the pieces reps need to see a customer's support level. You enable entitlements and set the lookup filters. You then add the Entitlements and Service Contracts tabs to the Service app. Next you update the page layouts for Service Contract, Account, Contact and Case, and set field-level security on the new case fields. Last, you create an entitlement for Edge Communications and open a case to check that the Remaining Cases count goes down by one. The unit takes about 15 minutes and ends with a hands-on challenge worth 100 points.
6. [6️⃣ Create an Entitlement Process](06-create-an-entitlement-process/README.md) · 10 questions
   - This unit is a hands-on project for Ursa Major Solar. You build the pieces of a platinum-level entitlement process for case management. First you create two milestones, First Response and Resolution Time. Then you create an Account picklist field called Support Level. Next you build a Case entitlement process named Platinum Support and add both milestones to it with criteria based on the Support Level. Finally you add a warning action to the First Response milestone. The warning action is a time trigger of 10 minutes plus an email alert, based on a classic email template, that goes to the case owner and a customer support role. The next project step, which is outside this unit, is to create a service contract and apply the entitlement process to it.
7. [7️⃣ Create Service Contracts with Entitlements](07-create-service-contracts-with-entitlements/README.md) · 9 questions
   - This unit is a hands-on project. You create a service contract for Edge Communications, add an entitlement to it, log a Product Support case that uses the entitlement, and add the Milestones component to the Case record page. The Milestones component shows the milestone countdown. The project finishes the end-to-end support process for Ursa Major Solar: custom fields, page layouts, record types, assignment rules, escalation rules, entitlements and milestones. It assumes the entitlement process and milestones are already set up. The source text has a few inconsistencies, which are noted below.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Create Support Processes

- [ ] Create a new playground and add Ada Balewa with the Support Profile and Service Cloud User.
- [ ] Add the statuses Product Defect Logged, Product Defect Fixed and On Hold, and reorder the list.
- [ ] Create Product Support Process (without On Hold) and Inquiry Process (New, Working, On Hold, Closed).
- [ ] Set the Product picklist to the four solar products and add the six Type values.
- [ ] Build both feed-based page layouts, with the Inquiry layout lacking Product and Case Reason.
- [ ] Create both record types and trim the Type values for each.
- [ ] Log the Pat Stumuller Inquiry test case.

### Create Case Queues and Assignment Rules

- [ ] I can create the three case queues with their emails, Case as a supported object and the right members.
- [ ] I can create and activate the Standard Case Assignment rule.
- [ ] I can add rule entries for the Product Support and Inquiry record types.
- [ ] I can explain why the Automated Case User is renamed to System.
- [ ] I can test the rule and confirm the case owner is the Product Support Tier 1 queue.

### Create a Case Escalation Rule

- [ ] Create the active `Standard Escalation` rule in Setup > Escalation Rules.
- [ ] Add a rule entry: `Case: Case Record Type` equals `Product Support`, business hours `Default`, and 'When case is created' selected.
- [ ] Add an escalation action with Age Over 4 and auto-reassign to the `Product Support Tier 2` queue.
- [ ] Notify Ada Balewa and the case owner with `Support: Escalated Case Notification`.
- [ ] Create a test Product Support case for Pyramid Construction Inc. with the Inverters product.
- [ ] Check Setup > Case Escalations > Search for the Escalate At time.
- [ ] Complete the +100 point challenge in your org.

### Create an Automation with Flow Builder

- [ ] Create a Text Classic Email Template in the Unfiled Public Classic Email Templates folder.
- [ ] Create an Email Alert on Case with Ada Balewa and your email as recipients.
- [ ] Create a Record-Triggered Flow on Case that runs when a record is created, with condition requirements None.
- [ ] Add the Decision `Large Account?` with a Yes outcome using OR: Annual Revenue >= 20000000, Employees >= 5000.
- [ ] Rename the Default Outcome to No.
- [ ] Add a Send Email Alert action on the Yes path, with Record ID set to Triggering Case > Case Id.
- [ ] Save the flow as `Notification: Case for Large Account` and activate it.
- [ ] Test by creating a Product Support case on United Oil & Gas Corp and check your email.

### Enable Entitlements and Set Up Service Contracts

- [ ] I can enable Entitlement Management and set the Asset and Entitlement lookup limits.
- [ ] I can add the Entitlements and Service Contracts tabs to the Service app in App Manager.
- [ ] I know which related lists go on the Service Contract, Account and Contact layouts.
- [ ] I know which fields and related list go on the Case layout.
- [ ] I can set field-level security to Visible for the Entitlement Name and SLA policy fields.
- [ ] I can create a Per Incident entitlement for Edge Communications.
- [ ] I can create a case and verify that Remaining Cases decreases by one.

### Create an Entitlement Process

- [ ] Create the First Response and Resolution Time milestones with No Recurrence.
- [ ] Create the Account picklist Support Level with Platinum, Gold and Silver.
- [ ] Create the Case entitlement process Platinum Support (active, enters on case created date, exits when closed).
- [ ] Add both milestones with the criteria Account: Support Level equals Platinum.
- [ ] Create the text Classic Email Template 'First Response due in 10 min!'.
- [ ] Add a 10-minute warning time trigger on First Response.
- [ ] Add an email alert to Case Owner and Role: Customer Support, International.
- [ ] Know the next step: create a service contract and apply the entitlement process.

### Create Service Contracts with Entitlements

- [ ] Create service contract `123-456789` for Edge Communications with a 12-month term.
- [ ] Add the entitlement from the Entitlements related list with SLA Policy `Platinum Support`.
- [ ] Set the account's Support Level to Platinum.
- [ ] Log a Product Support case with Entitlement Name `Basic Phone Support`.
- [ ] Check Entitlement Name and SLA Policy Start Time on the case.
- [ ] Add the Milestones component to the Case record page, then Save, Activate and Assign as Org Default for Desktop.
- [ ] Confirm the First Response and Resolution Time countdowns are running.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Service and Support Applications**](../README.md) · [⬅️ Previous **2️⃣ Create a Process for Managing Support Cases**](../02-create-a-process-for-managing-support-cases/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
