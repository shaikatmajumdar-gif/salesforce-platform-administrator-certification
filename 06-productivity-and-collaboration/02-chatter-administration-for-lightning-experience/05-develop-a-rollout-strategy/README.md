# Develop a Rollout Strategy

> [!NOTE]
>
> Section 5 of 5 · Module [Chatter Administration for Lightning Experience](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter) · original page: [Develop a Rollout Strategy](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_adoption)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to plan a Chatter rollout. You identify champions (Executive Sponsor, Evangelist, Community Manager), choose high-impact use cases, build a communication plan and schedule, publish rules of engagement (Chattiquette), and measure results. It also covers deciding between enabling Chatter for everyone at once and a profile-based deployment, and the basic steps for a profile-based rollout. Chatter is intuitive, so user training is rarely needed. Even so, the cultural shift needs champions and a clear launch plan.

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [⬅️ Previous **4️⃣ Approve Records from a Chatter Feed**](../04-approve-records-from-a-chatter-feed/README.md)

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

### 1. Deployment strategy basics

- Chatter is intuitive, so extensive user training is usually unnecessary. For many companies it is a cultural shift that needs champions at all levels.
- Do not skip these steps: identify champions, identify use cases, create a communication plan, communicate Chattiquette, and measure results.
- Learning objectives: identify top-priority Chatter use cases, put together a launch plan, and decide between a rollout to all users and a profile-based rollout.

### 2. Identify champions

- Executive Sponsor: at least one executive who believes in social collaboration and invests time in it. A good guideline is one post a day, because when the sponsor posts, others follow.
- Evangelist: knowledgeable users who already love social collaboration. They answer questions, encourage nervous users, create and manage groups, and curate content. Recognize them formally.
- Community Manager: curates quality content (helpful files, industry news links or videos, event posts, company announcements) and drives engagement strategically. They measure results, work with evangelists, and run adoption programs after the initial rollout.
- In smaller companies one person can fill multiple roles.
- Make champions publicly known, for example with specially branded profile photos for the Executive Sponsor, Community Manager, and Evangelists.

### 3. Identify use cases

- Bring business users together at the start of the project to brainstorm which processes can move into Chatter.
- Sample use cases: an All-Hands group (especially for distributed or remote teams), a #CorporateGoals topic such as #givingback, quick polls to gauge reaction to a directive, a Competitive Strategy group, and an Event Planning group that can include external vendors.
- Getting started: work with the Executive Sponsor on company-wide use cases, with the deployment team, and with each department.
- Prioritize use cases with high impact and easy implementation.
- Involving teams eases adoption and gives them value right away.

### 4. Create a communication plan

- Create marketing content such as emails and videos. Consider swag or a launch party to build excitement. A 'picture day' photo booth adds a sense of play, and employees can use the photos in their Chatter profiles.
- Choose the launch date carefully. Avoid holidays and busy times, such as the last day of the sales month. Turning on Chatter after hours is a best practice.
- Sample schedule: 12 weeks prior, project announced with an email from the Executive Sponsor. 8 weeks, email drip #1. 6 weeks, Evangelists and Community Manager announced. 4 weeks, drip #2. 2 weeks, drip #3. 1 week, email from the company President, training sessions and videos, and picture day. 1 day, flyers with final instructions and where to get help. Go-live day, first Chatter post from the CEO, launch party, and distribution of picture day photos.

### 5. Chattiquette

- Chattiquette is the set of rules of engagement. It helps users stay on topic and get the most value from Chatter.
- Publish the guidelines in a public place, such as an all-company Chatter group.
- Use mentions thoughtfully, so a mention triggers a less frequent and more meaningful notification.
- Where you post determines who you can mention. On a person's profile, anyone with access to that person. On a public group, anyone with access to the group. On a private or unlisted group, only group members (users with privileges such as Manage Unlisted Groups or Modify Unlisted Groups can also see the post). On a record detail page, anyone with access to the record.
- Executive Sponsors and leaders should set the example. The Community Manager identifies users who need guidance.

### 6. Measure results

- Download Salesforce Chatter Dashboards from AppExchange so the Community Manager can monitor the overall health of adoption.
- The Community Manager can run surveys, using Chatter polls or focus groups, to gauge response and prioritize future work.
- Follow Anything is a record page component to follow, unfollow, and view record feeds.
- Chatter Unfollow Rules automatically unfollows records that meet criteria, such as closed cases or opportunities. This helps users avoid the 500 follow limit.
- Only system administrators can install apps or components, so ask your admin if you cannot.

### 7. Set up Chatter and profile-based deployment

- For orgs created after June 22, 2010, Chatter is enabled for all users by default.
- Salesforce recommends deploying to everyone at the same time. Consider a profile-based deployment if the org is large (controlled department-by-department rollout) or if regulatory constraints require restricting access by role or profile.
- In a profile-based deployment, only users with the required profile or permission set get Chatter access.
- Steps: ask Salesforce to enable profile-based deployment of Chatter for your org. Determine which users can best use Chatter. Review and modify custom profiles and permission sets (for example, check the Enable Chatter permission). Then turn on Chatter: from Setup, enter Chatter Settings in Quick Find, select Chatter Settings, click Edit, select Enable under Chatter Settings, and click Save.
- Related resources: Salesforce Help 'Profile-Based Chatter Rollout Overview' and the Trailhead 'Overview of Data Security'.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Executive Sponsor | An executive who believes in social collaboration and models use by posting, ideally about once a day. |
| Evangelist | A knowledgeable, enthusiastic user formally recognized to answer questions, encourage others, manage groups, and curate content. |
| Community Manager | The person who curates content, drives engagement, measures results, and runs ongoing adoption programs. |
| Chattiquette | Rules of engagement for using Chatter that keep users on topic and maximize its value. |
| Profile-based deployment | A rollout that gives Chatter access only to users with the required profile or permission set. |
| Salesforce Chatter Dashboards | An AppExchange package of dashboards used to monitor Chatter adoption health. |
| Chatter Unfollow Rules | An AppExchange app that automatically unfollows records meeting criteria, helping users stay under the 500 follow limit. |
| Follow Anything | An AppExchange record page component for following, unfollowing, and viewing record feeds. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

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

