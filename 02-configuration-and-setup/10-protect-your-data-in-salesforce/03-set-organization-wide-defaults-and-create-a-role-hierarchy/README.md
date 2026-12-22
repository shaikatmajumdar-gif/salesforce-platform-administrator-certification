# Set Organization-Wide Defaults and Create a Role Hierarchy

> [!NOTE]
>
> Section 3 of 5 · Project [Protect Your Data in Salesforce](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce) · original page: [Set Organization-Wide Defaults and Create a Role Hierarchy](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/set-defaults-and-create-role-hierarchy)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project in which you build the data-access foundation for a recruiting scenario. You create three custom objects (Applicant, Interviewer and Position), add a `Status` picklist to Position, and set the organization-wide defaults (OWD) for those objects to Private. You then extend the role hierarchy with new roles under the VP of Services, Director of Direct Sales and SVP of Human Resources, and assign users to those roles. The scenario matters because Private defaults restrict record access, and the role hierarchy gives managers, directors and VPs access to the records owned by the people below them. The unit ends with a challenge worth 100 points that checks your work in your own hands-on org.

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [⬅️ Previous **2️⃣ Create New Users and Allow a User to Delete Accounts**](../02-create-new-users-and-allow-a-user-to-delete-accounts/README.md) · [↪️ Next **4️⃣ Create Sharing Rules**](../04-create-sharing-rules/README.md)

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

### 1. Scenario and purpose

- Profiles and permissions set which objects users can access. Record-level access (which individual records they can view and edit) is set separately with sharing settings.
- The project sets a baseline of access with organization-wide defaults. This baseline can leave directors and VPs without the access they need, and the role hierarchy addresses that.
- The finished objects (Applicants, Interviewers, Positions) are ready for sharing. The next project step sets up sharing rules so the recruitment team can share applicant information.

### 2. Create custom objects

- Go to Setup, then Object Manager, then Create, then Custom Object.
- You create three objects: Applicant, Interviewer and Position. The first two are marked 'Starts with vowel sound' and Position is not, because the article is 'an' for Applicant and Interviewer and 'a' for Position.
- For each object, set the Record Name Data Type to Text and select Allow Reports and Allow Search.
- Use Save & New between objects and Save on the last one.

### 3. Add the Status picklist to Position

- In the Position object, open Fields & Relationships, click New and choose Picklist.
- Set the Field Label to `Status`. Choose 'Enter values, with each value separated by a new line' and enter `New`, `Open` and `Closed`.
- Select 'Restrict picklist to the values defined in the value set', then click Next, Next and Save.

### 4. Set organization-wide defaults

- In Setup, open Quick Find, search for Sharing Settings and select it. Click Edit in the Organization-Wide Defaults area.
- Set the Default Internal Access for Applicant, Interviewer and Position to Private.
- Click Save. A notice says that sharing operations have been initiated and that certain operations may not be available. This is expected while the recalculation runs.
- With Private, users can see only the records they own, plus records shared with them through the role hierarchy, sharing rules and so on.

### 5. Build the role hierarchy

- In Setup, search for Roles, select Set Up Roles and click Expand All.
- Below CEO, add `VP of Services`. Under it, add `Accounts Receivable` and `Customer Support Director`.
- Add `Customer Support Rep` reporting to Customer Support Director.
- Add `Sales Engineer` reporting to Director, Direct Sales.
- Add `Recruiter` reporting to SVP, Human Resources.
- For each role, the label and the 'Role Name as displayed on reports' are the same. Use Save & New for each role except the last, and Save on the last one.
- Because roles above in the hierarchy inherit access to records owned by roles below (when Grant Access Using Hierarchies is on), the hierarchy gives directors and VPs access to their reports' records even under Private defaults.

### 6. Assign users to roles

- In Roles, click Expand All, then click Assign next to a role. In the Available Users picklist, select All Users, pick the user, click the Add arrow and Save.
- Noah Larkin is assigned to VP of Services, Maya Lorrette to Accounts Receivable, Amy Daniels to Sales Engineer, Ted Kim to Recruiter, and you to Customer Support Rep.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Organization-Wide Defaults (OWD) | The baseline level of access users have to records they do not own, set per object in Sharing Settings. |
| Private | An OWD setting where only the record owner and users above them in the role hierarchy can view and edit the record, unless access is opened up some other way. |
| Role hierarchy | A structure of roles that gives users higher in the hierarchy access to records owned by users below them. |
| Custom object | An object created to store data specific to your organization, such as Applicant, Interviewer or Position. |
| Restrict picklist to the values defined in the value set | A picklist option that stops users and API calls from saving values that are not in the defined list. |
| Sharing Settings | The Setup page where you configure OWDs and sharing rules. |
| Role Name as displayed on reports | The role name that appears in reports for a role. In this project it matches the role label. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Create the Applicant, Interviewer and Position custom objects with Text record names, Allow Reports and Allow Search.
- [ ] Know when to select 'Starts with vowel sound'.
- [ ] Add a restricted `Status` picklist to Position with New, Open and Closed.
- [ ] Set OWD default internal access to Private for all three objects in Sharing Settings.
- [ ] Build the roles VP of Services, Accounts Receivable, Customer Support Director, Customer Support Rep, Sales Engineer and Recruiter under the correct parents.
- [ ] Assign Noah Larkin, Maya Lorrette, Amy Daniels, Ted Kim and yourself to the correct roles.
- [ ] Explain why the role hierarchy matters when OWDs are Private.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which default internal access setting do you apply to Applicant, Interviewer and Position?

