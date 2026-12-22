# Get Started with Chatter

> [!NOTE]
>
> Section 1 of 5 · Module [Chatter Administration for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter) · original page: [Get Started with Chatter](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_intro)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit refreshes what Chatter is and shows an admin where its main features and settings live. It covers how to reach Chatter, the elements of the Chatter publisher and feed, who can delete posts, how to turn on Chatter email notifications on the Email Settings page, and what each section of Chatter Settings does when you enable or disable it. The recurring theme is adoption. Give users useful collaboration features, and help them avoid email overload by recommending notifications only for @mentions.

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [↪️ Next **2️⃣ Work with Chatter Groups**](../02-work-with-chatter-groups/README.md)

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

### 1. Navigating to Chatter

- Click the Chatter tab, or the Chatter option on the overflow menu, to reach Chatter features.
- If you can't see the tab or the option, open the App Launcher, search for Salesforce Chatter, and click it.
- For a full understanding of Chatter in Lightning Experience, start with the module Chatter for Lightning Experience.

### 2. Chatter feeds and the publisher

- A Chatter feed combines the Chatter publisher with the posts, polls, questions, comments and other objects added through the publisher.
- Use the publisher to write a post, ask a question or create a poll. You can also make other actions available to users through Setup.
- Typical publisher elements: Post, Poll and Question tabs; font styles (including remove styles); list styles; inline image; inline hyperlink; emoji selector; @Mention action; Add file action; link-to-record prompt.
- Copying inline images from external sources and pasting them into the editor isn't supported. Hyperlinking inline images isn't supported.
- For hyperlinks, highlight the link text before clicking the hyperlink icon. If the URL gives an error, check that it starts with http:// or https://, that the hostname and file name are correct, and that it doesn't point to a localhost domain.
- The link-to-record feature lists records you've recently viewed. If the record you want isn't listed, visit the record and try again.

### 3. Working with posts and who can delete

- Depending on your Chatter setup, anyone with access to a post can comment on it, like it and share it. They can also bookmark or mute it.
- The author and some permitted users can edit and delete a post.
- People can delete their own posts. Under most circumstances they can't delete other people's posts or generated posts, such as a post about a changed field on an account.
- System-generated posts about record updates are called Feed Tracked Changes (FTCs).
- The person who posted, the group owner, a group manager, and anyone with the Modify All Data permission can delete a post. The same people can delete a comment on the post.

### 4. Enabling Chatter email notifications

- When email notifications are enabled, users receive emails about new posts, comments and other changes.
- Users can keep the default notifications you set up, or override them. They control whether they get emails, which changes trigger emails and how often emails arrive.
- Too many notification emails can be a barrier to adoption, so tell users how to control the amount of email they receive.
- Salesforce recommends that users be notified only when they're @mentioned in a post or comment (or, per the knowledge check, when someone posts to their profile).
- To set this up, go to Setup, enter Email Settings in Quick Find and click Email Settings. This is the Chatter Email Settings page.
- Allow Emails turns on Chatter email notifications for all users.
- Allow Email Replies lets users post replies to email notifications in Chatter.
- Allow Posts via Email lets users post to groups through email.
- Allow Attachments via Email lets users include attachments when they post to a group by email.
- Show mobile app download badges adds App Store and Google Play badges for the Salesforce app to all Chatter email notifications from your internal org, which helps mobile adoption.
- Under Sender, enter the name and email address for your org's Chatter email account.
- Under Branding, provide an email-sized image such as your logo, and a footer with your company address. The footer appears in every email.
- Click Save.

### 5. Chatter Settings: where to find them and the core toggles

- To open them, go to Setup, enter Chatter in Quick Find and click Chatter Settings.
- Chatter Settings (main toggle) turns Chatter on or off for the org. If you remove Chatter in Salesforce Classic, global search is also removed. If you remove it in Lightning Experience, global search remains available.
- Groups controls three options. Allow Group Archiving provides the option to archive a group. Allow Records in Groups adds add-record actions and shows related records in the group detail view. Enable Unlisted Groups allows private groups that aren't on the group list page, with membership by invitation only.
- Disabling Allow Group Archiving removes the Disable automatic archiving setting from the New Group dialog. Disabling Allow Records in Groups prevents record creation and removes the Records section from the group detail page. Disabling Enable Unlisted Groups prevents unlisted groups.
- Draft Posts adds the My Drafts feed to the Chatter page and saves posts being drafted every seven seconds. The draft is removed from My Drafts when the user posts it. Only posts are saved as drafts. Questions and polls are not. Disabling it hides My Drafts and stops saving drafts.
- Rich Link Previews in Feed converts links into embedded videos, images and article previews. Larger images are truncated with a More link. Disabling it shows plain links.
- Emoji in Feed converts keyboard characters such as :) into emoji.
- Out of Office adds a control to user profile pages for a personal out-of-office message. The message appears anywhere the user's name appears in the org.

