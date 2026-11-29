---
title: "The Kerberos login server didn't answer"
kind: krb_kdc_unreachable
summary: "The app found the login server (KDC) but nothing answered on its Kerberos port. It's down, a firewall is in the way, or the port is wrong."
description: "NFS Files error krb_kdc_unreachable: The app found the login server (KDC) but nothing answered on its Kerberos port. It's down, a firewall is in the way, or the port is wrong."
---

## What this means

NFS Files has an address for the realm's KDC and sent it a sign-in request, but got no reply.

## Check these

1. **Is the KDC running?** On Active Directory, is the domain controller up? On Linux, `systemctl status krb5kdc` (MIT) or the FreeIPA services.
2. **Firewall.** Kerberos uses port **88**, TCP and UDP. The KDC's own firewall, and any firewall between your device and it, must allow it.
3. **The port.** If you typed `host:port` in **Login Server (KDC)**, check the port. Remove it to use the standard 88.
4. **VPN.** If the KDC is on an office network, connect the VPN first.
5. **Right machine?** In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**. Check the address in **Login Server (KDC)** points at the KDC itself, not at the NAS.
