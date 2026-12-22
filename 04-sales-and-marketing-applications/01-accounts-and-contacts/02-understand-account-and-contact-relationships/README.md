# Understand Account and Contact Relationships

> [!NOTE]
>
> Section 2 of 2 · Module [Accounts and Contacts](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience) · original page: [Understand Account and Contact Relationships](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/understand-account-and-contact-relationships-lightning)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the three kinds of relationships you can track around an account in Salesforce: contacts to accounts (including one contact related to several accounts), accounts to other accounts (account hierarchies via Parent Account), and accounts to your coworkers (account teams). Using the Get Cloudy Consulting example from Cloud Kicks, it shows how understanding these relationships helps you prepare for meetings and close deals more efficiently. It also covers best practices for modelling businesses with multiple locations and how to save time with a personal Default Account Team.

---
---

[↩️ Back to **Accounts and Contacts**](../README.md) · [⬅️ Previous **1️⃣ Store Information About Your Customers**](../01-store-information-about-your-customers/README.md)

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

### 1. Learning objectives and the three key relationships

- After this unit you can: understand the types of relationships accounts and contacts can have, relate a single contact to multiple accounts, create a hierarchy among related accounts, and set up an account team.
- Relationship 1: companies (accounts) and the people who work at them (contacts). Contacts to Multiple Accounts lets you track people who work with several companies, including indirect relationships.
- Relationship 2: customers (accounts) and other customers (other accounts). Account hierarchies, built with Parent Account, show how companies are related.
- Relationship 3: customers (accounts) and coworkers who deal with them (other Salesforce users). Account teams show which reps and colleagues work on a deal and help you coordinate.

### 2. Contacts to Multiple Accounts

- Use it when a contact works with more than one company, for example a business owner who owns several companies or a consultant working for several organizations.
- Relating one contact to multiple accounts lets you track relationships between people and businesses without creating duplicate records.
- Every contact must be directly associated with an account. That is the account shown in Account Name, usually the company the contact is most closely associated with.
- Any other accounts associated with the contact represent indirect relationships.
- The Related Contacts list view shows current and past relationships and lets you capture unique, custom details about each relationship.
- An administrator must enable Contacts to Multiple Accounts before your company can use it.

### 3. Using relationship details to help close deals

- On an account record you can review the contacts list with titles and roles. With Contacts to Multiple Accounts, contacts whose direct account is different still appear, such as James Gordan, who consulted for Get Cloudy but is not directly tied to it and may be worth contacting.
- You can modify the values in the Roles field and create custom fields, such as a checkbox that marks the main contact for the account, to represent your relationships accurately.

### 4. Account hierarchies

- If you record the Parent Account on each account that has one, Salesforce can generate a family tree for the account. For example, Get Cloudy West lists the main Get Cloudy office as its Parent Account.
- To view a hierarchy, click the Accounts tab, select an account, and click the hierarchy icon next to the account name.
- The hierarchy saves you from digging through each record to see how companies are related, and can show whether a parent company is one you already do business with.
- To set up a hierarchy, add a Parent Account to the account record.

### 5. Best practices for multi-location businesses

- Option 1, Global Enterprise Account: one global account with all contacts, opportunities, cases and so on linked to it. It makes records easy to find and report on at enterprise level, but the large mass of information is hard to manage and it is hard to see what each location needs.
- Option 2, Location-Specific Accounts: an account for each location with its own contacts, opportunities and cases. You maintain more accounts and need more complex reports for the big picture, but you can use account ownership, hierarchies, specific sharing settings and more granular reporting, and track interactions per account.
- Salesforce recommends establishing accounts for each separate location rather than squeezing all locations into one global account.

### 6. Account teams and Default Account Teams

- An account team is the group of employees working an account, such as a sales rep, sales manager, support agent, support manager and marketing personnel.
- Each team member can be assigned a role and a level of access to the account and its opportunities and cases. For example, a support agent can see and edit cases tied to the account.
- Account Teams is not set up automatically. An administrator must turn it on and set up the roles members can be assigned.
- You set up the team for accounts you own.
- A personal Default Account Team (set in your personal settings) saves re-entering the same members. Put in it the coworkers you usually work with on your accounts.
- Add the whole default team to an account with Add Default Team from the Account Team related list action menu. You can also set Salesforce to add your default team automatically.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Contacts to Multiple Accounts | A feature, enabled by an administrator, that lets one contact be related to several accounts without duplicate records. |
| Direct relationship | The account shown in a contact's Account Name field, usually the company the contact is most closely associated with. Every contact needs one. |
| Indirect relationship | Any additional account associated with a contact through Contacts to Multiple Accounts. |
| Related Contacts list | A list showing current and past contact-account relationships and custom details about them. |
| Parent Account | A field on an account record that links it to its parent company and is used to build the account hierarchy. |
| Account hierarchy | A family tree of related accounts generated from Parent Account values, viewed through the hierarchy icon next to the account name. |
| Account team | The Salesforce users who work with an account, each with a role and level of access to the account, its opportunities and cases. |
| Default Account Team | A personal team of the coworkers you usually work with, set in personal settings, that can be added to accounts quickly or automatically. |
| Global enterprise account | A single account for a whole multi-location business with everything linked to it. |
| Location-specific accounts | Separate accounts for each location of a business; the recommended approach. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three relationship types: contact-account, account-account, and account-coworker.
- [ ] I can explain direct versus indirect relationships in Contacts to Multiple Accounts.
- [ ] I know an administrator must enable Contacts to Multiple Accounts and Account Teams.
- [ ] I can build and view an account hierarchy using Parent Account and the hierarchy icon.
- [ ] I can compare global enterprise and location-specific accounts and state the recommendation.
- [ ] I can describe account team roles and access, and set up and use a Default Account Team.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What two types of account-contact relationships can you see in Contacts to Multiple Accounts?

