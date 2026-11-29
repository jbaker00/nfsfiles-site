---
title: "The login server doesn't know that user"
kind: krb_unknown_user
summary: "The KDC has no account with that name in that realm. Usually a typo in User, or the wrong Realm."
description: "NFS Files error krb_unknown_user: The KDC has no account with that name in that realm. Usually a typo in User, or the wrong Realm."
---

## Fix it

In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**.

- **User:** check the spelling. Use the bare account name (`alice`), not an email address and not `DOMAIN\alice`.
- **Realm:** check it's the realm the account lives in, in capitals. A user in `CORP.EXAMPLE.COM` doesn't exist in `EXAMPLE.COM`.
- On Active Directory the Kerberos name is the account's *sAMAccountName* (the pre-Windows 2000 logon name), which isn't always the same as the email address.
