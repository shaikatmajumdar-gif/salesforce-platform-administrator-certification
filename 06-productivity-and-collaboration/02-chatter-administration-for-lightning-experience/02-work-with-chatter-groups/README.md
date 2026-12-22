# Work with Chatter Groups

> [!NOTE]
>
> Section 2 of 5 · Module [Chatter Administration for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter) · original page: [Work with Chatter Groups](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_groups)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Chatter groups, the main collaboration space in Chatter. You learn the four group types (public, private, unlisted and broadcast only), how to monitor engagement, and how to create a public group and a private group that allows customers. You also learn how to enable unlisted groups, add members and promote members to managers. Use this guide to revise the concepts, the setup steps and the details that the knowledge check and challenge rely on.

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Chatter**](../01-get-started-with-chatter/README.md) · [↪️ Next **3️⃣ Enable Feed Tracking**](../03-enable-feed-tracking/README.md)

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

### 1. Introduction to Groups

- Groups are the main collaboration space in Chatter. You can organize one around a project, a topic, a line of business or anything else.
- Members use the group feed to exchange information, process a decision, and ask and answer questions.
- Groups help users build, preserve and share knowledge and keep everyone aligned.

### 2. Group Types

- Public groups are visible and open to all employees. Anyone in the company can join, then post, comment and add files.
- Private groups are members-only. People must request to join. Only members can post, comment and add files. Non-members can see the group picture and description, but not the feed or files. If the group allows external users such as customers, the group owner or manager must invite them.
- Unlisted groups are invitation-only. They don't appear in list views or search results, and they're hidden from everyone except members. Only the owner and managers can invite people. An admin must enable the option to create them.
- Broadcast Only groups are for announcements. Only the owner and managers can post, but members can comment on those posts. Any type of group can be made broadcast only.
- Admins can rearrange the group layout to show or hide elements, such as the Broadcast Only option in the Create Group dialog. If a control is missing when you create a group, adjust it in Setup | Group Layouts.

### 3. Monitor Engagement

- All groups have an Engagement tab for monitoring group membership and activity over time.
- It shows how active the group is, the cadence of activity and the stability of membership.
- It also shows count summaries: members, posts, questions, unanswered questions, likes and comments.

### 4. Group Examples

- Create starter groups around common interests and functional teams, such as product groups, internal training, HR and facilities.
- All Company (public, internal facing) is for company-wide topics and announcements.
- [Project Name] Team (private) is for team collaboration, feedback and documents.
- Competitive (public, internal facing) connects customer-facing employees with competitive and product experts.
- Product Feedback (public) lets sales and service teams give client feedback to R&D and engineering.
- Marketing (private) is for campaign concepts, event details and ideas.
- Sales (public, internal facing) is for stories, strategies and tips.
- [Customer Name] Meetings (private) gathers the key players on a deal, for example 'Acme July Meeting'.
- [Department Name] Policies (broadcast, internal facing) broadcasts policies and invites feedback. Members can't post but can comment.

### 5. Enable Unlisted Groups

