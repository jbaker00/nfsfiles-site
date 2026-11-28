---
title: "Known limitations"
kicker: Help
summary: "Things NFS Files can't work around from your iPhone, iPad or Mac, and what to do about each."
description: "Known limitations of NFS Files: allowed-client lists, IPv6-only servers by name, routers that rewrite ports, and privileged-port fallback."
---

## Connecting from a privileged port

NFS Files connects from a port below 1024, so shares without the `insecure` option (and NAS boxes such as Ubiquiti UNAS that have no switch for it) let it in. A few things are still outside its control:

### The server's allowed-client list still applies

A privileged port gets past the share's port check, not past the list of addresses it accepts. If your device's address or subnet isn't in that list, the server still refuses, with [The server refused this device]({{ site.baseurl }}/help/errors/mount_access_denied/). **Fix on the server:** add your network (for example `192.168.1.0/24`) to the share's rule. **Inspect Server** in NFS Files shows each share's rules.

### A server entered by name that only answers over IPv6

When you type a name rather than an address, the privileged-port connection is made over IPv4. If the name's IPv4 address doesn't answer, the connection times out instead of trying IPv6. **Workaround:** enter the server's IPv6 address directly, or turn off **Settings › Connection › Use a Privileged Port**.

### Routers or VPNs that rewrite ports

If something between you and the NAS translates addresses (NAT between subnets, some VPNs), the NAS may see a high port again and refuse. A flat home network and Tailscale don't do this. **Workaround:** enable `insecure` / *non-privileged ports* on the share if your NAS has the option.

### If your device won't open a privileged port

NFS Files then quietly falls back to an ordinary port. We haven't seen this in testing on iPhone or Mac. If it ever happens, a share that requires privileged ports refuses as it did before. **Workaround:** the `insecure` option on the share.

## Finding servers

### Scan My Network only checks addresses next to yours

The scan sweeps the 254 addresses in your device's own range (for example 192.168.1.1 to 192.168.1.254). On a larger network, such as one that spans 192.168.4.0 to 192.168.7.255, a NAS in a different block won't appear. **Workaround:** type the NAS's address or name in the add-server form; **Find Shared Folders** then lists its shares.

Something here you can't fix? [Email support]({{ site.baseurl }}/support/) with the error text and your NAS model.
