---
title: "This folder requires Kerberos"
kind: krb_required
summary: "The shared folder only accepts Kerberos sign-in, and Kerberos isn't turned on for this server in NFS Files."
description: "NFS Files error krb_required: The shared folder only accepts Kerberos sign-in, and Kerberos isn't turned on for this server in NFS Files."
---

## What this means

Ordinary NFS identifies you only by a numeric user ID. This share is set up (`sec=krb5`, `krb5i` or `krb5p`) to accept Kerberos sign-ins instead. That's common on company file servers and on NAS boxes joined to Active Directory or FreeIPA.

## Fix it

In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**. Turn on **Sign In with Kerberos** and fill in:

- **User** and **Realm**, for example `alice` and `EXAMPLE.COM`.
- **Password**, your domain password. It's kept in this device's Keychain.
- **Login Server (KDC)**, the domain controller or KDC. Leave it empty only if your network's DNS knows it.
- **Security:** leave on **Automatic**.

Make sure **Host** is the server's full DNS name (`nas.example.com`), not an IP address: Kerberos knows servers by name.

## Don't have a Kerberos account?

Then the share isn't meant for this kind of access. Ask the administrator for an export that also allows `sec=sys` for your network, or see [the server rejected the app's credentials]({{ site.baseurl }}/help/errors/auth_rejected/) for how to allow it on your own NAS.
