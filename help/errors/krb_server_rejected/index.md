---
title: "The NFS server refused the Kerberos sign-in"
kind: krb_server_rejected
summary: "You signed in at the login server fine, but the NFS server didn't accept the ticket. The server isn't set up for Kerberos, or its keys don't match the login server's."
description: "NFS Files error krb_server_rejected: You signed in at the login server fine, but the NFS server didn't accept the ticket. The server isn't set up for Kerberos, or its keys don't match the login server's."
---

## What this means

Signing in worked: the KDC issued a ticket for the NFS server. The NFS server then rejected it. The app's part is done; the fault is on the server's side.

## Common causes (for the administrator)

- **Keytab out of date.** The server's `/etc/krb5.keytab` has older keys for `nfs/<name>` than the KDC. This happens when the principal is re-created or the NAS is re-joined to the domain. Export a fresh keytab, or re-join.
- **GSS daemon not running.** On Linux, `rpc.svcgssd` / `gssproxy` must be running for nfsd to accept Kerberos. Check `systemctl status gssproxy`.
- **Wrong realm mapping.** The server's own `krb5.conf` must know the realm.
- **Server name mismatch.** If the NAS has more than one name, the ticket must be for the name its keytab holds. Set it in **Server's Kerberos Name** in the server's Kerberos settings.

The error message contains the server's exact reply. Include it if you email support or your administrator.
