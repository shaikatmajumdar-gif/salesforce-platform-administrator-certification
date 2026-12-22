# Protect Your Data in Salesforce

> [!NOTE]
>
> Study guide for the Trailhead project [Protect Your Data in Salesforce](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce) · 5 sections · 43 quiz questions · ~1 hr 5 mins · +500 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **9️⃣ Permission Set Groups**](../09-permission-set-groups/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Restrict Login Hours](01-restrict-login-hours/README.md) · 8 questions
   - This unit is a short hands-on project (about 10 minutes) set at AW Computing. The CEO, Jon Wiseman, wants to reduce the chance of unauthorized access to Salesforce data. You restrict when Support users can log in by setting login hours on the Support profile. Support users may log in only during standard office hours. All other users keep 24/7 access. The unit uses a brand-new Trailhead Playground. It ends with a Challenge worth +100 points. The wider project goes on to cover object access, the role hierarchy, sharing, teams and field-level access.
2. [2️⃣ Create New Users and Allow a User to Delete Accounts](02-create-new-users-and-allow-a-user-to-delete-accounts/README.md) · 9 questions
   - In this hands-on project scenario, the CEO wants delete permission limited to Executive Users and the Support team, while Noah Larkin, VP of Services, needs temporary permission to delete Accounts. This unit walks through the steps. You enable the Enhanced Profile User Interface and clone `Standard Platform User` into a profile with no Account delete. You then enable Login Access Policies and create users with that profile. Finally, you use a permission set to grant Account delete to one user and test it by logging in as that user. The core idea is to keep the base profile restrictive and add extra access to individual users with permission sets.
3. [3️⃣ Set Organization-Wide Defaults and Create a Role Hierarchy](03-set-organization-wide-defaults-and-create-a-role-hierarchy/README.md) · 10 questions
   - This unit is a hands-on project in which you build the data-access foundation for a recruiting scenario. You create three custom objects (Applicant, Interviewer and Position), add a `Status` picklist to Position, and set the organization-wide defaults (OWD) for those objects to Private. You then extend the role hierarchy with new roles under the VP of Services, Director of Direct Sales and SVP of Human Resources, and assign users to those roles. The scenario matters because Private defaults restrict record access, and the role hierarchy gives managers, directors and VPs access to the records owned by the people below them. The unit ends with a challenge worth 100 points that checks your work in your own hands-on org.
4. [4️⃣ Create Sharing Rules](04-create-sharing-rules/README.md) · 8 questions
   - This unit is a hands-on project in which you create sharing rules in Setup so that users who are not the record owner (or above the owner in the role hierarchy) can still get access to records. You build an criteria-based Opportunity rule for Accounts Receivable, owner-based rules for the Recruiter role on the Applicant, Interviewer and Position objects, a public group called VPs, and a criteria-based rule giving VPs Read Only access to open Positions. The project is not checked by Trailhead (you click Verify Step to proceed), and the next step sets up account teams.
5. [5️⃣ Set Up Account Teams](05-set-up-account-teams/README.md) · 8 questions
   - This unit walks you through setting up account teams in a Salesforce org for AW Computing. Selling is collaborative, so sales reps, sales engineers, customer support reps, and consulting reps all need access to the opportunities, cases, and contacts tied to the accounts they work on. You enable account teams, add two new team roles (Customer Support Rep and Sales Engineer), build a default account team in your own user settings, and then apply that default team to the Edge Communications account. The unit takes about 10 minutes and ends with a hands-on challenge worth 100 points. The wrap-up recaps the wider project: login hours and IP ranges, profiles and object access, the role hierarchy, and sharing rules.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Restrict Login Hours

- [ ] Explain why AW Computing wants to restrict Support users' login hours.
- [ ] Navigate to Setup > Profiles > Custom: Support Profile.
- [ ] Recall the hours: Mon-Fri 8:00 AM to 6:00 PM, Sat and Sun 12:00 AM to 12:00 AM.
- [ ] Remember that all other users keep 24/7 access.
- [ ] Remember to use a brand-new Trailhead Playground.
- [ ] Know that permission sets come in the next step of the project.

### Create New Users and Allow a User to Delete Accounts

- [ ] Enable the Enhanced Profile User Interface in User Management Settings
- [ ] Clone Standard Platform User and remove Delete on Accounts
- [ ] Enable Administrators Can Log in as Any User
- [ ] Create users with the Salesforce Platform license, the new profile and the right role, and set the license before the profile
- [ ] Free licenses by deactivating users
- [ ] Create the Delete Accounts permission set with a description and the Salesforce Platform type, and assign it to Noah Larkin
- [ ] Turn off Force relogin after Login-As-User and test by logging in as Noah
- [ ] Remember that permission sets add access on top of profiles

### Set Organization-Wide Defaults and Create a Role Hierarchy

- [ ] Create the Applicant, Interviewer and Position custom objects with Text record names, Allow Reports and Allow Search.
- [ ] Know when to select 'Starts with vowel sound'.
- [ ] Add a restricted `Status` picklist to Position with New, Open and Closed.
- [ ] Set OWD default internal access to Private for all three objects in Sharing Settings.
- [ ] Build the roles VP of Services, Accounts Receivable, Customer Support Director, Customer Support Rep, Sales Engineer and Recruiter under the correct parents.
- [ ] Assign Noah Larkin, Maya Lorrette, Amy Daniels, Ted Kim and yourself to the correct roles.
- [ ] Explain why the role hierarchy matters when OWDs are Private.

### Create Sharing Rules

- [ ] I can navigate to Sharing Settings and switch objects with the Manage sharing settings for picklist.
- [ ] I can configure the Opportunity rule: Won = True, Accounts Receivable, Read/Write.
- [ ] I can configure the Applicant and Interviewer rules: owned by Recruiter, share with Recruiter, Read Only.
- [ ] I can configure the Position rule: owned by Recruiter, share with Recruiter, Read/Write.
- [ ] I can create the VPs public group by selecting Roles and adding the VP roles.
- [ ] I can configure the open Positions rule: Status equals Open, share with VPs group, Read Only.
- [ ] I know the difference between owner-based and criteria-based rules.

### Set Up Account Teams

- [ ] I can enable account teams and select the Account Layout and Add to users' customized related lists checkboxes.
- [ ] I can add the Customer Support Rep and Sales Engineer team roles.
- [ ] I can create a default account team in Advanced User Details with Read/Write access.
- [ ] I can add the default team to Edge Communications with Add Default Team.
- [ ] I know how to add the Account Team related list to the page layout if it is missing.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Protect Your Data in Salesforce](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Configuration and Setup**](../README.md) · [⬅️ Previous **9️⃣ Permission Set Groups**](../09-permission-set-groups/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
