# Create and Convert Leads as Potential Customers

> [!NOTE]
>
> Section 1 of 4 · Module [Leads and Opportunities](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience) · original page: [Create and Convert Leads as Potential Customers](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/create-and-convert-leads-lightning)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit follows a lead record from creation to conversion in Salesforce Sales Cloud. It explains what a lead is, how a lead differs from an opportunity, and where leads come from. It covers the tools for managing leads: the lead record tabs, Lead Intelligence View and Sales Engagement. It then walks through the Cloud Kicks scenario, where you create the lead Aparna Bosu and convert her. Converting a lead creates an account, a contact and, optionally, an opportunity. The hands-on challenge has you create a lead for Chantal Smith, update her status, log a task, and convert her without creating an opportunity.

---
---

[↩️ Back to **Leads and Opportunities**](../README.md) · [↪️ Next **2️⃣ Work Your Opportunities**](../02-work-your-opportunities/README.md)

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

### 1. Leads and the sales process

- A lead is a potential sales prospect, either a person or a company. The lead has shown interest in a product or service but is not yet a customer.
- Leads sit at the early stage of the sales process. The focus there is gathering information, assessing interest and deciding whether a business relationship is possible.
- Using leads lets you track, report on and target marketing campaigns to prospects. It also helps you concentrate on the deals most likely to close.
- If a company has separate sales teams for prospects and for existing customers, using leads helps both teams work more efficiently.
- Common sources of leads are customer references, website contact form submissions, information exchanges with partner companies, ads in search results and on social media, and direct contact at conferences or trade shows.
- Lead assignment can be automatic, for example by geographic location or sales territory. Alternatively, all new leads can go to a queue. The Salesforce administrator sets up the assignment process.

### 2. Leads versus opportunities

- A lead is an early-stage prospect that still needs qualification.
- An opportunity is a qualified lead that has moved through initial evaluation and is considered a viable business deal.
- An opportunity holds more detailed sale information: expected revenue, sales stage, close date and probability of closing.
- Qualifying a lead moves it to the next stage of the sales process, the opportunity.

### 3. Lead record tabs

- The Activity tab is where you log calls, emails and notes from conversations. You can also plan ahead there by creating Tasks or Events.
- The Details tab lets you review, find and quickly update lead information.
- The Chatter tab is for collaborating with your team: posting updates, sharing files and discussing lead activity in real time.
- The Related tab shows related information such as campaigns or files associated with the lead.

### 4. Lead Intelligence View

- Lead Intelligence View is a place to review lead activities, take action and update records. To open it, go to the Lead home page and click Intelligence View. To go back, click List View.
- You can filter leads, review aggregate activity statistics for the results, and take action, all from the Leads tab.
- Click the side panel icon next to a record name to open detailed activity for that record.
- Total leads is the number of leads that meet your filter criteria.
- No activity means leads with no completed activities.
- Idle means leads with past activity but none completed in the last 30 days.
- No upcoming means leads with recently completed activity but no future activities scheduled.
- Overdue means leads with overdue activities.
- Due today means leads with activities due today.
- Upcoming means leads with activities due in the next 30 days.

### 5. Sales Engagement

- Sales Engagement is a high-productivity workspace for inside sales teams to handle leads and opportunities faster.
- Lightning Sales Console is a customizable interface that provides real-time insights, contextual data and streamlined workflows.
- Work Queue is a dynamic list where you view, prioritize and manage tasks, leads, opportunities and other items based on predefined cadences.
- Sales Dialer automates outbound calling, helps you connect with prospects, and tracks call outcomes.
- Cadences let managers create custom sales processes that guide reps through working different types of leads.
- Automation can drive productivity, for example automated actions, cadence screen flows and cadence autolaunched flows.
- Buyer Assistant bots transform the web-to-lead experience by generating leads and delivering personalized conversations.

### 6. Creating leads

