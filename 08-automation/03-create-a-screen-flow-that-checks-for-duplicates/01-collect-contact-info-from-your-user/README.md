# Collect Contact Info from Your User

> [!NOTE]
>
> Section 1 of 5 · Project [Create a Screen Flow That Checks for Duplicates](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow) · original page: [Collect Contact Info from Your User](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/collect-contact-info-from-your-user)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit starts building a screen flow in Flow Builder that helps prevent duplicate contacts. You create a screen flow named New Contact, add a record variable for a Contact, and build a screen with Name, Choice Lookup (parent Account), and Email components. Each component stores its output in the record variable. When you run the flow, it shows the screen and then restarts after Finish, because nothing follows the screen yet. Later steps in the project compare the email to existing contacts in the org. The overall project goal is a flow that captures user input, queries for a matching record, asks whether to update it, creates or updates the record, and links to the result.

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [↪️ Next **2️⃣ Check for a Matching Contact in Your Org**](../02-check-for-a-matching-contact-in-your-org/README.md)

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

### 1. Project goal and why it matters

- The finished project is a screen flow that captures user input, queries the org for a matching record, asks whether to update the match or make no changes, creates or updates a record, and provides a link to the record.
- Duplicate data harms org integrity, frustrates users, and hinders advanced technologies such as Data 360.
- The flow lets users create new contacts, but offers to update an existing contact if one with the same email address already exists.
- This unit covers only the first part: collecting the data on a screen and storing it in a variable.

### 2. Create the flow

- Open the App Launcher, search for `auto`, and select Automation.
- In the Flows panel click New, then under Frequently Used select Screen Flow. The Flow Builder canvas opens.
- Save the flow with Flow Label `New Contact` and Flow API Name `New_Contact`.
- Before a screen is connected to Start, you may see an error that the flow cannot run because nothing is connected to the Start element. It is expected and fixed by adding the screen.

### 3. Create the Contact record variable

- In the Toolbox, on the Manager tab, click New Resource and choose Resource Type Variable.
- Set API Name to `contact`, Data Type to Record, and Object to Contact.
- A record variable stores all fields for one contact in a single place, which makes the data easier to use later.

### 4. Create the Screen element

- On the path after Start, click the add (+) icon and select Screen.
- Set Label to `Contact Info`. The API Name is automatically set to `Contact_Info`.
- After clicking Done the canvas shows Start, the Contact Info screen, and End. Save the flow.

### 5. Name component

- Click the Contact Info element to open the Edit Screen window (the screen canvas). Search the Components tab for `name` and click Name to add it.
- Set API Name to `contactName`.
- Under Advanced, select Manually assign variables, then in Store Output Values to Select Variables map First Name to `contact` > First Name and Last Name to `contact` > Last Name.

### 6. Choice Lookup component

- Add Choice Lookup below the Name component so the user can pick the contact's parent account.
- Set Label to `Account` (API Name becomes `Account`), enable Require, and set Let Users Select Multiple Options to No.
- Create a new choice resource: Resource Type Record Choice Set, API Name `AllAccounts`, Object Account, Condition Requirements None—Get All Account Records, Sort Order Ascending, Sort By Name.
- Choice Label is Name, Data Type is Text, Choice Value is Id.
- Under storing the chosen value, Field is Account ID and Variable is `contact` > Account ID (the second one listed).
- Click Done to close the New Choice Resource window, then Done to close Edit Screen, and save.

### 7. Email component

- Add the Email component. Set API Name `contactEmail`, Label `Email`, and Required to True.
- The field must be required because the flow later uses the email value to find duplicate contacts.
- Under Advanced, select Manually assign variables and set Value to `contact` > Email. Click Done and save.

### 8. Run the flow

- Click Run in the toolbar, enter values, select an account, and click Finish.
- Nothing else happens on Finish because no elements follow the screen; the flow simply runs again and shows the screen again.
- So far the flow only collects input and stores it in flow variables. The next step is to compare the input with data in the org.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Screen flow | A flow type that requires user interaction, using screens to collect or display information. |
| Record variable | A flow variable of Data Type Record that holds all fields for one record of a specified object, such as `contact`. |
| Screen element | A flow element that displays screen components to request or show information to users. |
| Screen component | An item on a screen, such as Name, Email, or Choice Lookup, used to request or display information. |
| Choice Lookup | A screen component that lets a user select a record from a list of choices, such as accounts. |
| Record Choice Set | A choice resource that builds choices from the records of an object, with a label, value, sort, and filter. |
| Manually assign variables | An Advanced setting on a screen component that stores the component's output values in chosen flow variables. |
| Screen canvas | The Edit Screen window where you add and configure components on a screen. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can state the overall goal of the screen flow (capture, query, ask, create/update, link).
- [ ] I can create a Screen Flow from Automation in the App Launcher.
- [ ] I can create the `contact` record variable with Object Contact.
- [ ] I can add a Screen element labeled Contact Info.
- [ ] I can map the Name component to `contact` First Name and Last Name using Manually assign variables.
- [ ] I can configure the Choice Lookup with the `AllAccounts` record choice set and store its value in `contact` > Account ID.
- [ ] I can add a required Email component and map it to `contact` > Email.
- [ ] I can explain why the flow restarts after Finish at this stage.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which Resource Type and Data Type do you use to store all fields for one contact in the flow?

