# Meet Flow Builder

> [!NOTE]
>
> Section 3 of 4 · Module [Flow Builder Basics](https://trailhead.salesforce.com/content/learn/modules/flow-basics) · original page: [Meet Flow Builder](https://trailhead.salesforce.com/content/learn/modules/flow-basics/meet-flow-builder)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit introduces Flow Builder, the tool for building flows in Salesforce. It covers how to open Flow Builder, the parts of its interface (toolbox, canvas, button bar), the three building blocks of a flow (elements, connectors, resources), the three categories of elements (interaction, data, logic), useful keyboard shortcuts, and why you should plan a business process before automating it.

---
---

[↩️ Back to **Flow Builder Basics**](../README.md) · [⬅️ Previous **2️⃣ Go with the Flow**](../02-go-with-the-flow/README.md) · [↪️ Next **4️⃣ Learn About Flow Variables**](../04-learn-about-flow-variables/README.md)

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

### 1. Opening Flow Builder

- Click the App Launcher, enter `auto` in the Search apps and items box, select Automation, then click New in the Flows panel.
- The New Automation window lists the types of flows you can create. Under Frequently Used, select a flow type to open Flow Builder.

### 2. Flow Builder user interface

- Toolbox: lists the elements and resources you've built in your flow. You can also create resources such as variables, formulas, and choices here.
- Canvas: the working area where you add elements. Adding elements builds a visual diagram of the flow.
- Button bar: shows whether the flow is active, how long ago it was saved, and whether it has warnings or errors.
- Button bar controls: show or hide the Toolbox, Select Elements (select several elements to copy them elsewhere), Undo and Redo, show or hide the Errors and Warnings pane, and open Version Properties (rename the version and configure how it runs).
- Auto-Layout/Free-Form chooses the layout style. Auto-Layout is recommended whenever possible because it has additional features.
- View Tests is available on record-triggered flows. It creates test scenarios that run automatically when the flow runs, confirm the flow works as intended, and show custom error messages when it doesn't.
- Save and Save As New Version save your work. Activate makes the current version the one users encounter. A flow can have several versions, and you can activate any one of them, even if it isn't the most recent.
- Run runs the most recent saved version of the open flow. Unsaved changes aren't included.
- Debug tests the most recent saved version by feeding it sample data and reviewing what it does.

### 3. Flow building blocks

- Flows use three building blocks: elements, connectors, and resources.
- Elements are nodes on the canvas that make things happen.
- Connectors are lines on the canvas that define the path the flow takes and tell it which element to execute next.
- Resources are containers that don't appear on the canvas but are referenced by elements. Each holds a value or a formula that resolves to a value. For example, a flow can find an account's ID, store it in a variable, and later use that variable to choose which account to update.

### 4. Element categories

- Interaction elements interact with users. Data elements interact with Salesforce data. Logic elements interact with the flow itself.
- Interaction: the Screen element displays data to users or collects information, using standard components such as text, images, text entry, radio buttons, dropdowns, and file upload. You can add third-party or custom components.
- Interaction: the Action element reaches out to users, associates, customers, and external systems. It can create Chatter posts, send emails, submit records for approval, send mobile notifications, and push outbound messages. Developers can build custom actions in Apex.
- Interaction: the Subflow element calls an autolaunched flow from another flow. It interacts with other flows, not users.
- Data elements look up, create, update, and delete Salesforce records, one at a time or many at once.
- Logic elements evaluate and manipulate data. They can create multiple paths with criteria, update temporary data for later use, create loops over groups of data, pause the flow until a specified time, and change the contents or order of a collection.
- Logic operates only inside the flow. Data changed by logic elements is available only until the flow finishes. To keep data afterward, use a data element or an action that sends it to an external system.

### 5. Connectors and resources

- Most of the time the flow follows connectors from one element to the next. Other connector types send the flow down different paths in certain circumstances; other Flow badges cover them.
- You can create resources as needed, but many elements create them for you.
- A resource can store a single value, a formula, a formatted block of text, a whole record with all its values, or a collection of records. Variables are the most common type of resource.

### 6. Keyboard shortcuts

- Move the canvas: arrow keys.
- Zoom in: `CTRL+Alt+=` or `CTRL+Mouse Wheel Up` on Windows, and `Command+Option+=` or `Command+Mouse Wheel Up` on Mac.
- Zoom out: `CTRL+Alt+-` or `CTRL+Mouse Wheel Down` on Windows, and `Command+Option+-` or `Command+Mouse Wheel Down` on Mac.
- Zoom to fit: `CTRL+Alt+1` on Windows, `Command+Option+1` on Mac. Reset zoom: `CTRL+Alt+0` on Windows, `Command+Option+0` on Mac.
- Switch focus to another panel: `F6`.
- Undo: `CTRL+Z` or `Command+Z`. Redo: `CTRL+Y` or `Command+Y`. Save as: `Shift+CTRL+S` or `Shift+Command+S`.

### 7. Plan out the flow

- Plan the business process before automating it. Planning helps you spot problems early, identify extra resources you need, and possibly switch to a different solution before you're too deep.
- Example plan: Screen collects the contact's first name, last name, and account, and asks what to do if a match exists (Interaction). Get Records looks for a matching contact (Data). A Decision checks whether a match was found (Logic). Create Records creates the contact if there's no match (Data). Update Records updates it if there is a match (Data). An Action confirms what happened in Chatter (Interaction). A final Screen confirms the flow is done (Interaction).


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Flow Builder | The Salesforce tool for building flows, reached through App Launcher > Automation > New. |
| Toolbox | The panel listing the elements and resources in your flow, where you can also create resources. |
| Canvas | The working area where you add elements to build a visual diagram of the flow. |
| Button bar | The bar showing flow status and holding controls such as Save, Activate, Run, and Debug. |
| Element | A node on the canvas that makes something happen. Elements are interaction, data, or logic. |
| Connector | A line on the canvas that defines the path of the flow and tells it which element to execute next. |
| Resource | A container, not shown on the canvas, that holds a value, formula, text, record, or collection and is referenced by elements. |
| Screen element | An interaction element that displays information to users or collects input. |
| Action element | An interaction element that does things such as send emails, post to Chatter, submit for approval, send notifications, or push outbound messages. |
| Subflow element | An element that calls an autolaunched flow from another flow. |
| Debug | Tests the most recent saved version of the flow with sample data. |
| Activate | Makes a chosen version of a flow the version users encounter. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can describe how to open Flow Builder from the App Launcher.
- [ ] I can name the toolbox, canvas, and button bar and say what each does.
- [ ] I can explain the difference between Run and Debug.
- [ ] I can name the three flow building blocks and what each does.
- [ ] I can list the three element categories and give examples of each.
- [ ] I know that logic changes last only while the flow runs.
- [ ] I can name the zoom, undo, redo, and save-as keyboard shortcuts.
- [ ] I can explain why you plan a process before building a flow.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What does a flow connector do?

- [ ] A. It tells Salesforce which flow to start next.
- [ ] B. It tells the flow which resource to create next.
- [x] **C. It tells the flow which element to execute next.** ✅
- [ ] D. It tells the flow which external database to connect to.

**Answer:** C

> [!TIP]
>
> **Why:** Connectors are lines on the canvas that define the path the flow takes and tell it which element to execute next. They don't start other flows, create resources, or connect to databases.

### Question 2

Which flow element can send an email?

- [ ] A. Send Email
- [x] **B. Action** ✅
- [ ] C. Subflow
- [ ] D. Screen

**Answer:** B

> [!TIP]
>
> **Why:** The Action element can send emails, along with Chatter posts, approval submissions, mobile notifications, and outbound messages. There's no 'Send Email' element. Subflow calls another flow, and Screen displays or collects information.

### Question 3

What are the three building blocks of a flow?

- [x] **A. Elements, connectors, and resources** ✅
- [ ] B. Screens, actions, and variables
- [ ] C. Toolbox, canvas, and button bar
- [ ] D. Interaction, data, and logic

**Answer:** A

> [!TIP]
>
> **Why:** Flows use elements, connectors, and resources. The toolbox, canvas, and button bar are parts of the interface, and interaction, data, and logic are the element categories.

### Question 4

Which element category interacts with the flow itself, for example by creating decision paths or loops?

- [ ] A. Interaction
- [ ] B. Data
- [x] **C. Logic** ✅
- [ ] D. Resource

**Answer:** C

> [!TIP]
>
> **Why:** Logic elements evaluate and manipulate data inside the flow, with paths, loops, and pauses. Interaction elements work with users and data elements work with Salesforce records. Resources aren't an element category.

### Question 5

Which of the following are data elements' capabilities?

- [x] **A. Look up Salesforce records** ✅
- [x] **B. Create Salesforce records** ✅
- [x] **C. Update and delete Salesforce records** ✅
- [ ] D. Display radio buttons to users

**Answer:** A, B, C

> [!TIP]
>
> **Why:** Data elements look up, create, update, and delete records. Displaying radio buttons is a job for the Screen element, which is an interaction element.

### Question 6

What does the Debug button do?

- [ ] A. Runs the flow with unsaved changes included
- [ ] B. Activates the current version
- [x] **C. Tests the most recent saved version with sample data and shows what it does** ✅
- [ ] D. Deletes errors from the flow

**Answer:** C

> [!TIP]
>
> **Why:** Debug tests the most recent saved version by feeding it sample data so you can review its behavior. Unsaved changes aren't included, and it doesn't activate the flow or fix errors.

### Question 7

Data changed by a logic element is available when?

- [ ] A. Permanently in the Salesforce database
- [x] **B. Only until the flow finishes running** ✅
- [ ] C. Only on the canvas
- [ ] D. Until the next version is activated

**Answer:** B

> [!TIP]
>
> **Why:** Logic operates only in the flow, so its results are available only until the flow finishes. To keep data you need a data element or an action that sends it to an external system.

### Question 8

Which element lets one flow call an autolaunched flow?

- [ ] A. Screen
- [ ] B. Action
- [x] **C. Subflow** ✅
- [ ] D. Decision

**Answer:** C

> [!TIP]
>
> **Why:** The Subflow element calls an autolaunched flow from another flow. It interacts with other flows rather than users.

### Question 9

Which layout style does Salesforce recommend in Flow Builder whenever possible?

- [ ] A. Free-Form
- [x] **B. Auto-Layout** ✅
- [ ] C. Tabular
- [ ] D. Toolbox

**Answer:** B

> [!TIP]
>
> **Why:** Auto-Layout is recommended because it has additional features, and the examples in the badge use it.

### Question 10

In the planning example, which element type is used to look for a matching contact record?

- [ ] A. Interaction (Screen)
- [x] **B. Data (Get Records)** ✅
- [ ] C. Logic (Decision)
- [ ] D. Interaction (Action)

**Answer:** B

> [!TIP]
>
> **Why:** Get Records is a data element that looks up Salesforce records. The Decision then checks whether a match was found.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | A, B, C |
| 6 | C |
| 7 | B |
| 8 | C |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Meet Flow Builder](https://trailhead.salesforce.com/content/learn/modules/flow-basics/meet-flow-builder)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Flow Builder Basics**](../README.md) · [⬅️ Previous **2️⃣ Go with the Flow**](../02-go-with-the-flow/README.md) · [↪️ Next **4️⃣ Learn About Flow Variables**](../04-learn-about-flow-variables/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
