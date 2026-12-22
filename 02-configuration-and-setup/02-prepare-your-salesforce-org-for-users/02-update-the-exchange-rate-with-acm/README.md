# Update the Exchange Rate with ACM

> [!NOTE]
>
> Section 2 of 5 · Project [Prepare Your Salesforce Org for Users](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users) · original page: [Update the Exchange Rate with ACM](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/update-the-exchange-rate)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to use Advanced Currency Management (ACM) in Salesforce to manage exchange rates that apply from specific start dates. You enable ACM in Setup, add a dated exchange rate for the Euro, and then edit the close date on the Euro Currency Test opportunity. This shows that the converted amount changes when the opportunity's close date falls under the new rate. The project takes about 10 minutes in your own hands-on org and ends with a challenge worth 100 points.

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [⬅️ Previous **1️⃣ Set Up the Exchange Rate**](../01-set-up-the-exchange-rate/README.md) · [↪️ Next **3️⃣ Customize the Home Page**](../03-customize-the-home-page/README.md)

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

### 1. What ACM does

- Advanced Currency Management (ACM) lets you manage exchange rates with specific dates, which are called dated exchange rates.
- It is another way to work with exchange rates, besides the single static rate for each currency.
- Once ACM is on, an opportunity's converted amount depends on the rate in effect for its close date.

### 2. Enable ACM

- Click the gear icon and select Setup.
- Enter `Manage Currencies` in Quick Find and select Manage Currencies. If it doesn't appear, enter `Company Information` and click Currency Setup.
- Under Advanced Currency Management, click Enable if it isn't already enabled.
- On the confirmation, select the box `Yes, I want to enable Advanced Currency Management`, then click Enable.
- Depending on your browser, you may need to click Open, and a new tab opens in Classic.

### 3. Add a dated Euro exchange rate

- Click Manage Dated Exchange Rates, then click Continue on the splash screen.
- If the Manage Dated Exchange Rates interface doesn't appear, try disabling ACM and enabling it again.
- Click New Exchange Rates and complete the fields. Set Start Date to the first day of next month and Euro to `1.13`.
- Click Save. If you are in a Classic tab, close it.

### 4. Edit the Euro Currency Test opportunity

- Click the App Launcher and select Sales, then open the Opportunities tab.
- From Recently Viewed, click Euro Currency Test and open the Details tab. Compare the converted amount to the one you noted earlier.
- Click Edit, change the Close Date to the first date of next month, and click Save.
- The converted amount changes because the new dated exchange rate is now used.
- The next project in the series customizes a home page for the Support team's profile.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Advanced Currency Management (ACM) | A Salesforce feature that lets you define exchange rates that apply from specific dates. |
| Dated exchange rate | An exchange rate with a start date. It applies to records, such as opportunities, whose relevant date falls in its period. |
| Manage Currencies | The Setup page where you enable ACM and reach Manage Dated Exchange Rates. If it's missing, use Company Information > Currency Setup. |
| Converted amount | The opportunity amount shown in the corporate currency, calculated with the applicable exchange rate. |
| Start Date | The first date on which a dated exchange rate takes effect. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe what ACM and dated exchange rates are.
- [ ] I can enable ACM from Manage Currencies, or from Company Information > Currency Setup.
- [ ] I know to select the confirmation checkbox before clicking Enable.
- [ ] I can add a dated Euro rate of 1.13 with a start date of the first day of next month.
- [ ] I know to disable and re-enable ACM if Manage Dated Exchange Rates doesn't appear.
- [ ] I can edit the Euro Currency Test opportunity's Close Date and explain why the converted amount changes.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does Advanced Currency Management allow you to do?

- [x] **A. Manage exchange rates with specific dates** ✅
- [ ] B. Delete all currencies
- [ ] C. Convert leads automatically
- [ ] D. Create new profiles

**Answer:** A

> [!TIP]
>
> **Why:** ACM supports dated exchange rates, so the rate used depends on the date. The other options are unrelated to ACM.

### Question 2

Where do you enable ACM?

- [x] **A. Setup > Manage Currencies** ✅
- [ ] B. Setup > Profiles
- [ ] C. App Launcher > Sales
- [ ] D. Opportunity record Details tab

**Answer:** A

> [!TIP]
>
> **Why:** You enable ACM in Setup under Manage Currencies, or Company Information > Currency Setup if that isn't found.

### Question 3

If Manage Currencies doesn't appear in Quick Find, what should you search for?

- [x] **A. Company Information, then click Currency Setup** ✅
- [ ] B. Profiles
- [ ] C. Home
- [ ] D. Dated Rates

**Answer:** A

> [!TIP]
>
> **Why:** The project says to enter Company Information and click Currency Setup.

### Question 4

What must you do on the confirmation screen when enabling ACM?

- [x] **A. Select the 'Yes, I want to enable Advanced Currency Management' box and click Enable** ✅
- [ ] B. Enter a Euro rate
- [ ] C. Click Disable
- [ ] D. Nothing

**Answer:** A

> [!TIP]
>
> **Why:** The confirmation requires checking the box before clicking Enable.

### Question 5

Which Euro rate and start date does the project use for the new dated exchange rate?

- [x] **A. 1.13, first day of next month** ✅
- [ ] B. 1.13, today
- [ ] C. 0.88, first day of next month
- [ ] D. 1.00, last day of month

**Answer:** A

> [!TIP]
>
> **Why:** The project sets Start Date to the first day of next month and Euro to 1.13.

### Question 6

What should you try if the Manage Dated Exchange Rates interface isn't appearing?

- [x] **A. Disable ACM and re-enable it** ✅
- [ ] B. Delete the opportunity
- [ ] C. Change your profile
- [ ] D. Create a new org

**Answer:** A

> [!TIP]
>
> **Why:** The note says disabling and re-enabling ACM may fix it.

### Question 7

Which change to the Euro Currency Test opportunity shows the new rate in use?

- [x] **A. Change Close Date to the first date of next month** ✅
- [ ] B. Change the Stage name
- [ ] C. Rename the opportunity
- [ ] D. Delete the Amount

**Answer:** A

> [!TIP]
>
> **Why:** The close date now falls on or after the new rate's start date, so the new rate is used for the converted amount.

### Question 8

After saving the opportunity with the new close date, what do you observe?

- [x] **A. The converted amount changes** ✅
- [ ] B. Nothing changes
- [ ] C. The record is deleted
- [ ] D. The currency becomes USD

**Answer:** A

> [!TIP]
>
> **Why:** The converted amount changes because the new exchange rate is applied.

### Question 9

Which are steps in this project? (Select all that apply)

- [x] **A. Click New Exchange Rates** ✅
- [x] **B. Open Euro Currency Test from Recently Viewed** ✅
- [ ] C. Create a Support home page
- [x] **D. Edit the Close Date** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The home page for Support is what comes next, in a later project, not in this one.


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
| 8 | A |
| 9 | A, B, D |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Update the Exchange Rate with ACM](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/update-the-exchange-rate)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [⬅️ Previous **1️⃣ Set Up the Exchange Rate**](../01-set-up-the-exchange-rate/README.md) · [↪️ Next **3️⃣ Customize the Home Page**](../03-customize-the-home-page/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
