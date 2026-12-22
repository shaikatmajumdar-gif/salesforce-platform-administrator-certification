# Add Visibility Rules for Dynamic Pages

> [!NOTE]
>
> Section 5 of 7 · Module [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder) · original page: [Add Visibility Rules for Dynamic Pages](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/add-visibility-rules-for-dynamic-pages-lab)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to use visibility rules in the Lightning App Builder to make Lightning record pages dynamic. You add filter conditions and filter logic to components, fields and field sections so they appear only when criteria are met. Criteria can be field values, the device (form factor), the user's profile, or the user's permissions. You build the rules on the Opportunity record page from the previous units. You then test them on desktop and in the Salesforce mobile app. The unit ends with a challenge: add a Rich Text component that says "HOT ACCOUNT" and shows only when Rating equals Hot.

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **4️⃣ Get Started With Dynamic Forms**](../04-get-started-with-dynamic-forms/README.md) · [↪️ Next **6️⃣ Build an App Lightning Page**](../06-build-an-app-lightning-page/README.md)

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

### 1. Component visibility rules

- Component visibility properties appear when you select a component on a record, app, or Home page in the Lightning App Builder.
- Visibility rules work for standard components, custom components, and components from AgentExchange. Custom components need no extra work, because the Lightning App Builder handles it.
- If you define no filter, the component displays as usual. If you define filters and filter logic, the component is hidden until the criteria are met.
- Example from the unit: a Rich Text component with the text 'A million dollar opportunity closed! Oh yeah!' shows only when Amount is Greater Than or Equal to 1000000 and Stage equals Closed Won.
- Steps: open the page in Lightning App Builder, add the component, click Add Filter, set Field, Operator and Value, click Done, then add more filters as needed.
- The Display as card setting adds a white background to the component instead of a transparent one, which makes text more readable.

### 2. Device (form factor) visibility rules

- Visibility rules can also control whether a component appears based on the device you view the page on.
- To show a component on phones only, add a filter, set Filter Type to Device, and set Value to Phone.
- On desktop, the phone-only Rich Text component does not appear. In the Salesforce mobile app, it appears.

### 3. Visibility rules on fields and field sections

- You can set visibility filters on Field and Field Section components on Dynamic Forms pages.
- Examples: hide a field until a user with a certain profile or permission visits the page, or show a field only when another field has a specific value.
- Example from the unit: hide Tracking Number until Delivery/Installation Status is In progress or Completed. Create one filter for each value, then under Show component when, select Any filters are true.
- An eyeball icon on a component or field in the App Builder shows that it has visibility filters.
- Be careful with rules on several components in the same region, such as an accordion section, tab, or page column. If all of them are hidden when the page loads, the region is empty.

### 4. Dynamic vs. non-dynamic evaluation

- Visibility rules on fields are assessed dynamically. While a user edits a record, fields can appear and disappear as the rules are evaluated.
- Visibility rules on field sections are not dynamic and do not react to what the user does while editing. They are evaluated only after the record is saved.
- When you save a record and the filter criteria are met, the page updates automatically without a refresh. Example: set Amount over $1,000,000 and Stage to Closed Won, and the rich text component appears.

### 5. Seeing the results

- The activated page was assigned to the System Administrator profile, so other users in the org do not see it. You can create custom record pages and assign them by app, record type, and user profile.
- On the Details tab the page is more concise and organized. Moving fields out of the Details tab helps the page load a little faster.
- In the mobile app, the tabs in the Tabs component are stacked. The Activity tab is missing because the Activities component isn't supported on phones, so it was dropped. The tab was then empty, so it was dropped too.
- On the phone, you see the million-dollar component once the opportunity meets its criteria, and also the mobile-only rich text component.

### 6. Challenge

- Add a Rich Text component with the text 'HOT ACCOUNT'.
- Add a filter with Filter Type Record Field, Field Rating, Operator Equal, and Value Hot.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Visibility rule | A filter condition, with optional filter logic, set on a component, field, or field section. It controls when that item appears on a Lightning page. |
| Filter Type | The kind of criterion in a visibility filter, such as Record Field or Device. User profile and permission criteria are also available. |
| Filter logic | Setting under Show component when that decides how multiple filters combine, such as All filters are true or Any filters are true. |
| Dynamic Forms | Feature that lets you place fields and field sections directly on a Lightning record page, so you can apply visibility rules to them. |
| Display as card | Rich Text component setting that gives the component a white background instead of a transparent one. |
| Eyeball icon | Icon in the App Builder that marks a component or field that has visibility filters. |
| Form factor | The type of device used to view the page, such as Phone or Desktop. You can use it as a visibility filter. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can add a filter to a component in the Lightning App Builder using Field, Operator, and Value.
- [ ] I can set a Device filter so a component appears only on phones.
- [ ] I can use Any filters are true versus All filters are true.
- [ ] I can explain how field rules differ from field section rules (dynamic vs. evaluated after save).
- [ ] I can recognize the eyeball icon for visibility filters.
- [ ] I can warn about empty regions when all components in them are hidden.
- [ ] I can explain why the Activity tab is missing on mobile.
- [ ] I can build the HOT ACCOUNT challenge filter: Record Field, Rating, Equal, Hot.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What happens to a component that has no visibility filter defined?

