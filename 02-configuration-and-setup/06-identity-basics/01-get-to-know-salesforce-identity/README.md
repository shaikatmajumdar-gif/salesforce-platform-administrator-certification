# Get to Know Salesforce Identity

> [!NOTE]
>
> Section 1 of 3 · Module [Identity Basics](https://trailhead.salesforce.com/content/learn/modules/identity_basics) · original page: [Get to Know Salesforce Identity](https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_product)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Salesforce Identity, a set of features that lets you give the right people the right access to the right resources at the right time. It covers what "identity" means at Salesforce, the seven main features (single sign-on, external client apps, social sign-on, multi-factor authentication, My Domain, centralized user account management and the App Launcher), how they fit together, and how to enable Salesforce Identity through licensing. The goal is to improve security while making it easier for users to reach the apps they need.

---
---

[↩️ Back to **Identity Basics**](../README.md) · [↪️ Next **2️⃣ Get To Know Your Salesforce Identity Users**](../02-get-to-know-your-salesforce-identity-users/README.md)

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

### 1. What Salesforce Identity does

- Salesforce Identity gives the right people the right access to the right resources at the right time.
- You control who can access your orgs and who can use apps running on the Salesforce Platform, on-premises, in other clouds and on mobile devices.
- It increases security and also makes it easier for users to reach the apps and services they need.
- Benefits: users remember fewer usernames and passwords; admins spend less time on login problems; developers build web and mobile apps that fit existing business processes; CIOs strengthen security and trust while using their authentication investment; customers get help without hassle; partners can integrate their solutions with your org.

### 2. What identity means

- In general tech usage, identity means identity providers ensure people are who they say they are.
- At Salesforce, identity is digital information about users: who the user is and what they can do in a particular context.
- It can include attributes such as first and last name, contact information and job title.

### 3. Planning an implementation

- Identity management is a huge administrative area, so start by deciding which features suit your org and prioritizing them.
- Introduce one or two features first, then add more over time.
- Main features: single sign-on, external client apps, social sign-on, multi-factor authentication, My Domain, centralized user account management, App Launcher.

### 4. Single sign-on (SSO)

- SSO lets users access all authorized resources without logging in separately to each one and without separate credentials per app.
- Users can be connected to apps in other Salesforce orgs and other clouds, for example Google Apps, Microsoft Office 365 or Box, if the apps are configured for SSO.

### 5. External client apps

- External client apps are the authorized resources that signed-on users access. They bring Salesforce orgs, third-party apps and services together.
- If an external client app is created without SSO, it acts like a bookmark: users reach it from the App Launcher or dropdown app menu but may need to sign in again.
- With SSO configured, admins can set security policies and have explicit control over who uses which apps.
- External client apps can also manage authentication and policies for mobile applications.

### 6. Social sign-on

- Users log in to a Salesforce org with credentials from an external authentication provider such as Facebook, X, LinkedIn or Google. These are set up with a few clicks; others such as PayPal and Amazon need a little more work.
- It is especially useful for letting customers log in to an Experience Cloud site without creating a new username and password.
- Difference from SSO: SSO gives access to many authorized resources without logging in to each one; social sign-on lets users log in using an existing social account.

### 7. Multi-factor authentication (MFA)

- MFA is required for all users who log in directly to Salesforce (contractually required for the Salesforce UI) and is a default part of login for production orgs.
- Users provide two or more factors. One is username and password; others come from a verification method the user possesses, such as an authenticator app or USB security key.
- With the Salesforce Authenticator app, the second factor can be a response to a push notification on the user's mobile device.
- MFA adds a few seconds to login, but even if an attacker gets a password they cannot log in.

### 8. My Domain

- My Domain lets you customize your Salesforce URL to include your company or brand name, for example https://jedeye-tech.my.salesforce.com. It creates a subdomain within the Salesforce domain.
- You can customize the login page to reflect your brand design and messaging, and gain more control over login and simpler authentication.
- Salesforce requires My Domain to: work in multiple Salesforce orgs in the same browser; set up SSO with external identity vendors; set up authentication providers such as Google and Facebook for social login.
- All orgs get a My Domain by default. For production orgs, if none was specified at creation, the default is based on the internal Salesforce org ID. You can change it.

### 9. Centralized user account management

- Admins manage all user account tasks in one place: grant access to other apps and revoke or freeze access when needed.
- Admins can apply login policies and security controls, for example preventing login attempts by anyone who does not know your domain name.
- Gives greater security control, reduces access-related risk and eases life for users.

### 10. App Launcher

- The App Launcher is part of Salesforce Identity and shows tiles for standard apps, custom apps and external client apps.
- Users reach all apps from one location without logging in again. Admins choose which third-party and external client apps are added and which users see which apps.
- In Lightning Experience it is on the left side of the navigation bar; in Salesforce Classic it is in the dropdown app menu.

### 11. Integrated solution and enabling Identity

- Identity information is stored in the org's back office, so you configure identities in one place. Directory Integration in the diagram represents third-party technology.
- Users move from desktop to mobile with the same credentials.
- Salesforce Identity is included in standard user licenses. Special Identity Only licenses exist for users who want features like SSO but not other parts of Salesforce such as Sales Cloud or Service Cloud.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Salesforce Identity | A set of features giving the right people the right access to the right resources at the right time. |
| Single sign-on (SSO) | Lets users access all authorized resources without logging in separately to each one. |
| Social sign-on | Lets users log in to a Salesforce org using credentials from an external provider such as Google, Facebook, LinkedIn or X. |
| External client app | An authorized resource that brings Salesforce orgs, third-party apps and services together; acts like a bookmark unless configured for SSO. |
| Multi-factor authentication (MFA) | Login that requires two or more factors, such as password plus an authenticator app or USB security key. |
| My Domain | A feature that lets you customize your Salesforce URL and login page with your company or brand name. |
| Centralized user account management | Managing all user account tasks, access grants, revocation and login policies, in one place. |
| App Launcher | A page of tiles for standard, custom and external client apps, letting users reach all apps from one place. |
| Identity Only license | A license for users who need features like SSO but not other Salesforce products such as Sales Cloud or Service Cloud. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Salesforce Identity helps admins, users, developers, CIOs, customers and partners.
- [ ] List the seven main Salesforce Identity features.
- [ ] Distinguish SSO from social sign-on.
- [ ] Explain why external client apps should be configured for SSO.
- [ ] Describe MFA and examples of verification methods.
- [ ] State what My Domain does and what requires it.
- [ ] Describe centralized user account management and the App Launcher.
- [ ] Explain how Identity is licensed.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

How do admins and businesses benefit from Salesforce Identity?

- [x] **A. Convenient one-click access to all apps so users can be more productive.** ✅
- [ ] B. Users create more passwords, which provides higher levels of security.
- [ ] C. Decentralized user management.
- [ ] D. Admins can log in as any user in their org.

**Answer:** A

> [!TIP]
>
> **Why:** Identity gives users easy access to all the apps they need, which boosts productivity. It reduces passwords, centralizes (not decentralizes) user management, and has nothing to do with admins logging in as any user.

### Question 2

What's the difference between single sign-on (SSO) and social sign-on?

- [ ] A. With SSO, users log in to each service they access. With social sign-on, users can log in using their social account credentials.
- [x] **B. With SSO, users can access services without logging in to each one. With social sign-on, users can access a service using their social account credentials.** ✅
- [ ] C. With SSO, users can access unauthorized resources.
- [ ] D. Social sign-on is for Experience Cloud sites only.

**Answer:** B

> [!TIP]
>
> **Why:** SSO removes separate logins to each authorized resource; social sign-on uses an external provider account such as Google or Facebook. SSO covers only authorized resources, and social sign-on is not limited to Experience Cloud sites, although it is especially useful there.

### Question 3

Which of the following are listed as main features of Salesforce Identity?

- [x] **A. Single sign-on** ✅
- [x] **B. My Domain** ✅
- [x] **C. App Launcher** ✅
- [ ] D. Einstein Bots

**Answer:** A, B, C

> [!TIP]
>
> **Why:** SSO, My Domain and App Launcher are core Identity features. Einstein Bots is not in the list.

### Question 4

What happens when an external client app is created without SSO?

- [ ] A. It cannot be used at all.
- [x] **B. It acts like a bookmark and users may need to sign in again.** ✅
- [ ] C. It automatically uses MFA only.
- [ ] D. It is hidden from the App Launcher permanently.

**Answer:** B

> [!TIP]
>
> **Why:** Without SSO the app is essentially a bookmark reachable from the App Launcher or app menu, but users sometimes must sign in again.

### Question 5

Which are required to have a My Domain in place?

- [x] **A. Working in multiple Salesforce orgs in the same browser** ✅
- [x] **B. Setting up SSO with external identity vendors** ✅
- [x] **C. Setting up authentication providers like Google and Facebook** ✅
- [ ] D. Using the App Launcher in Classic

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Salesforce requires My Domain for the first three. The App Launcher does not require it according to the source.

### Question 6

Which is an example of a second factor in MFA?

- [ ] A. A second password typed into the same form
- [x] **B. An authenticator app or USB security key** ✅
- [ ] C. The user's job title
- [ ] D. The My Domain URL

**Answer:** B

> [!TIP]
>
> **Why:** Additional factors come from a verification method the user possesses, such as an authenticator app or security key. Password is the first factor.

### Question 7

Where do users find the App Launcher in Lightning Experience?

- [ ] A. In the dropdown app menu only
- [x] **B. On the left side of the navigation bar** ✅
- [ ] C. In Setup under Users
- [ ] D. In the browser address bar

**Answer:** B

> [!TIP]
>
> **Why:** In Lightning Experience it is on the left side of the navigation bar; the dropdown app menu is how Salesforce Classic users reach it.

### Question 8

What does Salesforce Identity licensing look like?

- [ ] A. It requires a separate purchase for every org
- [x] **B. It is included in standard user licenses, and Identity Only licenses exist for users who need features like SSO without other Salesforce clouds** ✅
- [ ] C. It is only available with Identity Only licenses
- [ ] D. It is only for Experience Cloud users

**Answer:** B

> [!TIP]
>
> **Why:** Identity is included in standard user licenses, and Identity Only licenses cover users who do not need Sales Cloud or Service Cloud.

### Question 9

Which statement about My Domain is true?

- [ ] A. Only production orgs can have one
- [x] **B. It creates a subdomain within the Salesforce domain and lets you brand the login page** ✅
- [ ] C. It cannot be changed once set
- [ ] D. It replaces MFA

**Answer:** B

> [!TIP]
>
> **Why:** My Domain creates a subdomain of Salesforce's domain and allows login page branding. All orgs get one by default and it can be changed. It does not replace MFA.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A, B, C |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get to Know Salesforce Identity](https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_product)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Identity Basics**](../README.md) · [↪️ Next **2️⃣ Get To Know Your Salesforce Identity Users**](../02-get-to-know-your-salesforce-identity-users/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
