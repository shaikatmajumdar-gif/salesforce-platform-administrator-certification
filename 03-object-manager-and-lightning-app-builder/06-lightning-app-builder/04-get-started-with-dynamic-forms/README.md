# Get Started With Dynamic Forms

> [!NOTE]
>
> Section 4 of 7 · Module [Lightning App Builder](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder) · original page: [Get Started With Dynamic Forms](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/get-started-with-dynamic-forms-lab)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Dynamic Forms, a Lightning App Builder feature that breaks the monolithic Record Detail component into individual field and section components. You can place these components anywhere on a Lightning record page, including in tabs and accordion sections, and control them with visibility rules. The unit walks through migrating an Opportunity record page with the migration wizard, adding the missing required field, trimming and reorganizing fields into a More Details tab, adding cross-object fields from a lookup, and replacing the Highlights Panel with the Dynamic Highlights Panel. It ends with a hands-on challenge on the Account page, including enabling Dynamic Forms on mobile.

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **3️⃣ Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App**](../03-build-a-custom-record-page-for-agentforce-360-platform-and-s/README.md) · [↪️ Next **5️⃣ Add Visibility Rules for Dynamic Pages**](../05-add-visibility-rules-for-dynamic-pages/README.md)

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

### 1. What Dynamic Forms is and why use it

- Dynamic Forms lets an admin configure record detail fields and sections inside the Lightning App Builder instead of the page layout editor.
- It breaks the Record Detail component into individual field and section components. You can place them anywhere on the page, including separate tabs and accordion sections.
- Visibility rules show users only the fields and sections they need, when they need them.
- Benefits: an instant upgrade from page layouts, dynamic layouts through visibility rules, and field and section management in the Lightning App Builder. It can also reduce the number of page layouts and record types you need. You can assign a Lightning page without also assigning a page layout.
- It helps with orgs that have several slightly different pages for different profiles or record types, or page layouts with 100+ fields.

### 2. How Dynamic Forms works and where it is supported

- Dynamic Forms adds a Fields tab to the component pane. It holds the Field Section component and a list of fields. You can put a Field Section anywhere on the page and fields anywhere within a Field Section.
- Two ways to start: create a fresh Lightning record page and drag sections and fields from the Fields tab, or open an existing record page and migrate it with the Dynamic Forms migration wizard.
- Dynamic Forms (desktop and mobile) is supported for most, but not all, standard LWC-enabled objects.
- If you open a record page for an object and see no Fields tab in the component panel, the object doesn't support Dynamic Forms. For example, Note has a fixed layout.
- Objects that aren't LWC-enabled, such as Campaigns, Products, and Tasks, still use information from the page layout.

### 3. Migrating a record page

- In Setup, open Lightning App Builder and edit the page. Click the Details tab, then click the record details to select the Record Detail component.
- In the properties pane, click Upgrade Now to start the migration wizard. Select the page layout (for example Opportunity Layout) and click Finish, then Save.
- If universally required fields were not on the layout you migrated from, they are not added automatically. In the unit, Forecast Category was missing from the Opportunity Layout.
- If required fields are missing from the page and have no values, users can't save a record after creating, editing, or cloning it. Fix this by dragging the missing field (for example Forecast Category) into a section, such as Opportunity Information.
- Choosing a layout in the wizard automatically adds that layout's fields and sections, which is faster than dragging every field by hand.
- After migration, each section and each field is its own component. The original Record Detail component is removed on purpose, because having both it and Dynamic Forms fields causes redundancy and can cause errors.
- The Lightning App Builder preview ignores field section density settings and always shows Comfy. Proper density is applied when users view the page.

### 4. Customizing the page for performance

- A page with many fields can have performance problems. Move lower-priority fields into tabs or accordion sections whose content isn't visible at page load.
- Steps in the unit: delete the empty Other Information section, add a new tab with Add Tab in the Tabs properties pane, set Tab Label to Custom, enter the Custom Label More Details, and drag the tab above Activity.
- To move an item between tabs, drag it onto the destination tab and hold briefly until the tab opens, then drop it. Keyboard users can cut and paste components.
- Field sections can have custom labels. For example, Description Information was relabeled Description.
- You can remove fields such as Main Competitor(s), Primary Campaign Source, and Next Step right in the builder. The column adjusts automatically. You can also reorder fields, for example dragging Stage above Close Date.
- For pages with 100+ fields, this optimization can significantly improve load time and reduce scrolling.

### 5. Cross-object fields

