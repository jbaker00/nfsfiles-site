---
title: "There's no Kerberos ticket for this user"
kind: krb_no_ticket
summary: "No password is saved for this server, and there's no existing Kerberos ticket to use instead."
description: "NFS Files error krb_no_ticket: No password is saved for this server, and there's no existing Kerberos ticket to use instead."
---

## Fix it

In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**. Enter the **Password** and save. NFS Files then signs in by itself whenever it needs to.

## Using an existing ticket (Mac)

On a Mac you can leave Password empty and use a ticket you already have, for example from your work login or from `kinit`:

```
kinit alice@EXAMPLE.COM
klist
```

`klist` should list a ticket for that user, and it must not have expired (tickets usually last 10 hours). Once it expires, run `kinit` again, or save the password in the app so it can renew on its own.

On iPhone and iPad there's no shared ticket to borrow, so a password is needed.
