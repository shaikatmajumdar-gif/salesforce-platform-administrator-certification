# Chatter Administration for Lightning Experience

> [!NOTE]
>
> Study guide for the Trailhead module [Chatter Administration for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter) · 5 sections · 52 quiz questions · ~1 hr 5 mins · +1,300 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Productivity and Collaboration**](../README.md) · [⬅️ Previous **1️⃣ Activities: Tasks, Events, and Calendars**](../01-activities-tasks-events-and-calendars/README.md) · [↪️ Next **3️⃣ AgentExchange Basics**](../03-agentexchange-basics/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Get Started with Chatter](01-get-started-with-chatter/README.md) · 11 questions
   - This unit refreshes what Chatter is and shows an admin where its main features and settings live. It covers how to reach Chatter, the elements of the Chatter publisher and feed, who can delete posts, how to turn on Chatter email notifications on the Email Settings page, and what each section of Chatter Settings does when you enable or disable it. The recurring theme is adoption. Give users useful collaboration features, and help them avoid email overload by recommending notifications only for @mentions.
2. [2️⃣ Work with Chatter Groups](02-work-with-chatter-groups/README.md) · 11 questions
   - This unit introduces Chatter groups, the main collaboration space in Chatter. You learn the four group types (public, private, unlisted and broadcast only), how to monitor engagement, and how to create a public group and a private group that allows customers. You also learn how to enable unlisted groups, add members and promote members to managers. Use this guide to revise the concepts, the setup steps and the details that the knowledge check and challenge rely on.
3. [3️⃣ Enable Feed Tracking](03-enable-feed-tracking/README.md) · 10 questions
   - This unit explains feed tracking in Salesforce Chatter. Feed tracking lets you choose record fields to follow, so that when a tracked field changes, a Chatter post is added to the record's feed. You learn which objects support it, which fields are tracked by default, how to enable it and pick up to 20 fields per object in Setup, how changes are bundled, and when old updates are deleted. The hands-on challenge is to enable feed tracking on the Task object and track Assigned To, Due Date, and Priority.
4. [4️⃣ Approve Records from a Chatter Feed](04-approve-records-from-a-chatter-feed/README.md) · 10 questions
   - This unit shows how to let approvers handle approval requests as Chatter posts. Approvals in Chatter depend on both Chatter and Approvals, so setup has several steps. First, enable approval posts in Chatter Settings. Second, create a post template that standardizes the record data shown in each post. Third, create and activate an approval process, here with the Jump Start Wizard. Fourth, enable feed tracking on each object that has an approval process. The unit's example uses the Account object, and the hands-on challenge asks you to build an Opportunity post template.
5. [5️⃣ Develop a Rollout Strategy](05-develop-a-rollout-strategy/README.md) · 10 questions
   - This unit explains how to plan a Chatter rollout. You identify champions (Executive Sponsor, Evangelist, Community Manager), choose high-impact use cases, build a communication plan and schedule, publish rules of engagement (Chattiquette), and measure results. It also covers deciding between enabling Chatter for everyone at once and a profile-based deployment, and the basic steps for a profile-based rollout. Chatter is intuitive, so user training is rarely needed. Even so, the cultural shift needs champions and a clear launch plan.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Get Started with Chatter

- [ ] I can find Chatter from the tab, the overflow menu or the App Launcher (search Salesforce Chatter).
- [ ] I can list the elements of the Chatter publisher.
- [ ] I know who can delete posts and comments, and that FTCs are generated posts.
- [ ] I can enable Chatter email notifications from the Email Settings page and name each option there.
- [ ] I know that Salesforce recommends notifying users only when they're @mentioned.
- [ ] I can open Chatter Settings from Setup and explain what each section does when enabled or disabled.
- [ ] I remember the specifics: drafts save every seven seconds (posts only), up to three pinned posts, and unlisted groups are invitation only.
- [ ] I know that removing Chatter in Salesforce Classic also removes global search, but not in Lightning Experience.

### Work with Chatter Groups

- [ ] I can describe the four group types: public, private, unlisted and broadcast only.
- [ ] I know that only the owner and managers can post in a broadcast only group, and that members can comment.
- [ ] I know that the Engagement tab shows membership and activity analytics.
- [ ] I can enable unlisted groups: Chatter Settings, Edit, select the checkbox, Save, with the Manage Unlisted Groups permission.
- [ ] I know that Allow Records in Groups lets you associate records such as opportunities, accounts and cases.
- [ ] I can create a public group: Groups tab, New, name and description, Public access type, upload an image, add members.
- [ ] I can create a private group with customers by selecting Private and Allow Customers, and I know the Private with Customers label.
- [ ] I know that groups archive after 90 inactive days by default, what archiving does, and who can change it.
- [ ] I know that a group has one owner and many managers, and how to promote a member to manager.
- [ ] I know that Group Layouts in Setup control which elements show when creating a group.

### Enable Feed Tracking

- [ ] I can describe feed tracking and what triggers a Chatter post.
- [ ] I know which objects support feed tracking.
- [ ] I know that Group, Site, and User have Chatter without feed tracking being enabled.
- [ ] I can enable feed tracking from Setup > Feed Tracking and choose up to 20 fields.
- [ ] I remember the default tracked fields for Account, Case, Contact, Lead, Opportunity, Group, and User.
- [ ] I know the bundling rules: three or more FTCs with the same parent ID within 1,440 minutes by default.
- [ ] I know the 45-day deletion rule and the audit history exception.
- [ ] I can enable Task feed tracking with Assigned To, Due Date, and Priority.

### Approve Records from a Chatter Feed

- [ ] I can list the five recommended steps for setting up Approvals in Chatter.
- [ ] I can enable Allow Approvals in Chatter Settings.
- [ ] I know that creating a post template requires the Customize Application permission.
- [ ] I can create a post template: select the object, name it, select Default, choose fields, and put text-heavy fields at the bottom.
- [ ] I can create an approval process with the Jump Start Wizard, including the entry criteria and approver assignment.
- [ ] I know the difference between FIRST response and UNANIMOUS approval.
- [ ] I remember to activate the approval process and enable feed tracking on the object.
- [ ] I know where approval posts appear and what happens when a user opts out.
- [ ] I know the settings for the Opportunity Approvals challenge.

### Develop a Rollout Strategy

- [ ] List the three champion roles and what each does.
- [ ] Explain the one-post-a-day guideline for the Executive Sponsor.
- [ ] Name sample Chatter use cases and how to prioritize them (high impact, easy implementation).
- [ ] Recall the sample communication schedule from 12 weeks prior to go-live.
- [ ] Explain when to avoid launching and why after hours is best.
- [ ] Describe who can be mentioned depending on where you post.
- [ ] Name the tools for measuring results and who can install them.
- [ ] State when to choose a profile-based deployment and outline its steps.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Chatter Administration for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Productivity and Collaboration**](../README.md) · [⬅️ Previous **1️⃣ Activities: Tasks, Events, and Calendars**](../01-activities-tasks-events-and-calendars/README.md) · [↪️ Next **3️⃣ AgentExchange Basics**](../03-agentexchange-basics/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
