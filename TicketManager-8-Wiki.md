# Overview
TicketManager is a powerful support-ticket plugin designed for both end-users and staff alike.
# Download Instructions
The following subsections describe installation based on your chosen platform. Please download the appropriate version for your platform (Spigot, Paper, Sponge, Velocity, etc). The filename should contain the target platform.

## Paper / Spigot
The instructions below apply to Spigot, Paper, or any fork of these platforms:
1. Place JAR file into plugins folder
2. Start server
3. Adjust permissions and the newly-generated config file as needed.

# Permissions
TicketManager has many permissions. While users can select individual nodes, individuals desiring immediate plugin functionalty may use the following preset nodes:
 - **`ticketmanager.*`:** Admins
 - **`ticketmanager.manage`:** Moderators
 - **`ticketmanager.basic`:** Players.

Most permission nodes are self-explanatory. However, a few nodes use the following format:
- **`random.node.all`:** Allows user to execute the command regardless of ticket creator
- **`random.node.own`:** Allows user to execute the command only on tickets they created.

Nodes without this distinction do not take ticket ownership into account.

## Elementary Nodes
Elementary nodes are nodes which do not contain other nodes. They are responsible for individual permissions.

### Command Nodes
| Node | Access |
| --- | --- |
| ticketmanager.command.assign | `/ticket assign` |
| ticketmanager.command.close.all | `/ticket close` |
| ticketmanager.command.close.own | `/ticket close` |
| ticketmanager.command.closeAll | `/ticket closeall` |
| ticketmanager.command.comment.all | `/ticket comment` |
| ticketmanager.command.comment.own | `/ticket comment` |
| ticketmanager.command.convertDatabase | `/ticket convertdatabase` |
| ticketmanager.command.create | `/ticket create` |
| ticketmanager.command.help | `/ticket help` |
| ticketmanager.command.history.all | `/ticket history` |
| ticketmanager.command.history.own | `/ticket history` |
| ticketmanager.command.list | `/ticket list` and `/ticket listassigned` |
| ticketmanager.command.reload | `/ticket reload` |
| ticketmanager.command.reopen | `/ticket reopen` |
| ticketmanager.command.search | `/ticket search` |
| ticketmanager.command.setPriority | `/ticket setpriority` |
| ticketmanager.command.teleport | `/ticket teleport` |
| ticketmanager.command.view.all | `/ticket view_ for any ticket` |
| ticketmanager.command.view.own | `/ticket view` |
| ticketmanager.command.viewdeep.all | `/ticket deepview` |
| ticketmanager.command.viewdeep.own | `/ticket deepview` |

### Command-Related Nodes
| Node | Access |
| --- | --- |
| ticketmanager.commandArg.cooldown.override | Bypass cooldowns (if enabled) |
| ticketmanager.commandArg.silence | Silent versions of commands |
| ticketmanager.commandArg.autotab | Tab-Complete |

THIS IS STILL A WORK IN PROGRESS