---
layout: default
title: RStudio on the Supercomputer
---
# RStudio on the Supercomputer

This tutorial shows you how to open **RStudio** on TACC's **Stampede3** supercomputer, right in your web browser, using the TACC Analysis Portal (TAP).

> **New to TAP?** Do the [Getting Started guide](./) first. You need a TACC account, Okta Verify set up for MFA, and at least one successful TAP login.

## Watch the Video

<video controls preload="metadata" poster="images/rstudio-video-poster.jpg" style="width:100%; border:1px solid #ddd; border-radius:6px;">
  <source src="videos/rstudio-login-tutorial.mp4" type="video/mp4">
  <track kind="captions" src="videos/rstudio-login-tutorial.en.vtt" srclang="en" label="English" default>
  Your browser can't play this video. <a href="videos/rstudio-login-tutorial.mp4">Download it here</a>.
</video>

*About 2 minutes. Captions are on by default; use the **CC** button in the player to turn them off. [Download the video](videos/rstudio-login-tutorial.mp4) · [Download captions (.vtt)](videos/rstudio-login-tutorial.en.vtt)*

<details markdown="1">
<summary><strong>Read the video transcript</strong></summary>

Okay, so first we're going to click Stampede3, and RStudio for our application. Our project name is TRA25001, our queue is skx-dev, and then job name, you can name this whatever. I'm just naming this "rstudio." And then you can click Submit, and that will submit a job.

So this is sending you onto an actual compute node so that you can run code, run RStudio, whatever else you would like to do.

So in my example, I have a pending status, so that just means that I'm waiting to get on a node. If you don't have a reservation, sometimes it can take a minute. I often just click Check Status, and that will refresh to see if I can actually get on a node. Usually they'll give me something like "Script Delayed," or it will take me directly onto a node.

All right, so as you see, it says "Script Delayed." That's no problem at all. Do the same thing. Click Check Status. Yours might already say Connect. That's okay. You can move forward. But now I see Connect.

All right, in this little message box, it tells me my username and my password. This is going to be the information I use for RStudio. So I hit Connect.

All right, so I type in my username. This is the same username as my TACC username, and then the password that was given to me in that message. So I'm going to just copy that over and paste that into the box. Sign in. And now I am on Stampede3 with RStudio.

All right, so a good practice, of course, is always to log out when it comes to these compute nodes. And then I'm also going to end the job to free up the space on the computer so somebody else can use it.

</details>

---

## Step-by-Step

### 1. Log in to TAP

Go to **[tap.tacc.utexas.edu](https://tap.tacc.utexas.edu/)** and log in with your TACC username, password, and Okta Verify code. See [Step 3 of the Getting Started guide](./#step-3-log-in-to-tap-for-the-first-time) if you need a refresher.

### 2. Fill out the Submit New Job form

On the left side of the dashboard, fill in these fields in order (each one unlocks the next):

| Field | Choose / enter |
|---|---|
| **System** | `Stampede3` |
| **Application** | `RStudio session` |
| **Project** | `TRA25001` |
| **Queue** | `skx-dev` |
| **Job Name** | `rstudio_example` (or any name, 20 characters max) |

Leave **Nodes** and **Tasks** at `1` and leave the other options blank.

![Submit New Job form filled out for an RStudio session on Stampede3](images/rstudio-video-poster.jpg)

### 3. Click Submit

TAP takes you to the **TAP Job Status** page. At first the status will say **PENDING** while Stampede3 finds a spot for your job. The page refreshes on its own, or you can click **Check Status**.

> This usually takes about a minute. If the status shows **SCRIPT_DELAYED**, that's normal. Keep waiting.

### 4. Copy the session password

When the status changes to **RUNNING**, the message box will show something like:

```
TAP: Your session is running at http://stampede3.tacc.utexas.edu:60514
authenticate using username your_tacc_username
and password AbC123...xyz
```

**Highlight and copy the long password** after the word "password."

> **This is not your TACC password.** TAP creates a new, one-time password every time you start an RStudio session. Copy it fresh each time.

### 5. Click Connect

Click the green **Connect** button. RStudio opens in a new browser tab.

> Your browser may show **"Not Secure"** in the address bar for this page. That's expected for TAP sessions.

### 6. Sign in to RStudio

On the **Sign in to RStudio** page:

- **Username:** your **TACC username**
- **Password:** **paste the session password** you copied in step 4

Click **Sign In**. You're now in RStudio running on Stampede3!

---

## When You're Done

1. **Save your work.** Keep scripts and projects in your `$WORK` directory so they're there next time.
2. Go back to the **TACC Analysis Portal** tab and click the red **End Job** button.

> **Always end your job.** Your session keeps using MSF's allocation hours until you end it or it reaches its time limit (2 hours by default), even if you close the RStudio tab.

---

## Troubleshooting

| Problem | What to try |
|---|---|
| RStudio says "Incorrect or invalid username/password" | Make sure you pasted the **session password** from the Job Status page, not your TACC password. Check that no extra spaces were copied. |
| `TRA25001` isn't in the **Project** menu | You haven't been added to the MSF allocation yet. Contact the allocation manager. |
| Job stays **PENDING** for a long time | Stampede3 is busy. Check **System Status** on the dashboard and try again later. |
| You closed the Job Status page | From the TAP dashboard, click your job's name under **Current Jobs** to get back to it. |

[← Back to the Getting Started guide](./)

---

*Guide created by Whitney Nelson.*
