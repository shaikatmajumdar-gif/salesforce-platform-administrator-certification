# Set Up the Exchange Rate

> [!NOTE]
>
> Section 1 of 5 · Project [Prepare Your Salesforce Org for Users](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users) · original page: [Set Up the Exchange Rate](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/set-up-the-exchange-rate)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is the first part of a project in which you act as the administrator for AW Computing, an international company adopting Salesforce. You prepare the org before users log in by turning on multiple currencies, adding a Euro currency with a conversion rate, and testing it on an opportunity. You then change the exchange rate and compare the converted amount. The project's wider objectives also mention home pages, list views and Chatter groups, but the steps in this unit cover only enabling multiple currencies and updating the exchange rate. Use a brand-new Trailhead Playground, because an existing org can cause problems with the challenge. The unit takes about 10 minutes and ends with a +100 point challenge.

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [↪️ Next **2️⃣ Update the Exchange Rate with ACM**](../02-update-the-exchange-rate-with-acm/README.md)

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

### 1. Why and where this fits

- AW Computing is an international company, so the org needs more than one currency before users log in.
- An org is an identifier that represents a customer's version of Salesforce and its data within an instance.
- Preparing the org in advance for users' needs makes adoption smoother.
- Use a brand-new Trailhead Playground. An existing org or playground can cause problems when you complete the challenges.

### 2. Enable multiple currencies

- In Setup, enter `Company Information` in the Quick Find box, select Company Information, and click Edit.
- Make sure Locale is English (United States) and Currency Locale is English (United States) - USD. You can change the currency back to your default after the project.
- Security Contact Information is required: enter a name, phone number and email address. The values do not have to be accurate.
- In the Currency Settings section, select the Activate Multiple Currencies checkbox and click Save.
- From the Company Information page, click the Currency Setup button, then click New in the Active Currencies section.
- Add the currency with Currency Type EUR – Euro, Conversion Rate 1.5, and Decimal Places 2, then click Save. Depending on your location, the rate may need to be entered as 1,5.

### 3. Test the exchange rate on an opportunity

- Open the Sales app from the App Launcher and create a new opportunity.
- Use these values: Opportunity Name `Euro Currency Test`; Account Name United Oil & Gas, UK; Opportunity Currency Euro; Close Date the end of the current month; Stage Closed Won; Amount 10000 (four zeros).
- The UK does not use the Euro. The example is made up to show how flexible the tool is.
- Save, then refresh the opportunity to make sure the changes show.
- Note the converted amount, which appears in parentheses in the Amount field. You compare against it later.

### 4. Update the exchange rate

- In Setup, enter `Manage Currencies` in Quick Find and select it. If it does not appear, search for Company Information and click Currency Setup.
- Click Edit Rates, change the Euro rate to 1.00, and click Save.
- Go back to the Sales app, open the Opportunities tab, and select Euro Currency Test from Recent Opportunities.
- Compare the converted amount with the one you noted. With the rate at 1.5, 10000 EUR converted to a different amount than it does at 1.00, where the converted amount equals the entered amount.
- Exchange rates change, so one fixed rate may not suit every situation. The project goes on to cover updating the rate based on a calendar date, which is advanced currency management.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Org | An identifier that represents a customer's version of Salesforce and its data within an instance. |
| Activate Multiple Currencies | A checkbox in the Currency Settings section of Company Information. It lets the org use more than one currency. |
| Currency Setup | A button on the Company Information page. It opens the page where you add and manage active currencies. |
| Conversion Rate | The exchange rate between the corporate currency and an added currency, for example 1.5 for EUR in this project. |
| Manage Currencies | A Setup page where you view active currencies and use Edit Rates to change exchange rates. |
| Converted amount | The amount shown in parentheses in an opportunity's Amount field. It is the amount converted to the corporate currency using the exchange rate. |
| Trailhead Playground | A hands-on Salesforce org used to practice steps and complete challenges. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Use a brand-new Trailhead Playground.
- [ ] Set Locale and Currency Locale to English (United States) and English (United States) - USD, and fill in the Security Contact Information.
- [ ] Select Activate Multiple Currencies on Company Information and save.
- [ ] Add EUR with conversion rate 1.5 and 2 decimal places through Currency Setup.
- [ ] Create the opportunity Euro Currency Test: account United Oil & Gas, UK, currency Euro, stage Closed Won, amount 10000, close date the end of the month.
- [ ] Note the converted amount in parentheses in the Amount field.
- [ ] Use Manage Currencies, then Edit Rates, to set the Euro to 1.00, and compare the new converted amount.
- [ ] Remember that exchange rates change and that a fixed rate may not suit every situation.
- [ ] Complete the +100 point challenge in the playground.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Setup page contains the Activate Multiple Currencies checkbox?

