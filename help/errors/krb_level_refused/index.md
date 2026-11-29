---
title: "This folder needs a different Kerberos security level"
kind: krb_level_refused
summary: "The shared folder only accepts a different Kerberos level than the one chosen in Security, for example Encrypted when you chose Sign-in only."
description: "NFS Files error krb_level_refused: The shared folder only accepts a different Kerberos level than the one chosen in Security, for example Encrypted when you chose Sign-in only."
---

## The three levels

| In the app | Server option | What it protects |
|---|---|---|
| Sign-in only (krb5) | `sec=krb5` | Proves who you are. Data travels unprotected. |
| Signed (krb5i) | `sec=krb5i` | Also detects tampering with data on the network. |
| Encrypted (krb5p) | `sec=krb5p` | Also encrypts everything on the network. |

A server can allow one level or several. If it doesn't allow the one you picked, it refuses the connection.

## Fix it

In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**. Set **Security** to **Automatic**. The app then uses the first level the server offers. Or choose the level the error message names.
