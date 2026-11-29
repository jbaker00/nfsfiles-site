---
title: "Kerberos sign-in failed: wrong password"
kind: krb_bad_password
summary: "The login server rejected the password for this user."
description: "NFS Files error krb_bad_password: The login server rejected the password for this user."
---

## Fix it

In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**. Re-enter the **Password** and save.

- The password is your Kerberos (domain) password: on Active Directory, the one you use to log in to your work computer.
- Passwords are case-sensitive. Check Caps Lock on a Mac.
- If you recently changed it, the app still has the old one. Enter the new one.
- Several wrong attempts can lock the account on Active Directory. If it keeps failing, try signing in somewhere else with it first.

NFS Files keeps the password in this device's Keychain, never in its settings file or anywhere off the device.
