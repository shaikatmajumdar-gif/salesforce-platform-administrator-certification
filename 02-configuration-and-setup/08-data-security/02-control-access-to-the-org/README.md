# Control Access to the Org

> [!NOTE]
>
> Section 2 of 7 · Module [Data Security](https://trailhead.salesforce.com/content/learn/modules/data_security) · original page: [Control Access to the Org](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_org)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit covers the broadest level of Salesforce data security: controlling who can get into the org at all. You learn how users are identified (username, password, one profile), how to create and deactivate (freeze) users, how to set password policies, and how to limit where and when users can log in using trusted IP ranges, profile Login IP Ranges, and Login Hours. The hands-on challenge asks you to create an inactive user with the Minimum Access - Salesforce profile and the Salesforce user license, alias testuser, and a username containing testuser.

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **1️⃣ Overview of Data Security**](../01-overview-of-data-security/README.md) · [↪️ Next **3️⃣ Control Access to Objects**](../03-control-access-to-objects/README.md)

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

### 1. Learning objectives and why it matters

- You learn to create, view and manage users, set password policies, limit the IP addresses users can log in from, and limit the times users can log in.
- Allowing only employees who meet certain criteria to log in protects data at the broadest level. You do this by managing authorized users, setting password policies, and limiting when and where users can log in.
- This is the first of four levels of data access control. The other three are objects, fields and records.

### 2. Manage users

- Every user is identified by a username, a password and a single profile.
- The profile defines default settings such as login restrictions and password policies.
- Permission sets and permission set groups are assigned in addition to the profile. They determine what tasks users can perform, what data they see and what they can do with it.
- To view and manage users, go to Setup, enter Users in Quick Find and select Users. The list shows all users in the org.

### 3. Developer Edition org for the challenge

- The challenges need a special free Developer Edition org that contains sample data. It is designed for this badge and may not work for other badges.
- Sign up with an active email address and a unique username that looks like an email address (for example yourname@example.com). It does not need to be a valid email account.
- Click Sign me up, then click Verify Account in the activation email. Set your password and challenge question.
- Connect the org to Trailhead from the Challenge section: click the org name, click Connect Org, log in, click Allow, then click Yes! Save it.

### 4. Create a user

- Go to Setup, Users, then click New User. Click Add Multiple Users to add up to ten users at a time.
- Enter the name, email and a unique username in the form of an email address. By default the username is the same as the email address.
- Select a user license. The license determines which profiles are available. Then select a profile, which sets the user's default settings.
- Select the option to generate a new password and notify the user, then save. Salesforce auto-generates the password and notifies the user immediately.
- The minimum you need is username, alias and email, plus a role, license and profile. Users can later change or add to their own personal information.

### 5. Deactivate a user

- You can't delete a user. You can deactivate the account so the user can't log in.
- Deactivated users lose access to all records, including records shared with them individually and records shared with them as team members.
- You can still transfer their data to other users and view their names on the Users page.
- In Setup, go to Users. To freeze a user, click the username and click Freeze. Freezing blocks login. To deactivate, click Edit next to the name and clear the Active checkbox.
- In the challenge, the new user must be inactive.

### 6. Set password policy

- In Setup, search for and select Password Policies.
- You can set password length (longer is usually better, within reason) and complexity (alphabetic, numeric, uppercase, lowercase or special characters).
- You can set how many days a password is valid and how many failed login attempts are allowed before lockout.
- You can choose what to do about forgotten passwords and locked accounts. Click Save.
- User Password Expiration expires passwords for all users except those with the Password Never Expires permission.
- User Password Resets resets the password for specified users. An admin can also unlock a user locked out by too many failed attempts.
- Password policies can also be set at the profile level. Profile password policy settings override the org-wide policies for that profile's users.

### 7. Trusted IP ranges for the org

- The first time you log in, the IP address is cached in your browser. Logging in from a different IP address prompts you to verify your identity, typically with a verification code.
- Trusted IP ranges bypass this verification. For example, users in the office can log in without a code.
- Set them in Setup under Network Access: click New, enter the start and end of the range, and click Save.
- Users outside the range are not blocked. They just have to verify their identity with a code.

### 8. Restrict login by IP address using profiles

- By default Salesforce doesn't restrict login locations. Users can log in from any IP address.
- In Setup, go to Profiles, select a profile and click Login IP Ranges. Without the Enhanced Profile Interface, scroll to the Login IP Range related list. Click New, enter the start and end addresses, and save.
- Users with that profile who are outside the range can't log in. There are no verification codes. A user is either in or out.

### 9. Restrict login by time

