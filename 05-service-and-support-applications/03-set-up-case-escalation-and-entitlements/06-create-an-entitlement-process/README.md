# Create an Entitlement Process

> [!NOTE]
>
> Section 6 of 7 · Project [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements) · original page: [Create an Entitlement Process](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-entitlement-process)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project for Ursa Major Solar. You build the pieces of a platinum-level entitlement process for case management. First you create two milestones, First Response and Resolution Time. Then you create an Account picklist field called Support Level. Next you build a Case entitlement process named Platinum Support and add both milestones to it with criteria based on the Support Level. Finally you add a warning action to the First Response milestone. The warning action is a time trigger of 10 minutes plus an email alert, based on a classic email template, that goes to the case owner and a customer support role. The next project step, which is outside this unit, is to create a service contract and apply the entitlement process to it.

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **5️⃣ Enable Entitlements and Set Up Service Contracts**](../05-enable-entitlements-and-set-up-service-contracts/README.md) · [↪️ Next **7️⃣ Create Service Contracts with Entitlements**](../07-create-service-contracts-with-entitlements/README.md)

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

### 1. Milestones

- Milestones are the tracked steps on an entitlement process timeline. They keep the process in check.
- The First Response milestone shows how quickly support should first respond to a case. The Resolution Time milestone shows how quickly a case should be resolved.
- Create them in Setup. Search Milestones in Quick Find, select Milestones, then click New Milestone.
- First Response: description 'Notification that the case has been received and is being worked on', Recurrence Type No Recurrence. Click Save & New.
- Resolution Time: description 'Deadline to resolve customer case', Recurrence Type No Recurrence. Click Save.

### 2. Support Level picklist field on Account

- In Object Manager, open Account, then Fields & Relationships, then New. Choose Picklist.
- Field Label is Support Level. Enter the values Platinum, Gold and Silver, one per line.
- Leave the other settings as they are. Select the Visible header checkbox to select all profiles for field-level security. Click Next, then Save.
- The entitlement process milestone criteria use this field.

### 3. Creating the Platinum Support entitlement process

- In Setup, search Entitlement Processes in Quick Find and select it. Click New Entitlement Process and choose Case as the Entitlement Process Type.
- Name: Platinum Support. Description: Platinum Support process for customers. Select Active.
- Case enters the process: Based on case created date. Case exits the process: Based on when case is closed. Click Save.
- In the Milestone section, click New to add the First Response milestone. Its criteria are met when Account: Support Level equals Platinum. Pick Platinum with the lookup icon.
- Click Save and then New under the Milestone related list to add Resolution Time with the same criteria: Account: Support Level equals Platinum.
- Each milestone entry also has a Time Trigger (Minutes), a Start Time and an Order. Criteria is set to 'criteria are met'.

### 4. Warning action and email alert

- First create a Classic Email Template. Search Classic Email Templates in Quick Find and click New Template. Choose Text and leave the folder as Unfiled Public Classic Email Templates.
- Select Available For Use. Name the template and set its Subject to 'First Response due in 10 min!'. Leave the unique name and encoding as default, then Save.
- Open Entitlement Processes, then Platinum Support, then click the First Response milestone name.
- Under Warning Actions, click Add Time Trigger. Enter 10 and choose Minutes, then Save. This fires the action 10 minutes before the milestone is due.
- Under Warning Actions, click Add Action and choose New Email Alert. Enter the description 'First Response due in 10 mins!' and look up the email template 'First Response due in 10 min!'.
- Add recipients. Search Owner and add Case Owner. Search Role and add Role: Customer Support, International. Click Save.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Entitlement process | A timeline that gives support agents the steps (milestones) needed to resolve a case. |
| Milestone | A required step in a support process, such as First Response or Resolution Time. Milestones are tracked on the timeline. |
| Recurrence Type | A milestone setting for whether the milestone repeats. This project uses No Recurrence. |
| Warning action | An automated action that fires a set time before a milestone is due. Here it is an email alert 10 minutes before. |
| Time trigger | The setting that defines when a milestone action runs. Here it is 10 minutes. |
| Classic Email Template | A template used by the email alert. Here it is a text template with the subject 'First Response due in 10 min!'. |
| Support Level | A custom Account picklist with the values Platinum, Gold and Silver. Milestone criteria use it. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create the First Response and Resolution Time milestones with No Recurrence.
- [ ] Create the Account picklist Support Level with Platinum, Gold and Silver.
- [ ] Create the Case entitlement process Platinum Support (active, enters on case created date, exits when closed).
- [ ] Add both milestones with the criteria Account: Support Level equals Platinum.
- [ ] Create the text Classic Email Template 'First Response due in 10 min!'.
- [ ] Add a 10-minute warning time trigger on First Response.
- [ ] Add an email alert to Case Owner and Role: Customer Support, International.
- [ ] Know the next step: create a service contract and apply the entitlement process.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What are the steps tracked within an entitlement process timeline called?

