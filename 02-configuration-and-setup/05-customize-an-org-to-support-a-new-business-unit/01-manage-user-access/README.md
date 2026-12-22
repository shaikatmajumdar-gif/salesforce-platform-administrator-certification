# Manage User Access

> [!NOTE]
>
> Section 1 of 4 · Project [Customize an Org to Support a New Business Unit](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit) · original page: [Manage User Access](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit/manage-user-access)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short hands-on project (about 15 minutes) in which you set up user access for a new Customer Support team in a brand-new Trailhead Playground. You create two users, Fumiko Suzuki (Japan-based) and Aaron Hartzler (US-based), choosing the right user license, profile, role and locale settings for each. You also verify your own email address so you can send test emails from Salesforce later in the project. After this unit you can create users with the appropriate licenses, profiles, roles and details, configure locale settings (language, time zone, regional preferences) for global teams, and assign access based on business requirements.

---
---

[↩️ Back to **Customize an Org to Support a New Business Unit**](../README.md) · [↪️ Next **2️⃣ Modify Objects**](../02-modify-objects/README.md)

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

### 1. Before you start

- Create a brand-new Trailhead Playground for this project. Click the three dots next to Launch at the bottom of the page and select Create a Trailhead Playground.
- Creating a playground typically takes 3-4 minutes.
- Using an existing org or playground can cause problems completing the badge.

### 2. Creating users: general rules

- Go to Setup, enter Users in Quick Find, select Users, then click New User.
- Some fields are mandatory (such as name and email). Others can be skipped if they don't apply to a user.
- The email address you enter auto-populates as the Username. Usernames must be unique across Salesforce, but email addresses do not have to be unique.
- In this project you use your own email address for the new users. You then replace the auto-populated username with this formula: first initial + last name @ your initials + your favorite color + .com. Example: ahartzler@DKorange.com.
- Alias and Nickname auto-populate.

### 3. User 1: Fumiko Suzuki (Japan)

- Role: Customer Support, International.
- User License: Salesforce Platform.
- Profile: Standard Platform User.
- Time Zone: (GMT +09:00) Japan Standard Time (Asia/Tokyo).
- Locale: Japanese (Japan).
- Language: Japanese.
- Click Save & New to go straight to the next user.

### 4. User 2: Aaron Hartzler (US)

- Role: Customer Support, North America.
- User License: Salesforce.
- Profile: Standard User.
- Keep the default locale settings (time zone, locale, language) because he is US-based.
- Use your own email address, replace the username with the formula, then click Save.

### 5. Verify your email address

- Salesforce requires a verified email address to send emails through Salesforce, such as emails to contacts or leads. A later step sends a test email.
- From Setup, click Users, then click your name to open the Advanced User Details.
- Click Verify next to your email address, then click OK in the pop-up window.
- Check your email and click the verification link.
- If it already says Verified, you don't need to do anything.

### 6. Concepts behind the choices

- The user license determines which features a user can access. The profile (which must be compatible with the license) controls what the user can do. The role determines the user's position in the role hierarchy.
- Locale settings (time zone, locale, language) support global teams. Language sets the display language, and locale controls regional formats such as dates and numbers.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| User License | Determines the baseline features a user can access. In this project: Salesforce Platform for Fumiko and Salesforce for Aaron. |
| Profile | Defines what a user can do in the org. Fumiko gets Standard Platform User and Aaron gets Standard User. |
| Role | Places a user in the role hierarchy, such as Customer Support, International or Customer Support, North America. |
| Username | A login name that auto-populates from the email address and must be unique across Salesforce. |
| Locale | A setting for regional formats such as dates, times and numbers, for example Japanese (Japan). |
| Time Zone | The user's time zone, for example (GMT +09:00) Japan Standard Time (Asia/Tokyo). |
| Verified email address | An email address confirmed through a link, which is required to send emails from Salesforce. |
| Trailhead Playground | A free hands-on Salesforce org used to complete Trailhead projects. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create a new Trailhead Playground (3-4 minutes) before starting.
- [ ] Open Setup > Users > New User.
- [ ] Remember that the email auto-populates the username, and that usernames must be unique.
- [ ] Replace the username with first initial + last name @ initials + color + .com.
- [ ] Fumiko: role Customer Support, International; Salesforce Platform license; Standard Platform User profile; Asia/Tokyo; Japanese (Japan); Japanese.
- [ ] Aaron: role Customer Support, North America; Salesforce license; Standard User profile; default locale settings.
- [ ] Save & New after Fumiko and Save after Aaron.
- [ ] Verify your own email address through Advanced User Details and the email link.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which user license and profile do you assign to Fumiko Suzuki?

