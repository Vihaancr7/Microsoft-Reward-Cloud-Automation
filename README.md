# Microsoft Reward Cloud Automation (Zero Maintenance)

Automatically complete daily Microsoft Rewards tasks (PC searches, Mobile searches, Daily Set quizzes, and punch cards) in the cloud using GitHub Actions—no PC, credit card, or phone number required. Powered by [TheNetsky/Microsoft-Rewards-Script](https://github.com).

> **Important Security Notice:** Always make your own copy **Private** before adding secrets or running workflows so nobody else can view your logs or account activity.

---

## Step-by-Step Setup Guide (5 Minutes)

### Step 1: Create Your Private Copy
1. Click the green **Use this template** button at the top-right -> **Create a new repository** (or click **Fork**).
2. Name your repository and set **Visibility** to **Private**.

### Step 2: Get Your 2FA Authenticator Secret Key (Prevents Email Verification Blocks)
Because cloud servers use rotating IPs, Microsoft will ask for a verification code unless you add your 2FA secret key:
1. Go to [://microsoft.com](https://://microsoft.com) and sign in.
2. Click **Manage how I sign in** -> **Add a new way to sign in or verify** -> **Use an app**.
3. Click **"Can't scan the QR code?"** to reveal your **Secret Key** (remove all spaces).
4. Enter that Secret Key into any authenticator app (such as Google Authenticator or a browser extension) and type the 6-digit code into Microsoft's verification box to finish enabling 2FA.

### Step 3: Add Your Account Secrets
In your private repository, go to **Settings** -> **Secrets and variables** -> **Actions** -> **New repository secret** and add:
* `ACCOUNT_1_EMAIL` — Your Microsoft email address
* `ACCOUNT_1_PASSWORD` — Your Microsoft password
* `ACCOUNT_1_TOTP` — Your 2FA Secret Key (without spaces)

*(Optional: Add up to 4 accounts using `ACCOUNT_2_...`, `ACCOUNT_3_...`, and `ACCOUNT_4_...` with the exact same naming format).*

### Step 4: Enable Auto-Keepalive Permissions
GitHub pauses scheduled workflows after 60 days of inactivity. To prevent this automatically:
1. Go to **Settings** -> **Actions** -> **General**.
2. Scroll to **Workflow permissions**, select **Read and write permissions**, and click **Save**.

### Step 5: Run Your First Test
1. Click the **Actions** tab -> select **Daily Rewards** on the left -> click **Run workflow**.
2. Once verified, the workflow will run automatically every day at **7:30 AM IST** (`02:00 UTC`).
