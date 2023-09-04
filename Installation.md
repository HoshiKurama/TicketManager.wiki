_Note: This page assumes you have downloaded the correct plugin version(s) for your runtime environment(s)._

# SE Setup
Setup occurs the same as any other plugin: 
1. Place the SE JAR into the plugins folder
2. Run the server
3. Modify the generated configuration file as desired.

Configuration file changes can safely be hot-loaded with the `/ticket reload` command. By default, only OP users may perform commands. Users with only one server and no addons can proceed to [permission configuration](https://github.com/HoshiKurama/TicketManager/wiki/TicketManager-8-Permissions). Otherwise, keep reading.

# PBE Setup
For each server you wish to include in the TM network:
1. Repeat the process outlined in the previous section
2. Open the config file and navigate to the proxy section. Enable proxy mode and enter the server's proxy name verbatim from its configuration files.

A configuration file for the PBE is generated on the first run, but no modification is necessary for network operation.

# Addons Setup
Addons are not part of TicketManager itself. Refer to documentation provided by the addon.