- [ ] A. Public Read Only
- [ ] B. Public Read/Write
- [x] **C. Private** ✅
- [ ] D. Controlled by Parent

**Answer:** C

> [!TIP]
>
> **Why:** The project sets all three custom objects to Private so that users see only their own records, plus any records shared with them through the hierarchy or sharing rules. The other options open up access more than the project requires.

### Question 2

Where do you configure organization-wide defaults?

- [x] **A. Setup > Sharing Settings** ✅
- [ ] B. Setup > Profiles
- [ ] C. Setup > Object Manager > Page Layouts
- [ ] D. Setup > Flows

**Answer:** A

> [!TIP]
>
> **Why:** OWDs are edited in Setup > Sharing Settings. Profiles control object and field permissions, not the record-level baseline.

### Question 3

Which values do you enter for the `Status` picklist on Position?

- [ ] A. Draft, Active, Retired
- [x] **B. New, Open, Closed** ✅
- [ ] C. Applied, Hired, Rejected
- [ ] D. Open, In Progress, Done

**Answer:** B

> [!TIP]
>
> **Why:** The project specifies New, Open and Closed, entered one per line, with the picklist restricted to those values.

### Question 4

Which role does the Recruiter role report to?

- [ ] A. VP of Services
- [ ] B. Director, Direct Sales
- [x] **C. SVP, Human Resources** ✅
- [ ] D. Customer Support Director

**Answer:** C

> [!TIP]
>
> **Why:** Recruiter reports to SVP, Human Resources. Sales Engineer reports to Director, Direct Sales, and the Customer Support roles sit under VP of Services.

### Question 5

Which role does Sales Engineer report to?

- [ ] A. Customer Support Director
- [x] **B. Director, Direct Sales** ✅
- [ ] C. VP of Services
- [ ] D. CEO

**Answer:** B

> [!TIP]
>
> **Why:** Sales Engineer is created under Director, Direct Sales.

### Question 6

Why do the Applicant and Interviewer objects select 'Starts with vowel sound' while Position does not?

- [ ] A. Because they are standard objects
- [x] **B. Because the label starts with a vowel sound, so the article is 'an' rather than 'a'** ✅
- [ ] C. Because it makes them searchable
- [ ] D. Because it makes them private

**Answer:** B

> [!TIP]
>
> **Why:** The checkbox only controls whether the grammatical article used in the UI is 'an' or 'a'. Applicant and Interviewer start with vowel sounds, and Position does not. It does not affect searching or privacy.

### Question 7

Which options are true about the role hierarchy built in this project? Select all that apply.

- [x] **A. Customer Support Rep reports to Customer Support Director** ✅
- [x] **B. Accounts Receivable and Customer Support Director both report to VP of Services** ✅
- [x] **C. VP of Services is created below CEO** ✅
- [ ] D. Recruiter reports to VP of Services

**Answer:** A, B, C

> [!TIP]
>
> **Why:** VP of Services is added below CEO. Accounts Receivable and Customer Support Director sit under it, and Customer Support Rep sits under the director. Recruiter reports to SVP, Human Resources, not the VP of Services.

### Question 8

What do you select on the Allow settings for each custom object?

- [x] **A. Allow Reports and Allow Search** ✅
- [ ] B. Allow Activities only
- [ ] C. Allow Chatter only
- [ ] D. Deploy only

**Answer:** A

> [!TIP]
>
> **Why:** The project has you select Allow Reports and Allow Search for each custom object.

### Question 9

After saving the OWD changes, you see a message that sharing operations have been initiated. What does it mean?

- [ ] A. The save failed and you must retry
- [x] **B. Sharing access is being recalculated, and this is expected** ✅
- [ ] C. The objects were deleted
- [ ] D. You lack permission

**Answer:** B

> [!TIP]
>
> **Why:** Changing OWDs triggers a sharing recalculation, and Salesforce shows the notification while it processes. It is not an error.

### Question 10

Which user is assigned to the Accounts Receivable role?

- [ ] A. Noah Larkin
- [x] **B. Maya Lorrette** ✅
- [ ] C. Amy Daniels
- [ ] D. Ted Kim

**Answer:** B

> [!TIP]
>
> **Why:** Maya Lorrette goes in Accounts Receivable. Noah Larkin is VP of Services, Amy Daniels is Sales Engineer and Ted Kim is Recruiter.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | A |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A, B, C |
| 8 | A |
| 9 | B |
| 10 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Set Organization-Wide Defaults and Create a Role Hierarchy](https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/set-defaults-and-create-role-hierarchy)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Protect Your Data in Salesforce**](../README.md) · [⬅️ Previous **2️⃣ Create New Users and Allow a User to Delete Accounts**](../02-create-new-users-and-allow-a-user-to-delete-accounts/README.md) · [↪️ Next **4️⃣ Create Sharing Rules**](../04-create-sharing-rules/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
