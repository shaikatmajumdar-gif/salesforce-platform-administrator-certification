# Store Information About Your Customers

> [!NOTE]
>
> Section 1 of 2 · Module [Accounts and Contacts](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience) · original page: [Store Information About Your Customers](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/accounts-and-contacts-lightning)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce stores customer information using accounts and contacts. Accounts are the companies you do business with, and contacts are the people who work there. A person account is a special account type for an individual customer, and it has no separate contacts. You follow a Cloud Kicks sales rep example: you create a Get Cloudy account, add contacts Alan Johnson and Leung Chan, and log a call on the Activity Timeline. The unit ends with best practices for keeping account and contact data useful. The challenge is to add a contact, Maria Clifton, to the Get Cloudy account.

---
---

[↩️ Back to **Accounts and Contacts**](../README.md) · [↪️ Next **2️⃣ Understand Account and Contact Relationships**](../02-understand-account-and-contact-relationships/README.md)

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

### 1. Accounts and contacts basics

- Accounts are companies you do business with. Contacts are the people who work for them.
- Accounts and contacts are related to many other standard objects, so they are among the most important objects in Salesforce.
- A business account record shows company information plus related records, such as people who work there, deals in progress, service requests (cases), past meetings or calls, and uploaded documents.
- Most account information is also available in the Salesforce mobile app. Tap Accounts, search for the account, and tap it.

### 2. Person accounts

- A person account is a special account type for doing business with a single person, such as a solo contractor or an individual consumer.
- Person accounts are similar to business accounts. Because they record one individual, they do not have their own contacts.
- This unit assumes business accounts only, but most of what it covers also applies to person accounts.

### 3. Creating an account

- Open the Accounts tab. If you don't see it, choose Sales in the app picker. Then click New.
- The example account is Get Cloudy: Phone 775-555-5309, Account Number 117, Account Site Single Location, Type Customer - Direct, Industry Consulting, Billing City Reno, Billing State/Province NV.
- Click Save to create the record.

### 4. Creating contacts

- From the account record, scroll to the Contacts related list and click New. This associates the contact with that account.
- The example contacts are Alan Johnson (Sales Manager) and Leung Chan (Marketing Manager), both at Get Cloudy.
- Save & New saves the current record and opens a blank form for the next one. Save saves and finishes.
- Find contacts through the Contacts tab (Recent Contacts list) or in the Contacts related list on their account.
- Contact records have their own related lists, such as cases, meetings, and call logs.

### 5. Tracking interactions

- Keep a running record of interactions so you and your coworkers know when you last worked with a customer, what you discussed, and what is scheduled.
- To log a call, open the contact record, find the Activity Timeline, click Log a Call, enter the details, and click Save.

### 6. Best practices

- Know your company's naming conventions for accounts. They help you find accounts, show relationships between them (for example, franchise hierarchies), and check whether a company already exists.
- Always associate contacts with an account. Contacts without accounts are private contacts, visible only to you and system administrators, so they are easy to forget and useless to colleagues.
- Watch for inactive accounts and contacts, for example with a report on records with no activity in the last 30, 60, or 90 days. They may be ripe for a new product, or you may exclude them from list views, reports, and campaigns.
- Maintain active ownership. If an owner has moved roles or left the company, help find a new owner for the account and its contacts.
- Keep records updated. Enter new information about accounts, contacts, or leads whenever you find it.

### 7. Challenge

- Add a contact to the Get Cloudy account with First Name Maria, Last Name Clifton, and Title Regional Sales Manager.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Account | A company you are doing business with, stored as a record in Salesforce. |
| Contact | A person who works for an account, with details such as employer, email address, and phone number. |
| Person account | A special account type for an individual customer. It does not have its own contacts. |
| Private contact | A contact not associated with an account. Only the owner and system administrators can see it. |
| Activity Timeline | The section of a record where you log calls and see interactions and scheduled activities. |
| Related list | A list of records connected to the record you are viewing, such as the contacts on an account. |
| Save & New | A button that saves the current record and opens a blank form to create another. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what accounts and contacts are and how they relate.
- [ ] I can describe a person account and say why it has no contacts.
- [ ] I can create an account and add contacts from its Contacts related list.
- [ ] I can log a call from the Activity Timeline.
- [ ] I can name the five best practices, including why private contacts are a problem.
- [ ] I know the challenge: add Maria Clifton, Regional Sales Manager, to Get Cloudy.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the relationship between accounts and contacts?

