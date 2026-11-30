---
layout: default
title: Getting Started with TAP
---
# Getting Started with the TACC Analysis Portal (TAP)

Welcome to the **Morehouse Supercomputing Facility (MSF)**! While we build out our own supercomputing infrastructure, we are using resources at the **Texas Advanced Computing Center (TACC)** to give HPC access to our researchers. MSF is not hosted at TACC. TACC is a partner that provides compute time while our facility is under development.

This guide gets you from a brand-new account to your first session on the **TACC Analysis Portal (TAP)**. TAP runs in your web browser, so you can launch Jupyter notebooks, RStudio, and remote desktops on TACC systems without using a terminal.

**What you'll do:**

1. [Create your TACC account](#step-1-create-your-tacc-account)
2. [Set up multi-factor authentication (MFA) with Okta Verify](#step-2-set-up-multi-factor-authentication-mfa-with-okta-verify)
3. [Log in to TAP for the first time](#step-3-log-in-to-tap-for-the-first-time)
4. [Get to know the TAP dashboard](#step-4-get-to-know-the-tap-dashboard)
5. [Launch your first session](#step-5-launch-your-first-session)

**Tutorials:** [RStudio on the Supercomputer (video)](rstudio.html)

---

## Step 1: Create Your TACC Account

After you submit the access request form, the allocation manager will add you to the project. You'll receive an email from TACC with the subject line:

> **"TACC Project Invitation Action Required: Account Request"**

Here's what to do:

1. **Open the invitation email** and click the link to create your account
2. Fill out the registration form:
   - Use your **institutional email** (e.g., @morehouse.edu)
   - Choose a username you'll remember. This is what you'll use to log in
   - Set a strong password
3. Complete the account verification if prompted

> **Important:** You must use the link in the invitation email. Do not go to the TACC portal separately. The invitation link connects your new account to the project allocation automatically.

---

## Step 2: Set Up Multi-Factor Authentication (MFA) with Okta Verify

TACC requires MFA for every login, including TAP. Set this up **before** you try to log in to TAP.

> **We strongly recommend Okta Verify for MFA.** It's free, works on iPhone and Android, and is the app this guide (and MSF support) is built around. **Do not use SMS/text messages.** Text codes are less secure and often arrive late, which can lock you out.

### 2a. Install Okta Verify on your phone

- **iPhone / iPad:** [Okta Verify on the App Store](https://apps.apple.com/app/okta-verify/id490179405)
- **Android:** [Okta Verify on Google Play](https://play.google.com/store/apps/details?id=com.okta.android.auth)

You don't need to create an Okta account. You'll pair the app with TACC by scanning a QR code in the next step.

### 2b. Open the TACC MFA setup page

There are two ways to get there:

**Option A:** Go directly to **TACC Accounts** at [accounts.tacc.utexas.edu](https://accounts.tacc.utexas.edu/) and click **Multi-factor Auth** in the sidebar.

![TACC Accounts sidebar: Multi-factor Auth](images/mfa-ss.png)

**Option B:** Log in to the **TACC User Portal** at [portal.tacc.utexas.edu](https://portal.tacc.utexas.edu/), click **Manage Account** in the sidebar, then click **Manage Multi-factor Authentication**.

![TACC User Portal: Manage Account](images/user-portal-manage-account.png)

### 2c. Pair Okta Verify with your TACC account

1. On the MFA page, choose the **token app** (authenticator app) option. **Do not choose SMS.**
2. A **QR code** will appear on your screen.
3. On your phone, open **Okta Verify**, tap **+** (Add account), choose **Other** as the account type, then scan the QR code.
4. Okta Verify will now show a **6-digit code** for your TACC account that refreshes every 30 seconds.
5. Type the current code into the TACC page to confirm pairing.
6. Test it by logging out of the portal and logging back in with your new code.

> **Tip:** Name the account in Okta Verify something obvious like **TACC** so you can find it quickly when you have many accounts in the app.

---

## Step 3: Log In to TAP for the First Time

With your account created and Okta Verify paired, you're ready to log in.

### 3a. Go to TAP

Open a web browser and go to **[tap.tacc.utexas.edu](https://tap.tacc.utexas.edu/)**. Click the blue **MFA Log In to TAP** button.

![TAP welcome page with the MFA Log In to TAP button](images/tap-welcome.png)

### 3b. Enter your TACC username and password

Enter the **TACC username and password** you created in Step 1, then click **Log In**.

![TAP login form with Username and Password fields](images/tap-login.png)

> **Forgot your password?** Click **Password Reset** on this screen. Your TAP password is the same as your TACC password.

### 3c. Enter your Okta Verify code

You'll be asked to **"Enter your OTP code or Yubikey."** OTP means *one-time password*, which is the 6-digit code in Okta Verify.

1. Open **Okta Verify** on your phone
2. Find your **TACC** account and read the 6-digit code
3. Type it into the box and click **Verify**

![TAP OTP entry screen with Verify button](images/tap-otp.png)

> **Code not working?** Codes expire every 30 seconds. If the timer in Okta Verify is almost out, wait for the next code before typing. If codes keep failing, make sure your phone's date and time are set automatically, because the code depends on an accurate clock.

---

## Step 4: Get to Know the TAP Dashboard

Once you're in, you'll see the TAP dashboard. Your TACC username is shown at the top, next to the red **Log Out** button.

![TAP dashboard showing Submit New Job, System Status, Current Jobs, and Past Jobs](images/tap-dashboard.png)

The dashboard has four parts:

| Section | What it shows |
|---|---|
| **Submit New Job** (left) | The form you use to start a new session (Jupyter, RStudio, remote desktop, and so on) |
| **System Status** (top right) | Each TACC system you can use (e.g., Lonestar6, Stampede3, Vista), whether it's **Open**, how busy it is, and how many jobs are running or waiting |
| **Current Jobs** | Sessions you have running right now, with **Connect** and **End** buttons |
| **Past Jobs** | Sessions you've run before. Click **Resubmit** to start the same setup again |

> **Tip:** Check **System Status** before submitting. A long "Waiting" count means jobs on that system may sit in the queue for a while before starting.

---

## Step 5: Launch Your First Session

Use the **Submit New Job** form on the left side of the dashboard. Fill in the fields from top to bottom, because each choice unlocks the next one.

| Field | What to enter |
|---|---|
| **System** | The TACC system to run on (e.g., Lonestar6, Stampede3, Vista). Pick one that shows **Open** in System Status. |
| **Application** | What you want to run, such as **Jupyter Notebook**, **RStudio**, or a remote desktop (**DCV** / **VNC**). The list depends on the system you chose. |
| **Project** | Your MSF allocation. If you only belong to one project, it's the only option. If you're unsure which to pick, ask the allocation manager. |
| **Queue** | For your first session, choose **`development`** if it's available. It's meant for short, interactive work and usually starts fastest. |
| **Nodes** / **Tasks** | Leave both at **1** unless you know you need more. |
| **Job Name** *(optional)* | A short name (20 characters max) so you can recognize the session later, e.g. `my-first-jupyter`. |
| **Time Limit** *(optional)* | How long the session can run, in `H:M:S`. The default is `2:0:0` (2 hours). Use something shorter, like `1:0:0`, for a first test. |
| **Reservation** *(optional)* | Leave blank unless an instructor or workshop gave you a reservation name. |
| **VNC Desktop Resolution** *(optional)* | Only used for VNC desktop sessions. Leave blank to use the default. |

Then:

1. Click **Submit**.
2. Your job appears under **Current Jobs**. While it waits in the queue, you'll see a **Status** link. Click it any time to check progress.
3. When the session is ready, a green **Connect** button appears. Click it to open your session in a new browser tab.
4. When you're finished, go back to the dashboard and click the red **End** button to stop the job.

> **Important: always click End when you're done.** A session keeps using MSF's allocation hours until you end it or it hits its time limit, even if you close the browser tab. Ending sessions you're not using keeps hours available for everyone.

> **Save your work.** When a session ends, anything not saved to your files is lost. Save notebooks and scripts in your `$WORK` directory so they're there next time.

When you're done for the day, click **Log Out** in the top-right corner.

> **Next:** Want to use R? Follow the [RStudio on the Supercomputer tutorial](rstudio.html) (includes a 2-minute video).

---

## Troubleshooting

| Problem | What to try |
|---|---|
| "Invalid username or password" | Use your **TACC** username (not your Morehouse email). Reset your password with **Password Reset** on the login screen. |
| OTP code rejected | Wait for a fresh code in Okta Verify. Set your phone's date and time to automatic. Make sure you're reading the **TACC** entry in the app. |
| Got a new phone / lost your phone | Okta Verify does not move to a new phone automatically. Open a [TACC support ticket](https://portal.tacc.utexas.edu/tacc-consulting) to reset your MFA, then pair Okta Verify again (Step 2). |
| No options in the **Project** menu | You may not have been added to the MSF allocation yet. Contact the allocation manager. |
| Job stuck waiting in the queue | The system is busy. Check **System Status**, try the `development` queue, or pick a less busy system. |
| No **Connect** button | The job is still starting. Click **Status** to see what it's doing, and give it a minute. |

---

## Getting Help

- **TAP User Guide:** click **User Guide** at the top of any TAP page
- **TACC Documentation:** [docs.tacc.utexas.edu](https://docs.tacc.utexas.edu/)
- **TACC Support Ticket:** [portal.tacc.utexas.edu/tacc-consulting](https://portal.tacc.utexas.edu/tacc-consulting)
- **Allocation Questions:** Contact Ashley Scruse: [ashley.scruse@morehouse.edu](mailto:ashley.scruse@morehouse.edu)

---

## Checklist

- [ ] Received the TACC project invitation email
- [ ] Created a TACC account using the invitation link
- [ ] Installed **Okta Verify** and paired it with TACC
- [ ] Logged in to [tap.tacc.utexas.edu](https://tap.tacc.utexas.edu/) with your username, password, and Okta Verify code
- [ ] Launched a session and clicked **Connect**
- [ ] Clicked **End** when finished

Once every box is checked, you're ready to start computing!

---

*Guide created by Whitney Nelson.*
