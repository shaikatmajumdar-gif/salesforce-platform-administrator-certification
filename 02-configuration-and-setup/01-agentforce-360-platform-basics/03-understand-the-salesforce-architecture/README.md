# Understand the Salesforce Architecture

> [!NOTE]
>
> Section 3 of 5 · Module [Agentforce 360 Platform Basics](https://trailhead.salesforce.com/content/learn/modules/starting_force_com) · original page: [Understand the Salesforce Architecture](https://trailhead.salesforce.com/content/learn/modules/starting_force_com/starting_understanding_arch)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains the layered Salesforce architecture and the key terms you need to know: trust, multitenancy, Data 360, metadata and the API. Everything Salesforce offers lives in the trusted, multitenant cloud. The platform sits at the foundation and is powered by metadata. It includes low-code tools, workflow automation, AI and robust APIs. Data 360 is built into the platform. Salesforce apps such as Sales Cloud and Marketing Cloud Engagement, and the apps you build, sit on top of the platform. Platform technologies such as predictive and generative AI and the development framework are integrated into everything. The unit takes about 10 minutes. Its learning objectives are to define key architecture terms, find trust information, and explain at least one use case for Salesforce APIs.

---
---

[↩️ Back to **Agentforce 360 Platform Basics**](../README.md) · [⬅️ Previous **2️⃣ Discover Use Cases for the Platform**](../02-discover-use-cases-for-the-platform/README.md) · [↪️ Next **4️⃣ Navigate Setup**](../04-navigate-setup/README.md)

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

### 1. What Is the Salesforce Architecture?

- Think of the architecture as layers stacked on top of each other, like a many-layered cake.
- Salesforce is a cloud company. Everything it offers resides in the trusted, multitenant cloud.
- The platform is the foundation of the services. It is powered by metadata and includes low-code tools, workflow automation, AI and robust APIs for development.
- Data 360 is a data engine designed for massive scale. It is built into the platform and is part of the metadata framework, so you can connect data and take action on it.
- All Salesforce apps sit on top of the platform. This includes prebuilt offerings like Sales Cloud and Marketing Cloud Engagement, and apps you build yourself. All of them have consistent, powerful functionality.
- Everything is integrated. Predictive and generative AI and the development framework are built into everything Salesforce offers and everything you build. They can be used with conversational AI like Salesforce Agents, and in Slack.
- The five extra-important terms are trust, multitenancy, data, metadata and the API.

### 2. Why Trust the Cloud?

- Trust is Salesforce's top priority. Customers keep sensitive data in their org and also build business-critical functionality on the platform.
- trust.salesforce.com is the trust site. Use it to view performance data and learn how Salesforce secures your data. It also shows planned maintenance that might affect your access to Salesforce.
- The Einstein Trust Layer focuses on AI safety. It adds security guardrails so you can use generative AI with company and customer data without compromising data privacy or governance.

### 3. Sharing Is Caring in the Multitenant Cloud

- Salesforce is like an apartment building. Your company has its own space, and your neighbors range from small shops to multinationals.
- Multitenancy means sharing resources. All customers get a core set of services in the multitenant cloud. Whatever your business size, you get the same computing power, data storage and core features.
- Trust and multitenancy go hand in hand. Your data stays secure even though you share space with other companies.
- Multitenancy makes automatic, seamless upgrades throughout the year possible. You never install new features or worry about hardware.

### 4. The Data 360 Difference

- Data 360 is a hyperscale data engine natively built into the Salesforce platform and usable across it.
- It is not a traditional database. It is a data lakehouse, an architecture that handles both structured and unstructured data and harmonizes it so all platform tools can use it.
- It does three main things. First, it connects and surfaces data to make every Salesforce Cloud better, using data inside and outside Salesforce. Second, it unlocks data trapped in other warehouses or lakes through zero copy integrations, so you connect to other systems without duplicating data. Third, it powers trusted predictive and generative AI by grounding AI in your complete business context.
- Examples from Dreamhouse Realty: surfacing web interactions, such as a buyer favoriting properties, in a real-time activity feed. It also gives service agents broader, more accurate client and support history, and it fuels new apps such as embedded AI prompts.
- It complements CRM data like cases and opportunities with data that arrives instantly and at much higher volumes, accessible and actionable on the same platform.

### 5. The Magic of Metadata

- Metadata is data about data. It is the shell that holds the content for any information you collect in your org.
- Example: on a Property record, the values Boston, $500,000 and 3 are data. The Property object and its empty fields (address, price, number of bedrooms) are metadata.
- Metadata also includes page layouts, security settings and other customizations to the structure of your org. All standard and custom configurations, functionality and code in your org are metadata.
- Salesforce knows how to store and serve metadata immediately after you create it, which is part of why you can move fast.
- Metadata gives structure to your org. It determines whether you enter a price or a number, lets an address reference a map using geolocation, and lets a contact relate to multiple objects.

### 6. All About That API

- An application programming interface (API) lets different pieces of software connect and exchange information. It is like a USB-C port: you don't need to know how it works internally.
- When you add a custom object or field, the platform automatically creates an API name, such as `{!Contact.Name}`. It is an access point between your org and the database and is used to retrieve metadata and data.
- Because of the API name, you can use a contact's Name field in many places, such as the Salesforce mobile app, a custom page or an email template.
- All your data and metadata is API enabled. Every time you use Salesforce, standard or custom, you interact with the API.
- The API gives Salesforce great flexibility to build unique, creative solutions beyond normal business software.

### 7. Resources

- Salesforce Trust, Trailhead: The Einstein Trust Layer, Trailhead: Data 360-Powered Experiences, and Salesforce Help: Data 360 Glossary of Terms.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Multitenancy | A model in which many customers share resources such as computing power, data storage and core features in the same cloud, like tenants in an apartment building. |
| Metadata | Data about data. It covers the structure and configuration of your org: objects, fields, page layouts, security settings, customizations and code. |
| Data 360 | A hyperscale data engine built natively into the Salesforce platform. It is a data lakehouse that harmonizes structured and unstructured data. |
| Data lakehouse | An architecture that handles both structured and unstructured data and harmonizes it so platform tools can use it. |
| Zero copy integration | A way to connect to data in other warehouses or lakes and work with it in Salesforce without duplicating it. |
| API (application programming interface) | A way for different pieces of software to connect to each other and exchange information. |
| API name | An identifier the platform creates automatically for a custom object or field, for example `{!Contact.Name}`. It is an access point between your org and the database. |
| Einstein Trust Layer | Security guardrails that let you use generative AI with company and customer data without compromising data privacy or governance. |
| trust.salesforce.com | The Salesforce trust site, with performance data, security information and planned maintenance. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the layers: the multitenant cloud, the metadata-powered platform with Data 360, and the apps on top.
- [ ] I know trust.salesforce.com shows performance data, security information and planned maintenance.
- [ ] I can explain what the Einstein Trust Layer does.
- [ ] I can define multitenancy and why it enables automatic upgrades.
- [ ] I can explain Data 360 as a data lakehouse and name its three main functions.
- [ ] I can define metadata and tell metadata apart from data, using the Property example.
- [ ] I can explain what an API name is and give a use case, such as reusing `{!Contact.Name}` in mobile, custom pages and email templates.
- [ ] I know all data and metadata in Salesforce is API enabled.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where can you find information about how we secure your data, planned maintenance, and performance data?

- [ ] A. In a multitenant apartment building
- [x] **B. trust.salesforce.com** ✅
- [ ] C. Data 360
- [ ] D. In the Salesforce API

**Answer:** B

> [!TIP]
>
> **Why:** trust.salesforce.com is the Salesforce trust site. It shows performance data, how data is secured and planned maintenance. The apartment building is only an analogy for multitenancy, Data 360 is a data engine, and the API connects software.

### Question 2

Metadata refers to what?

- [ ] A. Everything in your Salesforce org, including your customer and user data
- [ ] B. A representation of your standard functionality, without customizations
- [x] **C. Data about data** ✅
- [ ] D. Configuration-based modifications only

**Answer:** C

> [!TIP]
>
> **Why:** Metadata is data about data: the structure and configuration of the org. It covers standard and custom configurations, functionality and code. So it is not the customer data itself, and it is not limited to standard functionality or to configuration.

### Question 3

What does multitenancy mean in Salesforce?

- [ ] A. Each customer has its own dedicated hardware
- [x] **B. Customers share resources such as computing power, storage and core features in the cloud** ✅
- [ ] C. Only large companies can share services
- [ ] D. Customers must install upgrades themselves

**Answer:** B

> [!TIP]
>
> **Why:** Multitenancy means sharing resources. All customers, whatever their size, get the same core services. Upgrades are automatic and seamless, and there is no hardware to manage.

### Question 4

Which of these are metadata? Select all that apply.

- [x] **A. The Property object and its empty price field** ✅
- [x] **B. A page layout** ✅
- [ ] C. The value $500,000 in a price field
- [x] **D. Security settings** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Objects, fields, page layouts and security settings give structure to the org, so they are metadata. The value $500,000 is data stored in a field.

### Question 5

Which statements about Data 360 are true? Select all that apply.

- [x] **A. It is a data lakehouse handling structured and unstructured data** ✅
- [ ] B. It is a traditional database
- [x] **C. It uses zero copy integrations to connect to other systems without duplicating data** ✅
- [x] **D. It helps ground AI in your complete business context** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** Data 360 is a hyperscale data lakehouse, not a traditional database. It supports zero copy integrations and grounds predictive and generative AI in business context.

### Question 6

What is the purpose of the Einstein Trust Layer?

- [ ] A. To schedule maintenance windows
- [x] **B. To add security guardrails so generative AI can be used without compromising data privacy or governance** ✅
- [ ] C. To create API names for custom fields
- [ ] D. To store unstructured data

**Answer:** B

> [!TIP]
>
> **Why:** The Einstein Trust Layer focuses on AI safety. It protects data privacy and governance when generative AI is used with company and customer data.

### Question 7

What happens when you add a custom object or field?

- [ ] A. You must write an API manually
- [x] **B. The platform automatically creates an API name that serves as an access point to the database** ✅
- [ ] C. Nothing is stored until you deploy
- [ ] D. It becomes visible on trust.salesforce.com

**Answer:** B

> [!TIP]
>
> **Why:** The platform automatically creates an API name, such as `{!Contact.Name}`. Salesforce uses it to retrieve the metadata and data, which lets you reuse the field in many places.

### Question 8

Why does the unit compare APIs to a USB-C port?

- [ ] A. APIs only work with hardware
- [x] **B. You can connect things without knowing the internal details of how information passes** ✅
- [ ] C. APIs are limited to mobile devices
- [ ] D. APIs make data unstructured

**Answer:** B

> [!TIP]
>
> **Why:** Like plugging a phone into a USB-C port, APIs let you connect apps and systems without knowing the specifics. The underlying technology handles how information passes.

### Question 9

Which is the best description of where Salesforce apps like Sales Cloud sit in the architecture?

- [ ] A. Below the platform as the foundation
- [x] **B. On top of the platform, along with apps you build** ✅
- [ ] C. Outside the multitenant cloud
- [ ] D. Inside Data 360 only

**Answer:** B

> [!TIP]
>
> **Why:** The platform is the foundation. All Salesforce apps, prebuilt ones like Sales Cloud and Marketing Cloud Engagement and the ones you build, sit on top of it.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A, B, D |
| 5 | A, C, D |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand the Salesforce Architecture](https://trailhead.salesforce.com/content/learn/modules/starting_force_com/starting_understanding_arch)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Agentforce 360 Platform Basics**](../README.md) · [⬅️ Previous **2️⃣ Discover Use Cases for the Platform**](../02-discover-use-cases-for-the-platform/README.md) · [↪️ Next **4️⃣ Navigate Setup**](../04-navigate-setup/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
