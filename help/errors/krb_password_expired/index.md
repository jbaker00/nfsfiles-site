---
title: "Your Kerberos password has expired"
kind: krb_password_expired
summary: "The login server accepted the account but the password has expired, so it won't issue a ticket until it's changed."
description: "NFS Files error krb_password_expired: The login server accepted the account but the password has expired, so it won't issue a ticket until it's changed."
---

## Fix it

NFS Files can't change a Kerberos password. Change it the usual way for your organisation:

- **Active Directory:** log in to a Windows PC on the domain, or use your organisation's password-reset page.
- **Mac or Linux with Kerberos:** run `kpasswd alice@EXAMPLE.COM`.
- **FreeIPA:** the IPA web UI, or `kpasswd`.

Then in NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**. Enter the new **Password** and save.
