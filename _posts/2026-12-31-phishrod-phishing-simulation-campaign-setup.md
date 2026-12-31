---
title: "Phishing Simulation Campaign Setup Using PhishRod — Field Notes"
date: 2026-12-31
categories: [Field Notes, Phishing Attack Simulation]
tags: [phishing-simulation, phishrod, social-engineering, security-awareness, red-team]
description: Step-by-step field notes for configuring, approving, and running a phishing awareness simulation campaign on the PhishRod platform — including bulk user import, custom HTML email templates, and awareness landing pages.
image:
  path: /assets/FieldNotes/PhishingSimulation/phishrod-banner.png
---

## Overview

Running an internal **Phishing Attack Simulation** is one of the most effective ways to measure employee security awareness and reinforce safe email habits before real attackers strike.

These field notes document the end-to-end operational workflow for setting up and executing a **Click-Only** phishing simulation campaign on the **PhishRod** platform — from configuring the organization and approver to importing target users, crafting custom HTML email and awareness landing page templates, requesting approval, and launching the campaign.

> **Note:** All organization names, employee details, logos, and email addresses in the screenshots and HTML templates below have been sanitized/blurred for privacy.

---

## Step 1 — Set Up Organization & Approver

Before creating any campaign, configure the target organization and assign an authorized campaign approver.

1. Navigate to **User Management**, click the **Edit** icon next to the organization, and update its details (Organization Name, Organization Type, and optional logo).
2. Under **Approver Details**, enter the **First Name**, **Last Name**, and **Email** of the person authorized to review and approve phishing campaigns before they go live.

![Organization and Approver Details](/assets/FieldNotes/PhishingSimulation/step01-organization-approver.png)

---

## Step 2 — Add Target Users (Bulk Import)

1. From **User Management**, click the **Manage Users** icon next to the organization to open its user list.

![Manage Users Button](/assets/FieldNotes/PhishingSimulation/step02-manage-users.png)

2. For bulk user uploads, prepare an Excel sheet with the required columns:
   - **Mandatory fields:** `First Name`, `Last Name`, `Email`, and `Department` / user group details.
   - **Important:** Do **not** leave optional cells completely empty if the import template expects values — fill non-applicable cells with `N/A` (or `000` for numeric fields) and set `Action` to `ADD/UPDATE`.

![Sample Bulk User Excel Sheet](/assets/FieldNotes/PhishingSimulation/step03-bulk-upload-sheet.png)

3. Inside the **Manage Users** screen, click **Import Users**, upload the prepared spreadsheet, and confirm with your account password to load the target user group.

![Import Users Screen](/assets/FieldNotes/PhishingSimulation/step04-import-users.png)

---

## Step 3 — Create the Email Template

1. From the left navigation menu, go to **Phishing Simulator → My Templates** and click **Create My Template**.

![My Templates Page](/assets/FieldNotes/PhishingSimulation/step05-my-templates.png)

2. Fill in the basic template metadata:
   - **Template Name** and **Subject** (e.g., *Increment 2026*)
   - **Template Language** and **Template Difficulty**
   - **Template Type:** Select **Click Only** (for measuring link clicks without credential harvesting).

![Create Template Basic Info](/assets/FieldNotes/PhishingSimulation/step06-template-basic-info.png)

