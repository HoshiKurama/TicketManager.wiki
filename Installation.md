_Note: This page assumes you have downloaded the correct plugin version(s) for your runtime environment(s)._

# SE
1. Download and place the TM:Core plugin into the plugins folder ([here](https://github.com/HoshiKurama/TicketManager-Core/releases))
2. Download and place the TM:SE plugin into the plugins folder
3. Run the server
4. Modify the generated configuration file as desired.

Configuration file changes can safely be hot-loaded with the `/ticket reload` command. By default, only OP users may perform commands. Users with only one server and no extensions can proceed to [permission configuration](https://github.com/HoshiKurama/TicketManager/wiki/Permissions). Otherwise, keep reading.

# PBE
For each server you wish to include in the TM network:
1. Repeat the process outlined in the previous section
2. Open the config file and navigate to the proxy section. Enable proxy mode and enter the server's proxy name verbatim from its configuration files.

A configuration file for the PBE is generated on the first run, but no modification is necessary for network operation.

# Extensions
Extensions are not part of TicketManager itself. Refer to documentation provided by the extension.