- To add a lead manually, open the App Launcher and select Sales. Then open the Leads tab, click New, fill in the fields and click Save.
- The Cloud Kicks example uses First name Aparna, Last name Bosu, Company Get Cloudy West, Title Marketing Manager, an email address and Lead Status `Open - Not Contacted`.
- Other ways to add leads are importing a file and an automatic process such as a Web-to-Lead form on your website.

### 7. Converting leads

- Convert a lead once it is qualified, for example after you speak with the prospect and they show real interest.
- On conversion, Salesforce uses the lead's information to create a business account, a contact and an opportunity.
- If person accounts are enabled and the lead has no company name, the lead converts into a person account and an opportunity.
- To convert, open the lead on the Leads tab and click Convert at the top right.
- In the Account section, create a new account from the Company name, or select an existing account if the lead works for one.
- In the Contact section, create a contact from the lead name, or select the existing contact.
- In the Opportunity section, enter a descriptive name, such as the account name plus a product summary like 'Get Cloudy West - 50 Custom Stratus X11 Sneakers'.
- Check that the Record Owner and Converted Status are correct, then click Convert.
- When an opportunity is created by lead conversion, Salesforce automatically appends the account name to the new opportunity name.
- Flow Builder can be used to automate standardizing opportunity names.

### 8. Hands-on challenge summary

- Create a lead with First Name Chantal, Last Name Smith and Company Get Cloudy South.
- Change the Lead Status to `Working - Contacted`.
- Create a task with Subject `Call Ms. Smith` and any future Due Date.
- Convert the lead with a new account named Get Cloudy South and a new contact Chantal Smith.
- Select the 'Don't create an opportunity upon conversion' checkbox. The opportunity is created in the next unit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lead | A potential sales prospect, person or company, that has expressed interest but is not yet a customer. |
| Opportunity | A qualified lead that is considered a viable deal. It tracks expected revenue, sales stage, close date and probability of closing. |
| Lead conversion | The process of turning a qualified lead into an account, a contact and, optionally, an opportunity. |
| Person account | An account type for an individual consumer. A lead converts into one if person accounts are enabled and the lead has no company name. |
| Lead Intelligence View | A view on the Lead home page for filtering leads, seeing aggregate activity metrics and taking action. |
| Idle (lead metric) | Leads with past activity but no completed activities in the last 30 days. |
| Web-to-Lead | An automatic process in which a form on your website creates lead records. |
| Queue | A holding place where new leads can be assigned, instead of going straight to an individual. |
| Sales Engagement | A workspace for inside sales including Lightning Sales Console, Work Queue, Sales Dialer, cadences, automation and Buyer Assistant. |
| Cadence | A custom sales process created by managers that guides reps through working different types of leads. |
| Flow Builder | The Salesforce tool for building flows, which can be used to automate standardizing opportunity names. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can define a lead and say how it differs from an opportunity.
- [ ] I can list common sources of leads and ways to create them.
- [ ] I can explain how lead assignment works, by automatic rules or by queue.
- [ ] I can name the four tabs on a lead record and what each one does.
- [ ] I can describe the Lead Intelligence View activity metrics.
- [ ] I can name the Sales Engagement components.
- [ ] I can say what conversion creates and when a person account results.
- [ ] I can walk through the Convert steps and explain when to select an existing account or contact.
- [ ] I know the challenge requirements: lead status, task, account, contact and the no-opportunity checkbox.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which best describes a lead in Salesforce?

- [ ] A. A closed-won deal with a signed contract
- [x] **B. A potential prospect, person or company, who has shown interest but is not yet a customer** ✅
- [ ] C. An existing customer's business account
- [ ] D. A task scheduled on a future date

**Answer:** B

> [!TIP]
>
> **Why:** A lead is an early-stage prospect that has expressed interest but is not yet a customer. Closed deals and existing accounts are further along.

### Question 2

Which information is typically found on an opportunity rather than on a lead?

- [x] **A. Expected revenue, sales stage, close date and probability of closing** ✅
- [ ] B. Only the person's name and company
- [ ] C. Only campaign history
- [ ] D. Only Chatter posts

**Answer:** A

