# Create and Customize Agentforce 360 Platform Apps

> [!NOTE]
>
> Section 2 of 7 · Module [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization) · original page: [Create and Customize Agentforce 360 Platform Apps](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_apps)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains what a Lightning app is, how to manage apps in the Lightning Experience App Manager, what the Visible in Lightning Experience column means, how to create a custom-branded Lightning app (the Energy Consultations example for Ursa Major Solar), and best practices for planning apps for your org. It takes about 20 minutes. The app you build here is used in a challenge in a later unit, so build it in your own Trailhead playground.

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **1️⃣ Set Up Your Org**](../01-set-up-your-org/README.md) · [↪️ Next **3️⃣ Create and Customize List Views**](../03-create-and-customize-list-views/README.md)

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

### 1. What is a Lightning app?

- An app is a collection of items that work together to serve a particular function. In Lightning Experience, a Lightning app bundles objects, tabs and other items in the navigation bar.
- Lightning apps can be branded with a custom color and logo. They can also include a utility bar and Lightning page tabs.
- Users work more efficiently by switching between apps. For example, sales reps may need accounts, events and organizations, while sales managers may need reports and dashboards.
- Each app has a navigation bar at the top of the page. It lets users find items by name, complete actions and open recent records and lists with one click, and personalize the bar.
- The navigation bar is always there, but its items change depending on the app in use.
- Parts of the navigation bar: the app name on the left, the App Launcher icon for reaching other apps and items, and the ability to create records and open recent records and lists directly for items like Opportunities.
- Users switch between apps with the App Launcher, which keeps the items, objects and pages they need most within reach.

### 2. What can go in a Lightning app

- Most standard objects, including Home, the main Chatter feed, Groups and People.
- Your org's custom objects.
- Visualforce tabs, Lightning component tabs, and Canvas apps via Visualforce tabs.
- Web tabs.
- Lightning page tabs and utilities such as Lightning Voice.
- If your org uses utility features, you can enable a utility bar in the app. It gives instant access to productivity tools, such as integrated voice, in the Lightning Experience footer.
- You can build on-demand custom apps by grouping items into new apps.

### 3. Lightning Experience App Manager

- The App Manager in Setup is the place to manage apps for Lightning Experience. It shows connected apps and Salesforce apps.
- Use it to view all Salesforce apps, create Lightning apps or connected apps, see which apps are visible in Lightning Experience, and manage apps.
- Click a column header to sort the list by that column.

### 4. Visible in Lightning Experience column

- There are two types of apps: Classic and Lightning.
- A checkmark in the Visible in Lightning Experience column means the app is accessible in Lightning Experience via the App Launcher and is fully functional.
- Classic apps without the checkmark are enabled only for the Salesforce Classic UI. They do not appear in the App Launcher in Lightning Experience.
- Classic apps marked visible in Lightning Experience are fully usable there, but they don't take advantage of Lightning Experience app enhancements.

### 5. Creating a Lightning app (Energy Consultations)

- In Setup, enter App in Quick Find and select App Manager, then create a new Lightning app.
- In the example, App Name is Energy Consultations and Description is 'Track energy audits and product recommendations.'
- Image: JPG, PNG, BMP or GIF smaller than 5 MB. 128 by 128 pixels is best. Larger images are automatically resized to the 128 by 128 maximum display. Animated GIFs are allowed.
- Primary Hex Color Value in the example: #FA8B05. Select the Org Theme Options checkbox. Leave App Options and Utility Items as is.
- Navigation Items, in order: Home, Chatter, Groups, Energy Audits, Accounts, Contacts, Products, Tasks. If there are multiple Home tabs, choose the one with the red icon.
- Assign the app to user profiles. In the example, System Administrator is used for easy testing. In reality Maria would assign it to her consultants' profile.
- Click Save and Finish, then find and open the app from the App Launcher.
- The app shows the custom icon in the upper left and the custom color. Because Home is first in the navigation bar, it is the first page users see when opening the app.

### 6. Best practices for planning apps

- Talk to your users and ask about their priorities. Each group has its own priorities, so find out which objects and items matter most. You can ask for feedback in a Chatter group, publish polls, or hold lunch sessions.
- Create a master list of objects that everyone in your org wants, then trim it down for each group (sales reps, sales managers, execs and so on).
- Menus for every group share common objects, like Home, Tasks and Feed.
- Keep high-priority items at the top of the navigation. Put low-priority items at the bottom or remove them. Users can get less-used items from the App Launcher.
- Resources: Salesforce Help articles on Salesforce App Considerations and Personalized Navigation Considerations.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Lightning app | A bundle of objects, tabs and other items in the navigation bar that serves a particular function, with optional custom branding and utility bar. |
| Navigation bar | The bar at the top of a Lightning app that shows the app name and its items. Its contents change by app, and users can personalize it. |
| App Launcher | The icon and menu users click to switch between apps and reach other items. |
| App Manager | The Setup page for viewing, creating and managing Lightning, Classic and connected apps. |
| Visible in Lightning Experience | An App Manager column. A checkmark means the app is accessible in Lightning Experience through the App Launcher. |
| Utility bar | A footer in Lightning Experience that gives instant access to productivity tools such as Lightning Voice. |
| Primary Hex Color Value | The app branding color set when creating an app, such as #FA8B05. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe the benefits of Lightning apps: the navigation bar, quick access to records and lists, App Launcher switching, and branding.
- [ ] I can list what can go in a Lightning app: standard and custom objects, Visualforce, Lightning component and web tabs, Canvas apps via Visualforce tabs, Lightning page tabs, and utilities.
- [ ] I know the App Manager is in Setup and what it is used for.
- [ ] I can explain the Visible in Lightning Experience column.
- [ ] I can create a Lightning app with name, description, image, color, navigation items and profile assignment.
- [ ] I remember the image rules: JPG, PNG, BMP or GIF, under 5 MB, 128 by 128 pixels best.
- [ ] I can state two planning best practices: talk to users, and prioritize or trim the navigation items per group.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What's a key benefit (or benefits) of Lightning apps for your users?

