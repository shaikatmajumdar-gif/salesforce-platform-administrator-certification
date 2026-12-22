# Configure an Email Letterhead and Template

> [!NOTE]
>
> Section 3 of 4 · Project [Customize an Org to Support a New Business Unit](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit) · original page: [Configure an Email Letterhead and Template](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit/configure-an-email-letterhead-and-template)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit is a hands-on project. You build a consistent, professional look for Customer Support email. First you upload the Support Team logo (`GetCloudyConsultingLogo`) to Files. Next you create an Enhanced Letterhead that holds the logo and a personalized greeting. Then you create an HTML email template that uses the letterhead, and you test it from a Contact record. The scenario: manager Kenya Collins asked for custom letterhead for the Customer Support team's HTML email templates. The project takes about 15 minutes and ends with a challenge worth 500 points. The next step in the badge is automating a few processes.

---
---

[↩️ Back to **Customize an Org to Support a New Business Unit**](../README.md) · [⬅️ Previous **2️⃣ Modify Objects**](../02-modify-objects/README.md) · [↪️ Next **4️⃣ Automate Your Business Process**](../04-automate-your-business-process/README.md)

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

### 1. Purpose and scenario

- A consistent look makes team correspondence instantly recognizable and professional.
- The goal is a template and letterhead that all team members can use for day-to-day email.
- Manager Kenya Collins asked for custom letterhead for the Customer Support team's HTML email templates.
- For a default no-reply email address, the unit points to the Salesforce Help article Set Up a Default No-Reply Email Address. A second resource is Set Up Organization-Wide Email Addresses.

### 2. Save the logo to Files

- Save the Support Team logo image to your desktop and make sure its title is `GetCloudyConsultingLogo`.
- From the App Launcher, search for and select Files, then click Upload Files.
- Choose the image from your desktop and click Done.
- The logo has to be in Files before you can insert it into the letterhead.

### 3. Create the letterhead

- From the App Launcher, open Enhanced Letterheads and click New.
- Fill in the Name and Description for the letterhead. The email template step later refers to the letterhead as General Customer Support.
- Click in the header section and click Insert images into your message. Then choose Browse or Upload.
- Select `GetCloudyConsultingLogo` from the Owned by Me menu and click Insert.
- Click in the Header section and press ENTER to move to the next line.
- Type the word Dear and press the SPACEBAR. Click Insert merge field, search for First Name, select First Name, and click Insert.
- Add a comma after the last curly bracket, press ENTER, and click Save. The greeting then reads Dear, then the First Name merge field, then a comma.
- If the Letterhead Content shows an insufficient privileges error, go to Setup > Lightning Email Templates and toggle on Folders and Enhanced Sharing. Then refresh your browser.

### 4. Create the email template with the letterhead

- From the App Launcher, open Email Templates and click New Email Template.
- Set Folder to Public Email Templates so the whole team can use the template.
- Fill in the Email Template Name and Description, and set the Subject.
- Choose the Enhanced Letterhead option and select the General Customer Support letterhead.
- Click Save.

### 5. Send an email test

- From the App Launcher, open Contacts and select Andy Young.
- On the Details tab, edit the contact's Email to your own address and click Save.
- On the right, in the Activity tab, click Email. You may have to click More to find it.
- Click Insert, create, or update template, select the Public Facing General template, and click Insert in the pop-up.
- Review the template for accuracy.
- In the Subject field, delete `<<REPLACE WITH SUBJECT>>` and enter a subject of your choice.
- Click in the dashed line box and enter body text of your choice.
- Review the content. You do not need to send the email, because this is a training environment.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Enhanced Letterhead | A reusable header and footer design, such as a logo and greeting, that you apply to HTML email templates for a consistent look. |
| Merge field | A placeholder that is replaced with record data when the email is generated. This unit uses the First Name merge field in the greeting. |
| Files | The Salesforce area where you upload images such as `GetCloudyConsultingLogo`. You can then insert them into a letterhead from the Owned by Me menu. |
| Public Email Templates | The shared folder where the template is saved so it is available to the team. |
| Folders and Enhanced Sharing | A Lightning Email Templates setting in Setup. Turn it on to fix the insufficient privileges error in Letterhead Content. |
| No-reply email address | A default address for emails that do not accept replies. The unit points to a Salesforce Help article on setting one up. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Upload the logo to Files with the title `GetCloudyConsultingLogo`.
- [ ] Create the letterhead in Enhanced Letterheads and insert the logo into the header.
- [ ] Add the greeting: Dear, then the First Name merge field, then a comma.
- [ ] If you see an insufficient privileges error, enable Folders and Enhanced Sharing in Lightning Email Templates.
- [ ] Create the email template in the Public Email Templates folder using the General Customer Support letterhead.
- [ ] Test from Andy Young's Contact record using Activity > Email > Insert, create, or update template.
- [ ] Replace the `<<REPLACE WITH SUBJECT>>` placeholder and add body text in the dashed box.
- [ ] Remember you don't need to send the test email.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

