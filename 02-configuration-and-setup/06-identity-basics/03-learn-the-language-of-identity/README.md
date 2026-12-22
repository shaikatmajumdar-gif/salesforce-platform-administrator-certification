# Learn the Language of Identity

> [!NOTE]
>
> Section 3 of 3 · Module [Identity Basics](https://trailhead.salesforce.com/content/learn/modules/identity_basics) · original page: [Learn the Language of Identity](https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_protocols)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the industry standards and protocols that underpin identity and access management in Salesforce: SAML, OAuth 2.0 and OpenID Connect. It explains how SAML relates to XML, the difference between an identity provider (IdP) and a service provider (SP), how Salesforce can act as either one, the steps of the SAML SSO flow, and a cheat sheet of easily confused identity terms. It takes about 15 minutes.

---
---

[↩️ Back to **Identity Basics**](../README.md) · [⬅️ Previous **2️⃣ Get To Know Your Salesforce Identity Users**](../02-get-to-know-your-salesforce-identity-users/README.md)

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

### 1. Identity standards and protocols

- A standard is a set of widely agreed-upon practices that industry members follow. A standard can include a protocol that specifies how systems exchange information.
- Industry standards let many companies' products, even competing ones, work together securely.
- Salesforce and other identity vendors follow three protocols to implement identity solutions: SAML, OAuth 2.0 and OpenID Connect.

### 2. SAML and assertions

- Security Assertion Markup Language (SAML) is the protocol that enables single sign-on (SSO), so users move between Salesforce orgs and applications without logging in repeatedly.
- Examples: clicking the App Launcher in Salesforce to go straight to a Gmail inbox, or a user already logged in to another app opening a Salesforce org without logging in again.
- How it works: a user tries to access a service. The service provider asks the identity provider whether the user may access it. The identity provider checks its database and returns a response, the assertion, saying the user is authorized, plus information about the user.
- The assertion is the information being sent. It can carry attributes such as first and last name, contact information and job title.
- SAML happens in the background. Users just click an icon or link, and the destination may already know things about them.

### 3. SAML and XML

- SAML is an XML-based protocol: the packages of information exchanged are written in XML.
- XML is meant to be (almost) human-readable, which helps when checking that things work. A sample assertion fragment shows details such as username, phone number and first name.
- The receiving application can use this information to authorize the user and personalize the experience, and the user doesn't have to sign in again.

### 4. OAuth 2.0

- OAuth (Open Authorization) 2.0 is an open protocol that allows secure data sharing between applications. The user works in one app but sees data from another.
- The apps perform a handshake behind the scenes and ask the user to authorize the data sharing.
- Developers integrating their app with Salesforce use OAuth APIs.
- Examples: a mobile app that pulls contacts from a Salesforce org, a Salesforce org that gets contacts from another service, or the Salesforce mobile app showing your org data.

### 5. OpenID Connect

- OpenID Connect adds an authentication layer on top of OAuth 2.0 to enable secure exchange of user information.
- Like SAML, it sends identity information from one service to another, but it is built for today's world of social networks. A "Log in with your Google account" prompt is an example, and it is called social sign-on.
- Google holds the credentials. When it verifies a user's identity for another service, Google acts as an identity provider.
- Salesforce has built-in support for several social identity providers, including Google, Facebook and LinkedIn. Other providers, such as Amazon and PayPal, can be used if they implement OpenID Connect.
- Benefits: users have fewer accounts, usernames and passwords. Developers can authenticate users without owning and managing password files, which makes it harder for hackers to compromise accounts.

### 6. Identity providers and service providers

- In SAML, the holder of the identity information is the identity provider (IdP). The desired service is the service provider (SP). The IdP authenticates the user, and the SP asks for the authenticated identity.
- If a user logs in to Salesforce and then accesses Gmail, Salesforce is the IdP and Google is the SP.
- Salesforce can be both an SP and an IdP.
- Salesforce as a service provider: authenticated users flow from an external IdP into Salesforce. This is common because companies often already have an IdP, such as Microsoft ADFS, Ping Identity's PingFederate, open-source Shibboleth or ForgeRock's OpenAM. Users log in at the IdP and are redirected to Salesforce.
- Salesforce as an identity provider: authenticated users flow from Salesforce to other clouds and apps, and Salesforce provides SSO to different service providers.

### 7. SAML flow for SSO

- 1. The user tries to access Salesforce.
- 2. Salesforce recognizes the SSO request and generates a SAML request.
- 3. Salesforce redirects the SAML request back to the browser.
- 4. The browser redirects the SAML request to the external identity provider.
- 5. The IdP verifies the user's identity and packages the SAML assertion containing the authentication.
- 6. The IdP sends the assertion to the browser.
- 7. The browser redirects the assertion to Salesforce.
- 8. Salesforce verifies the assertion.
- 9. The user is signed in and can access Salesforce.
- The unit says the detailed flow is for the curious and not in the test.

### 8. Identity terminology cheat sheet

- Authentication means who a person is. Authorization means what a person can do. Authentication is often used as shorthand for both.
- Protocol is the set of rules that enable systems to exchange information. Standard is a specification, a set of industry practices vendors agree to support, and often contains a protocol. The two terms are often used interchangeably.
- Username and password are what the user supplies to log in. Credentials are basically the same thing.
- Single sign-on (SSO) lets a person log in once and access other apps and services without logging in again. Social sign-on lets a person log in to an app with credentials from a social account such as Google, without creating another account and password.
- Identity provider is a trusted service that lets users access other websites and services without logging in again. Service provider is a website or service that hosts apps and accepts identity from an identity provider.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Standard | A specification, a set of widely agreed-upon industry practices that vendors agree to support. It often contains a protocol. |
| Protocol | A set of rules that specifies how systems exchange information. |
| SAML | Security Assertion Markup Language, an XML-based protocol that enables single sign-on by passing assertions between an identity provider and a service provider. |
| SAML assertion | The response from the identity provider that says a user is authorized. It can include user attributes such as name, contact information and job title. |
| XML | The markup format in which SAML information is written, and which is (almost) human-readable. |
| OAuth 2.0 | An open protocol that allows secure data sharing between applications, with user authorization. |
| OpenID Connect | A protocol that adds an authentication layer on top of OAuth 2.0. It is used for social sign-on. |
| Identity provider (IdP) | The trusted service that holds identity information and authenticates the user. |
| Service provider (SP) | The website or service that hosts apps and accepts identity from an identity provider. |
| Single sign-on (SSO) | Logging in once to access other apps and services without logging in again. |
| Social sign-on | Logging in to an app with credentials from a social account such as Google. |
| Authentication | Establishing who a person is. |
| Authorization | Determining what a person can do. |
| Credentials | The username and password a user supplies to log in. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three identity protocols: SAML, OAuth 2.0 and OpenID Connect.
- [ ] I can explain what a standard is and what a protocol is.
- [ ] I can describe what a SAML assertion is and what it can carry.
- [ ] I can explain that SAML is XML-based.
- [ ] I can say what OAuth 2.0 is used for and give an example.
- [ ] I can explain how OpenID Connect relates to OAuth 2.0 and social sign-on.
- [ ] I can distinguish an identity provider from a service provider.
- [ ] I can describe when Salesforce is an SP and when it is an IdP.
- [ ] I can list the nine steps of the SAML SSO flow.
- [ ] I can distinguish authentication from authorization, and SSO from social sign-on.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which protocol allows secure data sharing between applications?

- [x] **A. OAuth** ✅
- [ ] B. SAML
- [ ] C. XML
- [ ] D. OpenID Connect

**Answer:** A

> [!TIP]
>
> **Why:** OAuth 2.0 is the open protocol for secure data sharing between applications. SAML is for SSO and exchanges identity assertions. XML is a markup format, not an identity protocol. OpenID Connect adds authentication on top of OAuth.

### Question 2

Which of the following is true when Salesforce acts as an identity provider to an external application?

- [ ] A. A user authenticated in an external application can flow through to Salesforce.
- [x] **B. A user logged in to Salesforce can flow through to the external application.** ✅
- [ ] C. Salesforce is using the IdP from an external org to authenticate to a Salesforce org.
- [ ] D. None of these. Salesforce can only act as a service provider.

**Answer:** B

> [!TIP]
>
> **Why:** When Salesforce is the IdP, authenticated Salesforce users flow to other apps, which are the service providers. The first option describes Salesforce as an SP. Salesforce can act as both an IdP and an SP, so the last option is wrong.

### Question 3

Which three protocols do Salesforce and other identity vendors follow to implement identity solutions?

- [x] **A. SAML, OAuth 2.0, OpenID Connect** ✅
- [ ] B. SAML, XML, HTML
- [ ] C. OAuth 2.0, SOAP, REST
- [ ] D. OpenID Connect, LDAP, Kerberos

**Answer:** A

> [!TIP]
>
> **Why:** The unit names SAML, OAuth 2.0 and OpenID Connect. XML is the format SAML uses, not an identity protocol.

### Question 4

How is SAML related to XML?

- [x] **A. SAML is an XML-based protocol, so the information exchanged is written in XML.** ✅
- [ ] B. SAML replaces XML.
- [ ] C. XML is built on top of SAML.
- [ ] D. They are unrelated.

**Answer:** A

> [!TIP]
>
> **Why:** SAML assertions are written in XML, which is (almost) human-readable and so helps in checking that things work.

### Question 5

A user is logged in to Salesforce and clicks the App Launcher to open Gmail. What is Salesforce's role?

- [ ] A. Service provider
- [x] **B. Identity provider** ✅
- [ ] C. OAuth client only
- [ ] D. Social sign-on provider only

**Answer:** B

> [!TIP]
>
> **Why:** Salesforce holds and authenticates the identity, so it is the IdP. Google is the service provider.

### Question 6

Which are examples of identity providers that can be used when Salesforce is the service provider?

- [x] **A. Microsoft ADFS** ✅
- [x] **B. PingFederate** ✅
- [x] **C. Shibboleth** ✅
- [x] **D. OpenAM** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The unit lists Microsoft's ADFS, Ping Identity's PingFederate, open-source Shibboleth and ForgeRock's OpenAM as IdPs that can authenticate users into Salesforce.

### Question 7

An app shows a "Log in with your Google account" prompt. Which protocol does it use?

- [x] **A. OpenID Connect** ✅
- [ ] B. SAML only
- [ ] C. XML
- [ ] D. A Salesforce-only proprietary protocol

**Answer:** A

> [!TIP]
>
> **Why:** OpenID Connect provides social sign-on, built on OAuth 2.0. Google holds the credentials and acts as the identity provider.

### Question 8

Which statement correctly distinguishes authentication from authorization?

- [x] **A. Authentication is who a person is, and authorization is what they can do.** ✅
- [ ] B. Authentication is what a person can do, and authorization is who they are.
- [ ] C. They are the same and never differ.
- [ ] D. Authentication is the protocol, and authorization is the standard.

**Answer:** A

> [!TIP]
>
> **Why:** Authentication verifies identity. Authorization determines permitted actions. Authentication is often used as shorthand for both, but the terms are distinct.

### Question 9

In the SAML SSO flow with an external IdP, what does the browser do with the assertion?

- [x] **A. It redirects the assertion to Salesforce, which verifies it.** ✅
- [ ] B. It discards it and asks for a password.
- [ ] C. It sends it back to the IdP.
- [ ] D. It stores it as an OAuth token.

**Answer:** A

> [!TIP]
>
> **Why:** The IdP sends the assertion to the browser, the browser redirects it to Salesforce, and Salesforce verifies it before the user is signed in.

### Question 10

Which are benefits of OpenID Connect?

- [x] **A. Users have fewer separate accounts and passwords.** ✅
- [x] **B. Developers can authenticate users without owning and managing password files.** ✅
- [x] **C. It makes it harder for hackers to compromise user accounts.** ✅
- [ ] D. It requires every app to store its own passwords.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** OpenID Connect reduces the number of accounts and passwords, and developers don't have to manage password files. The last option is the opposite of the benefit.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | B |
| 6 | A, B, C, D |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Learn the Language of Identity](https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_protocols)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Identity Basics**](../README.md) · [⬅️ Previous **2️⃣ Get To Know Your Salesforce Identity Users**](../02-get-to-know-your-salesforce-identity-users/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