> [!TIP]
>
> **Why:** Opportunities represent viable deals and hold detailed sale information such as expected revenue, stage, close date and probability.

### Question 3

What does Salesforce create when you convert a lead (assuming an opportunity is created)?

- [ ] A. Only a contact
- [x] **B. A business account, a contact and an opportunity** ✅
- [ ] C. Only an opportunity
- [ ] D. A campaign and a task

**Answer:** B

> [!TIP]
>
> **Why:** Conversion uses the lead information to create an account, a contact and an opportunity. Person accounts are an exception in specific cases.

### Question 4

Person accounts are enabled and a lead has no company name. What happens on conversion?

- [ ] A. Conversion is blocked
- [x] **B. The lead becomes a person account and an opportunity** ✅
- [ ] C. A business account and contact are created
- [ ] D. Only a contact is created

**Answer:** B

> [!TIP]
>
> **Why:** With person accounts enabled and no company name, the lead converts into a person account and an opportunity.

### Question 5

Which are valid ways to add leads to Salesforce? Select all that apply.

- [x] **A. Creating one manually with New on the Leads tab** ✅
- [x] **B. Importing a file** ✅
- [x] **C. A Web-to-Lead form on your website** ✅
- [ ] D. Converting an opportunity back into a lead

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Leads can be created manually, imported, or captured automatically through Web-to-Lead. Opportunities are not converted back into leads.

### Question 6

In Lead Intelligence View, what does the 'Idle' metric show?

- [ ] A. Leads with no completed activities ever
- [x] **B. Leads with past activity but no completed activities in the last 30 days** ✅
- [ ] C. Leads with activities due today
- [ ] D. Leads with activities due in the next 30 days

**Answer:** B

> [!TIP]
>
> **Why:** Idle means past activity exists but nothing has been completed in the last 30 days. 'No activity' means none ever completed, and 'Upcoming' means due in the next 30 days.

### Question 7

Which lead record tab lets you log calls and emails and create Tasks or Events?

- [ ] A. Details
- [ ] B. Chatter
- [x] **C. Activity** ✅
- [ ] D. Related

**Answer:** C

> [!TIP]
>
> **Why:** The Activity tab is for logging calls, emails and notes and for planning future Tasks or Events. Details holds field values, Chatter is for collaboration, and Related shows campaigns and files.

### Question 8

You convert a lead who works at a company already in Salesforce. What should you do in the Account section?

- [ ] A. Always create a duplicate account
- [x] **B. Select the existing account instead of creating a new one** ✅
- [ ] C. Delete the existing account first
- [ ] D. Skip the Account section

**Answer:** B

> [!TIP]
>
> **Why:** If the lead works for an existing account, you select that account on the Convert page. The same applies to an existing contact.

### Question 9

In the hands-on challenge, how do you stop an opportunity being created when converting Chantal Smith?

- [ ] A. Leave the Opportunity Name blank
- [x] **B. Select the 'Don't create an opportunity upon conversion' checkbox** ✅
- [ ] C. Change the Lead Status to Open - Not Contacted
- [ ] D. Delete the Get Cloudy South account

**Answer:** B

> [!TIP]
>
> **Why:** The challenge says to select the 'Don't create an opportunity upon conversion' checkbox, because the opportunity is created in the next unit.

### Question 10

Which Sales Engagement component is described as a tool that automates outbound calling and tracks call outcomes?

- [ ] A. Work Queue
- [x] **B. Sales Dialer** ✅
- [ ] C. Cadences
- [ ] D. Buyer Assistant

**Answer:** B

> [!TIP]
>
> **Why:** Sales Dialer automates outbound calling and tracks call outcomes. Work Queue prioritizes work items, cadences guide sales processes, and Buyer Assistant generates leads through bots.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | A |
| 3 | B |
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

- Page: [Create and Convert Leads as Potential Customers](https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/create-and-convert-leads-lightning)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Leads and Opportunities**](../README.md) · [↪️ Next **2️⃣ Work Your Opportunities**](../02-work-your-opportunities/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
