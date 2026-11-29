---
title: "This device's clock is wrong for Kerberos"
kind: krb_clock_skew
summary: "Kerberos refuses sign-ins from devices whose clock is more than about 5 minutes away from the server's."
description: "NFS Files error krb_clock_skew: Kerberos refuses sign-ins from devices whose clock is more than about 5 minutes away from the server's."
---

## Why time matters

Kerberos tickets carry timestamps to stop old ones from being replayed. If your device's clock and the login server's disagree by more than the realm allows (5 minutes by default), every sign-in is refused, even with the right password.

## Fix it

- **iPhone and iPad:** Settings → General → Date & Time → turn on **Set Automatically**.
- **Mac:** System Settings → General → Date & Time → turn on **Set time and date automatically**.
- Check the time zone too. A clock set to the right local time in the wrong zone is hours out.

If your device's time is right, the server's clock is the one that's off: ask the administrator to check NTP on the KDC.
