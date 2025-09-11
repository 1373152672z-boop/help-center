# Address Monitoring — User Guide

## 1. Overview

The Address Monitoring feature tracks real-time transaction activity for specified on-chain addresses.\
The system supports the Bitcoin and Ethereum public chains, and can monitor native chain coins as well as major stablecoins (USDT, USDC).\
Users can customize monitoring conditions (transaction type, amount range, quantity range, etc.) and receive real-time alerts via email so they are notified immediately of fund movements for monitored addresses.

**Applicable to:**

* Risk teams monitoring fund movements of key wallets
* Compliance staff tracking suspicious address activity
* Organizations or individuals monitoring their own asset wallets

## 2. Feature Details

#### 2.1 Address Monitoring List

Go to the left menu **\[Address Monitoring]** — the system will show the list of monitoring tasks you have created.

* Each user may add up to 20 addresses.

**List fields:**

* **Task ID:** Click to jump to the real-time activity page.
* **Monitored Address:** Click to jump to the real-time activity page.
* **Remarks**
* **Monitored Chain:** (Bitcoin / Ethereum)
* **Monitored Currency:** native coin, USDT, USDC (multi-select)
* **Monitoring Type:** All / Incoming / Outgoing
* **Amount Condition:** (if blank, no limit)
* **Quantity Range:** (if blank, no limit)
* **Creation Time**
* **Notification Email**
* **Status:** On / Off

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

#### 2.2 Add a Monitored Address

**Step 1 — Open the Add page**\
Click **\[Add Monitoring]** to open the new task configuration screen.

**Step 2 — Set the monitored address**

* **Select chain:** Bitcoin or Ethereum only (single choice).
* **Select currency:** native coin, USDT, USDC (multiple choices allowed).
* **Enter target address:** (Note: contract addresses are not supported.)
* **Enter remarks:** (optional)

**Step 3 — Configure monitoring conditions**

* **Select monitoring type:** All / Incoming / Outgoing.
* **(Optional)** Enter transaction amount range (USD, integers).
* **(Optional)** Enter token quantity range (precision up to two decimal places).

**Step 4 — Set notification method**

* **Default notification email:** the system auto-fills the current user’s registered email.
* **Custom notification emails:** you can add up to 5 additional email addresses.

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

#### 2.3 Edit or Delete a Monitoring Task

* **Edit task:** Click **\[Edit]** on the right side of a task to modify any field (chain, currency, conditions, emails, etc.).
* **Delete task:** Click **\[Delete]** — the system will require a confirmation step to prevent accidental deletion.

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

#### 2.4 View Real-time Monitoring Activity

On the **\[Address Monitoring]** page you can view all triggered records (transaction activities). By default the page displays activity from all monitoring tasks; if you enter via a specific Task ID/monitor, only that address’s activity will be shown.

**Activity fields:**

* Transaction time
* Triggering address (clickable — links to the Risk Screening module)
* Transaction hash (clickable — links to the Risk Screening module)
* Blockchain (main chain)
* Currency / token
* Transaction direction (Incoming / Outgoing)
* Token amount

**Filtering:**\
Support filtering by time, address, chain, and currency.

#### 2.5 Notes / Important Points

* Each user may add up to 20 monitored addresses.
* The system does not currently support monitoring contract addresses.
* Email alerts are the default notification method; you may add up to 5 additional email addresses.
* If amount or quantity conditions are left blank, the system treats them as unrestricted (i.e., full monitoring).

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

We hope this guide helps you successfully use the **Address Monitoring** feature in Trustformer KYT. If you have any questions or suggestions, please feel free to contact our customer support team.
