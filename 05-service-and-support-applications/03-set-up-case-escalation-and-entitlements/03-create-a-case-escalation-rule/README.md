# Create a Case Escalation Rule

> [!NOTE]
>
> Section 3 of 7 · Project [Set Up Case Escalation and Entitlements](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements) · original page: [Create a Case Escalation Rule](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-case-escalation-rule)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> In this unit, you set up a standard case escalation rule for Ursa Major Solar. The rule catches Product Support cases that stay open too long. After four hours, it reassigns them to the Product Support Tier 2 queue and notifies Ada Balewa, who handles escalated cases, and the case owner. You then test the rule by creating a Product Support case and checking the Case Escalations page for its Escalate At time. The unit ends with a hands-on challenge worth 100 points.

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **2️⃣ Create Case Queues and Assignment Rules**](../02-create-case-queues-and-assignment-rules/README.md) · [↪️ Next **4️⃣ Create an Automation with Flow Builder**](../04-create-an-automation-with-flow-builder/README.md)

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

### 1. Purpose of the escalation rule

- An escalation rule catches cases that have been open for an extended time and escalates them to a team that handles high-priority cases.
- It builds on the case routing (assignment) criteria already in place for Ursa Major Solar.
- In this scenario, cases open for more than four hours are escalated automatically to Ada, who handles escalated cases, and she is notified.

### 2. Create the escalation rule

- Click the gear icon and select Setup. Enter `Escalation Rules` in the Quick Find box and select Escalation Rules.
- Click New. Set Rule Name to `Standard Escalation`.
- Select the Active checkbox to make the rule active, then click Save.

### 3. Create the rule entry

- Click the `Standard Escalation` link, then click New to add a rule entry.
- Choose 'Run this rule if the criteria are met'. Set Field to `Case: Case Record Type`, Operator to `equals` and Value to `Product Support`. The lookup icon helps you pick the value.
- Set business hours to `Default` using the lookup icon.
- For 'When case is created', select the checkbox that makes the escalation clock start at case creation. Then click Save.

### 4. Create the escalation action

- Under Escalation Actions, click New.
- Set Age Over to `4`, which means 4 hours.
- In the Auto-reassign cases section, choose Queue from the picklist. Use the lookup to select `Product Support Tier 2`. Do not save yet.

### 5. Configure notifications

- Notify this User: use the lookup to find and select Ada Balewa.
- Under Notify users, set the Notification Template to `Support: Escalated Case Notification`. It is under Unfiled Public Classic Email Templates.
- Select Notify Case Owner so both Ada and the case owner get the email, then click Save.

### 6. Test the escalation rule

- Open the App Launcher, select Service, go to the Cases tab and click New. Make sure the Product Support record type is selected, then click Next.
- Enter these details: Type `Problem`, Case Reason `Performance`, Account Name `Pyramid Construction Inc.`, Status `New`, Case Origin `Phone`, Product `Inverters`. Add a Subject and Description. Select 'Assign using active assignment rule' if it is not already selected. Then click Save.
- In Setup, enter `Case Escalations` in Quick Find and select Case Escalations. Click Search.
- The Escalate At column shows when the new Standard escalation rule will escalate the case.

### 7. Resources and challenge

- Resources: Salesforce Help articles 'Set Up Escalation Rules' and 'Escalation Actions'.
- This unit includes a hands-on challenge worth +100 points, completed in your own org. The unit takes about 15 minutes.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Escalation rule | A set of rule entries that automatically escalate cases that stay open past a set time. |
| Rule entry | A criteria set inside a rule (for example, record type equals Product Support), together with business hours and the escalation actions for matching cases. |
| Escalation action | What happens when a case reaches the Age Over limit: reassigning it to a user or queue and notifying users. |
| Age Over | The number of hours a case can stay open before the escalation action runs. Here it is 4. |
| Business hours | The hours used to calculate case age for escalation. This project uses Default. |
| Case Escalations page | A Setup page that lists cases scheduled for escalation and shows an Escalate At time. |
| Queue | A holding area for records owned by a group. Escalated cases are reassigned to the Product Support Tier 2 queue. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create the active `Standard Escalation` rule in Setup > Escalation Rules.
- [ ] Add a rule entry: `Case: Case Record Type` equals `Product Support`, business hours `Default`, and 'When case is created' selected.
- [ ] Add an escalation action with Age Over 4 and auto-reassign to the `Product Support Tier 2` queue.
- [ ] Notify Ada Balewa and the case owner with `Support: Escalated Case Notification`.
- [ ] Create a test Product Support case for Pyramid Construction Inc. with the Inverters product.
- [ ] Check Setup > Case Escalations > Search for the Escalate At time.
- [ ] Complete the +100 point challenge in your org.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the name of the escalation rule you create in this unit?