### 6. Chatter Settings: access, invitations and editing

- Topics lets guest users and authenticated external users view topics in Salesforce Sites and portals. Salesforce turned this off for portals created before Summer '13 for increased security of topic names. To enable it, go to Setup | Chatter Settings and select Allow topics in Salesforce Sites and Portals.
- Approval Posts lets approval requests appear in a user's feed. Disabling it keeps them out of the feed.
- Coworker Invitations lets licensed users invite unlicensed coworkers to Chatter. Invitees see only profiles, files and groups. They can't see object details unless granted a full Salesforce license.
- Customer Invitations lets licensed users invite customers (including people outside your email domains) to private groups that the licensed user owns or manages. Invited customers see information only in the groups they're invited to, and interact only with members of those groups.
- Actions in the Publisher is a legacy setting that has no application in Lightning Experience.
- Recommendations in the Feed automatically posts recommendations for using the Salesforce Today app in users' feeds.
- Post and Comment Modification lets certain users edit feed posts and comments: the author, the owner of the record posted or commented on, and the Chatter or community moderator. Disabling it prevents everyone from editing.
- Rich Text Posts makes the publisher a rich text editor that supports text formats, inline images, hyperlinks and, when enabled for the org, code snippets. Disabling it gives a plain text editor.
- Pin Posts in Feeds makes post pinning available to communities and the internal org. First enable the setting, then assign the pin permission through profiles or permission sets. Users can then pin up to three posts to the top of the Topics and group feeds they can access.
- Case Feed Timestamps lets you choose relative (for example 10 minutes ago, Just now, 2 hours ago) or absolute (for example Feb 18, 2020, 2:29 PM) time stamps in Case feeds. In a feed item's detail view the time stamp is always relative. With relative time, users can hover to see the absolute date and time.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Chatter | A Salesforce collaboration tool that helps users work efficiently across the organization regardless of role or location. |
| Chatter publisher | The area of the feed used to write a post, ask a question or create a poll, and to take other actions you make available through Setup. |
| Feed Tracked Change (FTC) | A system-generated post about a record update, such as a changed field on an account. Most users can't delete these. |
| Chatter Email Settings | The Setup page (Quick Find: Email Settings) where you allow Chatter emails, replies, posts and attachments via email, and set the sender and branding. |
| Chatter Settings | The Setup page (Quick Find: Chatter) that controls Chatter features for the org, such as groups, drafts, link previews and invitations. |
| Unlisted group | A private group that isn't on the group list page. Membership is by invitation only. |
| My Drafts | A feed added to the Chatter page by the Draft Posts setting. It holds posts auto-saved every seven seconds. |
| Pin post | A permission-based feature that lets users pin up to three posts to the top of Topics and group feeds. |
| Coworker invitation | A feature that lets licensed users invite unlicensed coworkers to Chatter. Invitees see only profiles, files and groups. |
| Modify All Data | A permission that lets a user delete any post or comment, among other things. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can find Chatter from the tab, the overflow menu or the App Launcher (search Salesforce Chatter).
- [ ] I can list the elements of the Chatter publisher.
- [ ] I know who can delete posts and comments, and that FTCs are generated posts.
- [ ] I can enable Chatter email notifications from the Email Settings page and name each option there.
- [ ] I know that Salesforce recommends notifying users only when they're @mentioned.
- [ ] I can open Chatter Settings from Setup and explain what each section does when enabled or disabled.
- [ ] I remember the specifics: drafts save every seven seconds (posts only), up to three pinned posts, and unlisted groups are invitation only.
- [ ] I know that removing Chatter in Salesforce Classic also removes global search, but not in Lightning Experience.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is Chatter?

- [ ] A. Chatter is an application used to conduct voice and video conferences in Salesforce.
- [x] **B. It is a Salesforce collaboration tool to help your users work efficiently across your organization regardless of role or location.** ✅
- [ ] C. It is a collaboration tool used to communicate with only the members of your local team.
- [ ] D. It is an enterprise-class collaboration for cats.

**Answer:** B

> [!TIP]
>
> **Why:** Chatter is Salesforce's collaboration tool that helps users work efficiently across the organization regardless of role or location. It isn't a voice/video conferencing app, it isn't limited to a local team, and the cat option is a joke.

### Question 2

To help your users stay on top of important discussions without becoming overwhelmed by too much email, Salesforce recommends notifying a user:

- [ ] A. When someone posts.
- [ ] B. When someone comments.
- [ ] C. When someone changes their profile.
- [x] **D. When someone mentions them in a post or a comment or posts to their profile.** ✅

**Answer:** D

