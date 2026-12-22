# Create Chatter Groups

> [!NOTE]
>
> Section 5 of 5 · Project [Prepare Your Salesforce Org for Users](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users) · original page: [Create Chatter Groups](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/create-chatter-groups)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a short hands-on project (about 10 minutes) in which you create two Chatter groups for the fictional company AW Computing: a public All Sales group and a private All Support group. You post welcome messages to each group. You also post a training link about @mentions in the All Support group. Chatter groups let users communicate and share. They are either public or private, and that choice controls who can see content and who can join. The project finishes the customization work that began earlier in the badge: the support reps' home page, a list view for the Sales team, and the Chatter groups.

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [⬅️ Previous **4️⃣ Create a Unique Account List View**](../04-create-a-unique-account-list-view/README.md)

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

### 1. Public vs. private Chatter groups

- Chatter is a collaboration tool, and Chatter groups let users communicate and share.
- Public group: anyone can see and add posts, comments, and files. Anyone can join.
- Private group: only group members can see and add posts, comments, and files. People must ask the group's owner or managers to join.
- In this project, All Sales is Public and All Support is Private.

### 2. Creating the All Sales group

- Click the App Launcher, enter Chatter in the Search apps and items... box, and select the Salesforce Chatter app.
- Click the Groups tab, then click New.
- Group Name: `All Sales`. Description: `Collaboration space for all things related to Sales`. Access Type: Public.
- Click Save & Next. Skip the group photo by clicking Next. Skip adding members for now and click Done.
- In the Share an update... section, post `Welcome to the All Sales group, which replaces the All Sales email list.` and click Share.

### 3. Creating the All Support group

- On the Groups tab, click New.
- Group Name: `All Support`. Description: `Collaboration space for all things related to Support`. Access Type: Private.
- Click Save & Next, Next, then Done.
- Post `Welcome to the All Support group, which replaces the All Support email list.` in the Share an update... section and click Share.

### 4. Posting the @mention training link

- On the All Support group page, post: `Hi Support people! Here is some quick training on how to use the @mention feature, to bring another user or even an entire group into a Chatter conversation.`
- Press Enter to move the cursor to the next line, then add the link `https://help.salesforce.com/articleView?id=collab_add_mentioning_people.htm&type=5`.
- Do not add extra line breaks. Put the text first and the URL on the next line.
- Click Share.
- An @mention brings another user or an entire group into a Chatter conversation.

### 5. Wrap-up

- The project has a Challenge worth +100 points, checked in your own hands-on org.
- The project's work meets the AW Computing executives' requests: a customized support reps' home page, a unique Sales Team list view, and public and private Chatter groups.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Chatter | A Salesforce collaboration tool that lets users communicate and share. |
| Chatter group | A space in Chatter where users share posts, comments, and files. It is either public or private. |
| Public group | A group where anyone can see and add posts, comments, and files, and anyone can join. |
| Private group | A group where only members can see and add posts, comments, and files. People must ask the owner or managers to join. |
| @mention | A Chatter feature that brings another user or an entire group into a conversation. |
| App Launcher | The Salesforce menu used to find and open apps and items, such as the Salesforce Chatter app. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain the difference between public and private Chatter groups.
- [ ] Open Chatter via App Launcher and find the Groups tab.
- [ ] Create All Sales as a Public group with the given description.
- [ ] Create All Support as a Private group with the given description.
- [ ] Skip the photo and members when creating the groups.
- [ ] Post a welcome message in each group and click Share.
- [ ] Post the @mention text, then the link on the next line with no extra line breaks.
- [ ] Describe what an @mention does.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

In a public Chatter group, who can see and add posts, comments, and files?

- [ ] A. Only group members
- [x] **B. Anyone** ✅
- [ ] C. Only the group owner
- [ ] D. Only administrators

**Answer:** B

> [!TIP]
>
> **Why:** Public means anyone can see and add posts, comments, and files, and anyone can join. In a private group, only members can.

### Question 2

How does someone join a private Chatter group?

- [ ] A. They join automatically
- [ ] B. They click Join with no approval
- [x] **C. They ask the group's owner or managers** ✅
- [ ] D. They must be a system administrator

**Answer:** C

> [!TIP]
>
> **Why:** People must ask the owner or managers of a private group to join. Only public groups can be joined by anyone.

### Question 3

Which Access Type should the All Sales group use in this project?

- [ ] A. Private
- [x] **B. Public** ✅
- [ ] C. Unlisted
- [ ] D. Broadcast only

**Answer:** B

> [!TIP]
>
> **Why:** All Sales is created as a Public group. All Support is the Private one.

### Question 4

Which Access Type should the All Support group use?

- [ ] A. Public
- [x] **B. Private** ✅

**Answer:** B

> [!TIP]
>
> **Why:** All Support is created with the Private Access Type, so only members see its content.

### Question 5

Where do you start to create a Chatter group in this project?

- [ ] A. Setup > Users
- [x] **B. App Launcher > Salesforce Chatter app > Groups tab > New** ✅
- [ ] C. Home tab > New Group
- [ ] D. Lightning App Builder

**Answer:** B

> [!TIP]
>
> **Why:** Open the App Launcher, search for Chatter, select the Salesforce Chatter app, click the Groups tab, then click New.

### Question 6

After clicking Save & Next on the new group form, what do you do to finish creating All Sales?

- [ ] A. Upload a photo and add members
- [x] **B. Click Next to skip the photo, then click Done to skip adding members** ✅
- [ ] C. Click Share
- [ ] D. Click Cancel

**Answer:** B

> [!TIP]
>
> **Why:** The steps are to skip the group photo with Next and skip adding members with Done.

### Question 7

How should the @mention training link be added to the post in the All Support group?

- [ ] A. On the same line as the text, with a space
- [x] **B. On the next line after pressing Enter, with no extra line breaks** ✅
- [ ] C. In the group description
- [ ] D. In a comment on the welcome message

**Answer:** B

> [!TIP]
>
> **Why:** Post the text, press Enter to move to the next line, add the URL, and avoid extra line breaks. Then click Share.

### Question 8

What does an @mention do in Chatter?

- [ ] A. Deletes a post
- [x] **B. Brings another user or an entire group into a conversation** ✅
- [ ] C. Makes a group private
- [ ] D. Attaches a file

**Answer:** B

> [!TIP]
>
> **Why:** The @mention feature brings another user or even an entire group into a Chatter conversation.

### Question 9

Which of these are true of the groups created in this project? (Select all that apply.)

- [x] **A. All Sales is public** ✅
- [x] **B. All Support is private** ✅
- [x] **C. Both groups get welcome messages stating they replace an email list** ✅
- [ ] D. Both groups are created with members added during setup

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Members were skipped when creating the groups (Done without adding members), so the last option is false. The other three are true.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Chatter Groups](https://trailhead.salesforce.com/content/learn/projects/prepare-your-salesforce-org-for-users/create-chatter-groups)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Prepare Your Salesforce Org for Users**](../README.md) · [⬅️ Previous **4️⃣ Create a Unique Account List View**](../04-create-a-unique-account-list-view/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