- [x] **A. Company Information** ✅
- [ ] B. Manage Users
- [ ] C. Opportunity Settings
- [ ] D. Home Page Layouts

**Answer:** A

> [!TIP]
>
> **Why:** The checkbox is in the Currency Settings section of Company Information, after you click Edit. The other pages are not where multiple currencies are turned on.

### Question 2

Before you activate multiple currencies in this project, which Security Contact Information fields are required?

- [x] **A. Name, phone number and email address** ✅
- [ ] B. Only the email address
- [ ] C. Only the company name
- [ ] D. None, because the section is optional

**Answer:** A

> [!TIP]
>
> **Why:** The name, phone number and email address are required, but the values don't have to be accurate.

### Question 3

Which values do you use to add the Euro as an active currency?

- [x] **A. EUR – Euro, conversion rate 1.5, 2 decimal places** ✅
- [ ] B. USD – US Dollar, conversion rate 1.0, 0 decimal places
- [ ] C. EUR – Euro, conversion rate 1.00, 4 decimal places
- [ ] D. GBP – British Pound, conversion rate 1.5, 2 decimal places

**Answer:** A

> [!TIP]
>
> **Why:** The project adds EUR with a conversion rate of 1.5 and 2 decimal places. The rate is changed to 1.00 later.

### Question 4

After you click Currency Setup, which button do you click in the Active Currencies section to add a currency?

- [x] **A. New** ✅
- [ ] B. Edit Rates
- [ ] C. Deactivate
- [ ] D. Refresh

**Answer:** A

> [!TIP]
>
> **Why:** New adds a currency. Edit Rates is used later on the Manage Currencies page to change existing rates.

### Question 5

Where do you find the converted amount on the Euro Currency Test opportunity?

- [x] **A. In parentheses in the Amount field** ✅
- [ ] B. In the Close Date field
- [ ] C. In the account name
- [ ] D. In the Setup audit trail

**Answer:** A

> [!TIP]
>
> **Why:** The converted amount appears in parentheses next to the Amount. Note it before you change the exchange rate.

### Question 6

Which stage and amount do you use for the test opportunity?

- [x] **A. Closed Won and 10000** ✅
- [ ] B. Prospecting and 1000
- [ ] C. Closed Lost and 100
- [ ] D. Negotiation and 100000

**Answer:** A

> [!TIP]
>
> **Why:** The test opportunity uses Stage Closed Won and Amount 10000 (four zeros).

### Question 7

How do you change the Euro exchange rate after it has been added?

- [x] **A. Open Manage Currencies, click Edit Rates, set Euro to 1.00 and save** ✅
- [ ] B. Delete the account and recreate it
- [ ] C. Edit the opportunity Close Date
- [ ] D. Re-enter the Security Contact Information

**Answer:** A

> [!TIP]
>
> **Why:** On the Manage Currencies page, Edit Rates lets you change the rate. If the page isn't in Quick Find, go to Company Information and click Currency Setup.

### Question 8

Which statements about this exercise are true?

- [x] **A. The UK does not use the Euro, and the example is made up to show the tool's flexibility** ✅
- [ ] B. You should reuse an old org to save time
- [x] **C. Exchange rates may change, so a fixed rate might not fit every situation** ✅
- [x] **D. Locale and Currency Locale should be English (United States) and English (United States) - USD** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** The UK/Euro pairing is deliberately artificial. Rates change over time, so a single static rate may not suit every case. The locale settings are given in the steps. Using an existing org is wrong, because the project says to use a brand-new playground to avoid problems with the challenges.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | A, C, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Set Up the Exchange Rate](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/set-up-the-exchange-rate)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [↪️ Next **2️⃣ Update the Exchange Rate with ACM**](../02-update-the-exchange-rate-with-acm/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
