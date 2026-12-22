# Create Custom Buttons and Links

> [!NOTE]
>
> Section 6 of 7 · Module [Lightning Experience Customization](https://trailhead.salesforce.com/content/learn/modules/lex_customization) · original page: [Create Custom Buttons and Links](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_buttons_links)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how to create custom buttons and links in Lightning Experience and add them to page layouts. Custom buttons and links connect users to external URLs, Visualforce pages, your intranet, or back-office systems, and they can pass Salesforce data to the target through merge fields. There are three types: list buttons (on related lists), detail page links (in the Links section of the record details) and detail page buttons (in the actions menu of the highlights panel). In every case you define the button or link in Object Manager under Buttons, Links, and Actions, and then add it to the page layout so that users can see it.

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **5️⃣ Customize Record Page Components and Fields**](../05-customize-record-page-components-and-fields/README.md) · [↪️ Next **7️⃣ Empower Your Users with Quick Actions**](../07-empower-your-users-with-quick-actions/README.md)

---
---

## 📋 Table of Contents

- [🧠 Key Learnings](#-key-learnings)
- [📖 Glossary](#-glossary)
- [💻 Code Examples](#-code-examples)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [📝 Quiz](#-quiz)
- [🔑 Answer Key](#-answer-key)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🧠 Key Learnings

### 1. Custom buttons and links: purpose

- Custom buttons and links let you add shortcuts to pages inside or outside your org on object and record detail pages. They integrate Salesforce data with external URLs, applications, your company intranet, or back-office systems.
- Custom links can point to an external URL (such as www.google.com), a Visualforce page, or your intranet. Custom buttons can connect users to external applications such as web pages and can launch custom links.
- You can choose display window properties that determine how the target of a link or button is displayed.
- Custom links can include Salesforce fields as merge-field tokens in the URL, for example https://search.yahoo.com/bin/search?p={!Account_Name}.
- If the button or link needs to launch a custom page or other code, consider a Visualforce page.
- In Lightning Experience, custom buttons and links live on page layouts and appear in different areas of a Lightning page.

### 2. The three types and where they appear

- List button: appears on a related list on an object record page.
- Detail page link: appears in the Links section of the record details on an object record page.
- Detail page button: appears in the actions menu in the highlights panel of a record page.
- Detail page buttons and links can do the same things, so choose based on where and how you want them to appear.
- Buttons and links must be added to a page layout before users can see them.

### 3. Creating a custom list button

- A list button created for an object can be added to that object's related list when the list appears on other objects. For example, an Energy Audits related list appears on accounts because of a lookup relationship field.
- Example: Maria uploads a guidelines PDF to Files, shares it, and creates a public link (Password toggle Off, Create Link, Create, Copy Link, Done).
- In Setup, go to Object Manager, then the object (Energy Audit), then Buttons, Links, and Actions, then New Button or Link. Name it Audit Guidelines and select List Button.
- Paste the file URL into the formula editor. Because the file is local to your org, use only the part after the domain, such as /sfc/p/....
- The formula editor lets you add merge fields and operators to include Salesforce data. Save, then click OK.
- The button does not appear until you add it to the page layout: Object Manager, Account, Page Layouts, Account Layout, then the wrench icon on the Energy Audits related list. Expand Buttons, add Audit Guidelines to Selected Buttons, click OK, then Save.
- To check it, open an account, click the Related tab and scroll to the Energy Audits related list.

### 4. Creating a custom detail page link

- Example: a link called Google This Account on Account. In Object Manager, Account, Buttons, Links, and Actions, click New Button or Link, and name it Google This Account.
- Select Detail Page Link as the display type and leave the next two fields as they are.
- In the formula editor enter https://www.google.com/search?q={!Account.Name}, then Save and OK. Quick Save saves and lets you keep editing. Saving validates the URL if the content source is URL.
- Add it to the layout: Page Layouts, Account Layout, drag Google This Account from the Custom Links palette category into the Custom Links section.
- Hover over the Custom Links section, click the wrench icon, select Detail Page in Section Properties, click OK, then save the layout.
- To see it, open an account, click the Details tab and scroll to the bottom.
- Custom detail page links are supported only on record pages that do not use Dynamic Forms.

### 5. Creating a custom detail page button

- Example: a button called Map Location on Account that shows the account's address in Google Maps. Select Detail Page Button as the display type.
- The URL is http://maps.google.com/maps?q={!Account_BillingStreet}%20{!Account_BillingCity}%20{!Account_BillingState}%20{!Account_BillingPostalCode}. The merge fields pass data from the record the button is clicked on into the URL.
- Save, then add it to Account Layout by dragging Map Location from the Buttons palette category into the Custom Buttons area, then Save.
- On an account record, the highlights panel shows compact layout fields and an actions menu. The menu combines standard buttons, custom buttons and actions from the page layout. Selecting Map Location opens a new window or tab with Google Maps.
- Troubleshooting: if the button is missing from the actions menu, you may have overridden the default settings of the Salesforce Mobile and Lightning Experience Actions section. Fix it by dragging the missing buttons from the Mobile & Lightning Actions palette category into that section.

### 6. Challenge

- Create a custom button on Contact with Label Google Info and Name Google_Info. It opens https://www.google.com/search?q={!Contact.Name}. Add it to the Contact Layout page layout.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| List button | A custom button that appears on a related list on an object record page. |
| Detail page link | A custom link that appears in the Links section of the record details on a record page. |
| Detail page button | A custom button that appears in the actions menu in the highlights panel of a record page. |
| Merge field | A placeholder such as `{!Account.Name}` that inserts data from the record into a URL or formula. |
| Formula editor | The large text area used to define the target of a button or link, for example a URL, with merge fields and operators. |
| Content source | The setting that defines what the button or link opens, such as a URL or Visualforce page. |
| Dynamic Forms | A Lightning App Builder feature. Custom detail page links are not supported on record pages that use it. |
| Highlights panel | The top area of a record page, showing compact layout fields and the actions menu. |

[🔝 Back to **Top**](#-table-of-contents)

---

## 💻 Code Examples

### Detail page link URL

```text
https://www.google.com/search?q={!Account.Name}
```

### Detail page button URL with merge fields

```text
http://maps.google.com/maps?q={!Account_BillingStreet}%20{!Account_BillingCity}%20{!Account_BillingState}%20{!Account_BillingPostalCode}
```

### Challenge button URL

```text
https://www.google.com/search?q={!Contact.Name}
```


[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can name the three types of custom buttons and links and say where each appears.
- [ ] I can create a button or link in Object Manager under Buttons, Links, and Actions.
- [ ] I can use merge fields such as `{!Account.Name}` in a URL.
- [ ] I can add a list button to a related list on a page layout.
- [ ] I can add a detail page link to the Custom Links section and set it to Detail Page.
- [ ] I can add a detail page button to the Custom Buttons area of a page layout.
- [ ] I know that detail page links do not work on Dynamic Forms pages.
- [ ] I know how to fix a custom button missing from the actions menu.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Where does a custom list button appear?

- [x] **A. On a related list on an object record page** ✅
- [ ] B. In the Links section of the record details
- [ ] C. In the actions menu of the highlights panel
- [ ] D. In the global header

**Answer:** A

> [!TIP]
>
> **Why:** List buttons appear on related lists. Detail page links appear in the Links section, and detail page buttons appear in the highlights panel actions menu.

### Question 2

Where does a detail page button appear in Lightning Experience?

- [ ] A. On a related list
- [ ] B. In the Links section of the record details
- [x] **C. In the actions menu in the highlights panel** ✅
- [ ] D. Only in Salesforce Classic

**Answer:** C

> [!TIP]
>
> **Why:** Detail page buttons appear in the actions menu in the highlights panel of a record page.

### Question 3

Which are valid targets for a custom link?

- [x] **A. An external URL** ✅
- [x] **B. A Visualforce page** ✅
- [x] **C. Your company intranet** ✅
- [ ] D. Only standard Salesforce pages

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Custom links can link to an external URL, a Visualforce page or your intranet, so they are not limited to standard Salesforce pages.

### Question 4

What must you do before users can see a new custom button or link?

- [ ] A. Nothing; it appears automatically
- [x] **B. Add it to the object's page layout** ✅
- [ ] C. Restart the org
- [ ] D. Create a Visualforce page

**Answer:** B

> [!TIP]
>
> **Why:** Custom buttons and links must be added to an object's page layout before they can be used.

### Question 5

What does {!Account.Name} do in a custom link URL?

- [ ] A. Searches for the text Account.Name
- [x] **B. Is a merge field replaced with the name of the current account** ✅
- [ ] C. Creates a new account
- [ ] D. Is ignored by Salesforce

**Answer:** B

> [!TIP]
>
> **Why:** Merge fields pass data from the current record into the URL.

### Question 6

Which record pages do NOT support custom detail page links?

- [x] **A. Pages using Dynamic Forms** ✅
- [ ] B. Pages with a compact layout
- [ ] C. Account pages
- [ ] D. Pages with related lists

**Answer:** A

> [!TIP]
>
> **Why:** Custom detail page links are supported only on record pages that don't use Dynamic Forms.

### Question 7

The Map Location button is on the page layout but is not in the actions menu. What is a likely fix?

- [ ] A. Delete and recreate the object
- [x] **B. Drag it from the Mobile & Lightning Actions palette category into the Salesforce Mobile and Lightning Experience Actions section** ✅
- [ ] C. Change it to a list button
- [ ] D. Enable Dynamic Forms

**Answer:** B

> [!TIP]
>
> **Why:** If you overrode the default Salesforce Mobile and Lightning Experience Actions section, missing buttons must be added there as actions.

### Question 8

For the public file link example, what do you put in the custom list button's formula editor?

- [ ] A. The full URL including domain
- [x] **B. Only the part after the domain, such as /sfc/p/...** ✅
- [ ] C. The file name only
- [ ] D. The file's Salesforce ID

**Answer:** B

> [!TIP]
>
> **Why:** The file is local to the org, so you use everything after the domain portion of the URL.

### Question 9

How do you add a list button to a related list on a page layout?

- [ ] A. Drag it into the Custom Links section
- [x] **B. Click the wrench icon on the related list and add it to Selected Buttons** ✅
- [ ] C. Add it in Flow Builder
- [ ] D. Use the Files tab

**Answer:** B

> [!TIP]
>
> **Why:** You edit the related list with the wrench icon, expand Buttons, and add the button to Selected Buttons.

### Question 10

For the challenge, which values are required for the Contact button?

- [x] **A. Label Google Info, Name Google_Info, URL https://www.google.com/search?q={!Contact.Name}, added to Contact Layout** ✅
- [ ] B. Label Google_Info, Name Google Info, added to Account Layout
- [ ] C. Detail page link on Account
- [ ] D. List button on Lead

**Answer:** A

> [!TIP]
>
> **Why:** The challenge asks for a Contact button with label Google Info and name Google_Info that opens the Google search URL. It must be added to the Contact Layout.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | C |
| 3 | A, B, C |
| 4 | B |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Custom Buttons and Links](https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_buttons_links)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning Experience Customization**](../README.md) · [⬅️ Previous **5️⃣ Customize Record Page Components and Fields**](../05-customize-record-page-components-and-fields/README.md) · [↪️ Next **7️⃣ Empower Your Users with Quick Actions**](../07-empower-your-users-with-quick-actions/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
