# Restrict Login Hours

> [!NOTE]
>
> Section 1 of 5 · Project [Protect Your Data in Salesforce](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce) · original page: [Restrict Login Hours](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/restrict-login-hours-and-ip-ranges)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short hands-on project (about 10 minutes) set at AW Computing. The CEO, Jon Wiseman, wants to reduce the chance of unauthorized access to Salesforce data. You restrict when Support users can log in by setting login hours on the Support profile. Support users may log in only during standard office hours. All other users keep 24/7 access. The unit uses a brand-new Trailhead Playground. It ends with a Challenge worth +100 points. The wider project goes on to cover object access, the role hierarchy, sharing, teams and field-level access.

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [↪️ Next **2️⃣ Create New Users and Allow a User to Delete Accounts**](../02-create-new-users-and-allow-a-user-to-delete-accounts/README.md)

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

### 1. Scenario and goals

- Jon Wiseman, CEO of AW Computing, wants to reduce the chances of unauthorized access to data in Salesforce.
- Not everyone should have the same level of access.
- Support users should only be able to log in during the company's standard office hours.
- All other users should have 24/7 access and be able to log in on the company network and the VPN.
- Project learning objectives: restrict when users can log in, determine object access levels, set up a data access model with the role hierarchy, sharing and teams, and control field access levels.

### 2. Setup requirement

- Create a brand-new Trailhead Playground for this project. Using an existing org or playground can cause problems completing the steps.
- Scroll to the bottom of the page, click the playground name, then click Create Playground.
- Creating a new playground typically takes 3-4 minutes.

### 3. Restricting login hours on the Support profile

- Login hours are set on a profile. In this project the profile is Custom: Support Profile.
- Navigation: click the Setup gear, select Setup, enter Profiles in Quick Find, select Profiles, then click Custom: Support Profile.
- On the profile, find the Login Hours section and edit it with the hours below, then click Save.
- Sunday: 12:00 AM to 12:00 AM. This means no login access.
- Monday to Friday: 8:00 AM to 6:00 PM.
- Saturday: 12:00 AM to 12:00 AM. This means no login access.
- Only the Support profile is restricted, so other users keep 24/7 access.
- Next step in the wider project: add new users and set their security levels using permission sets.

### 4. Resources

- Salesforce Help: View and Edit Login Hours in Profiles.
- Completing the Challenge earns +100 points.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Login hours | A profile setting that defines the days and times users with that profile can log in to the org. |
| Profile | A collection of settings and permissions that determines what users can do. Login hours are set on it. |
| Custom: Support Profile | The profile in the AW Computing playground whose login hours you restrict in this project. |
| Trailhead Playground | A hands-on Salesforce org for completing Trailhead challenges. This project needs a brand-new one. |
| Permission set | A collection of permissions that extends user access. The next step of the project uses permission sets to set security levels for new users. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why AW Computing wants to restrict Support users' login hours.
- [ ] Navigate to Setup > Profiles > Custom: Support Profile.
- [ ] Recall the hours: Mon-Fri 8:00 AM to 6:00 PM, Sat and Sun 12:00 AM to 12:00 AM.
- [ ] Remember that all other users keep 24/7 access.
- [ ] Remember to use a brand-new Trailhead Playground.
- [ ] Know that permission sets come in the next step of the project.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where do you configure login hours for Support users in this project?

- [x] **A. On the Support profile** ✅
- [ ] B. On the role hierarchy
- [ ] C. In a sharing rule
- [ ] D. On each object's field settings

**Answer:** A

> [!TIP]
>
> **Why:** Login hours are a profile setting. You open Setup > Profiles > Custom: Support Profile. Roles, sharing rules and field settings control data visibility, not when users can log in.

### Question 2

What hours are set for Monday through Friday on the Support profile?

- [ ] A. 12:00 AM to 12:00 AM
- [x] **B. 8:00 AM to 6:00 PM** ✅
- [ ] C. 9:00 AM to 5:00 PM
- [ ] D. 6:00 AM to 8:00 PM

**Answer:** B

> [!TIP]
>
> **Why:** The project sets Monday to Friday to 8:00 AM to 6:00 PM. 12:00 AM to 12:00 AM is the Sunday and Saturday value.

### Question 3

What is set for Saturday and Sunday?

- [ ] A. 8:00 AM to 6:00 PM
- [x] **B. 12:00 AM to 12:00 AM** ✅
- [ ] C. No value is set
- [ ] D. 12:00 PM to 12:00 PM

**Answer:** B

> [!TIP]
>
> **Why:** Setting 12:00 AM to 12:00 AM for the weekend days means Support users cannot log in on those days.

### Question 4

Which Quick Find term do you enter to reach the correct Setup page?

- [ ] A. Users
- [x] **B. Profiles** ✅
- [ ] C. Roles
- [ ] D. Login Flows

**Answer:** B

> [!TIP]
>
> **Why:** The project tells you to enter Profiles in Quick Find and select Profiles. Login hours are edited on the profile.

### Question 5

Who should keep 24/7 access according to the scenario?

- [ ] A. Only Support users
- [x] **B. All users other than Support users** ✅
- [ ] C. No one
- [ ] D. Only the CEO

**Answer:** B

> [!TIP]
>
> **Why:** Only Support users are restricted to office hours. All other users should have 24/7 access.

### Question 6

Why does the project require a brand-new Trailhead Playground?

- [ ] A. Existing orgs cannot have profiles
- [x] **B. An existing org or playground can cause problems completing the steps** ✅
- [ ] C. It is faster to log in
- [ ] D. Login hours only work in new orgs

**Answer:** B

> [!TIP]
>
> **Why:** The project states that using an existing org or playground can cause problems completing the steps.

### Question 7

Which are learning objectives of the wider project? (Select all that apply.)

- [x] **A. Restrict when users can log in** ✅
- [x] **B. Control the levels of access users have to fields** ✅
- [ ] C. Build Lightning web components
- [x] **D. Set up a data access model using the role hierarchy, sharing, and teams** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** The project covers login restrictions, object access, the data access model with roles, sharing and teams, and field access. It doesn't cover building Lightning web components.

### Question 8

Roughly how long does it take to create a new Trailhead Playground?

- [ ] A. 10 seconds
- [x] **B. 3-4 minutes** ✅
- [ ] C. About an hour
- [ ] D. One day

**Answer:** B

> [!TIP]
>
> **Why:** The unit states that a new playground typically takes 3-4 minutes to create.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A, B, D |
| 8 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Restrict Login Hours](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/restrict-login-hours-and-ip-ranges)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [↪️ Next **2️⃣ Create New Users and Allow a User to Delete Accounts**](../02-create-new-users-and-allow-a-user-to-delete-accounts/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