- [x] **A. Milestones** ✅
- [ ] B. Escalation rules
- [ ] C. Assignment rules
- [ ] D. Time sheets

**Answer:** A

> [!TIP]
>
> **Why:** Milestones are the tracked steps in an entitlement process timeline. The other options are different Service Cloud features.

### Question 2

Which two milestones do you create in this unit?

- [x] **A. First Response** ✅
- [x] **B. Resolution Time** ✅
- [ ] C. Escalation Time
- [ ] D. Case Closed

**Answer:** A, B

> [!TIP]
>
> **Why:** The project creates First Response, which sets how quickly to respond first, and Resolution Time, which sets how quickly to resolve the case. The other two are not created.

### Question 3

Which Recurrence Type is used for both milestones?

- [ ] A. Independent
- [ ] B. Sequential
- [x] **C. No Recurrence** ✅
- [ ] D. Recurring

**Answer:** C

> [!TIP]
>
> **Why:** Both milestones use No Recurrence, because each one happens once per case.

### Question 4

Which Entitlement Process Type do you select for Platinum Support?

- [ ] A. Work Order
- [x] **B. Case** ✅
- [ ] C. Opportunity
- [ ] D. Lead

**Answer:** B

> [!TIP]
>
> **Why:** Platinum Support manages cases, so you select Case as the type.

### Question 5

Which criteria put a milestone in the Platinum Support process only for platinum customers?

- [ ] A. Case: Priority equals High
- [x] **B. Account: Support Level equals Platinum** ✅
- [ ] C. Contact: Title equals Platinum
- [ ] D. Case: Origin equals Web

**Answer:** B

> [!TIP]
>
> **Why:** The milestones use 'criteria are met' with Account: Support Level equals Platinum. This relies on the custom Support Level picklist on Account.

### Question 6

Which values go into the Support Level picklist?

- [x] **A. Platinum, Gold, Silver** ✅
- [ ] B. High, Medium, Low
- [ ] C. Bronze, Silver, Gold
- [ ] D. Basic, Premium

**Answer:** A

> [!TIP]
>
> **Why:** The project creates Support Level with the values Platinum, Gold and Silver.

### Question 7

How is the time trigger for the warning action set up?

- [ ] A. 10 Hours
- [x] **B. 10 Minutes** ✅
- [ ] C. 10 Days
- [ ] D. 1 Minute

**Answer:** B

> [!TIP]
>
> **Why:** The time trigger is 10 Minutes, so the email goes out 10 minutes before the first response is due. That matches the 'due in 10 min!' wording of the template.

### Question 8

Who receives the First Response warning email alert?

- [x] **A. Case Owner and Role: Customer Support, International** ✅
- [ ] B. Account Owner only
- [ ] C. All portal users
- [ ] D. Case Contact and Queue members

**Answer:** A

> [!TIP]
>
> **Why:** The alert adds Case Owner (from the Owner search) and Role: Customer Support, International (from the Role search).

### Question 9

Which setting makes a case enter the Platinum Support process, and which makes it exit?

- [x] **A. Enters on case created date; exits when the case is closed** ✅
- [ ] B. Enters on case closed; exits on created date
- [ ] C. Enters on owner change; exits on priority change
- [ ] D. Enters on case created date; exits after 10 minutes

**Answer:** A

> [!TIP]
>
> **Why:** Case enters the process is based on case created date. Case exits the process is based on when the case is closed.

### Question 10

Which kind of email template is created for the warning alert?

- [ ] A. Lightning email template with HTML
- [x] **B. Classic text template, available for use, in Unfiled Public Classic Email Templates** ✅
- [ ] C. Visualforce template
- [ ] D. Letterhead template

**Answer:** B

> [!TIP]
>
> **Why:** The project creates a Classic Email Template of type Text. It is saved in the default Unfiled Public folder and marked Available For Use.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A, B |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create an Entitlement Process](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-entitlement-process)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **5️⃣ Enable Entitlements and Set Up Service Contracts**](../05-enable-entitlements-and-set-up-service-contracts/README.md) · [↪️ Next **7️⃣ Create Service Contracts with Entitlements**](../07-create-service-contracts-with-entitlements/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