- [x] **A. Variable with Data Type Record and Object Contact** ✅
- [ ] B. Variable with Data Type Text
- [ ] C. Formula with Data Type Record
- [ ] D. Constant with Object Contact

**Answer:** A

> [!TIP]
>
> **Why:** A record variable (Resource Type Variable, Data Type Record, Object Contact) holds all fields for one contact. Text holds a single string, and formulas and constants do not store user-entered record data.

### Question 2

What is the API Name of the record variable created in this unit?

- [ ] A. Contact_Info
- [x] **B. contact** ✅
- [ ] C. New_Contact
- [ ] D. contactName

**Answer:** B

> [!TIP]
>
> **Why:** The record variable is named `contact`. `Contact_Info` is the screen, `New_Contact` is the flow, and `contactName` is the Name component.

### Question 3

Why must the Email component be required?

- [ ] A. Flow Builder will not save without it
- [x] **B. The flow later uses the email to find duplicate contacts** ✅
- [ ] C. Required fields are shown first
- [ ] D. Email is the only field a Contact needs

**Answer:** B

> [!TIP]
>
> **Why:** The flow uses the email value to look for existing contacts, so it cannot be empty.

### Question 4

What happens when you click Finish while running the flow at the end of this unit?

- [ ] A. A contact is created
- [ ] B. An existing contact is updated
- [x] **C. The flow runs again and shows the screen** ✅
- [ ] D. An error is thrown

**Answer:** C

> [!TIP]
>
> **Why:** No elements follow the screen yet, so nothing is saved and the flow simply restarts.

### Question 5

Which settings correctly configure the AllAccounts record choice set?

- [x] **A. Object Account, Condition Requirements None—Get All Account Records, Sort By Name Ascending** ✅
- [ ] B. Object Contact, filter on Email
- [ ] C. Object Account, only Closed accounts
- [ ] D. Object User, Sort by Id

**Answer:** A

> [!TIP]
>
> **Why:** The choice set uses Account as the object, gets all accounts with no condition, and sorts by Name ascending.

### Question 6

For the Choice Lookup, which values are used for the choice label and value?

- [ ] A. Label Id, Value Name
- [x] **B. Label Name, Value Id** ✅
- [ ] C. Label Name, Value Name
- [ ] D. Label Email, Value Id

**Answer:** B

> [!TIP]
>
> **Why:** The user sees the account Name as the label, while the Id is stored as the value so it can be saved in `contact` > Account ID.

### Question 7

How do you store the Name component's values in the `contact` variable?

- [x] **A. Advanced > Manually assign variables, mapping First Name and Last Name to contact fields** ✅
- [ ] B. Automatic, no setup needed
- [ ] C. Create an Assignment element
- [ ] D. Use a Get Records element

**Answer:** A

> [!TIP]
>
> **Why:** In the component's Advanced section, select Manually assign variables and map First Name and Last Name to `contact` > First Name and Last Name.

### Question 8

Which are true of the Choice Lookup configuration in this unit? (Select all that apply.)

- [x] **A. It is required** ✅
- [ ] B. Users can select multiple options
- [x] **C. Its value is stored in `contact` > Account ID** ✅
- [x] **D. It uses Resource Type Record Choice Set** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** Require is enabled, a record choice set is used, and the value goes to Account ID on `contact`. Multiple selection is set to No.

### Question 9

Which Flow Label and API Name are used when saving the flow?

- [x] **A. New Contact / New_Contact** ✅
- [ ] B. Contact Info / Contact_Info
- [ ] C. Screen Flow / Screen_Flow
- [ ] D. New Contact / contact

**Answer:** A

> [!TIP]
>
> **Why:** The flow is saved as label `New Contact` with API Name `New_Contact`; Contact Info is the screen's label.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | A, C, D |
| 9 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Collect Contact Info from Your User](https://trailhead.salesforce.com/content/learn/projects/build-a-simple-flow/collect-contact-info-from-your-user)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Create a Screen Flow That Checks for Duplicates**](../README.md) · [↪️ Next **2️⃣ Check for a Matching Contact in Your Org**](../02-check-for-a-matching-contact-in-your-org/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
