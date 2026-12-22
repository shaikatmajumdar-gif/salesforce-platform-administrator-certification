# Automate Your Business Process

> [!NOTE]
>
> Section 4 of 4 · Project [Customize an Org to Support a New Business Unit](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit) · original page: [Automate Your Business Process](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit/automate-your-business-process)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you automate case handling for a Customer Support team. Manager Kenya Collins wants billing cases routed to the right queue and wants the team notified when a performance issue is logged. First, you create a Billing Support Agents queue and add a rule entry to the Standard case assignment rule so that new Billing cases go to that queue. You test it with a billing case. Then you create an active escalation rule named Support. It has a rule entry for cases whose Case Reason equals Performance, and an escalation action that reassigns the case and notifies a user with an email template. You test it with a Product Support case and check the Case Escalations queue. The challenge is worth 500 points. The scraped text leaves some field values blank (for example the queue Label, the Sort Order and the case Subject and Description). Take those values from the instructions in your launched org.

---
---

[↩️ Back to **Customize an Org to Support a New Business Unit**](../README.md) · [⬅️ Previous **3️⃣ Configure an Email Letterhead and Template**](../03-configure-an-email-letterhead-and-template/README.md)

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

### 1. Assignment rules: concepts

- Assignment rules define conditions that determine how leads or cases are processed.
- In this project the goal is to route billing cases to the correct queue, as requested by Customer Support manager Kenya Collins.
- The case assignment rule is built from a rule and its rule entries. Each rule entry has a sort order, criteria and an assignee.

### 2. Create the Billing Support Agents queue

- In Setup, use Quick Find to open Queues, then click New.
- Complete the Label (the Queue Name field auto-populates). Deselect Send Email to Members.
- Under Available Objects, select Case and click Add so it moves to Selected Objects. The queue can then own Case records.
- In Queue Members, search Users. Select User: Aaron Hartzler and User: Fumiko Suzuki, click Add, then click Save.

### 3. Add a rule entry to the Standard case assignment rule

- In Setup, open Case Assignment Rules, click the Standard case assignment link, then click Edit.
- Select the Active checkbox so this is the active case assignment rule, then click Save. Only one case assignment rule can be active at a time.
- Under Rule Entries, click New and set the Sort Order (Step 1).
- Step 2 criteria are two rows. The first is Case: Status equals New. The second is Case: Case Record Type equals Billing. Use Lookup (New Window), select the value and click Insert Selected.
- In Step 3, choose Queue as the assignee type. Use Assignee Lookup (New Window) to select Billing Support Agents, then click Save.

### 4. Test the assignment rule

- From the App Launcher, open Service and go to the Cases tab. Click New, select the Billing record type and click Next.
- Use Contact Name Sean Forbes and Account Name Edge Communications. Choose any Product, set Type to Electronic and Case Origin to Phone, and fill in the Subject and Description. Click Save.
- The case matches the rule entry (Status New and record type Billing), so it should be assigned to the Billing Support Agents queue.

### 5. Escalation rules: concepts

- Escalation rules automatically escalate a case when it meets the criteria you choose.
- The business need is that the Customer Support team is notified whenever a case about a performance issue is logged.

### 6. Create the Support escalation rule

- In Setup, use Quick Find to open Escalation Rules, then click New.
- Enter the Rule Name Support, select the Active checkbox and click Save.
- Choose the new Support rule from the Case Escalation Rules list and click New under Rule Entries.
- Set the Sort Order. For the criteria, use the field Case: Case Reason, operator equals, value Performance (picked with Lookup (New Window) and Insert Selected). Click Save.

### 7. Configure the escalation action

- Under Escalation Actions, click New and set Age Over to 1.
- In Auto-reassign cases, use Assignee Lookup (New Window) to select your own name.
- In Notify This User, use User Lookup (New Window) to select your own name.
- For the Notification Template, use Email Template Lookup (New Window). Go to the Unfiled Public Classic Email Templates folder and choose Support: Escalated Case Notification. Click Save.

### 8. Test the escalation rule

- From Service, go to the Cases tab, click New, select the Product Support record type and click Next.
- Use Contact Name Sean Forbes and Account Name Edge Communications. Choose any Product, set Type to Electronic, Case Origin to Email and Case Reason to Performance, and fill in the Subject and Description. Click Save.
- Copy the new case number. In Setup, open Case Escalations from Quick Find.
- Filter the queue with Case To Escalate equals the case number and click Search.
- Note the escalation actions listed and when you can expect the escalation alert email for the case.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Assignment rule | A rule that defines conditions that determine how leads or cases are processed, for example which user or queue becomes the owner. |
| Queue | A holding place for records, such as cases, that members can pick up. A queue must have the relevant object (here Case) in its Selected Objects. |
| Rule entry | One row within a rule. It has a sort order, criteria and an action or assignee, and it is evaluated in sort order. |
| Escalation rule | A rule that automatically escalates a case when it meets the criteria you choose. |
| Escalation action | The step performed when a case meets an escalation rule entry. Here it has an Age Over value, an auto-reassign assignee, and a notified user with an email template. |
| Age Over | The escalation action setting for how old a case must be before the action fires. In this project it is set to 1. |
| Case Escalations queue | A Setup page where you can filter by Case To Escalate and review pending escalation actions for a case. |
| Record type | Used here to distinguish case types (Billing and Product Support). It is used as a criterion in the rule entry (Case: Case Record Type equals Billing). |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe what assignment rules and escalation rules do.
- [ ] I can create a queue with Case as a supported object, add members and deselect Send Email to Members.
- [ ] I can activate the Standard case assignment rule and add a rule entry for Status New and Record Type Billing that assigns to the queue.
- [ ] I can create and test a Billing case with Sean Forbes and Edge Communications.
- [ ] I can create an active escalation rule named Support with a Case Reason equals Performance entry.
- [ ] I can set the escalation action's Age Over, auto-reassign user, notified user and email template.
- [ ] I can test the escalation with a Product Support case and review it in the Case Escalations queue.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the purpose of assignment rules?