3. In the template editor, click the **`<> Source`** button, paste your custom HTML email source (see [Appendix A](#appendix-a--email-template-source-html)), then click **Save** and refresh the page.
   - Make sure your call-to-action link uses PhishRod's placeholder `href="$$LINK$$"` so PhishRod automatically injects the tracked simulation link for each recipient.

![Pasting HTML Source in Email Template](/assets/FieldNotes/PhishingSimulation/step07-template-source-html.png)

4. Click the **Preview** (eye) icon to verify that the email renders cleanly and looks realistic before using it in a live campaign.

![Email Template Preview](/assets/FieldNotes/PhishingSimulation/step08-template-preview.png)

---

## Step 4 — Create the Awareness Landing Page

The landing page is what an employee immediately sees if they click the simulated phishing link (for example, after clicking *"View Salary Increment Information"*).

1. Go to **Phishing Simulator → Landing Pages** and click **Create Landing Page** (or edit an existing template).

![Landing Pages List](/assets/FieldNotes/PhishingSimulation/step09-landing-pages.png)

2. Click the **`<> Source`** button, paste your awareness landing page HTML (see [Appendix B](#appendix-b--landing-page-source-html)), and save.

![Landing Page Source Editor](/assets/FieldNotes/PhishingSimulation/step10-landing-page-source.png)

---

## Step 5 — Create & Submit the Campaign for Approval

1. Note that **Data Entry Forms** are only required if your campaign is designed to capture credentials or form submissions — for a **Click Only** simulation, no data-entry form is needed.

![Data Entry Forms Menu](/assets/FieldNotes/PhishingSimulation/step11-data-entry-forms.png)

2. Navigate to **Phishing Simulator → Create Phishing Campaign** and click **Create Phishing Campaign**.

![Create Phishing Campaign Dashboard](/assets/FieldNotes/PhishingSimulation/step12-create-campaign.png)

3. In the popup modal, select **Single Template Campaign**.

![Single Template Campaign Selection](/assets/FieldNotes/PhishingSimulation/step13-single-template-selection.png)

4. On the **Campaign Detail** tab:
   - Enter the **Campaign Name**, **Sender Name**, and **Sender Email**.
   - Select the target **Organization** configured in Step 1 and move the target user group/department to the selected panel, then click **Next**.

> **Important Whitelisting Note:** Always configure the **Sender Email** using an authorized/whitelisted domain for the engagement (do not leave any unrelated default platform domain selected), and confirm with the IT/email security team that both the sender address and PhishRod phishing URL are whitelisted before execution.

![Campaign Detail Configuration](/assets/FieldNotes/PhishingSimulation/step14-campaign-details.png)

5. On the **Templates Detail** tab:
   - Select **Click Only**.
   - Choose your custom email template under **Select Template** and your awareness page under **Select Landing Page**.
   - Confirm the **Phishing URL(s)** and campaign schedule, then save and submit the campaign for approval.

![Templates Detail Configuration](/assets/FieldNotes/PhishingSimulation/step15-template-detail.png)

6. Back on the campaign list, click the **Request Approval** icon to route the campaign to the designated approver. The campaign moves into **Approval Pending** status until approved.

![Submit Campaign for Approval](/assets/FieldNotes/PhishingSimulation/step16-approval-request.png)

---

## Step 6 — Run the Campaign

Once the approver signs off on the campaign request, refresh the campaign dashboard and click the **Run Campaign** icon to launch the phishing simulation.

![Run Approved Campaign](/assets/FieldNotes/PhishingSimulation/step17-run-campaign.png)

---

## Step 7 — End-User Experience

When a targeted user clicks the simulated phishing link inside the email, they are immediately redirected to the custom awareness landing page explaining that it was an authorized security awareness exercise and reinforcing key safe-email practices.

![End-User Awareness Landing Page](/assets/FieldNotes/PhishingSimulation/step18-end-user-awareness-page.png)

---

## Appendix A — Email Template Source (HTML)

Sanitized, reusable HTML source for the *"Annual Salary Increment Announcement"* email template pasted into the **`<> Source`** editor in Step 3. Replace `Example Corp` with your target organization's name and keep `href="$$LINK$$"` intact for PhishRod click tracking:

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Annual Salary Increment Announcement</title>

<table border="0" cellpadding="0" cellspacing="0" width="100%"
       role="presentation"
       style="background-color:#f3f5f7;padding:30px 10px;font-family:Arial,Helvetica,sans-serif;">
  <tbody>
    <tr>
      <td align="center">

        <table border="0" cellpadding="0" cellspacing="0" width="600"
               role="presentation"
               style="width:100%;max-width:600px;background:#ffffff;border:1px solid #e3e7eb;">

          <!-- Header -->
          <tbody>
            <tr>
              <td align="center"
                  style="background:#55ad43;padding:28px 25px;">
                <h1 style="margin:0;color:#ffffff;font-size:26px;line-height:1.4;font-weight:bold;">
                  Example Corp
                </h1>

                <p style="margin:10px 0 0;color:#ffffff;font-size:18px;line-height:1.5;font-weight:bold;">
                  Annual Salary Increment Announcement
                </p>
              </td>
            </tr>

            <!-- Email Body -->
            <tr>
              <td style="padding:32px 30px;color:#333333;font-size:15px;line-height:1.8;">

                <p style="margin:0 0 18px;">
                  Dear Employee,
                </p>

                <p>
                  We are pleased to announce the annual salary increment,
                  effective from <strong>November 2026</strong>.
                </p>

                <p>
                  This increment reflects our continued commitment to
                  recognizing the dedication, contributions, and hard work
                  of our employees. We appreciate your efforts in supporting
                  our organizational goals and contributing to our success.
                </p>

                <p>
                  Please refer to the information below regarding the
                  annual salary increment process.
                </p>

                <!-- Call to Action Button -->
                <table align="center" border="0" cellpadding="0"
                       cellspacing="0" role="presentation"
                       style="margin:28px auto;">
                  <tbody>
                    <tr>
                      <td align="center" bgcolor="#55ad43"
                          style="border-radius:5px;">
                        <a href="$$LINK$$"
                           style="display:inline-block;padding:15px 28px;font-family:Arial,Helvetica,sans-serif;font-size:16px;font-weight:bold;color:#ffffff;text-decoration:none;border-radius:5px;">
                          View Salary Increment Information
                        </a>
                      </td>
                    </tr>
                  </tbody>
                </table>

                <p>
                  Thank you for your continued commitment and valuable
                  contributions to Example Corp.
                </p>

                <p style="margin:28px 0 0;">
                  Best regards,<br>
                  <strong>Human Resources Department</strong><br>
                  Example Corp
                </p>

              </td>
            </tr>

            <!-- Footer -->
            <tr>
              <td align="center"
                  style="background:#f7f8f9;border-top:1px solid #e9ecef;padding:18px 20px;color:#777777;font-size:12px;line-height:1.7;">
                Example Corp<br>
                Internal Employee Communication<br>
                &copy; 2026 Example Corp. All rights reserved.
              </td>
            </tr>

          </tbody>
        </table>

      </td>
    </tr>
  </tbody>
</table>
```

---

## Appendix B — Landing Page Source (HTML)

Sanitized, reusable HTML source for the *"You Have Been Hacked!"* awareness landing page pasted into the **`<> Source`** editor in Step 4. Replace the company logo URL and `Example Corp` footer text with your organization's branding:

```html
<style type="text/css">
  * {
    box-sizing: border-box;
  }

  body {
    margin: 0;
    padding: 0;
    font-family: Arial, Helvetica, sans-serif;
    color: #333333;
    background: #ffffff;
  }

  .main {
    width: 100%;
    max-width: 1100px;
    margin: 0 auto;
    background: #ffffff;
    min-height: 100vh;
  }

  .header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    padding: 22px 30px;
    border-bottom: 4px solid #55ad43;
  }

  .logo-company {
    display: block;
    width: 220px;
    max-width: 55%;
    height: auto;
  }

  .logo-phishrod {
    display: block;
    width: 150px;
    max-width: 40%;
    height: auto;
  }

  .content {
    padding: 55px 35px 60px;
    text-align: center;
  }

  .alert-icon {
    font-size: 58px;
    color: #df0c16;
    margin-bottom: 15px;
  }

  .headline {
    margin: 0 0 22px;
    color: #333333;
    font-size: 44px;
    line-height: 1.2;
    font-weight: 700;
  }

  .headline span {
    color: #e02020;
  }

  .intro {
    max-width: 720px;
    margin: 0 auto 35px;
    font-size: 18px;
    line-height: 1.7;
    color: #555555;
  }

  .warning {
    display: flex;
    align-items: center;
    gap: 22px;
    text-align: left;
    padding: 25px;
    background: #f0f8ed;
    border-left: 6px solid #55ad43;
    border-radius: 5px;
  }

  .warning-icon {
    font-size: 40px;
    flex-shrink: 0;
    color: #399447;
  }

  .warning h2 {
    margin: 0 0 10px;
    color: #287c37;
    font-size: 23px;
  }

  .warning p {
    margin: 0;
    font-size: 16px;
    line-height: 1.7;
    color: #444444;
  }

  .footer {
    padding: 24px 20px;
    text-align: center;
    background: #287c37;
    color: #ffffff;
    font-size: 14px;
    line-height: 1.8;
  }

  @media screen and (max-width: 680px) {
    .header {
      padding: 18px 15px;
      gap: 12px;
    }

    .logo-company {
      width: 165px;
    }

    .logo-phishrod {
      width: 115px;
    }

    .content {
      padding: 38px 18px;
    }

    .headline {
      font-size: 34px;
    }

    .intro {
      font-size: 16px;
    }

    .warning {
      padding: 18px;
      gap: 14px;
    }

    .warning-icon {
      font-size: 30px;
    }

    .warning h2 {
      font-size: 20px;
    }

    .warning p {
      font-size: 14px;
    }
  }
</style>

<div class="main">

  <div class="header">

    <img
      class="logo-company"
      src="https://example.com/assets/company-logo.png"
      alt="Example Corp"
    />

    <img
      class="logo-phishrod"
      src="https://phishrod.co/documents/30290/38515/footer_logo1600341280604.png"
      alt="PhishRod"
    />

  </div>

  <div class="content">

    <div class="alert-icon">&#9888;</div>

    <h1 class="headline">
      You Have Been<br />
      <span>Hacked!</span>
    </h1>

    <p class="intro">
      You clicked a link in a simulated phishing email.
      This is an authorized security awareness exercise,
      not an actual compromise of your account.
    </p>

    <div class="warning">

      <div class="warning-icon">&#9888;</div>

      <div>
        <h2>Think Before You Click!</h2>

        <p>
          Always verify the sender's email address and
          check where a link leads before clicking.
          Never open suspicious links or attachments.
          Report suspicious emails to your IT Security team.
        </p>
      </div>

    </div>

  </div>

  <div class="footer">
    <strong>Example Corp</strong><br />
    Phishing Awareness Simulation | Powered by PhishRod
  </div>

</div>
```