- Unlisted groups can't be found in search. You must be invited. They suit sensitive topics such as potential deals, compensation or individual performance.
- Creating unlisted groups is disabled by default. Enabling it requires the Manage Unlisted Groups permission.
- Steps: in Setup, enter Chatter Settings in Quick Find, open Chatter Settings and click Edit. Make sure Allow Records in Groups is selected (it's usually the default). Select 'I want to enable unlisted groups and understand that I may need to update Apex/Visualforce code in my organization'. Click Save.
- Allowing records in groups lets you associate records such as opportunities, accounts and cases with a group.

### 6. Create a Public Group

- Go to the Groups tab, or find Groups in the App Launcher, and click New.
- If groups are customized with record types, users see the Select the Type of Group dialog first.
- Enter a Name (the unit example is Volunteer Central) and a Description. Under Information you can add details with rich text formatting.
- After creation, the group email address appears under Group Email and in the right-hand column of the group page. People with access can use it to post to the group feed by email.
- Owner: a group can have only one owner but many managers, and owners and managers have the same privileges. You can keep yourself as owner.
- Member Count fills in after creation. Record Type shows the feed type chosen (for example Post or Question) if a choice was available.
- Archive: by default, groups are archived after 90 inactive days. Select Disable automatic archiving to prevent this. When a group is archived, members can't post or share files, but earlier posts, comments and files remain available. Mentioning a group (@group_name) doesn't count as activity and doesn't delay archiving. Owners, managers and users with Modify All Data can manually archive or change the archiving settings at any time.
- Set Access Type to Public. For this example leave Allow customers unchecked, and leave Broadcast Only unchecked if it's shown.
- Click Save & Next, upload an image and click Next. In Manage Members you can add people now or click Done and add them later.
- To change a group later, use Edit Group on the actions overflow menu. You can change the image, name, details and owner.

### 7. Create a Private Group with Customers

- Private groups suit project teams that share confidential information, and they can include external members such as customers or outside subject matter experts.
- Create it like a public group: open Groups, click New, then enter a name, description, details and owner.
- Select the Private access type and check Allow Customers. Then click Save & Next, Next, then Done.
- A group that allows customers shows the label Private with Customers under the group name. Always check for it and let it guide what you share.

### 8. Add and Promote Members

- To add members, open the group, use the actions menu in the group banner, select Manage Members, search for people in the Add Members dialog and click Add next to their names.
- To promote someone, open the Add Members dialog, search for the existing member and select Manager from the menu next to their name.
- Group managers can edit the group, manage membership and do other actions available to owners, which lets you share the management work.

### 9. Practice Environment and Resources

- Work in your Trailhead Playground so you don't change production data or post to your company's Chatter feed.
- Resources: Salesforce Help articles 'Collaborate in Chatter Groups' and 'Customize Groups'.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Chatter group | The main collaboration space in Chatter, where members share a feed to exchange information, make decisions, and ask and answer questions. |
| Public group | A group visible and open to all employees. Anyone can join, post, comment and add files. |
| Private group | A members-only group. People must request to join, and only members can see the feed and files or contribute. |
| Unlisted group | An invitation-only group that doesn't appear in list views or search results. It's hidden from everyone except members. |
| Broadcast Only group | A group where only the owner and managers can post. Members can comment on those posts. |
| Engagement tab | A tab on every group that shows membership and activity over time, plus counts of members, posts, questions, unanswered questions, likes and comments. |
| Manage Unlisted Groups | The permission needed to enable the creation of unlisted groups in Chatter Settings. |
| Allow Records in Groups | A Chatter Settings option that lets you associate records such as opportunities, accounts and cases with a group. |
| Group owner | The single person responsible for a group. A group has only one owner. Owners and managers have the same privileges. |
| Group manager | A member promoted to share management duties such as editing the group and managing membership. |
| Private with Customers | The label shown under the name of a private group that allows customers (external users) as members. |
| Automatic archiving | By default, groups are archived after 90 inactive days. Archived groups block new posts and files, but earlier content stays available. |
| Group Layouts | The Setup area where admins control which elements, such as Broadcast Only, appear when creating a group. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What type of Chatter group allows only group owners and managers to create new posts?

- [ ] A. Public
- [ ] B. Private
- [ ] C. Unlisted
- [x] **D. Broadcast** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Broadcast Only groups restrict posting to the owner and managers, while members can still comment. Public and private groups let members post, and unlisted groups are about invitation-only visibility.

### Question 2

Where can you view a Chatter group's engagement analytics?

- [ ] A. Group settings
- [ ] B. Group list views
- [x] **C. Engagement tab** ✅
- [ ] D. Analytics tab

**Answer:** C

> [!TIP]
>
> **Why:** All groups have an Engagement tab that shows membership and activity over time and count summaries. There's no Analytics tab for this purpose.

### Question 3

Which permission is required to enable unlisted groups in Chatter Settings?

- [ ] A. Modify All Data
- [x] **B. Manage Unlisted Groups** ✅
- [ ] C. Manage Chatter Groups
- [ ] D. Customize Application

**Answer:** B

> [!TIP]
>
> **Why:** The unit states you must have the Manage Unlisted Groups permission to enable unlisted groups.

### Question 4

By default, after how many inactive days is a Chatter group automatically archived?

- [ ] A. 30
- [ ] B. 60
- [x] **C. 90** ✅
- [ ] D. 180

**Answer:** C

> [!TIP]
>
> **Why:** Groups are archived after 90 inactive days by default. Select Disable automatic archiving to prevent it.

### Question 5

Which statements about unlisted groups are true? Select all that apply.

- [x] **A. They don't appear in list views or search results** ✅
- [x] **B. Only the owner and managers can invite people** ✅
- [ ] C. Anyone in the company can join them
- [ ] D. They're enabled by default

**Answer:** A, B

> [!TIP]
>
> **Why:** Unlisted groups are invitation-only and hidden from everyone except members, and only owners and managers can invite. They can't be freely joined, and creating them is disabled by default.

### Question 6

What label appears below the name of a private group that allows external users?

- [x] **A. Private with Customers** ✅
- [ ] B. External Group
- [ ] C. Customer Portal Group
- [ ] D. Broadcast with Customers

**Answer:** A

> [!TIP]
>
> **Why:** A private group that allows customers shows the label Private with Customers below the group name. It tells you to be careful about what you share.

### Question 7

How do you promote an existing member to group manager?

- [ ] A. Edit the group's record type
- [x] **B. Open the Add Members dialog, find the member and select Manager from the menu next to their name** ✅
- [ ] C. Change the group access type to Private
- [ ] D. Ask the member to click Join as Manager

**Answer:** B

> [!TIP]
>
> **Why:** Open Manage Members, search for the existing member and choose Manager from the menu beside their name.

### Question 8

Which are true of group ownership? Select all that apply.

- [x] **A. A group can have only one owner** ✅
- [x] **B. A group can have many managers** ✅
- [ ] C. Owners have more privileges than managers
- [x] **D. You can keep yourself as owner when creating a group** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** A group has one owner and can have many managers, and owners and managers have the same privileges. The creator can keep ownership.

### Question 9

When creating the private group with customers, which settings do you select?

- [ ] A. Public access type and Allow Customers
- [x] **B. Private access type and Allow Customers** ✅
- [ ] C. Private access type and Broadcast Only
- [ ] D. Unlisted access type and Allow Customers

**Answer:** B

> [!TIP]
>
> **Why:** Select the Private access type and check Allow Customers. Public groups can't include customers in this example.

### Question 10

What happens when a Chatter group is archived?

- [ ] A. All its posts and files are deleted
- [x] **B. Members can't post or share files, but earlier posts, comments and files remain available** ✅
- [ ] C. Members can still post but not comment
- [ ] D. The group becomes public

**Answer:** B

> [!TIP]
>
> **Why:** Archiving stops new posts and files but keeps previous content available for reference.

### Question 11

A control you expect, such as Broadcast Only, is missing when you create a group. Where can an admin adjust this?

- [x] **A. Setup | Group Layouts** ✅
- [ ] B. Setup | Chatter Settings only
- [ ] C. The Engagement tab
- [ ] D. The group email address

**Answer:** A

> [!TIP]
>
> **Why:** Admins control which elements appear in the group creation dialog through Group Layouts in Setup.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | A, B |
| 6 | A |
| 7 | B |
| 8 | A, B, D |
| 9 | B |
| 10 | B |
| 11 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Work with Chatter Groups](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_groups)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [⬅️ Previous **1️⃣ Get Started with Chatter**](../01-get-started-with-chatter/README.md) · [↪️ Next **3️⃣ Enable Feed Tracking**](../03-enable-feed-tracking/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