Which title should the Support Team logo have when you upload it to Files?

- [ ] A. `SupportLogo`
- [x] **B. `GetCloudyConsultingLogo`** ✅
- [ ] C. `LetterheadImage`
- [ ] D. `KenyaCollinsLogo`

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to make sure the title is `GetCloudyConsultingLogo`. You later select that file from the Owned by Me menu when inserting it into the letterhead.

### Question 2

Where do you create a new letterhead?

- [ ] A. Setup > Process Builder
- [x] **B. App Launcher > Enhanced Letterheads** ✅
- [ ] C. App Launcher > Contacts
- [ ] D. Setup > Flows

**Answer:** B

> [!TIP]
>
> **Why:** You open Enhanced Letterheads from the App Launcher and click New.

### Question 3

You get an insufficient privileges error in the Letterhead Content. What should you do?

- [ ] A. Delete the logo and re-upload it
- [x] **B. In Setup > Lightning Email Templates, toggle on Folders and Enhanced Sharing, then refresh the browser** ✅
- [ ] C. Change the contact's email address
- [ ] D. Switch to Plain Text templates

**Answer:** B

> [!TIP]
>
> **Why:** The unit says to enable Folders and Enhanced Sharing under Lightning Email Templates in Setup and refresh. The other options don't address the permission setting.

### Question 4

Which merge field is added to the greeting in the letterhead header?

- [ ] A. Last Name
- [ ] B. Account Name
- [x] **C. First Name** ✅
- [ ] D. Email

**Answer:** C

> [!TIP]
>
> **Why:** You type Dear, insert the First Name merge field, and add a comma. The result is a personalized greeting.

### Question 5

Which are steps to build the letterhead header? (Select all that apply.)

- [x] **A. Insert the logo image using Insert images into your message** ✅
- [x] **B. Press ENTER to move to the next line** ✅
- [x] **C. Type Dear and insert a merge field** ✅
- [ ] D. Create a validation rule on Contact

**Answer:** A, B, C

> [!TIP]
>
> **Why:** The header contains the logo, then a new line, then the Dear greeting with the First Name merge field. A validation rule is not part of this unit.

### Question 6

In which folder is the email template saved?

- [ ] A. Private Email Templates
- [ ] B. Unfiled Public Email Templates
- [x] **C. Public Email Templates** ✅
- [ ] D. My Templates

**Answer:** C

> [!TIP]
>
> **Why:** The Folder value is Public Email Templates, so the template is shared with the team.

### Question 7

Which contact do you use to test the template?

- [ ] A. Kenya Collins
- [x] **B. Andy Young** ✅
- [ ] C. Jane Smith
- [ ] D. Any Lead

**Answer:** B

> [!TIP]
>
> **Why:** You open Contacts and select Andy Young. You then change the contact's Email to your own address.

### Question 8

What do you do with `<<REPLACE WITH SUBJECT>>` during the test?

- [ ] A. Leave it in place
- [x] **B. Delete it and enter your own subject line** ✅
- [ ] C. Replace it with a merge field named Subject
- [ ] D. Move it into the body

**Answer:** B

> [!TIP]
>
> **Why:** It is placeholder text. The unit tells you to delete it and enter a subject of your choice.

### Question 9

Do you have to actually send the test email?

- [ ] A. Yes, to complete the badge
- [x] **B. No, it's a training environment, so you only need to review the content** ✅
- [ ] C. Yes, to Kenya Collins
- [ ] D. Yes, but only to a Lead

**Answer:** B

> [!TIP]
>
> **Why:** The unit notes that no email needs to be sent in this training environment. You just review the content.

### Question 10

Why do you change Andy Young's Email to your own address?

- [x] **A. So the email can be addressed to you for testing** ✅
- [ ] B. Because Contacts require an email domain change
- [ ] C. To activate the letterhead
- [ ] D. To unlock the template folder

**Answer:** A

> [!TIP]
>
> **Why:** Using your own address means the test email goes to you, not to a real customer contact.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | A, B, C |
| 6 | C |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | A |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Configure an Email Letterhead and Template](https://trailhead.salesforce.com/content/learn/projects/customize-an-org-to-support-a-new-business-unit/configure-an-email-letterhead-and-template)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Customize an Org to Support a New Business Unit**](../README.md) · [⬅️ Previous **2️⃣ Modify Objects**](../02-modify-objects/README.md) · [↪️ Next **4️⃣ Automate Your Business Process**](../04-automate-your-business-process/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
