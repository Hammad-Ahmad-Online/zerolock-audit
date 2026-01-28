\# ZERO LOCK | Public Audit Report



This report explains how we protect your data and the simple methods we use to keep everything private.



\## 1. How We Encrypt Your Data

Zero Lock uses \*\*AES-256-GCM\*\* to lock your passwords. This ensures two things:

\- \*\*Privacy\*\*: No one can read your data without your master password.

\- \*\*Tamper-proofing\*\*: If any single piece of your data is changed by someone else, it won't unlock.



\### The Technical Parts:

\- \*\*Algorithm\*\*: AES-256

\- \*\*Mode\*\*: GCM (Authenticated Encryption)

\- \*\*Password Protection\*\*: PBKDF2 (100,000 Rounds)

\- \*\*Hashing\*\*: HMAC-SHA256



\## 2. Setting Up Your Master Password

To make sure your master password is strong enough to protect your vault, we do the following locally on your device:



1\. \*\*Unique Salt\*\*: We grab a unique piece of "salt" (random data) for your account.

2\. \*\*Work Rounds\*\*: We run your password and salt through 100,000 rounds of hashing. This makes it extremely slow and expensive for hackers to try and guess your password.

3\. \*\*Session Key\*\*: The resulting key is kept in your browser's temporary memory (RAM). We never save it to your hard drive or send it over the internet.



\## 3. The Encryption Process

When you save a new password or note:

\- Your data is encrypted using your unique \*\*Session Key\*\*.

\- A random "Starting Number" (IV) is used for every single item you save.

\- A "Check Tag" is created to make sure the data hasn't been changed.

\- We then send the encrypted "scrambled" version to the cloud.



\## 4. Cloud Storage \& Security

We use \*\*Google Firebase\*\* to keep your data synced between your devices, but we've built it so \*\*we never see your data\*\*:

\- \*\*Where it's stored\*\*: Google Firebase (Encrypted Storage).

\- \*\*Where it's unlocked\*\*: Only in your browser.

\- \*\*Who has the keys\*\*: Only you. We have no way to unlock your vault or reset your password.



\## 5. View the Code

To be fully open, we have provided a simple version of our code that you can read and check yourself.



\- \*\*\[audit.js](./audit.js)\*\*: A plain-English reference of our encryption code.



---

\*Last Updated: January 2026\*

\*Zero Lock\*



