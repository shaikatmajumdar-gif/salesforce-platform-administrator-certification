# Approve Records with Approval Processes

> [!NOTE]
>
> Study guide for the Trailhead module [Approve Records with Approval Processes](https://trailhead.salesforce.com/content/learn/modules/business_process_automation) · 2 sections · 19 quiz questions · ~30 mins · +600 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Automation**](../README.md) · [↪️ Next **2️⃣ Build a Discount Approval Process**](../02-build-a-discount-approval-process/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Customize How Records Get Approved](01-customize-how-records-get-approved/README.md) · 9 questions
   - This unit introduces approval processes in Salesforce. An approval process automates how records are approved in your org. You define the steps a record must go through, who approves at each step, and the actions that run based on what happens. The unit walks through an example (a request for a new position) and then shows how to plan an approval process for opportunities discounted more than 40%. The main lesson is to plan the business process before you automate it.
2. [2️⃣ Build an Approval Process](02-build-an-approval-process/README.md) · 10 questions
   - This unit shows how to build a classic approval process on the Opportunity object. You create a Classic Email Template to notify approvers, add custom fields (`Discount Percent` and `Discount Percent Status`) to track the discount and approval state, and build an approval process with the Jump Start Wizard. The process starts when an opportunity's discount is greater than 40%. You then make sure records actually get submitted, either by adding the Submit for Approval button to the page layout or by using a record-triggered flow with the Submit for Approval action. The hands-on challenge has you build a similar approval process for Accounts.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Customize How Records Get Approved

- [ ] I can define an approval process.
- [ ] I can name its parts: steps, approvers, and actions.
- [ ] I can explain what the default initial submission action does.
- [ ] I can list other submission actions.
- [ ] I can describe what happens on rejection and on final approval.
- [ ] I know final approval actions run only when there are no further steps.
- [ ] I can list what is needed to plan the 40% discount approval scenario.
- [ ] I know to plan the process before building it.

### Build an Approval Process

- [ ] I can create a Text Classic Email Template with a merge field for the record name.
- [ ] I can add a Percent field and a Picklist field to Opportunity.
- [ ] I can create an approval process with the Jump Start Wizard and set entry criteria (Discount Percent greater than 40).
- [ ] I know how to let the submitter choose the approver manually, and how to automatically assign an approver.
- [ ] I can add field update actions for approval and rejection.
- [ ] I remember to activate the approval process.
- [ ] I can add the Submit for Approval button to a page layout, or the action to a Lightning page highlights panel.
- [ ] I can explain how a record-triggered flow can submit records automatically.
- [ ] I know the Account challenge criteria, the field updates, and the unique names.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Approve Records with Approval Processes](https://trailhead.salesforce.com/content/learn/modules/business_process_automation)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Automation**](../README.md) · [↪️ Next **2️⃣ Build a Discount Approval Process**](../02-build-a-discount-approval-process/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