- [ ] A. Salesforce license, Standard User profile
- [x] **B. Salesforce Platform license, Standard Platform User profile** ✅
- [ ] C. Salesforce Platform license, Standard User profile
- [ ] D. Salesforce license, Standard Platform User profile

**Answer:** B

> [!TIP]
>
> **Why:** Fumiko uses the Salesforce Platform license with the Standard Platform User profile. Aaron is the one with the Salesforce license and Standard User profile.

### Question 2

Which role is assigned to Aaron Hartzler?

- [ ] A. Customer Support, International
- [x] **B. Customer Support, North America** ✅
- [ ] C. Customer Support Manager
- [ ] D. No role

**Answer:** B

> [!TIP]
>
> **Why:** Aaron is US-based, so his role is Customer Support, North America. International is Fumiko's role.

### Question 3

Which locale settings apply to Fumiko Suzuki?

- [x] **A. Time zone Asia/Tokyo, locale Japanese (Japan), language Japanese** ✅
- [ ] B. Time zone Asia/Tokyo, locale English (US), language English
- [ ] C. Default US settings
- [ ] D. Time zone Pacific, language Japanese

**Answer:** A

> [!TIP]
>
> **Why:** Fumiko is based in Japan, so her time zone is (GMT +09:00) Japan Standard Time (Asia/Tokyo), her locale is Japanese (Japan) and her language is Japanese.

### Question 4

What must be true of a Salesforce username?

- [ ] A. It must match the email address
- [x] **B. It must be unique within Salesforce** ✅
- [ ] C. It must be the user's alias
- [ ] D. It must be the user's nickname

**Answer:** B

> [!TIP]
>
> **Why:** Usernames must be unique within Salesforce. Email addresses don't have to be unique, which is why the auto-populated username is replaced.

### Question 5

Which are valid parts of the username formula in this project? Select all that apply.

- [x] **A. User's first initial** ✅
- [x] **B. User's last name** ✅
- [x] **C. Your initials and favorite color followed by .com** ✅
- [ ] D. The user's profile name

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The formula is first initial + last name @ your initials + your favorite color + .com, such as ahartzler@DKorange.com. The profile name is not part of it.

### Question 6

Why verify your own email address in this unit?

- [ ] A. It's required to log in
- [x] **B. Salesforce requires a verified email to send emails through Salesforce, and a later step sends a test email** ✅
- [ ] C. It changes your profile
- [ ] D. It creates a new user

**Answer:** B

> [!TIP]
>
> **Why:** A verified email address is required to send emails to contacts or leads from Salesforce. You need it for the test email later in the project.

### Question 7

Which locale settings does Aaron Hartzler get?

- [ ] A. Japanese language and Tokyo time zone
- [x] **B. The default locale settings** ✅
- [ ] C. No locale settings
- [ ] D. Settings copied from Fumiko

**Answer:** B

> [!TIP]
>
> **Why:** The project tells you to stick with the default locale settings for the US-based Aaron.

### Question 8

Where do you start the verification of your email address?

- [x] **A. Setup > Users > click your name > click Verify next to your email address** ✅
- [ ] B. Setup > Profiles
- [ ] C. Setup > Roles
- [ ] D. The Trailhead Playground launch menu

**Answer:** A

> [!TIP]
>
> **Why:** From Setup, click Users and open your name to reach the Advanced User Details. There you click Verify, click OK, then follow the link in the email.

### Question 9

Why does the project recommend a brand-new Trailhead Playground?

- [ ] A. Existing orgs can't have users
- [x] **B. Using an existing org or playground can cause problems completing the badge** ✅
- [ ] C. It's faster to log in
- [ ] D. New playgrounds have no licenses

**Answer:** B

> [!TIP]
>
> **Why:** The source warns that an existing org or playground can cause problems completing the badge.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A, B, C |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Manage User Access](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit/manage-user-access)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize an Org to Support a New Business Unit**](../README.md) · [↪️ Next **2️⃣ Modify Objects**](../02-modify-objects/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
