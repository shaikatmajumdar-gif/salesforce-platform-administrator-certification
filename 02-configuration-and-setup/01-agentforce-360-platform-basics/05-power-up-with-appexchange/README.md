# Power Up with AppExchange

> [!NOTE]
>
> Section 5 of 5 · Module [Agentforce 360 Platform Basics](https://trailhead.salesforce.com/content/learn/modules/starting_force_com) · original page: [Power Up with AppExchange](https://trailhead.salesforce.com/content/learn/modules/starting_force_com/starting_developer_console)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces AppExchange, Salesforce's marketplace for apps and solutions built by partners and Salesforce Labs. It explains why you need an AppExchange strategy before installing anything, walks through the key questions to answer before installing an app, and shows how to find an installed app afterward through Installed Packages in Setup. The running example is D'Angelo's Dreamhouse company, which wants to add payroll, travel approval, and integrations such as Evernote and MailChimp without building everything itself.

---
---

[↩️ Back to **Agentforce 360 Platform Basics**](../README.md) · [⬅️ Previous **4️⃣ Navigate Setup**](../04-navigate-setup/README.md)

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

### 1. What Is AppExchange?

- AppExchange is Salesforce's app store. Partners in the Salesforce enterprise ecosystem use the flexibility of the platform to build apps and other solutions that anyone can use.
- Some offerings are free and some cost money.
- Unlike a phone app store, a Salesforce org is a complicated environment. You shouldn't install an app just because it has a cool logo or a convincing catchphrase.

### 2. Developing an AppExchange strategy

- A strategy helps you get the highest-value apps without duplicating functionality or investing in something you don't need.
- Step 1: Identify the departments that use or plan to use Salesforce. They are your primary stakeholders.
- Step 2: Research what's on AppExchange that meets stakeholder requirements. Discuss business cases with department heads. Useful questions: What business problem are you trying to solve? What are your main pain points? How many users need the app? What's your budget? What's your timeline?
- Step 3: When you find a promising app, download it into a test environment, such as a free Developer Edition org or a sandbox. Check that it doesn't interfere with other installed apps or your customizations. A sandbox is a copy of your org in a separate environment, used for development and testing.
- Step 4: If you're choosing between several apps, evaluate your test results. Look for feature gaps or unwanted functionality. If needed, invite stakeholders to demo the apps and give feedback.
- Step 5: Install and deploy the app in production. Keep users informed about what's changing, and provide training and documentation as needed.

### 3. Questions to answer before installing an app

- Are there notes or requirements on the app listing? Example: an SMS app for Marketing Cloud Engagement automations says you MUST own Digital Engagement and have Messaging enabled before installing. Meet all requirements first.
- Where should I install it, production or sandbox? Best practice is to install in a nonproduction environment first, such as a sandbox for your production org or a Developer Edition org. This helps you avoid conflicts in production, such as object name conflicts.
- Should I give app permissions to admins only, all users, or specific profiles? It depends on who the app is for. To limit access to certain users, plan to modify those user profiles before you install.
- To start an install, you click Get It Now on the listing. This opens the installation wizard, which guides you through the steps.

### 4. Finding an installed app

- Apps are installed as packages.
- From Setup, enter Installed Packages in the Quick Find box and select it.
- Click the name of your package. It matches the name on the AppExchange download page.
- Click View Components to open the Package Details page. It lists all components in the package, including custom fields, custom objects, and Apex classes. Use it to check for conflicts with your own customizations.

### 5. Salesforce Labs

- Salesforce Labs apps on AppExchange are free and open source.
- You can customize them and look under the hood to see how they work, which makes them a good way to learn about the platform.
- Suggested next steps: the Trailhead module Platform Development Basics, the Salesforce AppExchange site, and the Salesforce Admins Blog post Creating an AppExchange Strategy.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| AppExchange | Salesforce's marketplace where partners and Salesforce Labs offer apps and solutions, some free and some paid, for installation in your org. |
| Sandbox | A copy of your Salesforce organization in a separate environment, used for development and testing. |
| Developer Edition org | A free Salesforce org used to build and test, and a good place to trial an app before production. |
| Package | The container used to install an AppExchange app. It holds components such as custom objects, custom fields, and Apex classes. |
| Installed Packages | The Setup page, found through Quick Find, that lists the packages installed in your org. |
| View Components | The option on an installed package that opens the Package Details page, which lists the package's components. |
| Get It Now | The button on an AppExchange listing that starts the installation wizard. |
| Salesforce Labs | A Salesforce group that publishes free, open-source apps on AppExchange. |
| Stakeholders | The departments that use or plan to use Salesforce and whose requirements drive your AppExchange choices. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain what AppExchange is and who builds the apps on it.
- [ ] I can list the five steps of an AppExchange strategy.
- [ ] I can name the questions to ask department heads: problem, pain points, number of users, budget, timeline.
- [ ] I can name the three questions to answer before installing: listing requirements, where to install, and who gets permissions.
- [ ] I know why to install in a sandbox or Developer Edition org first.
- [ ] I can find an installed app through Setup > Installed Packages > package name > View Components.
- [ ] I know Salesforce Labs apps are free and open source.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

When you're getting started with AppExchange, what is a best practice?

- [ ] A. Install apps of interest right away.
- [ ] B. Request the top 3 apps from each department.
- [x] **C. Develop a plan, including budget, timing, and key department use cases.** ✅
- [ ] D. Install apps directly into production.

**Answer:** C

> [!TIP]
>
> **Why:** A strategy that covers budget, timeline and department use cases helps you pick high-value apps and avoid duplicated functionality. Installing right away, collecting arbitrary top-3 lists, or installing straight into production skips planning and testing.

### Question 2

When you want to find an app after you install it, what should you type in the Quick Find box in Setup?

- [ ] A. Installed Apps
- [x] **B. Installed Packages** ✅
- [ ] C. Installed Components
- [ ] D. Installations
- [ ] E. Apps

**Answer:** B

> [!TIP]
>
> **Why:** Apps are installed as packages, so you search for Installed Packages in Setup. The other terms are not the Setup page that lists installed packages.

### Question 3

Where is it generally best practice to install an AppExchange app first?

- [ ] A. Directly in production
- [x] **B. In a sandbox or Developer Edition org** ✅
- [ ] C. On every user's device
- [ ] D. Nowhere until all departments approve

**Answer:** B

> [!TIP]
>
> **Why:** Testing in a nonproduction environment such as a sandbox or Developer Edition org helps you avoid conflicts, such as object name clashes, in production.

### Question 4

Which of these are good questions to ask department heads when researching apps? (Select all that apply.)

- [x] **A. What business problem are you trying to solve?** ✅
- [x] **B. What's your budget?** ✅
- [x] **C. What's your timeline?** ✅
- [ ] D. What color is the app logo?

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Problem, pain points, number of users, budget and timeline help identify the best-fit app. The logo has no bearing, and the unit warns against installing an app for a cool logo.

### Question 5

What does clicking View Components on an installed package show you?

- [ ] A. Only the app's pricing
- [x] **B. The Package Details page listing components such as custom fields, custom objects and Apex classes** ✅
- [ ] C. A list of users who have used the app
- [ ] D. The AppExchange reviews

**Answer:** B

> [!TIP]
>
> **Why:** The Package Details page lists all the package's components, which helps you check for conflicts with your own customizations.

### Question 6

What does the Get It Now button on an AppExchange listing do?

- [ ] A. Installs the app immediately in production with no prompts
- [x] **B. Opens the installation wizard that guides you through the install steps** ✅
- [ ] C. Downloads the source code to your computer
- [ ] D. Sends a request to your Salesforce admin

**Answer:** B

> [!TIP]
>
> **Why:** Get It Now takes you to the installation wizard, which guides you through the steps.

### Question 7

Which statements about Salesforce Labs apps are true? (Select all that apply.)

- [x] **A. They are free.** ✅
- [x] **B. They are open source.** ✅
- [ ] C. They can't be customized.
- [x] **D. They let you see how they work and learn about the platform.** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Salesforce Labs apps are free and open source, so you can customize them and look under the hood. The statement that they can't be customized is false.

### Question 8

An app listing says you MUST own Digital Engagement and have Messaging enabled before installing. What should you do?

- [ ] A. Ignore it and install anyway
- [x] **B. Make sure you've met all listed requirements before installing** ✅
- [ ] C. Install it only after the first user complains
- [ ] D. Install it, then check requirements

**Answer:** B

> [!TIP]
>
> **Why:** Notes and requirements on the listing are one of the three key questions to answer before installing, so confirm you meet them first.

### Question 9

If an app should only be used by a specific set of users, what should you plan to do before installing?

- [x] **A. Modify those user profiles before you install the app** ✅
- [ ] B. Install it in all sandboxes
- [ ] C. Give every user admin rights
- [ ] D. Delete the package afterward

**Answer:** A

> [!TIP]
>
> **Why:** The unit says that to limit access to a particular set of users, you should plan to modify those user profiles before installing. Permissions can go to admins only, all users, or specific profiles.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | B |
| 4 | A, B, C |
| 5 | B |
| 6 | B |
| 7 | A, B, D |
| 8 | B |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Power Up with AppExchange](https://trailhead.salesforce.com/content/learn/modules/starting_force_com/starting_developer_console)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce 360 Platform Basics**](../README.md) · [⬅️ Previous **4️⃣ Navigate Setup**](../04-navigate-setup/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
