---
title: "Kerberos needs a user name and a realm"
kind: krb_not_configured
summary: "Sign In with Kerberos is on, but the user name or the realm is missing, so the app has nobody to sign in as."
description: "NFS Files error krb_not_configured: Sign In with Kerberos is on, but the user name or the realm is missing, so the app has nobody to sign in as."
---

## What this means

A Kerberos identity has two parts: a user (`alice`) and a realm (`EXAMPLE.COM`), written together as `alice@EXAMPLE.COM`. NFS Files needs both before it can ask for a ticket.

## Fix it

In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**.

- **User:** your Kerberos user name, for example `alice`. You can also type `alice@EXAMPLE.COM` and leave Realm empty.
- **Realm:** usually your company's domain name in capitals, for example `EXAMPLE.COM`. On Active Directory it's the AD domain (`CORP.EXAMPLE.COM`). If you're not sure, a Mac or Linux machine that already uses Kerberos shows it: run `klist` and look at the part after `@` in the "Principal" line.

Realms are case-sensitive and almost always upper case. `example.com` and `EXAMPLE.COM` are different realms.