- Dynamic Forms can show data from related objects through cross-object fields on lookup relationships.
- In the Fields list, fields marked with an arrow icon (>) can be drilled into. The palette then shows the fields of the related object, and a breadcrumb at the top of the Fields tab tracks your location.
- In the unit, a Campaign Information field section was added to the More Details tab. Fields from Primary Campaign Source were added: Campaign Name, Campaign Owner, Active, and Description.
- The section shows content only if the opportunity has a campaign associated. In the unit, you set the Primary Campaign Source on Dickenson Mobile Generators to see the values.

### 6. Dynamic Highlights Panel

- The standard Highlights Panel takes its fields from the object's compact layout and its quick actions from the page layout.
- With Dynamic Forms you can replace it with the Dynamic Highlights Panel from the Fields tab. This lets you customize highlight fields and actions in the Lightning App Builder.
- It can contain up to 12 key record fields. The Primary Field is preset to the object's Name field.
- Add actions through the Add Action button in the properties pane. In the unit, the Edit action was added along with others such as Delete, Clone, and New Case.
- The unit's Opportunity highlight fields included Account Name, Close Date, and Amount.

### 7. Challenge summary

- Enable Dynamic Forms on Mobile.
- Upgrade the New Account Page to Dynamic Forms and add a More Information tab.
- Move the Additional Information, System Information, and Description Information sections to the More Information tab. Also move the Fax and SLA Expiration Date fields.
- Make sure the Record Detail - Mobile component isn't on the page.
- Replace the Highlights Panel with the Dynamic Highlights Panel. Use highlight fields Type, Industry, Phone, Rating, and Account Owner, and actions Edit, New Case, New Contact, and New Opportunity.
- Save the page before clicking Check Challenge.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Dynamic Forms | A Lightning App Builder feature that breaks the Record Detail component into individual field and section components, placeable anywhere on a record page and controllable with visibility rules. |
| Fields tab | The tab added to the Lightning App Builder component pane by Dynamic Forms. It contains the Field Section component and the list of fields. |
| Field Section | A component that groups fields. It can be placed anywhere on the page, including in tabs and accordions. |
| Dynamic Forms migration wizard | A wizard launched from the Record Detail component's Upgrade Now button. It converts a page layout's fields and sections into individual Dynamic Forms components. |
| Universally required fields | Fields required for the object regardless of layout. If missing from the migrated layout, they are not added automatically and must be added manually. |
| Cross-object field | A field from a related object reached through a lookup relationship. In the Fields list it is marked with an arrow icon (>). |
| Dynamic Highlights Panel | A Dynamic Forms component that replaces the Highlights Panel. It holds up to 12 fields and has actions configured in the Lightning App Builder. |
| Highlights Panel | The standard component whose fields come from the compact layout and whose actions come from the page layout. |
| Comfy density | The field section density that the Lightning App Builder preview always shows. Real density settings apply when users view the page. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain how Dynamic Forms pages differ from standard record pages.
- [ ] List the benefits of Dynamic Forms.
- [ ] Describe the two ways to start using Dynamic Forms.
- [ ] Know how to find Upgrade Now and run the migration wizard.
- [ ] Remember that universally required fields missing from the layout must be added manually.
- [ ] Explain why the Record Detail component is removed after migration.
- [ ] Know that the App Builder preview always shows Comfy density.
- [ ] Move field sections into tabs and use custom labels.
- [ ] Add cross-object fields by drilling into arrow-marked lookup fields.
- [ ] Replace the Highlights Panel with the Dynamic Highlights Panel (up to 12 fields, configurable actions).
- [ ] Know which objects don't support Dynamic Forms and how to tell.
- [ ] Review the Account page challenge requirements, including enabling Dynamic Forms on mobile.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which of the following are benefits of Dynamic Forms?

- [x] **A. Place fields and sections anywhere on the page** ✅
- [x] **B. Use visibility rules to show and hide fields and sections** ✅
- [x] **C. Reduce the number of page layouts and record types needed** ✅
- [x] **D. Assign a Lightning page without assigning a page layout** ✅

**Answer:** A, B, C, D

> [!TIP]
>
> **Why:** All four are listed benefits of Dynamic Forms: flexible placement, visibility rules, fewer layouts and record types, and no need to assign a page layout along with the Lightning page.

### Question 2

You open a record page for an object in the Lightning App Builder and see no Fields tab in the component panel. What does this mean?

- [x] **A. Dynamic Forms isn't supported for that object** ✅
- [ ] B. You haven't saved the page
- [ ] C. You need to enable mobile support first
- [ ] D. The page is already migrated

