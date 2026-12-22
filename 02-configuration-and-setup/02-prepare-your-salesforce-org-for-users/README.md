# Prepare Your Salesforce Org for Users

> [!NOTE]
>
> Study guide for the Trailhead project [Prepare Your Salesforce Org for Users](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users) · 5 sections · 45 quiz questions · ~50 mins · +500 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **1️⃣ Agentforce 360 Platform Basics**](../01-agentforce-360-platform-basics/README.md) · [↪️ Next **3️⃣ User Management**](../03-user-management/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Set Up the Exchange Rate](01-set-up-the-exchange-rate/README.md) · 8 questions
   - This unit is the first part of a project in which you act as the administrator for AW Computing, an international company adopting Salesforce. You prepare the org before users log in by turning on multiple currencies, adding a Euro currency with a conversion rate, and testing it on an opportunity. You then change the exchange rate and compare the converted amount. The project's wider objectives also mention home pages, list views and Chatter groups, but the steps in this unit cover only enabling multiple currencies and updating the exchange rate. Use a brand-new Trailhead Playground, because an existing org can cause problems with the challenge. The unit takes about 10 minutes and ends with a +100 point challenge.
2. [2️⃣ Update the Exchange Rate with ACM](02-update-the-exchange-rate-with-acm/README.md) · 9 questions
   - This unit shows how to use Advanced Currency Management (ACM) in Salesforce to manage exchange rates that apply from specific start dates. You enable ACM in Setup, add a dated exchange rate for the Euro, and then edit the close date on the Euro Currency Test opportunity. This shows that the converted amount changes when the opportunity's close date falls under the new rate. The project takes about 10 minutes in your own hands-on org and ends with a challenge worth 100 points.
3. [3️⃣ Customize the Home Page](03-customize-the-home-page/README.md) · 9 questions
   - This unit is a hands-on project. You build a customized Lightning Experience Home page for support reps using Lightning App Builder, then activate it for the Service Console app and two profiles. The home page is the first thing users see after logging in, so showing information relevant to them helps them work faster. You create a Home Page called Support Home Page from the Standard Home Page template. You add a Recent Items component relabeled "Recent Cases", a Chatter Feed, Today's Tasks and Today's Events components, and a Rich Text component that links to the Salesforce Trust site. Then you save and activate the page. The unit ends by pointing to the next request: a custom account list view for sales reps.
4. [4️⃣ Create a Unique Account List View](04-create-a-unique-account-list-view/README.md) · 10 questions
   - This unit is a short hands-on project (about 10 minutes, with a +100 point challenge). Sales users need quick access to accounts in two industries: biotechnology and energy. You build a custom Accounts list view named `Energy and Biotech Accounts`. You make it visible to all users, set the owner filter to all accounts, add an `Industry` filter, and show the `Industry` column. The unit ends by pointing to the next project, Chatter groups, which lets sales reps collaborate.
5. [5️⃣ Create Chatter Groups](05-create-chatter-groups/README.md) · 9 questions
   - This unit is a short hands-on project (about 10 minutes) in which you create two Chatter groups for the fictional company AW Computing: a public All Sales group and a private All Support group. You post welcome messages to each group. You also post a training link about @mentions in the All Support group. Chatter groups let users communicate and share. They are either public or private, and that choice controls who can see content and who can join. The project finishes the customization work that began earlier in the badge: the support reps' home page, a list view for the Sales team, and the Chatter groups.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Set Up the Exchange Rate

- [ ] Use a brand-new Trailhead Playground.
- [ ] Set Locale and Currency Locale to English (United States) and English (United States) - USD, and fill in the Security Contact Information.
- [ ] Select Activate Multiple Currencies on Company Information and save.
- [ ] Add EUR with conversion rate 1.5 and 2 decimal places through Currency Setup.
- [ ] Create the opportunity Euro Currency Test: account United Oil & Gas, UK, currency Euro, stage Closed Won, amount 10000, close date the end of the month.
- [ ] Note the converted amount in parentheses in the Amount field.
- [ ] Use Manage Currencies, then Edit Rates, to set the Euro to 1.00, and compare the new converted amount.
- [ ] Remember that exchange rates change and that a fixed rate may not suit every situation.
- [ ] Complete the +100 point challenge in the playground.

### Update the Exchange Rate with ACM

- [ ] I can describe what ACM and dated exchange rates are.
- [ ] I can enable ACM from Manage Currencies, or from Company Information > Currency Setup.
- [ ] I know to select the confirmation checkbox before clicking Enable.
- [ ] I can add a dated Euro rate of 1.13 with a start date of the first day of next month.
- [ ] I know to disable and re-enable ACM if Manage Dated Exchange Rates doesn't appear.
- [ ] I can edit the Euro Currency Test opportunity's Close Date and explain why the converted amount changes.

### Customize the Home Page

- [ ] I can open Lightning App Builder from Setup and create a Home Page labeled Support Home Page using the Standard Home Page template.
- [ ] I can configure Recent Items with the Custom label Recent Cases, the Case object only, and 5 records.
- [ ] I can set the Chatter Feed type to To Me.
- [ ] I can add Today's Tasks and Today's Events components.
- [ ] I can add a Rich Text link to https://trust.salesforce.com.
- [ ] I can activate the page for the Service Console app and the Custom: Support Profile and System Administrator profiles.

### Create a Unique Account List View

- [ ] App Launcher > Sales > Accounts tab > List View Controls > New.
- [ ] List Name is `Energy and Biotech Accounts`, visible to all users.
- [ ] Filter by Owner is All accounts, then click Done.
- [ ] Add the filter `Industry` equals Energy and Biotechnology, then Save.
- [ ] Gear icon > Select Fields to Display > add `Industry` > Save.
- [ ] Click Hide Filters (the funnel icon) to close the filter panel.
- [ ] Next project: Chatter groups for sales collaboration.

### Create Chatter Groups

- [ ] Explain the difference between public and private Chatter groups.
- [ ] Open Chatter via App Launcher and find the Groups tab.
- [ ] Create All Sales as a Public group with the given description.
- [ ] Create All Support as a Private group with the given description.
- [ ] Skip the photo and members when creating the groups.
- [ ] Post a welcome message in each group and click Share.
- [ ] Post the @mention text, then the link on the next line with no extra line breaks.
- [ ] Describe what an @mention does.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Prepare Your Salesforce Org for Users](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **1️⃣ Agentforce 360 Platform Basics**](../01-agentforce-360-platform-basics/README.md) · [↪️ Next **3️⃣ User Management**](../03-user-management/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
