# Basic Information
TicketManager 8.1.0+ supports the following proxies:
- Velocity
- Waterfall

When enabled, TicketManager performs the additional key functions:
- **Notification Forwarding:** Mass notifications and creator status ticket-change alerts will be forwarded to other networked servers running a supported plugin version with proxy mode enabled.
- **Cross-Server Teleportation:** Tickets created on other networked servers may be teleported to provided the user has the correct permission.

# Notes
**Bungeecord support is not guaranteed.** While the Waterfall bridge *should* work with Bungeecord, compatibility is not considered in the development process. Users experiencing issues with this platform will *not* receive support.

**Proxy support currently only exists on TicketManager: Paper Edition.**

**By default, tickets created in non-proxy mode may not be teleported to after enabling proxy mode.** If you believe the plugin will eventually operate in proxy mode, provide the expected server name in the plugin config file. Instructions are provided in the setup section.

**MySQL must be used for proper functionality.** While not enforced, MySQL mode is the *only* database mode that syncs tickets across servers. Other database modes will cause servers to retain their own tickets which cannot be viewed on other servers.

**Always match plugin versions between the proxy and the servers.** The plugin is only guaranteed to work with similar plugin versions. Differing version may cause issues or fail to work.

# Setup
Please pay close attention to setup as misconfiguration will yield improper plugin operation. Note: This tutorial assumes you have an existing, operational network.

1. Follow [installation instructions](https://github.com/HoshiKurama/TicketManager/wiki/Versioning) for **each** backend server you wish to use.
2. Follow [installation instructions](https://github.com/HoshiKurama/TicketManager/wiki/Versioning) for one proxy. 
3. Perform the following on **each** backend server's config file:
	-  Set `Enable_Proxy` to `true`.
	- Set `Proxy_Server_Name` to match the server's name in your proxy setup. **These values must match exactly**.

TicketManager should now operate across your proxy!