---
title: "Kerberos doesn't know this NFS server"
kind: krb_no_service_principal
summary: "The login server has no Kerberos identity for the server under the name the app used. Almost always: the server was entered by IP address or by a short name instead of its full DNS name."
description: "NFS Files error krb_no_service_principal: The login server has no Kerberos identity for the server under the name the app used. Almost always: the server was entered by IP address or by a short name instead of its full DNS name."
---

## What this means

To connect, NFS Files asks the KDC for a ticket for `nfs/<server name>@REALM`. The KDC only knows the server under the exact name it was registered with, typically its full DNS name such as `nas.example.com`. An IP address (`192.168.1.20`), a short name (`nas`) or a `.local` name won't match.

## Fix it

In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**.

1. **Host:** enter the server's full DNS name, for example `nas.example.com`, the same name used when the NAS was joined to the domain.
2. **If you must use an IP address** (no DNS for it from this device): keep the IP in Host and put the full name in **Server's Kerberos Name**.
3. **Still failing?** The NAS may not be registered in Kerberos at all. On the server, `klist -k /etc/krb5.keytab` should list `nfs/<its name>@REALM`. If it doesn't, the administrator needs to create the `nfs/` principal and keytab. Joining a Synology or TrueNAS to the domain usually does this.