> [!TIP]
>
> **Why:** Notifying only on direct mentions (or posts to the user's profile) keeps the emails relevant. Notifying on every post or comment is what causes email overload, which is a barrier to adoption. Profile changes aren't an important discussion.

### Question 3

Which Chatter Email Settings option lets users post to groups through email?

- [ ] A. Allow Emails
- [ ] B. Allow Email Replies
- [x] **C. Allow Posts via Email** ✅
- [ ] D. Allow Attachments via Email

**Answer:** C

> [!TIP]
>
> **Why:** Allow Posts via Email lets users post to groups by email. Allow Emails turns on notifications, Allow Email Replies lets users reply to notifications into Chatter, and Allow Attachments via Email only covers attachments on those group posts.

### Question 4

Which of the following can delete a post in Chatter? Select all that apply.

- [x] **A. The person who posted** ✅
- [x] **B. The group owner** ✅
- [x] **C. A group manager** ✅
- [x] **D. Anyone with the Modify All Data permission** ✅
- [ ] E. Any user who can see the post

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** The author, the group owner, a group manager and users with Modify All Data can delete a post. Under most circumstances, people can't delete other people's posts just because they can see them.

### Question 5

What are Feed Tracked Changes (FTCs)?

- [ ] A. Posts users save as drafts
- [x] **B. System-generated posts about record updates, such as a changed field on an account** ✅
- [ ] C. Hyperlinks added through the publisher
- [ ] D. Polls that users have edited

**Answer:** B

> [!TIP]
>
> **Why:** FTCs are system-generated posts about record updates. They are generated posts, so most users can't delete them.

### Question 6

How does the Draft Posts setting behave when enabled?

- [ ] A. It saves posts, questions and polls every seven seconds.
- [x] **B. It saves posts only, every seven seconds, and shows them in a My Drafts feed.** ✅
- [ ] C. It saves posts only when the user clicks Save Draft.
- [ ] D. It saves posts every seven minutes.

**Answer:** B

> [!TIP]
>
> **Why:** Draft Posts adds the My Drafts feed and automatically saves posts every seven seconds. Questions and polls are not saved as drafts. Once the user posts, the draft is removed from My Drafts.

### Question 7

After enabling the Pin Posts in Feeds setting, what must you do before users can pin posts, and how many posts can a user pin?

- [ ] A. Nothing more. Users can pin up to 10 posts.
- [x] **B. Assign the pin permission through profiles or permission sets. Users can pin up to three posts.** ✅
- [ ] C. Assign the pin permission through profiles or permission sets. Users can pin up to one post.
- [ ] D. Enable Rich Text Posts. Users can pin up to three posts.

**Answer:** B

> [!TIP]
>
> **Why:** The setting only makes the permission available. You then assign it through profiles or permission sets. Users can pin up to three posts to the top of the Topics and group feeds they can access.

### Question 8

What is true of unlisted groups?

- [ ] A. They are public groups hidden from search.
- [x] **B. They are private groups not shown on the group list page, and membership is by invitation only.** ✅
- [ ] C. They are archived groups.
- [ ] D. They can only be created by users with Modify All Data.

**Answer:** B

> [!TIP]
>
> **Why:** With Enable Unlisted Groups on, users can create private groups not included on the group list page, with membership by invitation only. If you disable it, unlisted groups can't be created.

### Question 9

What can an unlicensed coworker who accepts a Chatter coworker invitation see?

- [ ] A. All object details in the org
- [x] **B. Only profiles, files and groups** ✅
- [ ] C. Only Case records
- [ ] D. Only the My Drafts feed

**Answer:** B

> [!TIP]
>
> **Why:** Invited unlicensed coworkers see only profiles, files and groups. They can't see object details unless you grant them a full Salesforce license.

### Question 10

What happens to global search if you remove Chatter?

- [ ] A. Global search is removed in both Salesforce Classic and Lightning Experience.
- [x] **B. Global search is removed in Salesforce Classic, but remains available in Lightning Experience.** ✅
- [ ] C. Global search is removed in Lightning Experience, but remains in Salesforce Classic.
- [ ] D. Global search is never affected.

**Answer:** B

> [!TIP]
>
> **Why:** Removing Chatter in Salesforce Classic also removes global search. In Lightning Experience, global search remains available.

### Question 11

A user's hyperlink URL in the publisher returns an error. Which checks apply? Select all that apply.

- [x] **A. The URL starts with http:// or https://.** ✅
- [x] **B. The hostname and file name are correct.** ✅
- [x] **C. The URL doesn't point to a localhost domain.** ✅
- [ ] D. The URL must be linked to an inline image.

**Answer:** A, B, C

> [!TIP]
>
> **Why:** These are the three syntax checks given. Hyperlinking inline images isn't supported, so the last option is wrong.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | C |
| 4 | A, B, C, D |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | B |
| 11 | A, B, C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started with Chatter](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_intro)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [↪️ Next **2️⃣ Work with Chatter Groups**](../02-work-with-chatter-groups/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
