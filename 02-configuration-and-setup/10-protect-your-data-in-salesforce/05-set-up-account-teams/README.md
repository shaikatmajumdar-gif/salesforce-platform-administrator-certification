# Set Up Account Teams

> [!NOTE]
>
> Section 5 of 5 · Project [Protect Your Data in Salesforce](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce) · original page: [Set Up Account Teams](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/set-up-account-teams)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit walks you through setting up account teams in a Salesforce org for AW Computing. Selling is collaborative, so sales reps, sales engineers, customer support reps, and consulting reps all need access to the opportunities, cases, and contacts tied to the accounts they work on. You enable account teams, add two new team roles (Customer Support Rep and Sales Engineer), build a default account team in your own user settings, and then apply that default team to the Edge Communications account. The unit takes about 10 minutes and ends with a hands-on challenge worth 100 points. The wrap-up recaps the wider project: login hours and IP ranges, profiles and object access, the role hierarchy, and sharing rules.

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [⬅️ Previous **4️⃣ Create Sharing Rules**](../04-create-sharing-rules/README.md)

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

### 1. Why account teams

- Selling at AW Computing is collaborative. Customer support reps work on customer accounts alongside sales reps.
- Account teams give sales reps, engineers, customer support reps, and consulting reps access to the opportunities and cases related to the accounts they work on.

### 2. Enable account teams

- From Setup, enter `Account Teams` in the Quick Find box and select Account Teams.
- Click Enable Account Teams, select the Account Teams Enabled checkbox, and click Save.
- Select the Account Layout checkbox to add the Account Team related list to the account page layout.
- Select the Add to users' customized related lists checkbox and click Save.

### 3. Add new team roles

- On the Account Teams setup page, click Team Roles and then New.
- Enter the picklist values, each on a separate line: `Customer Support Rep` and `Sales Engineer`.
- Click Save.

### 4. Create a default account team

- Click your user icon/picture in the upper right, then click Settings.
- On the left sidebar, click Advanced User Details.
- In the Default Account Team related list, click Add.
- Add one member with Account Access, Opportunity Access, and Case Access all set to Read/Write and Team Role set to Customer Support Rep.
- Add a second member with the same Read/Write access levels and Team Role set to Sales Engineer.
- Click Save.

### 5. Add the default team to an account

- Click the App Launcher and select Sales, then open the Accounts tab.
- From the List Views picklist, select All Accounts and click Edge Communications.
- In the Account Team related list, click Add Default Team.
- Check the Account Team related list again to confirm the team was added.
- If the Account Team related list is missing, go to Setup > Edit Object > Page Layouts > Account (Marketing) layout > Related Lists. Drag the Account Team component onto the layout and save.

### 6. Project wrap-up

- Across the whole project you restricted login hours and IP ranges, created profiles and set up object access, built a role hierarchy, and created sharing rules so users can collaborate on records.
- You complete the project in your own hands-on org. The challenge is worth 100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Account Team | A group of users who work together on an account. Each member has a team role and access levels to the account and its related opportunities and cases. |
| Default Account Team | A team a user defines in Advanced User Details. It can be added to accounts in one step with the Add Default Team button. |
| Team Role | A picklist value describing a member's function on an account team, such as `Customer Support Rep` or `Sales Engineer`. |
| Advanced User Details | The page reached through your user Settings. It holds the Default Account Team related list. |
| Account Layout checkbox | A setting that adds the Account Team related list to the account page layout. |
| Add Default Team | A button in the Account Team related list that copies your default team onto the account. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can enable account teams and select the Account Layout and Add to users' customized related lists checkboxes.
- [ ] I can add the Customer Support Rep and Sales Engineer team roles.
- [ ] I can create a default account team in Advanced User Details with Read/Write access.
- [ ] I can add the default team to Edge Communications with Add Default Team.
- [ ] I know how to add the Account Team related list to the page layout if it is missing.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you go in Setup to turn on account teams?

- [x] **A. Quick Find > Account Teams > Enable Account Teams** ✅
- [ ] B. Quick Find > Sharing Settings
- [ ] C. Quick Find > Role Hierarchy
- [ ] D. Quick Find > Profiles

**Answer:** A

> [!TIP]
>
> **Why:** Enter Account Teams in Quick Find, select it, click Enable Account Teams, and select the Account Teams Enabled checkbox. The other pages cover other security features.

### Question 2

Which team roles do you add in this unit?

- [x] **A. Customer Support Rep and Sales Engineer** ✅
- [ ] B. Sales Manager and Executive
- [ ] C. Consulting Lead and Admin
- [ ] D. Account Owner and Partner

**Answer:** A

> [!TIP]
>
> **Why:** You add the picklist values Customer Support Rep and Sales Engineer, one per line, under Team Roles.

### Question 3

Which checkbox adds the Account Team related list to the account page layout?

- [x] **A. Account Layout** ✅
- [ ] B. Account Teams Enabled
- [ ] C. Add Default Team
- [ ] D. Team Roles

**Answer:** A

> [!TIP]
>
> **Why:** The Account Layout checkbox adds the related list to the page layout. Account Teams Enabled only turns the feature on.

### Question 4

Where do you create your default account team?

- [x] **A. User Settings > Advanced User Details > Default Account Team** ✅
- [ ] B. Setup > Profiles
- [ ] C. Setup > Sharing Rules
- [ ] D. The Edge Communications account record

**Answer:** A

> [!TIP]
>
> **Why:** The Default Account Team related list sits in Advanced User Details, reached from your user icon, then Settings.

### Question 5

What access levels are given to the default team members in this unit?

- [x] **A. Read/Write for Account, Opportunity, and Case** ✅
- [ ] B. Read Only for all three
- [ ] C. Private for all three
- [ ] D. Read/Write for Account only

**Answer:** A

> [!TIP]
>
> **Why:** Both team members get Read/Write on Account, Opportunity, and Case access.

### Question 6

Which account do you add the default team to?

- [x] **A. Edge Communications** ✅
- [ ] B. Burlington Textiles
- [ ] C. GenePoint
- [ ] D. United Oil & Gas

**Answer:** A

> [!TIP]
>
> **Why:** The steps have you open Edge Communications from the All Accounts list view and click Add Default Team.

### Question 7

The Account Team related list does not appear on the account. What should you do?

- [x] **A. Edit the Account (Marketing) page layout and drag the Account Team component onto it, then save** ✅
- [ ] B. Create a new sharing rule
- [ ] C. Reset the user's password
- [ ] D. Disable account teams and enable them again

**Answer:** A

> [!TIP]
>
> **Why:** Go to Setup > Edit Object > Page Layouts > Account (Marketing) layout > Related Lists, then add the Account Team component and save.

### Question 8

Which statements about the setup process are true? (Select all that apply.)

- [x] **A. Team roles are entered as picklist values, each on a separate line** ✅
- [x] **B. The default team is added to an account with the Add Default Team button** ✅
- [ ] C. Account teams work without enabling them first
- [ ] D. The default team is configured from the App Launcher

**Answer:** A, B

> [!TIP]
>
> **Why:** Roles go in one per line, and Add Default Team applies the default team to the account. Account teams must be enabled first. The default team is set up in Advanced User Details, not the App Launcher.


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
| 8 | A, B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Set Up Account Teams](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/set-up-account-teams)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [⬅️ Previous **4️⃣ Create Sharing Rules**](../04-create-sharing-rules/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
