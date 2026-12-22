# Enable Feed Tracking

> [!NOTE]
>
> Section 3 of 5 · Module [Chatter Administration for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter) · original page: [Enable Feed Tracking](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_feed_tracking)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains feed tracking in Salesforce Chatter. Feed tracking lets you choose record fields to follow, so that when a tracked field changes, a Chatter post is added to the record's feed. You learn which objects support it, which fields are tracked by default, how to enable it and pick up to 20 fields per object in Setup, how changes are bundled, and when old updates are deleted. The hands-on challenge is to enable feed tracking on the Task object and track Assigned To, Due Date, and Priority.

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [⬅️ Previous **2️⃣ Work with Chatter Groups**](../02-work-with-chatter-groups/README.md) · [↪️ Next **4️⃣ Approve Records from a Chatter Feed**](../04-approve-records-from-a-chatter-feed/README.md)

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

### 1. What feed tracking is

- Feed tracking lets you select record fields to follow. When a tracked field changes, a Chatter post appears on the record's feed.
- It makes changes to critical records easy to see at any time, for example a new account owner or a revised account name.
- Many records and fields are tracked by default, and you can add your own.

### 2. Objects that support feed tracking

- You can track fields on User, Group, Custom, and External objects.
- Supported standard objects: Account, Article Type, Asset, Campaign, Case, Contact, Contract, Dashboard, Event, Lead, Opportunity, Product, Report, Solution, and Task.
- In Lightning Experience, feed tracking must be enabled on an object for Chatter to be available to it. Group, Site, and User are the exceptions: Chatter is available to them whether or not feed tracking is enabled.

### 3. Fields tracked by default

- Accounts: Account Name, Account Owner.
- Cases: Case Owner, Priority.
- Groups: Allow Customers, Description, Access Type, Information, Information Title, Name, Owner.
- Contacts: Account Name, Contact Owner, Name.
- Leads: Lead Owner, Lead Status, Name.
- Opportunities: Amount, Close Date, Opportunity Name, Opportunity Owner, Stage.
- Users: About Me, Address, Email, Manager, Phone, Title.

### 4. Visibility and retention

- Sharing rules and field-level security affect who sees record changes in feeds. Users must be able to access a record to see notifications about its changes.
- Tracked field updates older than 45 days with no likes or comments are deleted automatically and no longer appear in the feed.
- If auditing is enabled for a tracked field, its field audit history is still available after the feed update is deleted.

### 5. Enabling and customizing feed tracking

- From Setup, enter `Feed Tracking` in the Quick Find box and click Feed Tracking.
- Select the object (for example Contact) from the list.
- Select Enable Feed Tracking. It is not enabled by default for all objects, so don't skip this step.
- Select up to 20 fields to track, then click Save. The number of tracked fields then shows to the right of the object.
- When a tracked field changes, the record feed gets a system message. Followers see it in the What I Follow feed when the filter is set to All Updates.
- Be selective and track only fields that matter to users, to reduce noise. Ask users which changes matter to them.

### 6. Bundles of feed tracked changes

- Feed tracked changes (FTCs) are bundled into a quick-reference list to save time and space.
- A bundle forms when at least three FTCs with the same parent ID occur within a specified time. The default is 1,440 minutes. New FTCs join the bundle if they occur within that time.
- To change the default time, contact Salesforce Customer Support.
- Bundles appear in the browser and the new Salesforce mobile app. In Salesforce for Android and iOS, they appear only in record feeds.
- When someone comments on a bundled FTC, it is removed from the bundle and shown on its own.
- FTCs without comments or likes are deleted and removed from the bundle after 45 days.
- If a bundle drops to two FTCs, it is preserved. If it drops to one, the bundle is deleted and the single FTC appears on its own.

### 7. Challenge

- Enable Feed Tracking on the Task object.
- Set up tracking for the Assigned To, Due Date, and Priority fields.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Feed tracking | A Chatter feature that posts to a record's feed when a selected field changes. |
| Feed tracked change (FTC) | A feed item created when a tracked field value changes. |
| Bundle | A collection of FTCs shown as a quick-reference list in a feed. It forms when at least three FTCs with the same parent ID occur within the specified time (default 1,440 minutes). |
| What I Follow feed | A feed that shows updates for records a user follows. Tracked changes appear when the filter is All Updates. |
| Field-level security | Settings that control field visibility. Along with sharing rules, they affect who sees record changes in feeds. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe feed tracking and what triggers a Chatter post.
- [ ] I know which objects support feed tracking.
- [ ] I know that Group, Site, and User have Chatter without feed tracking being enabled.
- [ ] I can enable feed tracking from Setup > Feed Tracking and choose up to 20 fields.
- [ ] I remember the default tracked fields for Account, Case, Contact, Lead, Opportunity, Group, and User.
- [ ] I know the bundling rules: three or more FTCs with the same parent ID within 1,440 minutes by default.
- [ ] I know the 45-day deletion rule and the audit history exception.
- [ ] I can enable Task feed tracking with Assigned To, Due Date, and Priority.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the maximum number of fields you can track per object?