- [ ] A. It is hidden on all pages
- [x] **B. It displays on the Lightning page as usual** ✅
- [ ] C. It displays only to administrators
- [ ] D. It displays only on desktop

**Answer:** B

> [!TIP]
>
> **Why:** With no filter defined, the component displays as usual. A component is hidden only when you define filters and their criteria are not met.

### Question 2

You want a Rich Text component to show only when the page is viewed on a phone. Which filter setup is correct?

- [ ] A. Filter Type: Record Field, Field: Phone
- [x] **B. Filter Type: Device, Value: Phone** ✅
- [ ] C. Filter Type: Permission, Value: Phone
- [ ] D. Filter Type: Device, Value: Desktop

**Answer:** B

> [!TIP]
>
> **Why:** Device is the filter type for form factor. Set its Value to Phone to show the component only on phones.

### Question 3

You create two filters on Tracking Number: Delivery/Installation Status equals In progress, and Delivery/Installation Status equals Completed. Which Show component when option makes the field appear for either value?

- [ ] A. All filters are true
- [x] **B. Any filters are true** ✅
- [ ] C. Custom logic only
- [ ] D. No filters are true

**Answer:** B

> [!TIP]
>
> **Why:** The status can't be both values at once. With All filters are true the field would never appear. Any filters are true shows it when either filter is met.

### Question 4

Which statements about visibility rules on fields and field sections are true?

- [x] **A. Field rules are assessed dynamically while a user edits a record** ✅
- [x] **B. Field section rules are evaluated only after a record is saved** ✅
- [ ] C. Field section rules react instantly to edits
- [ ] D. Visibility rules cannot be applied to fields

**Answer:** A, B

> [!TIP]
>
> **Why:** Field rules update as the user edits. Field section rules are not dynamic and are evaluated only after save.

### Question 5

What does the eyeball icon on a field in the Lightning App Builder indicate?

- [ ] A. The field is read-only
- [ ] B. The field is required
- [x] **C. The field has visibility filters assigned** ✅
- [ ] D. The field is hidden for everyone

**Answer:** C

> [!TIP]
>
> **Why:** The eyeball icon marks a component or field that has visibility filters assigned.

### Question 6

Why does the Activity tab not appear when viewing the opportunity page in the Salesforce mobile app?

- [ ] A. The tab's visibility filter hides it
- [x] **B. The Activities component isn't supported on a phone, so the tab became empty and was dropped** ✅
- [ ] C. Only administrators see the tab on mobile
- [ ] D. The tab was deleted from the page

**Answer:** B

> [!TIP]
>
> **Why:** The Activities component isn't supported on phones and was dropped. That left the tab empty, so the tab was dropped too.

### Question 7

What is a risk of setting visibility rules on many components in the same region, such as a tab or column?

- [ ] A. The page cannot be saved
- [x] **B. If all components are hidden on load, the region is empty** ✅
- [ ] C. Fields will be deleted
- [ ] D. Rules are ignored

**Answer:** B

> [!TIP]
>
> **Why:** If every component in a region is invisible when the page loads, the region displays empty.

### Question 8

Which kinds of components support visibility rules in the Lightning App Builder?

- [ ] A. Only standard components
- [ ] B. Only custom components
- [x] **C. Standard components, custom components, and components from AgentExchange** ✅
- [ ] D. Only Rich Text components

**Answer:** C

> [!TIP]
>
> **Why:** The behavior applies to standard, custom, and AgentExchange components, with no extra work on custom components.

### Question 9

For the challenge, which filter makes the 'HOT ACCOUNT' Rich Text component appear correctly?

- [x] **A. Filter Type: Record Field, Field: Rating, Operator: Equal, Value: Hot** ✅
- [ ] B. Filter Type: Device, Value: Hot
- [ ] C. Filter Type: Record Field, Field: Type, Operator: Equal, Value: Hot
- [ ] D. Filter Type: Record Field, Field: Rating, Operator: Not Equal, Value: Hot

**Answer:** A

> [!TIP]
>
> **Why:** The challenge requires a Record Field filter on Rating, with operator Equal and value Hot.

### Question 10

After you set Amount over $1,000,000 and Stage to Closed Won and save the record, what happens to the million-dollar rich text component?

- [ ] A. You must refresh the page to see it
- [x] **B. It appears automatically once the criteria are met** ✅
- [ ] C. It appears only for the next user who logs in
- [ ] D. It appears only on mobile

**Answer:** B

> [!TIP]
>
> **Why:** The page updates automatically on save when the filter criteria are met, with no refresh needed.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | A, B |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | C |
| 9 | A |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Add Visibility Rules for Dynamic Pages](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/add-visibility-rules-for-dynamic-pages-lab)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **4️⃣ Get Started With Dynamic Forms**](../04-get-started-with-dynamic-forms/README.md) · [↪️ Next **6️⃣ Build an App Lightning Page**](../06-build-an-app-lightning-page/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