## 📝 Quiz

### Question 1

A Chatter launch plan:

- [x] **A. Should include advertising and explaining Chatter to your users so they get excited about what's coming.** ✅
- [ ] B. Doesn’t require communicating with your users since Chatter is so intuitive and easy to use.
- [ ] C. Should use a launch date during busy times to ensure quick adoption.
- [ ] D. Isn’t needed.

**Answer:** A

> [!TIP]
>
> **Why:** A communication plan builds excitement and momentum. Skipping it, launching in busy times, or having no plan are all contrary to the guidance. Launch dates should avoid busy times.

### Question 2

A profile-based rollout of Chatter:

- [x] **A. Allows you to control access to Chatter using profiles or permission sets.** ✅
- [ ] B. Allows individual users to turn Chatter on or off.
- [ ] C. Isn’t possible in Salesforce.
- [ ] D. Is available only using permission sets.

**Answer:** A

> [!TIP]
>
> **Why:** Profile-based deployment gives access only to users with the required profile or permission set. Individual users cannot toggle it, it is possible, and it is not limited to permission sets.

### Question 3

Which is a recommended guideline for the Executive Sponsor?

- [x] **A. One post a day** ✅
- [ ] B. One post a month
- [ ] C. Never post, only approve
- [ ] D. Post only on launch day

**Answer:** A

> [!TIP]
>
> **Why:** One post a day is manageable for a busy executive and sets an example for others.

### Question 4

Which role curates content, measures results, and runs ongoing adoption programs?

- [ ] A. Executive Sponsor
- [ ] B. Evangelist
- [x] **C. Community Manager** ✅
- [ ] D. System Administrator

**Answer:** C

> [!TIP]
>
> **Why:** The Community Manager drives engagement at a strategic level, measures results, and works with evangelists.

### Question 5

Which are good timing practices for launching Chatter? (Select all that apply.)

- [x] **A. Avoid holidays** ✅
- [x] **B. Avoid the last day of the sales month** ✅
- [x] **C. Turn on Chatter after hours** ✅
- [ ] D. Launch during the busiest day to get attention

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Avoid holidays and busy times, and turn Chatter on after hours. Launching on a busy day works against adoption.

### Question 6

You post on a private group. Who can you mention?

- [ ] A. Anyone in the company
- [x] **B. Only members of the group (people with privileges such as Manage Unlisted Groups can also see the post)** ✅
- [ ] C. Anyone with access to your profile
- [ ] D. Only the group owner

**Answer:** B

> [!TIP]
>
> **Why:** For private or unlisted groups, only group members can be mentioned. Special privileges let some other users see the post.

### Question 7

Which are reasons to choose a profile-based Chatter deployment? (Select all that apply.)

- [x] **A. A large org wanting a department-by-department rollout** ✅
- [x] **B. Regulatory constraints requiring restricted access by role or profile** ✅
- [ ] C. Chatter is disabled for orgs created after June 22, 2010
- [ ] D. You want users to individually opt in

**Answer:** A, B

> [!TIP]
>
> **Why:** Large orgs and regulatory constraints are the stated reasons. Chatter is enabled by default for orgs created after June 22, 2010. Individual opt-in is not a feature.

### Question 8

How do you help users avoid hitting the 500 follow limit?

- [x] **A. Install the Chatter Unfollow Rules app to automatically unfollow records such as closed cases** ✅
- [ ] B. Disable Chatter
- [ ] C. Use Follow Anything to follow more records
- [ ] D. Ask users to delete their profiles

**Answer:** A

> [!TIP]
>
> **Why:** Chatter Unfollow Rules automatically unfollows records that meet criteria, for example closed cases or opportunities.

### Question 9

Where do you enable Chatter after planning a profile-based deployment?

- [x] **A. Setup > Chatter Settings > Edit > select Enable > Save** ✅
- [ ] B. Setup > Profiles > Delete Chatter
- [ ] C. Chatter app > Admin menu
- [ ] D. AppExchange > Chatter Dashboards

**Answer:** A

> [!TIP]
>
> **Why:** From Setup, search Chatter Settings in Quick Find, click Edit, select Enable, and click Save.

### Question 10

Who can install AppExchange components such as Chatter Dashboards?

- [ ] A. Any user
- [ ] B. Community Managers
- [x] **C. Only system administrators** ✅
- [ ] D. Evangelists

**Answer:** C

> [!TIP]
>
> **Why:** To keep the org secure, only system administrators can install apps or components. Others should ask their admin.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | C |
| 5 | A, B, C |
| 6 | B |
| 7 | A, B |
| 8 | A |
| 9 | A |
| 10 | C |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Develop a Rollout Strategy](https://trailhead.salesforce.com/content/learn/modules/lex_implementation_chatter/lex_implementation_chatter_adoption)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Chatter Administration for Lightning Experience**](../README.md) · [⬅️ Previous **4️⃣ Approve Records from a Chatter Feed**](../04-approve-records-from-a-chatter-feed/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
