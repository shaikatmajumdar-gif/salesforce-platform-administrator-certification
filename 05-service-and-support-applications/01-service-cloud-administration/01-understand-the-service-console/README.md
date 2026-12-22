# Understand the Service Console

> [!NOTE]
>
> Section 1 of 4 · Module [Service Cloud Administration](https://trailhead.salesforce.com/content/learn/modules/service_lex) · original page: [Understand the Service Console](https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_cloud)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces the Service Console, the unified, agentic workspace in Service Cloud where service reps and AI agents collaborate. It brings customer history, assets, and prior conversations into one screen, so reps don't have to switch between many browser tabs. It also integrates AI agents, Omni-Channel routing, and Slack swarming. You tour the main parts of the console (Navigation Bar, Split View, Record Pages, Utility Bar, Agentforce integrations). Then you learn how to create and update cases, and how admins build or customize a console app in App Manager in Setup. The unit takes about 20 minutes. The hands-on challenge is worth 100 points and is done in a Trailhead Playground.

---
---

[↩️ Back to **Service Cloud Administration**](../README.md) · [↪️ Next **2️⃣ Administer Service Cloud**](../02-administer-service-cloud/README.md)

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

### 1. What the Service Console is and why it matters

- The Service Console is a unified workspace that brings all customer information (history, assets, prior conversations) into one view.
- For reps it surfaces and summarizes customer details on one screen. For admins it is a flexible, customizable canvas that fits team workflows, such as high-volume phone support or complex field service dispatching.
- Legacy tools made reps toggle between dozens of browser tabs. The console brings the work to the rep and integrates AI agents, Omni-Channel routing, and Slack swarming into the layout.
- Open it by selecting Service Console in the App Launcher. The interface is designed to minimize clicks and scrolling. Your actual console may differ depending on enabled features and setup.
- Recommended prerequisites: Service Cloud: Quick Look and Service Cloud Basics.

### 2. Navigation Bar and tabs

- The Navigation Bar at the top lets you work with multiple records at once, unlike standard apps.
- The Object Menu (the dropdown next to the tab name) switches between cases, accounts, contacts, and reports.
- A record you click opens as a primary tab. Related records, such as a contact, open as subtabs under it. This tab-focused navigation keeps you from losing your place when multitasking.

### 3. Split View

- Split View is on the far left of the console. It keeps a list of cases open in a collapsible sidebar while you work on a record in the main pane.
- It replaces the old habit of clicking Back to List, selecting a record, and waiting for it to load.
- Reps can click through the queue one record at a time and update records without navigating away.

### 4. Record Pages (360-degree view)

- The center of the screen is the workspace and a 360-degree view of a record.
- Highlights Panel: a customizable banner at the top that shows the most critical data at a glance, such as Priority, Status, and Case Origin.
- Feed: a timeline of every interaction (emails, calls, portal messages, internal notes). AI Work Summaries can generate a recap of a long thread.
- Related Record Components: sidebars that show related data without leaving the page. For example, the Contact Details component shows the customer's phone and email on the case page.
- Knowledge Component: an intelligent sidebar that suggests articles based on the case subject. You can attach an article to the case or email it to the customer with one click.

### 5. Utility Bar

- The Utility Bar runs along the bottom of the screen. Its tools are always on and customizable, whichever tab you are viewing.
- History: lets you jump back to the last 10 records you visited.
- Macros: perform repetitive tasks, such as sending a standard Reset Password email and updating the case status, with a single click.
- Omni-Channel: routes work (cases, chats, calls) to you based on your availability and skills, so the right work reaches the right rep.

### 6. Agentforce integrations

- Service Assistant: often in the sidebar or utility bar. It proactively surfaces data and drafts responses, acting as an AI sidekick for data entry and drafting.
- Slack Swarming: click Begin Swarm from the case to open a dedicated Slack channel linked to the record and bring in experts in real time.
- When the issue is resolved, the whole Slack conversation is captured back into the Feed automatically.

### 7. Creating a case

- Open Service Console from the App Launcher. Click the dropdown arrow on the Cases tab in the navigation bar and select Cases. Then use the dropdown next to the list view and select New.
- Contact Name: search for the customer. For a new customer, choose + New Contact from the dropdown to create the profile on the fly. Selecting the contact often auto-fills the Account Name.
- Set Status (for example New) and Priority (for example Low).
- Case Origin: choose Phone, Email, Web, or another relevant channel. This helps admins track which channels are busiest.
- Subject: a concise summary, such as Design issue with mechanical door.
- Description: specific, detailed notes about the issue. This data feeds the AI agent, which uses it to recommend knowledge articles and next best actions.
- Click Save. The new case opens. Admin-configured Omni-Channel or AI workflows route it to the right experts, AI agents, or queues. Automatic responses, escalations, and SLA milestones are triggered too.

### 8. Updating cases

- Find cases with search or Split View, then use the Feed to log calls, send emails, or start a Slack swarm.
- To change fields such as Priority or Status, click the pencil icon next to the field.
- When the issue is resolved, set Status to Closed. This triggers an automatic AI Work Summary.

### 9. Creating or customizing a console

- Build and customize console apps from App Manager in Setup. Click the gear icon, select Setup, then search for App Manager in Quick Find.
- App Manager lists all apps in the org. For the Service Console, use the dropdown and click Edit.
- There you refine navigation rules and add productivity features. To offer Slack swarming or AI case summaries, turn those features on. Then edit the console app and drag the components into the utility bar or page layout.
- You can customize at any time, for example to toggle new features or adjust the layout as the team grows. A clean, focused design means reps spend less time clicking and more time solving.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Service Console | A unified, customizable Service Cloud workspace that puts all customer information, AI agents, Omni-Channel routing, and Slack swarming on one screen. |
| Navigation Bar | The top bar of the console. It lets you work with multiple records at once, using the Object Menu and primary tabs with subtabs. |
| Object Menu | The dropdown next to the tab name in the Navigation Bar. It switches between cases, accounts, contacts, and reports. |
| Primary tab and subtab | A record you open appears as a primary tab. Related records, such as a contact, open as subtabs under it. |
| Split View | A collapsible left sidebar that keeps a list of records, such as cases, open while you work on a record in the main pane. |
| Highlights Panel | A customizable banner at the top of a record page that shows key data such as Priority, Status, and Case Origin. |
| Feed | A timeline of every interaction on a record (emails, calls, portal messages, internal notes, and captured Slack swarm conversations). |
| Work Summary | An AI-generated recap of a long thread. One is also triggered automatically when a case Status is set to Closed. |
| Knowledge Component | A sidebar that suggests help articles based on the case subject, which you can attach to the case or email to the customer. |
| Utility Bar | The bar along the bottom of the console with always-on, customizable tools such as History, Macros, and Omni-Channel. |
| History | A utility that lets you jump back to the last 10 records you visited. |
| Macros | A utility that performs repetitive tasks, such as sending a standard email and updating the case status, with one click. |
| Omni-Channel | The routing engine that pushes cases, chats, and calls to reps based on their availability and skills. |
| Service Assistant | An AI sidekick, often in the sidebar or utility bar, that proactively surfaces data and drafts responses. |
| Slack Swarming | Clicking Begin Swarm on a case opens a dedicated Slack channel linked to the record so experts can collaborate. The conversation is captured back into the Feed. |
| App Manager | The Setup page that lists all apps in the org. Admins use it to create or edit console apps. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Describe the Service Console and its key benefit: one unified workspace with no tab toggling.
- [ ] Name the five tour areas: Navigation Bar, Split View, Record Pages, Utility Bar, Agentforce integrations.
- [ ] Explain primary tabs, subtabs, and the Object Menu.
- [ ] Explain what Split View does and why it saves time.
- [ ] List the Record Page parts: Highlights Panel, Feed, Related Record Components, Knowledge Component.
- [ ] Recall Utility Bar tools: History (last 10 records), Macros, Omni-Channel.
- [ ] Explain Service Assistant and Slack Swarming (Begin Swarm, conversation captured in Feed).
- [ ] Walk through creating a case: Contact Name, Status, Priority, Case Origin, Subject, Description, Save.
- [ ] Know that Description holds detailed notes that feed AI recommendations.
- [ ] Know how to update a case (pencil icon) and that Closed triggers an AI Work Summary.
- [ ] Know that you customize a console from App Manager in Setup, using Edit on the app.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which part of the console lets service reps see a list of cases in a collapsible sidebar while working on a record in the main pane?

- [ ] A. The Highlights Panel
- [x] **B. The Split View** ✅
- [ ] C. The Utility Bar
- [ ] D. The Feed

**Answer:** B

> [!TIP]
>
> **Why:** Split View keeps the list of cases open in a collapsible sidebar on the left while you work on a record in the main pane. The Highlights Panel shows key fields. The Utility Bar holds always-on tools along the bottom. The Feed is a timeline of interactions.

### Question 2

When creating a case, where should the service rep add specific notes about the customer's issue?

- [ ] A. The Contact Name field
- [ ] B. The Case Origin field
- [ ] C. The Subject field
- [x] **D. The Description field** ✅

**Answer:** D

> [!TIP]
>
> **Why:** The Description field holds specific, detailed notes, and that data feeds the AI agent's recommendations. Contact Name identifies the customer, Case Origin records the channel, and Subject is only a concise summary.

### Question 3

Which Utility Bar tool lets you jump back to the last 10 records you visited?

- [ ] A. Macros
- [ ] B. Omni-Channel
- [x] **C. History** ✅
- [ ] D. Service Assistant

**Answer:** C

> [!TIP]
>
> **Why:** History is the 'time machine' that returns you to your last 10 visited records. Macros automate repetitive tasks, Omni-Channel routes work, and Service Assistant drafts responses and surfaces data.

### Question 4

A rep repeatedly sends a standard Reset Password email and then updates the case status. Which console tool lets them do both with a single click?

- [x] **A. Macros** ✅
- [ ] B. Split View
- [ ] C. Knowledge Component
- [ ] D. Highlights Panel

**Answer:** A

> [!TIP]
>
> **Why:** Macros perform repetitive multi-step tasks with one click. The other options display information or suggest articles. They don't automate actions.

### Question 5

How does Omni-Channel decide which rep receives incoming cases, chats, and calls?

- [ ] A. Alphabetically by rep name
- [x] **B. Based on the rep's availability and skills** ✅
- [ ] C. Based on the Case Origin only
- [ ] D. Randomly across all users

**Answer:** B

> [!TIP]
>
> **Why:** Omni-Channel pushes work to reps based on their availability and skills so the right work goes to the right rep.

### Question 6

A rep is stuck on a case and wants expert help in real time. What should they do?

- [x] **A. Click Begin Swarm on the case to open a linked Slack channel** ✅
- [ ] B. Close the case and create a new one
- [ ] C. Use Back to List and email a manager
- [ ] D. Edit the console app in App Manager

**Answer:** A

> [!TIP]
>
> **Why:** Begin Swarm opens a dedicated Slack channel linked to the record and brings in experts. When the issue is resolved, the conversation is captured back into the Feed automatically.

### Question 7

Where do admins go to create or edit a console app?

- [ ] A. The Utility Bar
- [x] **B. App Manager in Setup** ✅
- [ ] C. The Feed
- [ ] D. The Object Menu

**Answer:** B

> [!TIP]
>
> **Why:** Console apps are built and customized in App Manager in Setup. For the Service Console, use the dropdown and click Edit.

### Question 8

In the console, a rep opens a case and then a related contact from it. How do these records appear?

- [ ] A. The case is a subtab and the contact is a primary tab
- [ ] B. Both open as primary tabs in separate browser windows
- [x] **C. The case opens as a primary tab and the contact opens as a subtab under it** ✅
- [ ] D. The contact replaces the case in the same tab

**Answer:** C

> [!TIP]
>
> **Why:** Records you click open as primary tabs, and related records such as a contact open as subtabs underneath. This keeps you from losing your place when multitasking.

### Question 9

Which of the following does the Highlights Panel show at a glance? (Select all that apply.)

- [x] **A. Priority** ✅
- [x] **B. Status** ✅
- [x] **C. Case Origin** ✅
- [ ] D. Last 10 visited records

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The Highlights Panel shows critical data such as Priority, Status, and Case Origin. The last 10 visited records are in the History utility, not the Highlights Panel.

### Question 10

What happens when a rep updates a case's Status to Closed after resolving the issue?

- [x] **A. An automatic AI Work Summary is triggered** ✅
- [ ] B. The case is deleted
- [ ] C. The Slack channel is deleted
- [ ] D. The Split View is turned off

**Answer:** A

> [!TIP]
>
> **Why:** Setting Status to Closed triggers an automatic AI Work Summary. Closing a case doesn't delete it or affect Split View.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | D |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | C |
| 9 | A, B, C |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Understand the Service Console](https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_cloud)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Service Cloud Administration**](../README.md) · [↪️ Next **2️⃣ Administer Service Cloud**](../02-administer-service-cloud/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