- [x] **A. Standard Escalation** ✅
- [ ] B. Product Support Escalation
- [ ] C. Tier 2 Rule
- [ ] D. Case Routing

**Answer:** A

> [!TIP]
>
> **Why:** The rule is named `Standard Escalation` and is marked Active.

### Question 2

After how long will a matching case be escalated by the rule entry's escalation action?

- [ ] A. After 1 hour
- [ ] B. After 2 hours
- [x] **C. After 4 hours** ✅
- [ ] D. After 24 hours

**Answer:** C

> [!TIP]
>
> **Why:** Age Over is set to 4, so cases open more than four hours are escalated.

### Question 3

Which criterion defines the rule entry?

- [ ] A. Case Origin equals Phone
- [x] **B. Case: Case Record Type equals Product Support** ✅
- [ ] C. Case Priority equals High
- [ ] D. Account Name equals Pyramid Construction Inc.

**Answer:** B

> [!TIP]
>
> **Why:** The entry runs if `Case: Case Record Type` equals `Product Support`. The other options are test-case values or were not used.

### Question 4

Where is the escalated case reassigned?

- [ ] A. To Ada Balewa as a user
- [x] **B. To the Product Support Tier 2 queue** ✅
- [ ] C. To the case owner's manager
- [ ] D. To the Default business hours

**Answer:** B

> [!TIP]
>
> **Why:** Auto-reassign is set to Queue with `Product Support Tier 2`. Ada is notified but is not the reassignment target.

### Question 5

Who receives the escalation email notification? Select all that apply.

- [x] **A. Ada Balewa** ✅
- [x] **B. The case owner** ✅
- [ ] C. Every Service Cloud user
- [ ] D. The account contact

**Answer:** A, B

> [!TIP]
>
> **Why:** You set Notify this User to Ada Balewa and select Notify Case Owner.

### Question 6

Which email template is used for the notification?

- [x] **A. Support: Escalated Case Notification** ✅
- [ ] B. Support: Case Assignment Notification
- [ ] C. Support: Case Creation Notification
- [ ] D. Web: New Case Created

**Answer:** A

> [!TIP]
>
> **Why:** The project uses `Support: Escalated Case Notification` from Unfiled Public Classic Email Templates.

### Question 7

How do you check when your test case will be escalated?

- [ ] A. Open the case's Escalate At field on the Cases tab
- [x] **B. In Setup, open Case Escalations and click Search to see the Escalate At column** ✅
- [ ] C. Open the Standard Escalation rule and view its history
- [ ] D. Check Ada's inbox only

**Answer:** B

> [!TIP]
>
> **Why:** The Case Escalations page in Setup lists cases with an Escalate At time after you click Search.

### Question 8

Which setting makes the escalation clock start when the case is created?

- [x] **A. Select 'When case is created' on the rule entry** ✅
- [ ] B. Set Case Origin to Phone
- [ ] C. Select Notify Case Owner
- [ ] D. Set the sort order to 1

**Answer:** A

> [!TIP]
>
> **Why:** The rule entry's 'When case is created' option is selected for this project. It makes the escalation age count from creation.

### Question 9

Why do you click Save on the rule entry before creating the escalation action?

- [x] **A. Escalation actions belong to a saved rule entry, so the entry must exist first** ✅
- [ ] B. The action can be created only by Ada
- [ ] C. It activates the rule
- [ ] D. It sets the business hours

**Answer:** A

> [!TIP]
>
> **Why:** The New button under Escalation Actions appears on the saved rule entry. Actions are children of the entry.

### Question 10

Which business hours are used in the rule entry?

- [x] **A. Default** ✅
- [ ] B. 24/7 Support
- [ ] C. Holiday hours
- [ ] D. None

**Answer:** A

> [!TIP]
>
> **Why:** The project selects `Default` through the lookup icon.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A, B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create a Case Escalation Rule](https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-case-escalation-rule)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Set Up Case Escalation and Entitlements**](../README.md) · [⬅️ Previous **2️⃣ Create Case Queues and Assignment Rules**](../02-create-case-queues-and-assignment-rules/README.md) · [↪️ Next **4️⃣ Create an Automation with Flow Builder**](../04-create-an-automation-with-flow-builder/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
