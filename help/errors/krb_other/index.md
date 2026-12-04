---
title: "Kerberos sign-in failed"
kind: krb_other
summary: "Kerberos reported an error the app doesn't recognise. The message shows Kerberos's own description."
description: "NFS Files error krb_other: Kerberos reported an error the app doesn't recognise. The message shows Kerberos's own description."
---

## What to do

The text after "Kerberos sign-in failed:" is Kerberos's own description of the problem. It usually names the cause. The most common ones have their own pages:

- [Wrong password]({{ site.baseurl }}/help/errors/krb_bad_password/)
- [Login server not found]({{ site.baseurl }}/help/errors/krb_kdc_not_found/) or [not answering]({{ site.baseurl }}/help/errors/krb_kdc_unreachable/)
- [Clock too far off]({{ site.baseurl }}/help/errors/krb_clock_skew/)
- [Server not known to Kerberos]({{ site.baseurl }}/help/errors/krb_no_service_principal/)

If none of those fit, tap **Email Support** in the error alert. It includes the exact message, which is what's needed to work out the rest.