- [ ] A. Accounts are people and contacts are companies
- [x] **B. Accounts are companies you do business with and contacts are the people who work for them** ✅
- [ ] C. They are the same thing
- [ ] D. Contacts are only used for internal employees

**Answer:** B

> [!TIP]
>
> **Why:** Accounts represent companies, and contacts are the people who work at those companies. The other options reverse or confuse this.

### Question 2

What is a person account?

- [ ] A. An account for a large enterprise
- [x] **B. A special account type for doing business with a single individual, with no separate contacts** ✅
- [ ] C. A contact with no account
- [ ] D. An account owned by a person rather than a queue

**Answer:** B

> [!TIP]
>
> **Why:** Person accounts record an individual, such as a solo contractor or consumer, so they don't have their own contacts.

### Question 3

Why should you always associate a contact with an account?

- [ ] A. Because Salesforce won't save contacts otherwise
- [x] **B. Because contacts without an account are private, visible only to you and admins** ✅
- [ ] C. Because it makes contacts load faster
- [ ] D. Because it deletes duplicates

**Answer:** B

> [!TIP]
>
> **Why:** Private contacts are hidden from other users, so they are easy to forget and useless to colleagues. Salesforce can save them, so the first option is wrong.

### Question 4

Where do you click to log a call with a contact?

- [ ] A. Contacts related list
- [x] **B. Activity Timeline on the contact record** ✅
- [ ] C. Accounts tab list view
- [ ] D. App Launcher

**Answer:** B

> [!TIP]
>
> **Why:** On the contact record, use Log a Call in the Activity Timeline, then Save.

### Question 5

If you don't see the Accounts tab, what should you do?

- [ ] A. Create a custom tab
- [x] **B. Select Sales from the app picker** ✅
- [ ] C. Use the Contacts tab instead
- [ ] D. Contact Salesforce Support

**Answer:** B

> [!TIP]
>
> **Why:** The Sales app includes the Accounts tab, and you can switch to it with the app picker.

### Question 6

Which are recommended best practices for managing accounts and contacts? (Select all that apply.)

- [x] **A. Follow company naming conventions for accounts** ✅
- [x] **B. Maintain active ownership of records** ✅
- [x] **C. Keep records updated with new information** ✅
- [ ] D. Leave inactive accounts in all list views and campaigns

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Naming conventions, active ownership, and up-to-date records are recommended. Inactive customers should be reviewed and possibly excluded from list views, reports, and campaigns.

### Question 7

How can you find inactive accounts and contacts?

- [x] **A. Create a report on records with no activities in the last 30, 60, or 90 days** ✅
- [ ] B. Delete all accounts older than a year
- [ ] C. Check only the mobile app
- [ ] D. Wait for Salesforce to flag them

**Answer:** A

> [!TIP]
>
> **Why:** The unit recommends a report on records without recent activity, so you can decide whether to market to them or exclude them.

### Question 8

What does Save & New do when creating a contact?

- [x] **A. Saves the record and opens a blank form for another record** ✅
- [ ] B. Discards the record and starts over
- [ ] C. Saves the record as a new account
- [ ] D. Clones the record

**Answer:** A

> [!TIP]
>
> **Why:** It lets you create contacts one after another, as with Alan and then Leung.

### Question 9

An account owner has left the company. What should you do?

- [ ] A. Nothing, the owner stays the same
- [x] **B. Help find a new owner for the account and its contacts** ✅
- [ ] C. Delete the account
- [ ] D. Convert it to a person account

**Answer:** B

> [!TIP]
>
> **Why:** Accounts are hard to manage if the owner isn't using Salesforce, so active ownership means reassigning them.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | A, B, C |
| 7 | A |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Store Information About Your Customers](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/accounts-and-contacts-lightning)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Accounts and Contacts**](../README.md) · [↪️ Next **2️⃣ Understand Account and Contact Relationships**](../02-understand-account-and-contact-relationships/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
