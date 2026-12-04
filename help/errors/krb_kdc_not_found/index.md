---
title: "Couldn't find the Kerberos login server"
kind: krb_kdc_not_found
summary: "The app doesn't know where the realm's login server (KDC) is: the name in Login Server doesn't resolve on this device, or none was given and DNS doesn't advertise one."
description: "NFS Files error krb_kdc_not_found: The app doesn't know where the realm's login server (KDC) is: the name in Login Server doesn't resolve on this device, or none was given and DNS doesn't advertise one."
---

## What this means

Before it can talk to the NFS server, NFS Files has to sign in at the realm's **Key Distribution Center (KDC)**, the Kerberos login server. On Active Directory that's a domain controller; on FreeIPA it's the IPA server. The app couldn't find an address for it.

## Fix it

In NFS Files, long-press the server card (right-click on a Mac) → **Edit**, or tap **Edit Server…** in the error alert, and scroll to **Kerberos**.

1. **Login Server (KDC):** enter the KDC's name or IP address, for example `dc1.example.com` or `192.168.1.10`. Add `:port` only if it doesn't use the standard port 88.
2. **Check what you typed.** Look for stray spaces or characters pasted along with the name. The error message shows the name exactly as the app tried it.
3. **Leaving it empty** works only if your network's DNS publishes `_kerberos._udp` / `_kerberos._tcp` records for the realm. Active Directory and FreeIPA do on the office network; a home Wi-Fi or mobile network doesn't.
4. **Network and VPN.** A company KDC is usually only reachable on the office network or over its VPN. Connect the VPN first.
5. **`.local` names** only work on the same network segment as the KDC. Over a VPN, use its full DNS name or IP address.
