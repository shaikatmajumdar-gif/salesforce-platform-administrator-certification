# Resolve and Prevent Duplicate Data in Salesforce

> [!NOTE]
>
> Section 2 of 2 · Module [Duplicate Management](https://trailhead.salesforce.com/content/learn/modules/sales_admin_duplicate_management) · original page: [Resolve and Prevent Duplicate Data in Salesforce](https://trailhead.salesforce.com/content/learn/modules/sales_admin_duplicate_management/sales_admin_duplicate_management_unit_2)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit explains how Salesforce keeps sales data free of duplicates using two complementary tools that you manage in Setup. Matching rules identify potential duplicates. Duplicate rules decide what happens when one is found: allow with a warning, or block. You learn what standard matching rules compare, how to activate them, how to build a custom matching rule for contacts with fuzzy Mailing Street matching, how to pair it with a duplicate rule that blocks duplicates, and how to build custom report types on Duplicate Record Items so managers can see duplicates that reps created after bypassing warnings. The unit ends with a hands-on challenge to create a Contact matching rule.

---
---

[↩️ Back to **Duplicate Management**](../README.md) · [⬅️ Previous **1️⃣ Improve Data Quality in Salesforce**](../01-improve-data-quality-in-salesforce/README.md)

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

### 1. Matching rules vs. duplicate rules

- Matching rules and duplicate rules work together to give sales teams duplicate-free data. Before reps save new and updated records, they get warnings of potential duplicates.
- Both kinds of rules are managed in Setup.
- Matching rules identify potential duplicates by comparing records.
- Duplicate rules determine what to do with potential duplicates. The admin chooses whether to block reps from creating duplicates or to allow it, usually with a warning.
- An active matching rule does nothing until it is paired with a duplicate rule.

### 2. Standard matching rules

- Standard matching rules are built to return the best possible set of match candidates for business accounts, contacts, leads, and person accounts.
- First Name uses these algorithms: Exact, Initials, Jaro-Winkler Distance, Metaphone 3, and Name Variant. If both First Name and Last Name have values, they are transposed to catch data entry mistakes. For example, Luis Antonio is also evaluated as Antonio Luis.
- Title uses these algorithms: Acronym, Exact, and Kullback-Leibler Distance. It considers acronyms and full titles, so VP matches Vice President.
- Mailing Street uses Edit Distance and Exact. The address is split into sections, each with its own method and weight: Street Name (Edit Distance, 50%), Street Number (Exact, 20%), Street Suffix (Exact, 15%), and Suite Number (Exact, 15%). The section scores are combined into one field score. This works best with North American data.
- Example: 123 Market St, Ste 100 and 123 Market Dr, Ste 300 match only on street number and street name. The field scores 70 out of a possible 80, and this comparison isn't a match.
- You can customize matching rules. For example, a custom rule can add fuzzy matching for phone numbers so a number with a country code matches one without.

### 3. Activate a matching rule

- Standard matching rules are provided. If your org was established for Winter '15 or earlier, you must activate the standard rules you want to use.
- From Setup, enter Matching Rules in Quick Find, select Matching Rules, and click Activate next to the rules you want, such as the account and lead rules in Maria's case.

### 4. Create a custom matching rule for contacts

- From Setup, go to Matching Rules and click New Rule.
- Select the object (Contact), then give the rule a descriptive name, for example Custom Contact Matching Fuzzy Mailing Street, plus a description so other admins understand its value.
- Add the matching criteria, save the rule, and activate it.

### 5. Block duplicates with a duplicate rule

- From Setup, go to Duplicate Rules, click New Rule, and select the object (Contact). Give the rule a name and description.
- Set the actions to block creation of duplicates. You can also block editing of records that would result in duplicates.
- Compare the new or updated record with existing records using the custom matching rule, then save and activate the duplicate rule.
- Limits: up to three matching rules in each duplicate rule, and up to five active matching rules per object.
- Fuzzy Mailing Street matching lets the rule catch variants like SW Barnes Ave and Southwest Barnes Avenue.

### 6. Report on duplicates created for accounts and leads

- If reps are allowed to create duplicates, you can create custom report types that show duplicates created after reps bypass the warnings.
- From Setup, enter Report Types in Quick Find, select Report Types, and click New Custom Report Type.
- Select the primary object (Accounts), name the report type, and store it in a category.
- Select Duplicate Record Items so newly created duplicate records appear on the report, then save. Repeat for leads.
- These reports let managers like Lincoln see data quality and how well duplicate rules work.

### 7. Hands-on challenge

- Create a matching rule on Contact named Contact with Fuzzy Logic, with unique name Contact_with_Fuzzy_Logic.
- Add the Email field with matching method Exact, and don't select Match Blank Fields.
- Add the First Name field with matching method Fuzzy: First Name, and don't select Match Blank Fields. Selecting it would treat blank values as evidence of a duplicate.
- Save and activate the matching rule.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Matching rule | A rule that identifies potential duplicate records by comparing fields with matching methods. |
| Duplicate rule | A rule that decides what happens when a matching rule finds potential duplicates, such as allowing with a warning or blocking. |
| Standard matching rule | A Salesforce-provided matching rule for business accounts, contacts, leads, and person accounts. |
| Fuzzy matching | Matching that finds close variants, not only exact values, such as Southwest vs SW. |
| Jaro-Winkler Distance | A string similarity algorithm used for First Name matching. |
| Edit Distance | A matching method used for Mailing Street name that measures how many edits separate two values. |
| Duplicate Record Items | The object you select in a custom report type to report on duplicate records created after warnings were bypassed. |
| Match Blank Fields | An option that treats blank values in a field as evidence of a duplicate. Leave it unselected in the challenge. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] I can explain that matching rules identify potential duplicates and duplicate rules decide the action.
- [ ] I know standard rules need activating in orgs from Winter '15 or earlier.
- [ ] I can describe the Mailing Street section weights and the 70 of 80 example.
- [ ] I can create a custom contact matching rule and pair it with a duplicate rule that blocks creation and edits.
- [ ] I remember the limits: 3 matching rules per duplicate rule, 5 active per object.
- [ ] I can build a custom report type using Duplicate Record Items.
- [ ] I know the challenge settings: Email Exact and First Name Fuzzy, with Match Blank Fields unselected.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