- [ ] A. Users can create records and access recent records and lists directly from the navigation bar.
- [ ] B. It's easy to switch contexts with the App Launcher.
- [ ] C. Lightning apps give users access to the items, objects, and pages they need most.
- [x] **D. All of the above** ✅

**Answer:** D

> [!TIP]
>
> **Why:** All three statements are benefits described in this unit: quick create and recent items from the navigation bar, easy context switching through the App Launcher, and access to the items, objects and pages users need most.

### Question 2

What can you include in a Lightning app?

- [ ] A. Unique scents that get released when a user clicks a button
- [ ] B. Custom sound effects and flashing text
- [x] **C. Web tabs, standard and custom objects, and utility features like Lightning Voice** ✅
- [ ] D. All of the above

**Answer:** C

> [!TIP]
>
> **Why:** Lightning apps can include web tabs, standard and custom objects, and utilities like Lightning Voice. Scents, sound effects and flashing text are not app items.

### Question 3

What's a good way to optimize an app for your users?

- [ ] A. Brand the app with an animated GIF and neon colors to get their attention.
- [x] **B. Put the highest priority objects and tabs first in the navigation menu.** ✅
- [ ] C. Have a developer code in a sad trombone sound effect that plays for every error message.
- [ ] D. Add every object in the org to the navigation menu.

**Answer:** B

> [!TIP]
>
> **Why:** Keep high-priority items at the top of the navigation. Flashy branding and sound effects don't help users work. Adding every object clutters the menu, and less-used items are available in the App Launcher.

### Question 4

What does a checkmark in the Visible in Lightning Experience column of the App Manager mean?

- [x] **A. The app is accessible in Lightning Experience via the App Launcher and is fully functional.** ✅
- [ ] B. The app is enabled only for Salesforce Classic.
- [ ] C. The app has been assigned to the System Administrator profile.
- [ ] D. The app includes a utility bar.

**Answer:** A

> [!TIP]
>
> **Why:** A checkmark means the app can be reached in Lightning Experience through the App Launcher and is fully functional. Classic-only apps lack the checkmark.

### Question 5

Which image formats and size can you use for a Lightning app image?

- [x] **A. JPG, PNG, BMP or GIF under 5 MB, best at 128 by 128 pixels** ✅
- [ ] B. Only PNG under 1 MB
- [ ] C. SVG only, any size
- [ ] D. Only JPG, exactly 256 by 256 pixels

**Answer:** A

> [!TIP]
>
> **Why:** The app image can be a JPG, PNG, BMP or GIF smaller than 5 MB. 128 by 128 pixels is best, and larger images are automatically resized. Animated GIFs work too.

### Question 6

In the Energy Consultations app, Home is first in the navigation items. What is the effect?

- [x] **A. Home becomes the first page users see when they open the app.** ✅
- [ ] B. Home is hidden from users.
- [ ] C. The app can only be used by administrators.
- [ ] D. Home replaces the app logo.

**Answer:** A

> [!TIP]
>
> **Why:** The first navigation item becomes the first page users see when opening the app.

### Question 7

Which of these are good practices when planning Lightning apps? Select all that apply.

- [x] **A. Ask users about their priorities, for example through Chatter polls or lunch sessions.** ✅
- [x] **B. Build a master list of objects, then trim it down for each user group.** ✅
- [ ] C. Put low-priority items at the top so they are not forgotten.
- [ ] D. Include every item for every group in every app.

**Answer:** A, B

> [!TIP]
>
> **Why:** Talk to users and trim a master list for each group. Low-priority items belong at the bottom or removed, since users can get them from the App Launcher. Putting everything in every app defeats the purpose.

### Question 8

What happens to a Classic app that has no checkmark in the Visible in Lightning Experience column?

- [x] **A. It is enabled only for Salesforce Classic and won't appear in the App Launcher in Lightning Experience.** ✅
- [ ] B. It appears in the App Launcher but is read-only.
- [ ] C. It is deleted automatically.
- [ ] D. It is converted into a Lightning app.

**Answer:** A

> [!TIP]
>
> **Why:** Classic apps without the checkmark are enabled only for the Classic UI, so you won't find them in the Lightning Experience App Launcher.

### Question 9

Where do you create and manage Lightning apps?

- [x] **A. Setup, in the App Manager** ✅
- [ ] B. The Developer Console
- [ ] C. The Chatter feed
- [ ] D. The Reports tab

**Answer:** A

> [!TIP]
>
> **Why:** From Setup, search App in Quick Find and select App Manager to create and manage apps.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | D |
| 2 | C |
| 3 | B |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | A, B |
| 8 | A |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create and Customize Agentforce 360 Platform Apps](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_apps)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **1️⃣ Set Up Your Org**](../01-set-up-your-org/README.md) · [↪️ Next **3️⃣ Create and Customize List Views**](../03-create-and-customize-list-views/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
