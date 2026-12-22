# Create a Screen Flow That Checks for Duplicates

> [!NOTE]
>
> Study guide for the Trailhead project [Create a Screen Flow That Checks for Duplicates](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow) · 5 sections · 46 quiz questions · ~1 hr 5 mins · +500 points.

> [!IMPORTANT]
>
> **HOW TO USE THIS GUIDE**
>
> Work through the sections in order. Each one summarises the unit and ends with a fully answered quiz that explains why each answer is correct.

---
---

[↩️ Back to **Automation**](../README.md) · [⬅️ Previous **2️⃣ Build a Discount Approval Process**](../02-build-a-discount-approval-process/README.md) · [↪️ Next **4️⃣ Flow Builder Basics**](../04-flow-builder-basics/README.md)

---
---

## 📋 Table of Contents

- [🗺️ Sections](#-sections)
- [✅ Quick Revision Checklist](#-quick-revision-checklist)
- [🔗 Source](#-source)

[🔝 Back to **Top**](#-table-of-contents)

---

## 🗺️ Sections

1. [1️⃣ Collect Contact Info from Your User](01-collect-contact-info-from-your-user/README.md) · 9 questions
   - This unit starts building a screen flow in Flow Builder that helps prevent duplicate contacts. You create a screen flow named New Contact, add a record variable for a Contact, and build a screen with Name, Choice Lookup (parent Account), and Email components. Each component stores its output in the record variable. When you run the flow, it shows the screen and then restarts after Finish, because nothing follows the screen yet. Later steps in the project compare the email to existing contacts in the org. The overall project goal is a flow that captures user input, queries for a matching record, asks whether to update it, creates or updates the record, and links to the result.
2. [2️⃣ Check for a Matching Contact in Your Org](02-check-for-a-matching-contact-in-your-org/README.md) · 10 questions
   - In this unit, you add two elements to a simple screen flow. First, a Get Records element named `Find_a_Match` looks in your org for an existing Contact whose Email equals the email the user entered on the Contact Info screen. Second, a Decision element named `Match_Found` checks whether a record came back. It has two paths: a `Found` outcome and a default outcome labeled `Not Found`. The unit takes about 10 minutes and ends with a hands-on challenge worth 100 points. The next unit builds on the Found path by adding a screen and another decision to confirm what the user wants to do.
3. [3️⃣ Confirm Whether to Update the Contact](03-confirm-whether-to-update-the-contact/README.md) · 9 questions
   - In this unit, you extend the Found path of a screen flow. After the `Match Found?` decision finds an existing contact with the same email address, you add a screen named `Update or Leave`. The screen shows the existing and newly entered values and has a toggle for the user's choice. You then add a Decision element, `What Did User Choose`, that splits the Found path into two paths: update the existing contact, or do nothing. The flow then has three paths in total. Two of them still need elements that act on the data, which you build in the next unit.
4. [4️⃣ Create or Update a Contact](04-create-or-update-a-contact/README.md) · 9 questions
   - This unit finishes the data elements of a simple duplicate-checking flow. On the Update Existing path, you use an Assignment element to put the matched contact's ID into the `contact` record variable. Then you use an Update Records element to update that contact with every value in the variable. On the Not Found path, you use a Create Records element to create a new contact from the same record variable. Keeping all the values in one record variable means you don't have to map each field one by one. The unit takes about 10 minutes and ends with a hands-on challenge worth 100 points. The next unit adds two screens that tell the user what happened.
5. [5️⃣ Present Confirmation Screens](05-present-confirmation-screens/README.md) · 9 questions
   - This unit finishes the flow built in earlier parts of the project by adding confirmation screens. Good UX tells users what changed, so you create a text formula resource that builds a record URL, then add a Contact Updated screen and a Contact Created screen. Each screen shows a Display Text component with a link to the affected contact record. You build the Contact Updated screen first, then copy and paste it to make the Contact Created screen. The unit takes about 15 minutes and ends with a challenge worth 100 points.

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

### Collect Contact Info from Your User

- [ ] I can state the overall goal of the screen flow (capture, query, ask, create/update, link).
- [ ] I can create a Screen Flow from Automation in the App Launcher.
- [ ] I can create the `contact` record variable with Object Contact.
- [ ] I can add a Screen element labeled Contact Info.
- [ ] I can map the Name component to `contact` First Name and Last Name using Manually assign variables.
- [ ] I can configure the Choice Lookup with the `AllAccounts` record choice set and store its value in `contact` > Account ID.
- [ ] I can add a required Email component and map it to `contact` > Email.
- [ ] I can explain why the flow restarts after Finish at this stage.

### Check for a Matching Contact in Your Org

- [ ] I can describe what the Get Records element `Find a Match` queries and why.
- [ ] I can recall its settings: Object Contact, Email Equals contact > Email, All Conditions Are Met (AND), other fields left at defaults.
- [ ] I know the Decision label `Match Found?` (`Match_Found`) and outcome `Found`.
- [ ] I can explain the condition: Contact from Find a Match > Entire Resource, Is Blank, False.
- [ ] I know the default outcome is labeled `Not Found`.
- [ ] I know the flow must be saved after each element is added.
- [ ] I know the next unit adds a screen and another decision to confirm the user's choice when a match is found.

### Confirm Whether to Update the Contact

- [ ] Add the `Update or Leave` screen on the Found path after `Match Found?`.
- [ ] Add Display Text with API Name `duplicateInfo`, using `Find_a_Match` for existing values and `contact` for new values.
- [ ] Add the Toggle with API Name `update_toggle` and the correct label, active label and inactive label.
- [ ] Add the `What Did User Choose` Decision after the screen.
- [ ] Set the `Update Existing` outcome condition to the toggle's value Equals True.
- [ ] Set the Default Outcome label to `Do Nothing`.
- [ ] Save the flow after each step.

### Create or Update a Contact

- [ ] Update Existing path: Assignment `Set Contact ID`, with `contact > Contact ID` Equals `Contact from Find a Match > Contact ID`.
- [ ] Then add Update Records `Update_Contact`, using the IDs and all field values from the `contact` record variable.
- [ ] Not Found path: Create Records `Create_Contact`, set From a Record Variable, One record, using the `contact` variable.
- [ ] Save the flow after each element.
- [ ] Next unit: two screens that tell the user what happened.

### Present Confirmation Screens

- [ ] I can create a Text formula `contactURL` that uses `&` to build the contact URL.
- [ ] I can add a Screen named Contact Updated on the Update Existing path.
- [ ] I can add a Display Text component and turn the contact's name into a link to `{!contactURL}`.
- [ ] I can copy and paste an element to create the Contact Created screen on the Not Found path.
- [ ] I know that API names must be unique within a flow.
- [ ] I know how to run and debug the flow.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- [Create a Screen Flow That Checks for Duplicates](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Automation**](../README.md) · [⬅️ Previous **2️⃣ Build a Discount Approval Process**](../02-build-a-discount-approval-process/README.md) · [↪️ Next **4️⃣ Flow Builder Basics**](../04-flow-builder-basics/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
