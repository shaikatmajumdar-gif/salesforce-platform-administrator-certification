# Customize an Org to Support a New Business Unit

> [!NOTE]
>
> Study guide for the Trailhead project [Customize an Org to Support a New Business Unit](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit) · 4 sections · 40 quiz questions · ~1 hr 15 mins · +2,000 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **4️⃣ View and Manage Users**](../04-view-and-manage-users/README.md) · [↪️ Next **6️⃣ Identity Basics**](../06-identity-basics/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Manage User Access](01-manage-user-access/README.md) · 9 questions
   - This unit is a short hands-on project (about 15 minutes) in which you set up user access for a new Customer Support team in a brand-new Trailhead Playground. You create two users, Fumiko Suzuki (Japan-based) and Aaron Hartzler (US-based), choosing the right user license, profile, role and locale settings for each. You also verify your own email address so you can send test emails from Salesforce later in the project. After this unit you can create users with the appropriate licenses, profiles, roles and details, configure locale settings (language, time zone, regional preferences) for global teams, and assign access based on business requirements.
2. [2️⃣ Modify Objects](02-modify-objects/README.md) · 10 questions
   - This unit is a hands-on project in which you modify the data model of a Salesforce org to support a new support team led by manager Kenya Collins. You customize a field on Account (a custom Date field), create a dependent picklist on Opportunity, create two support processes, add Case Type picklist values, and create two Case record types (Billing and Product Support) that tie together processes, picklist values and page layouts. Finally, you create sample Product Support and Billing cases on the Edge Communications account to demonstrate the result. The project ends with a challenge worth 500 points and takes about 30 minutes.
3. [3️⃣ Configure an Email Letterhead and Template](03-configure-an-email-letterhead-and-template/README.md) · 10 questions
   - This unit is a hands-on project. You build a consistent, professional look for Customer Support email. First you upload the Support Team logo (`GetCloudyConsultingLogo`) to Files. Next you create an Enhanced Letterhead that holds the logo and a personalized greeting. Then you create an HTML email template that uses the letterhead, and you test it from a Contact record. The scenario: manager Kenya Collins asked for custom letterhead for the Customer Support team's HTML email templates. The project takes about 15 minutes and ends with a challenge worth 500 points. The next step in the badge is automating a few processes.
4. [4️⃣ Automate Your Business Process](04-automate-your-business-process/README.md) · 11 questions
   - This unit is a hands-on project in which you automate case handling for a Customer Support team. Manager Kenya Collins wants billing cases routed to the right queue and wants the team notified when a performance issue is logged. First, you create a Billing Support Agents queue and add a rule entry to the Standard case assignment rule so that new Billing cases go to that queue. You test it with a billing case. Then you create an active escalation rule named Support. It has a rule entry for cases whose Case Reason equals Performance, and an escalation action that reassigns the case and notifies a user with an email template. You test it with a Product Support case and check the Case Escalations queue. The challenge is worth 500 points. The scraped text leaves some field values blank (for example the queue Label, the Sort Order and the case Subject and Description). Take those values from the instructions in your launched org.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Manage User Access

- [ ] Create a new Trailhead Playground (3-4 minutes) before starting.
- [ ] Open Setup > Users > New User.
- [ ] Remember that the email auto-populates the username, and that usernames must be unique.
- [ ] Replace the username with first initial + last name @ initials + color + .com.
- [ ] Fumiko: role Customer Support, International; Salesforce Platform license; Standard Platform User profile; Asia/Tokyo; Japanese (Japan); Japanese.
- [ ] Aaron: role Customer Support, North America; Salesforce license; Standard User profile; default locale settings.
- [ ] Save & New after Fumiko and Save after Aaron.
- [ ] Verify your own email address through Advanced User Details and the email link.

### Modify Objects

- [ ] Create a Date custom field on Account with help text, and set it editable for the right profiles
- [ ] Explain why custom field labels must be unique
- [ ] Define a dependent picklist and its controlling field options
- [ ] Create the Stage to Delivery/Installation Status dependency on Opportunity
- [ ] Create two support processes from Master and set the Default
- [ ] Add the six new Case Type picklist values
- [ ] Create Billing and Product Support Case record types and tailor Type values for each
- [ ] Create sample Product Support and Billing cases on Edge Communications

### Configure an Email Letterhead and Template

- [ ] Upload the logo to Files with the title `GetCloudyConsultingLogo`.
- [ ] Create the letterhead in Enhanced Letterheads and insert the logo into the header.
- [ ] Add the greeting: Dear, then the First Name merge field, then a comma.
- [ ] If you see an insufficient privileges error, enable Folders and Enhanced Sharing in Lightning Email Templates.
- [ ] Create the email template in the Public Email Templates folder using the General Customer Support letterhead.
- [ ] Test from Andy Young's Contact record using Activity > Email > Insert, create, or update template.
- [ ] Replace the `<<REPLACE WITH SUBJECT>>` placeholder and add body text in the dashed box.
- [ ] Remember you don't need to send the test email.

### Automate Your Business Process

- [ ] I can describe what assignment rules and escalation rules do.
- [ ] I can create a queue with Case as a supported object, add members and deselect Send Email to Members.
- [ ] I can activate the Standard case assignment rule and add a rule entry for Status New and Record Type Billing that assigns to the queue.
- [ ] I can create and test a Billing case with Sean Forbes and Edge Communications.
- [ ] I can create an active escalation rule named Support with a Case Reason equals Performance entry.
- [ ] I can set the escalation action's Age Over, auto-reassign user, notified user and email template.
- [ ] I can test the escalation with a Product Support case and review it in the Case Escalations queue.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Customize an Org to Support a New Business Unit](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **4️⃣ View and Manage Users**](../04-view-and-manage-users/README.md) · [↪️ Next **6️⃣ Identity Basics**](../06-identity-basics/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