**Answer:** A

> [!TIP]
>
> **Why:** If the Fields tab is missing, the object doesn't support Dynamic Forms. Note is an example, because it has a fixed layout.

### Question 3

After migrating the Opportunity page, saving fails because a required field is missing. Why was Forecast Category not added by the wizard?

- [ ] A. The wizard never migrates required fields
- [x] **B. It wasn't on the Opportunity Layout page layout, and universally required fields not on the layout aren't added automatically** ✅
- [ ] C. It's a cross-object field
- [ ] D. It only appears on mobile

**Answer:** B

> [!TIP]
>
> **Why:** The wizard only brings over fields on the selected layout. Missing universally required fields must be dragged in manually, for example into Opportunity Information.

### Question 4

Why is the original Record Detail component removed after migration?

- [ ] A. It has a bug that deletes records
- [x] **B. Having both it and Dynamic Forms fields causes redundancy and can cause page errors** ✅
- [ ] C. It is only for mobile
- [ ] D. It cannot be used in tabs

**Answer:** B

> [!TIP]
>
> **Why:** The removal is intentional. Keeping both causes redundancy and can cause errors.

### Question 5

How can you improve performance on a record page with many fields after migration?

- [ ] A. Add more fields to the Highlights Panel
- [x] **B. Move lower-priority fields into tabs or accordion sections not visible at page load, and remove unneeded fields** ✅
- [ ] C. Switch the density to Comfy
- [ ] D. Add more page layouts

**Answer:** B

> [!TIP]
>
> **Why:** Fewer fields loading initially means faster pages. Tabs and accordions defer content, and removing unneeded fields reduces load.

### Question 6

How do you identify a cross-object field in the Fields list of the component palette?

- [ ] A. It has a lock icon
- [x] **B. It has an arrow icon (>) you can click to drill in** ✅
- [ ] C. It's listed under Field Section
- [ ] D. It is shown in bold

**Answer:** B

> [!TIP]
>
> **Why:** Lookup relationship fields are marked with an arrow. Clicking it shows the related object's fields, with a breadcrumb at the top.

### Question 7

What is true of the Dynamic Highlights Panel?

- [ ] A. It holds up to 12 key record fields
- [ ] B. Its Primary Field is preset to the object's Name field
- [ ] C. Actions can be customized in the Lightning App Builder
- [x] **D. All of the above** ✅

**Answer:** D

> [!TIP]
>
> **Why:** All the statements are true. Unlike the standard Highlights Panel, it doesn't depend on the compact layout or page layout actions.

### Question 8

The fields in a migrated Field Section look more spread out in the Lightning App Builder than expected. Why?

- [ ] A. The page is corrupted
- [x] **B. The App Builder preview ignores density settings and always shows Comfy** ✅
- [ ] C. Field sections can't be compact
- [ ] D. Cross-object fields add spacing

**Answer:** B

> [!TIP]
>
> **Why:** The preview always shows Comfy. Proper density settings apply when the page is displayed to users.

### Question 9

Which objects still use information from the page layout because they aren't LWC-enabled?

- [ ] A. Opportunity and Account
- [x] **B. Campaigns, Products, and Tasks** ✅
- [ ] C. Contact and Lead
- [ ] D. Case and Opportunity

**Answer:** B

> [!TIP]
>
> **Why:** The unit names Campaigns, Products, and Tasks as non-LWC-enabled objects that still use page layout information.

### Question 10

Where do the Highlights Panel's fields and actions come from, as opposed to the Dynamic Highlights Panel?

- [x] **A. Fields from the compact layout, actions from the page layout** ✅
- [ ] B. Fields from the page layout, actions from the compact layout
- [ ] C. Both from the Lightning page properties
- [ ] D. Both from Flow

**Answer:** A

> [!TIP]
>
> **Why:** The standard Highlights Panel uses the compact layout for fields and page layout for quick actions. The Dynamic Highlights Panel lets you configure both in the App Builder.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A, B, C, D |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | D |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Get Started With Dynamic Forms](https://trailhead.salesforce.com/content/learn/modules/lightning_app_builder/get-started-with-dynamic-forms-lab)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Lightning App Builder**](../README.md) · [⬅️ Previous **3️⃣ Build a Custom Record Page for Agentforce 360 Platform and Salesforce Mobile App**](../03-build-a-custom-record-page-for-agentforce-360-platform-and-s/README.md) · [↪️ Next **5️⃣ Add Visibility Rules for Dynamic Pages**](../05-add-visibility-rules-for-dynamic-pages/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