- [x] **A. They define conditions that determine how leads or cases are processed** ✅
- [ ] B. They automatically close cases after a set time
- [ ] C. They control which fields are visible on a page layout
- [ ] D. They grant object permissions to profiles

**Answer:** A

> [!TIP]
>
> **Why:** Assignment rules define conditions that determine how leads or cases are processed, for example routing them to a user or queue. The other options describe other features.

### Question 2

Which object must be moved to the Selected Objects list so the Billing Support Agents queue can own billing cases?

- [ ] A. Lead
- [x] **B. Case** ✅
- [ ] C. Account
- [ ] D. Contact

**Answer:** B

> [!TIP]
>
> **Why:** A queue can only own records of the objects listed in its Selected Objects. Because the queue must hold billing cases, you add Case.

### Question 3

Which users are added as members of the Billing Support Agents queue?

- [ ] A. Kenya Collins and Sean Forbes
- [x] **B. Aaron Hartzler and Fumiko Suzuki** ✅
- [ ] C. Sean Forbes and Fumiko Suzuki
- [ ] D. Aaron Hartzler and Kenya Collins

**Answer:** B

> [!TIP]
>
> **Why:** The project adds User: Aaron Hartzler and User: Fumiko Suzuki as queue members. Kenya is the manager and Sean Forbes is the case contact.

### Question 4

Which setting is changed on the queue when it is created?

- [x] **A. Send Email to Members is deselected** ✅
- [ ] B. Send Email to Members is selected
- [ ] C. The queue is made inactive
- [ ] D. Lead is added as a supported object

**Answer:** A

> [!TIP]
>
> **Why:** The instructions say to deselect Send Email to Members. The only object added is Case.

### Question 5

Which assignment rule is edited and activated in this project?

- [ ] A. A new rule named Support
- [x] **B. The Standard case assignment rule** ✅
- [ ] C. The Standard lead assignment rule
- [ ] D. The Case Escalations rule

**Answer:** B

> [!TIP]
>
> **Why:** You open the Standard case assignment rule, select Active and save, then add a rule entry. The Support rule is the escalation rule created later.

### Question 6

Which criteria does the rule entry use to route cases to the Billing Support Agents queue?

- [x] **A. Case: Status equals New, and Case: Case Record Type equals Billing** ✅
- [ ] B. Case: Case Reason equals Performance only
- [ ] C. Case: Case Origin equals Phone, and Case: Type equals Electronic
- [ ] D. Account Name equals Edge Communications

**Answer:** A

> [!TIP]
>
> **Why:** The two criteria rows are Case: Status equals New and Case: Case Record Type equals Billing. Case Reason Performance belongs to the escalation rule.

### Question 7

In Step 3 of the assignment rule entry, which assignee type do you choose?

- [ ] A. User
- [x] **B. Queue** ✅
- [ ] C. Role
- [ ] D. Public Group

**Answer:** B

> [!TIP]
>
> **Why:** You select Queue and then use Assignee Lookup to choose Billing Support Agents.

### Question 8

Which criterion does the Support escalation rule entry use?

- [x] **A. Case: Case Reason equals Performance** ✅
- [ ] B. Case: Status equals New
- [ ] C. Case: Case Record Type equals Billing
- [ ] D. Case: Priority equals High

**Answer:** A

> [!TIP]
>
> **Why:** Kenya wants the team notified about performance issues, so the entry matches Case: Case Reason equals Performance.

### Question 9

Which settings are configured in the escalation action? Select all that apply.

- [x] **A. Age Over set to 1** ✅
- [x] **B. Auto-reassign to your own user** ✅
- [x] **C. Notify your own user with the Support: Escalated Case Notification template** ✅
- [ ] D. Assign the case to the Billing Support Agents queue

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The action sets Age Over to 1, auto-reassigns to your name, and notifies your name using the Support: Escalated Case Notification template. The Billing Support Agents queue is used only in the assignment rule.

### Question 10

Which record type and Case Reason do you use to test the escalation rule?

- [ ] A. Billing record type, Case Reason Performance
- [x] **B. Product Support record type, Case Reason Performance** ✅
- [ ] C. Product Support record type, Case Origin Phone only
- [ ] D. Billing record type, Case Origin Email

**Answer:** B

> [!TIP]
>
> **Why:** The test case uses the Product Support record type with Case Reason Performance, so that it matches the escalation rule entry. Its Case Origin is Email.

### Question 11

How do you check the escalation actions for the test case?

- [x] **A. Open Case Escalations in Setup and filter with Case To Escalate equals the case number** ✅
- [ ] B. Open Queues in Setup and view the Billing Support Agents queue
- [ ] C. Run a standard case report
- [ ] D. Open Email Templates and view the template history

**Answer:** A

> [!TIP]
>
> **Why:** The project has you copy the case number, open Case Escalations from Quick Find, and filter on Case To Escalate equals that number.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A, B, C |
| 10 | B |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Automate Your Business Process](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit/automate-your-business-process)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize an Org to Support a New Business Unit**](../README.md) · [⬅️ Previous **3️⃣ Configure an Email Letterhead and Template**](../03-configure-an-email-letterhead-and-template/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
