# Get To Know Your Salesforce Identity Users

> [!NOTE]
>
> Section 2 of 3 · Module [Identity Basics](https://trailhead.salesforce.com/content/learn/modules/identity_basics) · original page: [Get To Know Your Salesforce Identity Users](https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_users)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains who uses Salesforce Identity and how each group benefits. Employees need simple, secure access to the org and other apps. Customers and partners are less well known to your company, so they get a different, less privileged experience that is branded as your company's and is easy to register for and log in to. The unit ends by noting that most Identity features benefit everyone, some benefit only employees or only customers and partners, and you can implement features independently or combine them.

---
---

[↩️ Back to **Identity Basics**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Salesforce Identity**](../01-get-to-know-salesforce-identity/README.md) · [↪️ Next **3️⃣ Learn the Language of Identity**](../03-learn-the-language-of-identity/README.md)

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

- Describe how employees benefit from Salesforce Identity.
- Describe how customers and partners benefit from Salesforce Identity.
- Describe what is important when setting up user registration.
- Know which Identity features benefit employees, which benefit customers and partners, and which benefit both.

### 2. Who needs access to your orgs and sites

- Employees have special, trusted access to company orgs and online assets. As an admin, you must grant that special access only to employees and remove obstacles that make their jobs harder.
- Customers, prospective customers and partners also need access to your Salesforce orgs or Experience Cloud sites.
- Your company knows customers and partners less well, so they should not get the same privileged access as employees. You still want to make it easy for them to reach their goals.

### 3. How Salesforce Identity helps employees

- Convenience: employees can log in to a workstation and connect to a Salesforce org without logging in again. A single login can work for all web and mobile apps, including one-click access to third-party tools such as Gmail or Microsoft Office 365.
- The App Launcher gathers all the apps an employee needs in one place, so each app is one click away. Add new services to it as the company adopts them.
- Control: managers and supervisors get more control over employee access. You can require manager or supervisor approval for employee requests to access an app or service, and you can revoke access to an app.
- Security: convenience plus control adds up to enhanced security. One identity source for credentials across corporate networks and the web makes usage easier to monitor and manage. Fewer redundant accounts means less vulnerability to malicious activity.
- Multi-factor authentication gives extra confidence that users are who they claim to be.

### 4. How Salesforce Identity helps customers and partners

- Like employees, customers and partners want to collaborate, get answers and do business in your org or Experience Cloud site. They also don't want to log in repeatedly to reach other outside services.
- Extra benefits: they can use existing social media accounts such as Facebook or Google to log in, so they don't need a new account each time. They can also easily approve and share information such as their address and phone number.
- Customers and partners can connect through the web, an app, an API, a device or a product. Identity helps recognize them across all channels and build a multidimensional picture of them.

### 5. User registration

- You can customize the registration process for customers and partners.
- During registration you can collect information that personalizes the experience, such as location, contact preferences or a profile photo. Users can edit this information later to keep it current.
- Because Identity is part of the Salesforce Platform, you can launch workflows and other business processes straight from registration. This is why customizing registration is valuable: it supports business processes after registration.

### 6. Brand control

- Your company controls its own brand at every stage of the user journey, from registration to login and beyond.
- You can configure Identity so customers and partners see your corporate brand, not Salesforce's, and never guess Salesforce is behind the experience.

### 7. Social sign-on

- Customers can sign in with credentials from Facebook, LinkedIn, X or another social provider, so they don't need another username and password.
- Out-of-the-box social sign-on is available for popular social networks. OpenID Connect-based providers are also supported.
- With some coding you can create a custom authentication provider plug-in to authenticate users with any provider that uses OAuth.
- Social sign-on can also register new user accounts automatically, without the customer filling in a form.

### 8. Seamless web experience and one picture of the user

- Identity provides SSO for customers and partners, so they can move between your sites and third-party websites without disruptive login screens. This matters because the online experience mixes Salesforce and non-Salesforce content, services and apps.
- Because Identity is part of the Salesforce Platform, it gives multiple divisions a complete, consistent picture of each customer.
- For example, social sign-on can create both a new user and an associated contact record. You can then start an email campaign to drive engagement, or open a task reminding an account executive to give the new user a welcome call.

### 9. Comparing features

- Most Identity features benefit everyone. Some benefit either employees or customers and partners. Others are specifically for one group.
- You don't have to set up everything at once. Features can stand alone or build on one another to create a secure but flexible user experience.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Salesforce Identity | A set of Salesforce features that gives users one identity with simple, secure access to many services. |
| App Launcher | A place that gathers all the apps an employee needs so each is one click away. |
| Multi-factor authentication (MFA) | A security method that requires more than a password, giving greater confidence that users are who they claim to be. |
| Social sign-on | Letting users log in to an org or site with credentials from a social provider such as Facebook, LinkedIn, X or Google. |
| OpenID Connect | An authentication standard. Salesforce Identity supports OpenID Connect-based providers for social sign-on. |
| Custom authentication provider plug-in | A coded plug-in that lets you authenticate users with any provider that uses OAuth. |
| Single sign-on (SSO) | Logging in once to access multiple apps and sites without extra login screens. |
| Experience Cloud site | A site where customers and partners can collaborate, get answers and do business with your company. |
| Brand control | Configuring the user journey so customers and partners see your company's brand, not Salesforce's. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain how Identity benefits employees: convenience, control and security.
- [ ] I can explain what the App Launcher does.
- [ ] I can describe the extra benefits for customers and partners: social login and easy information sharing.
- [ ] I can explain why customizing user registration matters: it personalizes the experience and launches business processes.
- [ ] I know Identity should show my company's brand, not Salesforce's.
- [ ] I can list the social sign-on options: out-of-the-box providers, OpenID Connect and a custom OAuth plug-in.
- [ ] I understand how SSO gives a seamless web experience.
- [ ] I know that features can stand alone or be combined.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How do users benefit from Salesforce Identity?

- [ ] A. They can personalize their login page.
- [x] **B. They can use one username and password to access everything they need.** ✅
- [ ] C. They can access Salesforce from outside the office.
- [ ] D. They can update their social media account through Salesforce.

**Answer:** B

> [!TIP]
>
> **Why:** Identity provides single sign-on and one login across apps and services. The other options aren't described as Identity benefits in this unit.

### Question 2

What is a good reason to customize the user registration for your org or site?

- [ ] A. To ensure that users see the Salesforce brand throughout the process
- [x] **B. To better support business processes after registration** ✅
- [ ] C. To automatically sign up new users to receive all your marketing emails
- [ ] D. To include a brief user survey that collects feedback about your registration process

**Answer:** B

> [!TIP]
>
> **Why:** Registration can collect information such as location and contact preferences, and it can launch workflows and other business processes. Identity is meant to show your brand, not Salesforce's. The unit doesn't describe auto-subscribing users to marketing or running surveys.

### Question 3

Which feature gathers all the apps an employee needs in one place, each one click away?

- [x] **A. App Launcher** ✅
- [ ] B. Social sign-on
- [ ] C. User registration
- [ ] D. Brand control

**Answer:** A

> [!TIP]
>
> **Why:** The App Launcher collects the apps and services an employee needs in one place.

### Question 4

Which are benefits of Salesforce Identity for employees and your company?

- [x] **A. Convenience** ✅
- [x] **B. Control** ✅
- [x] **C. Security** ✅
- [ ] D. Requiring a new password for every app

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The unit lists convenience, control and security as the key employee benefits. Repeated passwords are what Identity removes.

### Question 5

How can you get fine-grained control over who uses an app?

- [x] **A. Require manager or supervisor approval for employee access requests** ✅
- [ ] B. Let all users self-approve
- [ ] C. Use social sign-on
- [ ] D. Disable the App Launcher

**Answer:** A

> [!TIP]
>
> **Why:** Managers or supervisors can be required to approve employee requests, and access can be revoked.

### Question 6

Which options does Salesforce Identity support for social sign-on?

- [x] **A. Out-of-the-box support for popular social networks** ✅
- [x] **B. OpenID Connect-based providers** ✅
- [x] **C. A custom authentication provider plug-in for any OAuth provider** ✅
- [ ] D. Only Salesforce usernames

**Answer:** A, B, C

> [!TIP]
>
> **Why:** All three are described. Social sign-on is not limited to Salesforce usernames.

### Question 7

What can you configure so customers and partners never guess Salesforce is behind the experience?

- [x] **A. Brand control** ✅
- [ ] B. Multi-factor authentication
- [ ] C. App Launcher
- [ ] D. Reduced redundant accounts

**Answer:** A

> [!TIP]
>
> **Why:** Brand control lets you present your own brand through registration, login and beyond.

### Question 8

Why shouldn't customers and partners get the same privileged access as employees?

- [x] **A. Your company knows them less well than it knows employees** ✅
- [ ] B. They never need access to Salesforce
- [ ] C. They can't use SSO
- [ ] D. Identity cannot support them

**Answer:** A

> [!TIP]
>
> **Why:** Employees are well known and trusted. Customers and partners need access to reach their goals, but with less privilege.

### Question 9

What can social sign-on do besides authenticate a user?

- [ ] A. Automatically register a new user account without a form
- [ ] B. Create both a user and an associated contact record
- [x] **C. Both of the above** ✅
- [ ] D. Neither of the above

**Answer:** C

> [!TIP]
>
> **Why:** Social sign-on can register new accounts automatically and can create a user plus an associated contact record. This enables follow-ups such as email campaigns or welcome-call tasks.

### Question 10

What does Identity let customers and partners do that avoids disruptive login screens between your site and third-party sites?

- [x] **A. SSO for a seamless web experience** ✅
- [ ] B. Mandatory re-login
- [ ] C. Manager approval
- [ ] D. Profile photo upload

**Answer:** A

> [!TIP]
>
> **Why:** SSO lets them move between your sites and third-party websites without repeated logins.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | A, B, C |
| 5 | A |
| 6 | A, B, C |
| 7 | A |
| 8 | A |
| 9 | C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get To Know Your Salesforce Identity Users](https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_users)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Identity Basics**](../README.md) · [⬅️ Previous **1️⃣ Get to Know Salesforce Identity**](../01-get-to-know-salesforce-identity/README.md) · [↪️ Next **3️⃣ Learn the Language of Identity**](../03-learn-the-language-of-identity/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
