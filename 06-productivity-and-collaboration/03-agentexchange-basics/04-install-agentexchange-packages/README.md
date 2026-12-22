# Install AgentExchange Packages

> [!NOTE]
>
> Section 4 of 5 · Module [AgentExchange Basics](https://trailhead.salesforce.com/content/learn/modules/appexchange_basics) · original page: [Install AgentExchange Packages](https://trailhead.salesforce.com/content/learn/modules/appexchange_basics/appexchange_basics_install)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to install AgentExchange solutions into a Salesforce org. You compare managed and unmanaged packages, learn the questions to ask before installing (right org, documentation, who needs access), and practise by connecting a Trailhead Playground to your Trailblazer profile and installing the Salesforce Adoption Dashboards package for admins only. Afterwards you open the 1 - User Adoption (Logins) dashboard to see the result. The hands-on challenge (+500 points) asks you to connect your playground, install the Salesforce Adoption Dashboards listing and choose Install for Admins Only.

---
---

[↩️ Back to **AgentExchange Basics**](../README.md) · [⬅️ Previous **3️⃣ Explore AgentExchange Listings**](../03-explore-agentexchange-listings/README.md) · [↪️ Next **5️⃣ Connect and Contribute to the AgentExchange Community**](../05-connect-and-contribute-to-the-agentexchange-community/README.md)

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

### 1. Managed and unmanaged packages

- AgentExchange solutions are installed in packages, which are containers for apps, tabs, and objects.
- The solution provider decides whether to distribute a managed or unmanaged package, and this influences how the solution behaves in your org.
- Customization: with a managed package you can't view or change the code or metadata. With an unmanaged package you can customize code and metadata.
- Upgrades: a provider can automatically upgrade a managed package. For an unmanaged package you must uninstall it and then reinstall a new version from AgentExchange.
- Org limits: the contents of a managed package don't count against your org's app, tab, and object limits. The contents of an unmanaged package do count.
- If you want to get under the hood of a solution, look for an unmanaged package. Otherwise a managed package is probably best: no worry about limits and painless upgrades.

### 2. Questions to ask before installing

- Am I installing in the right org? Experts never install in production without testing first in a Developer Edition org or a sandbox. Have that org's login credentials available, because you need them to establish the connection with AgentExchange.
- Have I reviewed the documentation? Providers often include installation, configuration, and troubleshooting documentation, which appears on the listing's Overview tab.
- Who needs access? You choose admins only, all users, or specific profiles. If unsure, choose admins only because you can grant access to others later.

### 3. Getting playground credentials and connecting to Trailblazer

- Launch your Trailhead Playground. If there is a Get Your Login Credentials tab, use it. Otherwise open the Playground Starter app from the App Launcher.
- Note your username, click Reset My Password, click the link in the email sent to the address tied to your username, then enter and confirm a new password and click Change Password.
- Trailblazer gives you one identity for logging in to AgentExchange and other Salesforce sites. You can disconnect the playground after the challenge if you don't want it connected.
- To connect: go to Trailblazer settings, click Connect An Account, choose Salesforce as the account type, enter the playground username and password, click Log In, and click Allow if prompted.
- The same steps work for production orgs, Developer Edition orgs, and Trailhead Playgrounds.

### 4. Choosing the org at install time

- When you click Get It Now, the AgentExchange Account Picker shows all orgs that you linked to your Trailblazer account and have install permissions for.
- Use the arrows in Connected Salesforce Accounts to select the org.
- If an org is missing, check that it's connected to your Trailblazer profile and that you have the Manage Billing permission.
- Depending on your role, check with your Salesforce admin before installing in a production org.

### 5. Installing Salesforce Adoption Dashboards

- Org: a Trailhead Playground (or DE org), so Ursa Major's users aren't affected. Documentation: the Overview datasheet recommends the Salesforce normal install procedure. Access: admins only, since you're the only user.
- Steps: open the listing in AgentExchange, click Get It Now, choose your playground username from Connected Salesforce Accounts, click Install in Production, check the username on the confirmation screen, tick the terms and conditions box, and click Confirm and Install.
- Then log in with your playground username and password, select Install for Admins Only, click Install (it can take a few minutes), and click Done.
- When finished, the org shows the Installed Packages page in Setup, where you can view package details and do admin tasks such as uninstalling.

### 6. Viewing the dashboards

- The app includes three dashboards: user behavior (e.g. logins by region or role), usage of key objects (e.g. new account records), and sales and marketing data.
- To view: App Launcher > Dashboards > All Folders > Salesforce Adoption Dashboards > 1 - User Adoption (Logins).
- The User Adoption dashboard shows who logs in most and least, total logins, and logins by role.
- Nothing needed building or configuration, so time can go to getting the sales team to 100% adoption.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Package | A container for apps, tabs, and objects used to distribute an AgentExchange solution. |
| Managed package | A package whose code and metadata you can't view or change. The provider can upgrade it automatically, and its contents don't count against org limits. |
| Unmanaged package | A package whose code and metadata you can customize. Upgrading requires uninstalling and reinstalling, and its contents count against org limits. |
| AgentExchange Account Picker | The screen shown after Get It Now that lists orgs linked to your Trailblazer account where you have install permissions. |
| Installed Packages | The Setup page shown after installation, where you view package details and perform tasks such as uninstalling. |
| Install for Admins Only | An install option that gives access only to admins. Access can be widened later. |
| Trailblazer account | A single identity for logging in to AgentExchange and other Salesforce-related sites. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Compare managed and unmanaged packages on customization, upgrades, and org limits.
- [ ] List the three questions to ask before installing.
- [ ] Explain why to test in a DE org or sandbox before production.
- [ ] Describe how to find playground credentials and reset the password.
- [ ] Connect an org to your Trailblazer profile via Connect An Account.
- [ ] Explain what the Account Picker shows and why an org might be missing.
- [ ] Walk through the install steps for Salesforce Adoption Dashboards, including Install for Admins Only.
- [ ] Locate the 1 - User Adoption (Logins) dashboard.
- [ ] Recall the challenge requirements.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which statement describes a managed package?

- [ ] A. You can edit its code and metadata
- [x] **B. The provider can automatically upgrade it** ✅
- [ ] C. Its contents count against your org's app, tab, and object limits
- [ ] D. You must uninstall and reinstall to upgrade it

**Answer:** B

> [!TIP]
>
> **Why:** Managed packages can be upgraded automatically by the provider. The other options describe unmanaged packages.

### Question 2

You want to look at and modify a solution's code and metadata. Which package type should you look for?

- [ ] A. Managed
- [x] **B. Unmanaged** ✅
- [ ] C. Either; both allow customization
- [ ] D. Neither

**Answer:** B

> [!TIP]
>
> **Why:** Unmanaged packages let you customize code and metadata. Managed packages hide them.

### Question 3

Which are key questions to ask before installing a package?

- [x] **A. Am I installing in the right org?** ✅
- [x] **B. Have I reviewed the documentation?** ✅
- [x] **C. Who needs access to the solution?** ✅
- [ ] D. How many Trailhead badges do I have?

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The three questions are about org, documentation, and access. Badge count is irrelevant.

### Question 4

Where do you find a listing's documentation, if the provider includes it?

- [x] **A. On the Overview tab** ✅
- [ ] B. In Installed Packages in Setup
- [ ] C. On the Dashboards tab
- [ ] D. In Trailblazer settings

**Answer:** A

> [!TIP]
>
> **Why:** Documentation appears on the app's Overview tab.

### Question 5

You're unsure who should use a newly installed package. What's the best choice?

- [ ] A. All users
- [x] **B. Admins only** ✅
- [ ] C. Every profile
- [ ] D. Don't install

**Answer:** B

> [!TIP]
>
> **Why:** Admins only is safest because you can give other users access later.

### Question 6

An org you want isn't in the AgentExchange Account Picker. What should you check?

- [x] **A. That it's connected to your Trailblazer profile** ✅
- [x] **B. That you have the Manage Billing permission** ✅
- [ ] C. That the package is unmanaged
- [ ] D. That it's a sandbox

**Answer:** A, B

> [!TIP]
>
> **Why:** The picker lists orgs linked to your Trailblazer account for which you have install permissions, including Manage Billing. Package type doesn't matter.

### Question 7

Why is a managed package often a good fit?

- [x] **A. Its contents don't count against org limits and upgrades are painless** ✅
- [ ] B. It lets you edit all code
- [ ] C. It must be reinstalled for each upgrade
- [ ] D. It can only be installed in production

**Answer:** A

> [!TIP]
>
> **Why:** Managed packages don't count against app, tab, and object limits and are upgraded by the provider.

### Question 8

What happens in the playground after the Adoption Dashboards install completes?

- [x] **A. The Installed Packages page in Setup appears** ✅
- [ ] B. The org is deleted
- [ ] C. The User Adoption dashboard opens automatically
- [ ] D. You're returned to Trailblazer settings

**Answer:** A

> [!TIP]
>
> **Why:** The org displays the Installed Packages page in Setup, where you can view details and uninstall.

### Question 9

How do you open the user adoption dashboard after installing?

- [x] **A. App Launcher > Dashboards > All Folders > Salesforce Adoption Dashboards > 1 - User Adoption (Logins)** ✅
- [ ] B. Setup > Users > Logins
- [ ] C. Setup > Installed Packages > Run
- [ ] D. Reports tab > New Report

**Answer:** A

> [!TIP]
>
> **Why:** The dashboards are in the Salesforce Adoption Dashboards folder under Dashboards.

### Question 10

What is the recommended practice for testing a package before production?

- [ ] A. Install directly in production
- [x] **B. Test first in a Developer Edition org or sandbox** ✅
- [ ] C. Skip testing for managed packages
- [ ] D. Install for all users first

**Answer:** B

> [!TIP]
>
> **Why:** AgentExchange experts never install in production without testing in a DE org or sandbox first.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A, B, C |
| 4 | A |
| 5 | B |
| 6 | A, B |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Install AgentExchange Packages](https://trailhead.salesforce.com/content/learn/modules/appexchange_basics/appexchange_basics_install)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **AgentExchange Basics**](../README.md) · [⬅️ Previous **3️⃣ Explore AgentExchange Listings**](../03-explore-agentexchange-listings/README.md) · [↪️ Next **5️⃣ Connect and Contribute to the AgentExchange Community**](../05-connect-and-contribute-to-the-agentexchange-community/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