What is the main difference between a matching rule and a duplicate rule?

- [x] **A. Matching rules identify potential duplicates; duplicate rules decide what to do with them** ✅
- [ ] B. Matching rules block records; duplicate rules compare fields
- [ ] C. Matching rules only work on leads; duplicate rules only work on accounts
- [ ] D. There is no difference

**Answer:** A

> [!TIP]
>
> **Why:** Matching rules do the work of identifying potential duplicates. Duplicate rules then determine the action, such as allow with a warning or block. The other options reverse the roles or invent object limits.

### Question 2

Your org was established for Winter '15 or earlier. What must you do to use standard matching rules?

- [ ] A. Nothing, they're always active
- [x] **B. Activate the standard rules you want in Matching Rules in Setup** ✅
- [ ] C. Create them from scratch
- [ ] D. Contact Salesforce Support

**Answer:** B

> [!TIP]
>
> **Why:** In orgs established for Winter '15 or earlier, you click Activate next to the standard rules you want to use.

### Question 3

How many matching rules can you include in one duplicate rule, and how many active matching rules are allowed per object?

- [ ] A. 1 and 3
- [x] **B. 3 and 5** ✅
- [ ] C. 5 and 3
- [ ] D. 5 and 10

**Answer:** B

> [!TIP]
>
> **Why:** A duplicate rule can include up to three matching rules, and each object can have up to five active matching rules.

### Question 4

Compare 123 Market St, Ste 100 with 123 Market Dr, Ste 300. What is the result?

- [ ] A. A match, because the street number matches
- [ ] B. A match, because the street name matches
- [x] **C. Not a match; the field scores 70 of 80** ✅
- [ ] D. Not a match; the field scores 0

**Answer:** C

> [!TIP]
>
> **Why:** Only street number and street name match, giving 70 of a possible 80 for the field. The suffix and suite number differ, so it is not a match.

### Question 5

Which section of the Mailing Street field carries the most weight in the match score?

- [x] **A. Street Name (50%)** ✅
- [ ] B. Street Number (20%)
- [ ] C. Street Suffix (15%)
- [ ] D. Suite Number (15%)

**Answer:** A

> [!TIP]
>
> **Why:** Street Name uses Edit Distance and is 50% of the field's match score. The others are 20%, 15%, and 15%.

### Question 6

Which are true about matching an active matching rule? Select all that apply.

- [x] **A. It needs to be paired with a duplicate rule to take effect** ✅
- [ ] B. It can only be used for standard objects
- [x] **C. Duplicate rules can block creation of duplicates** ✅
- [x] **D. Duplicate rules can also block edits that would result in duplicates** ✅

**Answer:** A, C, D

> [!TIP]
>
> **Why:** An active matching rule must be paired with a duplicate rule. Duplicate rules can block creation and edits that create duplicates. The claim about standard objects only is invented.

### Question 7

To report on accounts that reps created after bypassing duplicate warnings, what should you select when creating the custom report type?

- [x] **A. Duplicate Record Items** ✅
- [ ] B. Matching Rules
- [ ] C. Duplicate Rules
- [ ] D. Report Folders

**Answer:** A

> [!TIP]
>
> **Why:** Selecting Duplicate Record Items in the custom report type makes newly created duplicate records appear on the report.

### Question 8

For the challenge, which setting is correct for the Email field in the Contact with Fuzzy Logic rule?

- [ ] A. Fuzzy matching with Match Blank Fields selected
- [x] **B. Exact matching with Match Blank Fields not selected** ✅
- [ ] C. Exact matching with Match Blank Fields selected
- [ ] D. Fuzzy: First Name matching

**Answer:** B

> [!TIP]
>
> **Why:** Email uses the Exact method and Match Blank Fields is not selected. Selecting it would treat blank emails as evidence of duplicates.

### Question 9

How does the standard matching rule handle a contact with first name Luis and last name Antonio?

- [ ] A. It ignores the last name
- [x] **B. It also evaluates first name Antonio and last name Luis** ✅
- [ ] C. It only matches exact names
- [ ] D. It converts names to acronyms

**Answer:** B

> [!TIP]
>
> **Why:** When both fields have values, they are transposed to catch possible data entry mistakes.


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
| 6 | A, C, D |
| 7 | A |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Resolve and Prevent Duplicate Data in Salesforce](https://trailhead.salesforce.com/content/learn/modules/sales_admin_duplicate_management/sales_admin_duplicate_management_unit_2)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Duplicate Management**](../README.md) · [⬅️ Previous **1️⃣ Improve Data Quality in Salesforce**](../01-improve-data-quality-in-salesforce/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