- For each profile you can specify the hours when users can log in. For example, call center staff can be blocked evenings and weekends.
- In Setup, go to Profiles, click the profile and click Edit under Login Hours.
- Clear all times allows login at any time. To prohibit login on a specific day, set the start and end times to the same value.
- If users are logged in when their hours end, they can still view their current page but can't take further action.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Profile | Every user has exactly one. It defines default settings such as login restrictions (IP ranges, login hours) and password policies. |
| Permission set / permission set group | Assigned in addition to the profile. They determine the tasks users can perform and the data they can see and work with. |
| User license | Determines which profiles are available for a user. |
| Freeze | Stops a user from logging in without deleting the user. Users can't be deleted, only frozen or deactivated. |
| Trusted IP range | A range set under Network Access. Logins from it skip the identity verification code. Logins from outside it are still allowed but need a code. |
| Login IP Ranges | A profile setting. Users with that profile can't log in from outside the range. |
| Login Hours | A profile setting that limits when users with that profile can log in. |
| Password Never Expires | A permission that exempts a user from org-wide password expiration. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state that a user has a username, a password and a single profile, plus permission sets and permission set groups.
- [ ] I can create a user and use Add Multiple Users (up to ten).
- [ ] I know users can't be deleted, only frozen or deactivated, and what deactivation does to record access.
- [ ] I can name the password policy options and know profile policies override org-wide ones.
- [ ] I can explain the difference between trusted IP ranges (Network Access, verification code) and profile Login IP Ranges (hard block).
- [ ] I can set Login Hours and know what happens to users logged in when hours end.
- [ ] I know the challenge requirements: Minimum Access - Salesforce profile, Salesforce license, alias testuser, username containing testuser, inactive user.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What identifies every Salesforce user?

- [x] **A. Username, password and a single profile** ✅
- [ ] B. Username and multiple profiles
- [ ] C. Email and role only
- [ ] D. Alias and license only

**Answer:** A

> [!TIP]
>
> **Why:** Each user has a username, a password and exactly one profile. Extra access comes from permission sets and permission set groups, not extra profiles.

### Question 2

A user logs in from an IP address outside the trusted IP ranges defined under Network Access. What happens?

- [ ] A. Login is blocked
- [x] **B. They must verify their identity, typically with a verification code** ✅
- [ ] C. The password expires
- [ ] D. The account is frozen

**Answer:** B

> [!TIP]
>
> **Why:** Trusted IP ranges only bypass the verification step. Users outside them can still log in after verifying their identity.

### Question 3

A profile has a Login IP Range set. A user with that profile logs in from outside the range. What happens?

- [ ] A. They get a verification code
- [x] **B. They can't log in** ✅
- [ ] C. They can log in only during login hours
- [ ] D. They can log in with read-only access

**Answer:** B

> [!TIP]
>
> **Why:** Profile Login IP Ranges are strict: a user is in or out, with no verification codes.

### Question 4

Which statements about deactivating users are true?

- [ ] A. Users can be permanently deleted
- [x] **B. Deactivated users lose access to all records, including those shared with them individually** ✅
- [x] **C. You can still transfer their data to other users** ✅
- [ ] D. Their names disappear from the Users page

**Answer:** B, C

> [!TIP]
>
> **Why:** Users can't be deleted. Deactivated users lose record access, but their data can be transferred and their names stay visible on the Users page.

### Question 5

A user is logged in when their profile's login hours end. What happens?

- [ ] A. They're logged out immediately
- [ ] B. They can keep working normally
- [x] **C. They can view the current page but can't take further action** ✅
- [ ] D. Their account is deleted

**Answer:** C

> [!TIP]
>
> **Why:** Login hours end access to actions, not the displayed page.

### Question 6

Org-wide password policies and a profile's password policies conflict. Which wins for that profile's users?

- [ ] A. Org-wide policy
- [x] **B. Profile policy** ✅
- [ ] C. The stricter of the two always
- [ ] D. Permission set policy

**Answer:** B

> [!TIP]
>
> **Why:** Profile password policy settings override the org-wide password policies for that profile's users.

### Question 7

How many users can you add at once with Add Multiple Users?

- [ ] A. Up to 3
- [x] **B. Up to 10** ✅
- [ ] C. Up to 50
- [ ] D. Unlimited

**Answer:** B

> [!TIP]
>
> **Why:** The Add Multiple Users option lets you add up to ten users at a time.

### Question 8

Which setting determines which profiles are available when you create a user?

- [ ] A. Role
- [ ] B. Alias
- [x] **C. User license** ✅
- [ ] D. Username

**Answer:** C

> [!TIP]
>
> **Why:** The user license determines which profiles can be selected.

### Question 9

By default, how does Salesforce restrict login locations?

- [ ] A. Only the company's IP range is allowed
- [x] **B. It doesn't. Users can log in from any IP address unless you restrict it with profiles** ✅
- [ ] C. Only trusted IP ranges can log in
- [ ] D. Logins are limited to the first IP used

**Answer:** B

> [!TIP]
>
> **Why:** By default there are no location restrictions. You add them with profile Login IP Ranges.

### Question 10

Which users are NOT affected when you expire all passwords in the org?

- [x] **A. Users with the Password Never Expires permission** ✅
- [ ] B. Users with the System Administrator profile
- [ ] C. Frozen users only
- [ ] D. Users created that day

**Answer:** A

> [!TIP]
>
> **Why:** User Password Expiration applies to all users except those with the Password Never Expires permission.

### Question 11

How do you prohibit login on a specific day using Login Hours?

- [x] **A. Set start and end times to the same value** ✅
- [ ] B. Click Clear all times
- [ ] C. Delete the profile
- [ ] D. Set the end time to midnight

**Answer:** A

> [!TIP]
>
> **Why:** Setting the same start and end time blocks that day. Clear all times does the opposite and allows login at any time.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | B, C |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | C |
| 9 | B |
| 10 | A |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Control Access to the Org](https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_org)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Data Security**](../README.md) · [⬅️ Previous **1️⃣ Overview of Data Security**](../01-overview-of-data-security/README.md) · [↪️ Next **3️⃣ Control Access to Objects**](../03-control-access-to-objects/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
