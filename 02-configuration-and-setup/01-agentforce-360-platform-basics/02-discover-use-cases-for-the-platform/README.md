# Discover Use Cases for the Platform

> [!NOTE]
>
> Section 2 of 5 · Module [Agentforce 360 Platform Basics](https://trailhead.salesforce.com/content/learn/modules/starting_force_com) · original page: [Discover Use Cases for the Platform](https://trailhead.salesforce.com/content/learn/modules/starting_force_com/starting_discovering)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how the Salesforce platform speeds up a business by replacing manual, scattered work with streamlined and automated processes. It uses the fictional Dreamhouse Realty to show a "high impact, low effort" first project (a custom property object, a screen flow and a Prompt Builder template). It then covers use cases in HR, IT, Finance, Product, Supply Chain and Ops, and lists the traits that make a process a good early candidate for the platform.

---
---

[↩️ Back to **Agentforce 360 Platform Basics**](../README.md) · [⬅️ Previous **1️⃣ Unlock Business Success with Salesforce Data Platform**](../01-unlock-business-success-with-salesforce-data-platform/README.md) · [↪️ Next **3️⃣ Understand the Salesforce Architecture**](../03-understand-the-salesforce-architecture/README.md)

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

### 1. Learning objectives

- Describe sample use cases for the platform.
- Explain why the platform is useful across multiple departments, not only Sales.

### 2. High impact, low effort

- When you start building on the platform, tackle projects with a big impact that are easy to implement.
- Dreamhouse problem: brokers like Michelle add properties in different ways. Some import data from outside sources and some create listing records by hand. This gives inconsistent formatting (such as price or square footage) and a lot of missing information.
- Solution: D'Angelo (the admin) already built a custom property object with fields for each property's details. He then uses Flow Builder to create a screen flow for new listings. The flow captures all the details, minimizes missing information and standardizes formatting.
- He then uses Prompt Builder, a low-code AI builder that is part of Salesforce's generative AI tools. It creates custom AI prompts grounded in Dreamhouse and customer data and sends them to large language models (LLMs). The prompts can generate things like personalized emails or customer service replies.
- D'Angelo's prompt template generates customized emails about new properties for potential buyers. The emails are based on the property preferences each buyer has discussed with their broker.
- Many Salesforce generative AI features are not enabled in regular Trailhead Playgrounds. Use the Quick Start: Prompt Builder module for hands-on practice.
- One custom object plus low-code and generative AI tools can change how an organization collaborates.

### 3. What to look for in a good early project

- Heavy email collaboration.
- Reliance on spreadsheets.
- Shared local documents.
- Time-intensive, repetitive manual steps.
- Impact on only a few departments. This keeps the number of stakeholders small while you are still learning.

### 4. HR use case

- Julian in HR has hundreds of applications for dozens of openings. He also has to arrange training and hardware requests for new hires.
- D'Angelo can build a custom app that streamlines and automates hiring and onboarding. It can list job openings, store applicants for each opening, send automated reminders to hiring managers, store orientation and training plans, manage equipment orders and track employee time off.
- Apps built on the platform are available in the Salesforce mobile app, so HR reps can work from the office or a recruiting fair.
- Flow Builder and generative AI work in any platform app. Prompt Builder can summarize candidate information, generate activities for prospective hires and create AI-generated outreach emails.

### 5. IT use case

- Regina in IT is swamped with tickets. D'Angelo can build the IT ticketing system in the same place as the CRM.
- Benefits: all users and their information are already there, you can track cases per user, and it promotes collaboration between IT and employees.
- Ways to streamline IT: reports and dashboards to aggregate and analyze requests, confirmation emails when requests are received, completed or updated, flows to queue requests and route them to the right team, screen flows to capture employee requests and build a knowledge base of common issues, and tracking of employee hardware assets.
- The result is happier users, and IT has more time to build infrastructure instead of maintaining a separate system.

### 6. Use cases for other departments

- Finance: budget management, contract management, pricing.
- Product: warranty management, preproduction testing, product ideas and innovation.
- Supply Chain: procurement, vendor management, logistics.
- Ops: asset and facilities management, merger and acquisition enablement, business agility.
- For more inspiration, see the Salesforce Platform Customer Showcase in Resources.

### 7. Resources

- Salesforce Customer Stories: Salesforce Platform Customer Showcase.
- Trailhead: Flow Builder Basics, Screen Flows and Prompt Builder Basics.
- Salesforce Help: Einstein Generative AI Glossary of Terms.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Flow Builder | The tool used to build flows that automate processes. In this unit it builds a screen flow for creating new property listings. |
| Screen flow | A flow with screens that guide users through entering data, such as a new property listing, in a consistent format. |
| Prompt Builder | A low-code AI builder, part of Salesforce's generative AI tools. It creates prompt templates grounded in Salesforce and customer data and sends them to LLMs. |
| Large language model (LLM) | The AI model that receives the prompts from Prompt Builder and generates text such as emails or replies. |
| Custom object | An object created for your own data needs, such as the Dreamhouse property object, with fields for each detail. |
| High impact, low effort | The approach of choosing early projects that make a big difference but are easy to implement. |
| Dreamhouse Realty | The fictional real estate company used in Trailhead examples. Its admin is D'Angelo and its broker is Michelle. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what "high impact, low effort" means and give the Dreamhouse property example.
- [ ] I can name the five traits of a good early project.
- [ ] I can say what Flow Builder screen flows and Prompt Builder each do.
- [ ] I can list what an HR app can do.
- [ ] I can list ways to streamline IT on the platform.
- [ ] I can match use cases to Finance, Product, Supply Chain and Ops.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When identifying processes to bring into Salesforce, what are some things to look for?

- [ ] A. Manual processes with numerous steps
- [ ] B. Documents shared on local directories
- [ ] C. Teams relying on spreadsheets to run the business
- [x] **D. A, B, and C** ✅
- [ ] E. A and C

**Answer:** D

> [!TIP]
>
> **Why:** Good candidates include time-intensive manual steps, shared local documents and reliance on spreadsheets. All three listed items are traits, so "A, B, and C" is correct and "A and C" leaves one out.

### Question 2

What are three use cases for Finance on the Salesforce platform?

- [ ] A. Help desk, Pricing, Facilities management
- [ ] B. Vendor management, Transportation, Contract management
- [x] **C. Budget management, Pricing, Contract management** ✅
- [ ] D. Identity management, Billing management, Budget management.

**Answer:** C

> [!TIP]
>
> **Why:** Finance use cases are budget management, contract management and pricing. Help desk is IT, facilities management is Ops, and vendor management and logistics are Supply Chain.

### Question 3

Which tool did D'Angelo use to create a workflow that standardizes how brokers enter new property listings?

- [ ] A. Prompt Builder
- [x] **B. Flow Builder** ✅
- [ ] C. Report Builder
- [ ] D. Einstein Glossary

**Answer:** B

> [!TIP]
>
> **Why:** He used Flow Builder to create a screen flow for new listings. Prompt Builder generates AI content such as emails, not the data-entry workflow.

### Question 4

What does Prompt Builder do?

- [x] **A. Creates custom AI prompts grounded in company and customer data that communicate with LLMs** ✅
- [ ] B. Imports property data from spreadsheets
- [ ] C. Builds mobile apps without any configuration
- [ ] D. Creates dashboards of IT tickets

**Answer:** A

> [!TIP]
>
> **Why:** Prompt Builder is a low-code AI builder that creates prompt templates grounded in Dreamhouse and customer data and sends them to LLMs to generate content such as personalized emails.

### Question 5

Which are traits of a good early project on the platform? Select all that apply.

- [x] **A. Heavy email collaboration** ✅
- [x] **B. Reliance on spreadsheets** ✅
- [ ] C. Impact on many departments with many stakeholders
- [x] **D. Time-intensive, repetitive manual steps** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Email collaboration, spreadsheets and repetitive manual steps are all good signs. Early projects should affect only a few departments, which keeps stakeholders to a minimum while you learn.

### Question 6

Which is a benefit of building an IT ticketing system in the same place as your CRM?

- [x] **A. Users and their information are already there** ✅
- [ ] B. It removes the need for any reports
- [ ] C. It works only on desktop
- [ ] D. It stops employees from submitting requests

**Answer:** A

> [!TIP]
>
> **Why:** All users and their information are already in Salesforce, so you can track cases per user and encourage collaboration between IT and employees.

### Question 7

Which of these can a custom HR app on the platform do? Select all that apply.

- [x] **A. Store applicants for each job opening** ✅
- [x] **B. Send automated reminders to hiring managers** ✅
- [x] **C. Track employee time off** ✅
- [ ] D. Replace the need for a mobile app on every device

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The HR app can list openings, store applicants, send reminders, store training plans, manage equipment orders and track time off. Apps are available in the Salesforce mobile app, but the unit does not say they replace it.

### Question 8

Which department's use cases are procurement, vendor management and logistics?

- [ ] A. Finance
- [ ] B. Product
- [x] **C. Supply Chain** ✅
- [ ] D. Ops

**Answer:** C

> [!TIP]
>
> **Why:** Procurement, vendor management and logistics are Supply Chain use cases. Ops covers asset and facilities management, M&A enablement and business agility.

### Question 9

Why did Dreamhouse brokers have trouble describing properties accurately to clients?

- [x] **A. Properties were entered inconsistently, with varying formats and missing information** ✅
- [ ] B. The platform could not store property data
- [ ] C. Brokers had no mobile access
- [ ] D. Too many AI prompts were created

**Answer:** A

> [!TIP]
>
> **Why:** Brokers imported data or created records by hand, which led to inconsistent formatting of details like price and square footage, and to missing information.

### Question 10

Which is NOT listed as a way to streamline IT with the platform?

- [ ] A. Flows to queue and route incoming requests
- [ ] B. Screen flows to build a knowledge base of common issues
- [ ] C. Tracking employee hardware assets
- [x] **D. Managing job openings and applicants** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Managing job openings and applicants is an HR use case. The other three are listed IT uses.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | B |
| 4 | A |
| 5 | A, B, D |
| 6 | A |
| 7 | A, B, C |
| 8 | C |
| 9 | A |
| 10 | D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Discover Use Cases for the Platform](https://trailhead.salesforce.com/content/learn/modules/starting_force_com/starting_discovering)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce 360 Platform Basics**](../README.md) · [⬅️ Previous **1️⃣ Unlock Business Success with Salesforce Data Platform**](../01-unlock-business-success-with-salesforce-data-platform/README.md) · [↪️ Next **3️⃣ Understand the Salesforce Architecture**](../03-understand-the-salesforce-architecture/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
