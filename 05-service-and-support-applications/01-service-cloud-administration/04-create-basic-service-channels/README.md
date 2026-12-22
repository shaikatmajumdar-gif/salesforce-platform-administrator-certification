# Create Basic Service Channels

> [!NOTE]
>
> Section 4 of 4 · Module [Service Cloud Administration](https://trailhead.salesforce.com/content/learn/modules/service_lex) · original page: [Create Basic Service Channels](https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_channels)

> [!IMPORTANT]
>
> **BY THE END OF THIS SECTION**
>
> This unit shows how to start collecting customer cases in Salesforce by setting up two basic channels: Email-to-Case and Web-to-Case. You first plan with the service team (attachment size, outbound email routing, templates and branding, web code snippets, custom case fields). Then you use Salesforce Go to turn on Email-to-Case and connect a support email address with a guided setup that ends in email forwarding. Last, you turn on Web-to-Case, configure its settings, and generate HTML for a web form that a web developer posts on the website.

---
---

[↩️ Back to **Service Cloud Administration**](../README.md) · [⬅️ Previous **3️⃣ Automate Case Management**](../03-automate-case-management/README.md)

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

### 1. Learning objectives and why channels matter

- After this unit you can add an email service channel and turn questions from the web into cases.
- Until customers' cases reach Salesforce, there is nothing to track, route, escalate, or answer, so channels come after basic case management setup.

### 2. Plan for web and email channels

- Ask the service team planning questions before you build the channels.
- Example: maximum email attachment size to support. Answer in the unit: under 25 MB is fine.
- Example: should outgoing email route through your own email servers for security or compliance? Answer in the unit: no, outgoing email can route through Salesforce.
- Example: does the team use email templates, and are there branding requirements? Answer in the unit: no templates now, but they should use them later for consistency and add a logo.
- Example: can a code snippet be added to the customer website to show a web form? Answer in the unit: yes.
- Example: are custom case fields needed for the web form? Answer in the unit: not now.

### 3. Add Email-to-Case service

- Open Salesforce Go from the Setup Menu, search features for Email-to-Case, select it, click Get Started, then Turn on, then Confirm.
- Next to Connect Your Support Email, click Manage, then Start, and select your email provider (the exercise uses Other Email).
- Enter the support email address that appears to customers. In the exercise, use an unimportant address, not your Trailhead account email.
- Choose details to add automatically to cases, such as priority or origin, then click Next.
- Salesforce sends a verification email to your address. Open it in another tab, click Verify Email Address, then Continue. You land in the Service Console and can close that tab.
- Back in the guided setup, check the box confirming you verified the address and click Next.
- Copy the email-forwarding address that Salesforce shows and paste it into the forwarding field of your email application. Check your email provider's help for how.
- Check the box confirming forwarding is set up and click Next. Salesforce tests the forwarding. Click Done after the test.
- After setup, emails customers send to your address route to Salesforce as cases. Advertise the address on websites, brochures, business cards, and anywhere customers look for help.

### 4. Add Web-to-Case service

- Web-to-Case creates a form of case fields that customers fill out on your website. It can collect up to 5,000 new cases a day.
- Process: decide which case fields display, generate the HTML for the form, and send the HTML to a web developer who puts it on the website.
- In Salesforce Go, search features for Web-to-Case and select it. If it is off, click Turn On. Turning on Case Management also turns on some Web-to-Case features automatically.
- Deselect any reCAPTCHA settings, because this exercise does not cover reCAPTCHA.
- Click Set Case Origin to Web so cases from the form get the Web origin.
- Select a response template to notify customers automatically that their case was created.
- Click Hide Record Information to keep case information out of the email sent to customers. This applies only in the unlikely event that a case fails to create.
- Optionally enter an email signature if you want one different from the response template's. Save your changes.
- To generate the form, click Go to Setup next to Generate and Test Your Web-to-Case form on the Web-to-Case page in Salesforce Go.
- Add the case fields you want, enter the URL customers go to after submitting (such as a thank-you page), and deselect Include reCAPTCHA in HTML if selected.
- Click Generate, copy the HTML, send it to your web developer to post on the website, then click Finished.

### 5. Wrap up

- You can now collect cases from customers by email and web directly in Salesforce.
- This builds on the Service Console, the stages of a service center implementation, and using Salesforce Go and Setup to find and deploy foundational case management features.
- Resources: Salesforce Help articles on Web-to-Case and Email-to-Case, and a Knowledge article on configuring email forwarding from Gmail to Salesforce for Email-to-Case.


[🔝 Back to **Top**](#-table-of-contents)

---

## 📖 Glossary

| Term | Definition |
| --- | --- |
| Email-to-Case | A feature that turns customer emails sent to your support address into Salesforce cases, using email forwarding. |
| Web-to-Case | A feature that generates an HTML web form of case fields so customers can submit cases from your website. It can collect up to 5,000 new cases a day. |
| Salesforce Go | A Setup area with guided setup, reached from the Setup Menu, where you search for and turn on features such as Email-to-Case and Web-to-Case. |
| Email-forwarding address | The Salesforce-generated address you copy and paste into your email application's forwarding field so that support emails reach Salesforce. |
| Support email address | The address that appears to customers and that you advertise as the way to contact support. |
| Case Origin | A case field showing how a case was created. In Web-to-Case, Set Case Origin to Web assigns the origin Web. |
| Response template | An email template used in Web-to-Case to notify customers automatically that their case was created. |
| Hide Record Information | A Web-to-Case setting that keeps case information out of the email sent to customers, which matters only if a case fails to create. |
| reCAPTCHA | A verification option for Web-to-Case forms. It is not covered in this exercise, so it is deselected. |

[🔝 Back to **Top**](#-table-of-contents)

---

## ✅ Quick Revision Checklist

- [ ] Explain why channels are set up after basic case management.
- [ ] List the planning questions for email and web channels.
- [ ] Describe the Email-to-Case guided setup from Salesforce Go through forwarding and the Done step.
- [ ] Know which address you copy from Salesforce (the email-forwarding address) and which one customers see (the support address).
- [ ] State the Web-to-Case limit of 5,000 new cases a day.
- [ ] List the Web-to-Case settings: Set Case Origin to Web, response template, Hide Record Information, signature.
- [ ] Describe how to generate the Web-to-Case HTML and who posts it.
- [ ] Remember that reCAPTCHA is deselected in this exercise.

[🔝 Back to **Top**](#-table-of-contents)

---

## 📝 Quiz

### Question 1

During an Email-to-Case implementation, what must an admin copy from Salesforce to configure their email application?

- [ ] A. The verification code sent to the support email address
- [ ] B. The support email address for advertising on business cards
- [x] **C. The email-forwarding address** ✅
- [ ] D. The HTML code for the auto-response template

**Answer:** C

> [!TIP]
>
> **Why:** The guided setup shows an email-forwarding address, which you paste into your email application's forwarding field. The support email address is what customers see, and you do not copy it from Salesforce. Verification is done by clicking a link in an email, not by entering a code. The HTML code belongs to Web-to-Case.

### Question 2

What is the purpose of the Web-to-Case HTML Generator?

- [ ] A. It creates the URL for the “thank you” page that customers see after submission.
- [x] **B. It provides the HTML code for the customer-facing web form that a web developer posts.** ✅
- [ ] C. It automatically updates the case assignment rules to route new web cases.
- [ ] D. It embeds reCAPTCHA verification into the support form.

**Answer:** B

> [!TIP]
>
> **Why:** You pick the case fields and click Generate to get HTML for the form, then send it to a web developer to post. You enter the thank-you URL yourself, it does not change assignment rules, and reCAPTCHA is optional and was deselected in this exercise.

### Question 3

How many new cases per day can Web-to-Case help a team collect?

- [ ] A. 500
- [ ] B. 1,000
- [x] **C. 5,000** ✅
- [ ] D. 25,000

**Answer:** C

> [!TIP]
>
> **Why:** The unit states that Web-to-Case can help collect up to 5,000 new cases a day. The 25 MB figure in the unit is the email attachment planning example, not a case limit.

### Question 4

Where do you start the guided setup for Email-to-Case and Web-to-Case in this unit?

- [x] **A. Salesforce Go, from the Setup Menu** ✅
- [ ] B. The App Launcher
- [ ] C. The Service Console utility bar
- [ ] D. Process Builder

**Answer:** A

> [!TIP]
>
> **Why:** The unit begins both setups by selecting Salesforce Go from the Setup Menu and searching for the feature.

### Question 5

Which are steps in the Email-to-Case guided setup? (Select all that apply.)

- [x] **A. Verify the support email address using the email Salesforce sends** ✅
- [x] **B. Paste the forwarding address into your email application** ✅
- [ ] C. Generate HTML for a web developer
- [x] **D. Wait for Salesforce to test that forwarding works, then click Done** ✅

**Answer:** A, B, D

> [!TIP]
>
> **Why:** Email-to-Case needs verification of the address, forwarding set up in the email application, and a Salesforce forwarding test. Generating HTML is part of Web-to-Case.

### Question 6

What does the Web-to-Case setting Hide Record Information do?

- [ ] A. It hides case fields from the web form.
- [x] **B. It keeps case information out of the email sent to customers if a case fails to create.** ✅
- [ ] C. It hides the case from service reps.
- [ ] D. It removes the response template.

**Answer:** B

> [!TIP]
>
> **Why:** Hide Record Information prevents case information from appearing in the email sent to customers, which matters only in the unlikely event that a case fails to create.

### Question 7

What does Set Case Origin to Web do in Web-to-Case?

- [x] **A. It sets the origin of cases submitted through the form to Web.** ✅
- [ ] B. It sends the form to the web developer.
- [ ] C. It publishes the form on your website.
- [ ] D. It turns on reCAPTCHA.

**Answer:** A

> [!TIP]
>
> **Why:** The setting makes cases created through the form carry the Web origin, so you can tell how they arrived.

### Question 8

After you click Generate on the Web-to-Case form page, what is the next step to make the form live?

- [ ] A. Email the forwarding address to customers
- [x] **B. Copy the HTML and send it to a web developer to post on your website** ✅
- [ ] C. Verify the support email address
- [ ] D. Turn on Email-to-Case

**Answer:** B

> [!TIP]
>
> **Why:** The generated HTML must be placed on your website, so you copy it and give it to a web developer. The other options belong to the Email-to-Case setup or are unrelated.

### Question 9

In the planning examples, what was the answer about whether outgoing emails must route through the company's email servers?

- [ ] A. Yes, for compliance
- [x] **B. No, outgoing emails can route through Salesforce** ✅
- [ ] C. Only for emails with attachments
- [ ] D. Only for emails with templates

**Answer:** B

> [!TIP]
>
> **Why:** The service team said outgoing emails can route through Salesforce, so no routing through company email servers is needed for this exercise.


[🔝 Back to **Top**](#-table-of-contents)

---

## 🔑 Answer Key

| Question | Answer |
| --- | --- |
| 1 | C |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | A, B, D |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |

[🔝 Back to **Top**](#-table-of-contents)

---

## 🔗 Source

- Page: [Create Basic Service Channels](https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_channels)
- Generated by: Claude (`us.anthropic.claude-sonnet-5-5`)

[🔝 Back to **Top**](#-table-of-contents)

---
---

[↩️ Back to **Service Cloud Administration**](../README.md) · [⬅️ Previous **3️⃣ Automate Case Management**](../03-automate-case-management/README.md)

[🔝 Back to **Top**](#-table-of-contents)

---
---