- [ ] A. 5
- [ ] B. 10
- [x] **C. 20** ✅
- [ ] D. 50

**Answer:** C

> [!TIP]
>
> **Why:** You can select up to 20 fields per object to track. You should still be selective to reduce noise.

### Question 2

Where in Setup do you enable feed tracking?

- [x] **A. Quick Find > Feed Tracking** ✅
- [ ] B. Quick Find > Chatter Settings > Audit
- [ ] C. Object Manager > Page Layouts only
- [ ] D. Quick Find > Field History Tracking

**Answer:** A

> [!TIP]
>
> **Why:** From Setup, enter Feed Tracking in Quick Find and click Feed Tracking. Then select the object.

### Question 3

Which objects have Chatter available in Lightning Experience even if feed tracking isn't enabled for them?

- [ ] A. Account
- [x] **B. Group** ✅
- [x] **C. Site** ✅
- [x] **D. User** ✅
- [ ] E. Opportunity

**Answer:** B, C, D

> [!TIP]
>
> **Why:** Group, Site, and User are the exceptions. Other objects need feed tracking enabled for Chatter to be available.

### Question 4

After how long are tracked field updates with no likes or comments deleted automatically?

- [ ] A. 15 days
- [ ] B. 30 days
- [x] **C. 45 days** ✅
- [ ] D. 90 days

**Answer:** C

> [!TIP]
>
> **Why:** Tracked feed updates older than 45 days with no likes or comments are deleted automatically.

### Question 5

When are feed tracked changes bundled?

- [ ] A. When at least two FTCs with different parent IDs occur
- [x] **B. When at least three FTCs with the same parent ID occur within a specified time** ✅
- [ ] C. When any FTC is older than 45 days
- [ ] D. When a user comments on an FTC

**Answer:** B

> [!TIP]
>
> **Why:** A bundle forms when at least three FTCs share the same parent ID within the specified time. The default is 1,440 minutes.

### Question 6

What happens to a bundled FTC when someone comments on it?

- [ ] A. It is deleted
- [ ] B. It stays in the bundle
- [x] **C. It is removed from the bundle and shown on its own in the feed** ✅
- [ ] D. The whole bundle is deleted

**Answer:** C

> [!TIP]
>
> **Why:** A commented FTC is taken out of the bundle and placed on its own in the feed.

### Question 7

A bundle has three FTCs and one is deleted, leaving two. What happens?

- [ ] A. The bundle is deleted
- [x] **B. The bundle is preserved** ✅
- [ ] C. The remaining FTCs are deleted
- [ ] D. The bundle is moved to the Group feed

**Answer:** B

> [!TIP]
>
> **Why:** A bundle that drops to two FTCs is preserved. It is deleted only when it drops to one, and that single FTC then appears on its own.

### Question 8

Which fields are tracked by default for Opportunities?

- [x] **A. Amount, Close Date, Opportunity Name, Opportunity Owner, Stage** ✅
- [ ] B. Account Name and Account Owner only
- [ ] C. Lead Owner, Lead Status, Name
- [ ] D. Case Owner and Priority

**Answer:** A

> [!TIP]
>
> **Why:** Opportunity defaults are Amount, Close Date, Opportunity Name, Opportunity Owner, and Stage. The other lists belong to Account, Lead, and Case.

### Question 9

A tracked field on a record changes. Who sees the change in their feed?

- [ ] A. Every user in the org
- [x] **B. Only users who can access the record** ✅
- [ ] C. Only the record owner
- [ ] D. Only system administrators

**Answer:** B

> [!TIP]
>
> **Why:** Sharing rules and field-level security apply. Users must be able to access the record to see notifications about its changes.

### Question 10

The tracked update is deleted after 45 days, but field auditing was enabled on the tracked field. What is true?

- [ ] A. The audit history is also deleted
- [x] **B. The tracking field audit history is still available** ✅
- [ ] C. The update remains in the feed
- [ ] D. Auditing is disabled automatically

**Answer:** B

> [!TIP]
>
> **Why:** The feed update disappears, but if auditing is enabled for the field, the field audit history remains available.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | B, C, D |
| 4 | C |
| 5 | B |
| 6 | C |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Enable Feed Tracking](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_feed_tracking)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [⬅️ Previous **2️⃣ Work with Chatter Groups**](../02-work-with-chatter-groups/README.md) · [↪️ Next **4️⃣ Approve Records from a Chatter Feed**](../04-approve-records-from-a-chatter-feed/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