- [ ] A. Positive and negative
- [ ] B. Parent and sibling
- [ ] C. Happy and unhappy
- [x] **D. Direct and indirect** ✅
- [ ] E. Complete and incomplete

**Answer:** D

> [!TIP]
>
> **Why:** A contact has one direct relationship (the account in Account Name) and can have other indirect relationships with additional accounts. The other options are not relationship types in Salesforce.

### Question 2

How do you set up the account hierarchy?

- [ ] A. Ask an administrator to set it up for you.
- [x] **B. Add a Parent Account to the account's record.** ✅
- [ ] C. Record the parent account's name in a Note on the account.
- [ ] D. Write it on a sticky note and put it on your desk.

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce generates the hierarchy from the Parent Account field on each account record. Notes and sticky notes are not used to build it, and no administrator is needed.

### Question 3

Who should be on your personal Default Account Team?

- [ ] A. Coworkers from your department who want to know how you achieve all your success
- [ ] B. All the contacts for all your accounts
- [x] **C. Coworkers you usually work with on your accounts** ✅
- [ ] D. Customers who responded positively to the last marketing campaign

**Answer:** C

> [!TIP]
>
> **Why:** Account teams are made of coworkers (Salesforce users). A default team saves you re-entering the people you usually work with. Contacts and customers are not team members.

### Question 4

Which account must every contact be associated with?

- [ ] A. Any account the contact has worked with
- [x] **B. A direct account shown in Account Name** ✅
- [ ] C. The parent account only
- [ ] D. No account is required

**Answer:** B

> [!TIP]
>
> **Why:** Every contact needs a direct association with an account, which appears in Account Name. Other accounts are indirect relationships.

### Question 5

Who must enable Contacts to Multiple Accounts and Account Teams for your company?

- [ ] A. Each sales rep individually
- [x] **B. An administrator** ✅
- [ ] C. The contact
- [ ] D. Salesforce enables both automatically

**Answer:** B

> [!TIP]
>
> **Why:** Neither feature is on automatically. An administrator must enable Contacts to Multiple Accounts, and turn on Account Teams and set up its roles.

### Question 6

Which approach does Salesforce recommend for a business with multiple locations?

- [ ] A. One global enterprise account for all locations
- [x] **B. A separate account for each location** ✅
- [ ] C. Only contacts, with no accounts
- [ ] D. Duplicate contacts for each location

**Answer:** B

> [!TIP]
>
> **Why:** Location-specific accounts allow ownership, hierarchies, specific sharing settings and granular reporting, while hierarchies still give the big picture.

### Question 7

Which are benefits of location-specific accounts over a single global account? (Select all that apply.)

- [x] **A. Account ownership and specific sharing settings** ✅
- [x] **B. More granular reporting** ✅
- [ ] C. Fewer accounts to maintain
- [x] **D. Easier tracking of opportunities and cases per location** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Location-specific accounts give ownership, sharing, granular reporting and per-location tracking. The drawback is that you maintain more accounts, so option 3 is wrong.

### Question 8

How do you view an account's hierarchy?

- [x] **A. Click the hierarchy icon next to the account name** ✅
- [ ] B. Open the Related Contacts list
- [ ] C. Open the Account Team related list
- [ ] D. Run the Roles field report

**Answer:** A

> [!TIP]
>
> **Why:** On the account record, click the hierarchy icon next to the account name. The other places show contacts or team members, not the account family tree.

### Question 9

What can members of an account team be given? (Select all that apply.)

- [x] **A. Different roles** ✅
- [x] **B. Different levels of access to the account, opportunities and cases** ✅
- [ ] C. Ownership of the contacts' personal settings
- [x] **D. Access to edit cases, such as for a support agent** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Each team member can have a role and a level of access to the account and its opportunities and cases; for example, a support agent can see and edit cases. Personal settings are not part of team access.

### Question 10

How can you add your default team to an account?

- [x] **A. Select Add Default Team from the Account Team related list action menu** ✅
- [ ] B. Create a new contact for each member
- [ ] C. Email an administrator
- [ ] D. It can never be automated

**Answer:** A

> [!TIP]
>
> **Why:** Use Add Default Team in the Account Team related list. You can also set Salesforce to add your default team automatically.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A, B, D |
| 8 | A |
| 9 | A, B, D |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand Account and Contact Relationships](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/understand-account-and-contact-relationships-lightning)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Accounts and Contacts**](../README.md) · [⬅️ Previous **1️⃣ Store Information About Your Customers**](../01-store-information-about-your-customers/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
