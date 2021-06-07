# TicketManager
TicketManager is a powerful Bukkit-API plugin designed with both the end-user and the staff alike. Extensive customization exists through the config file and through permissions, so a variety of servers can tailor the plugin to suit their needs!  

# Installation Instructions:
* Drag and drop TicketManager plugin into plugins folder
* Start server
* Now you just need to set up permissions! You can either pick the exact permission nodes you need, or you can make use of some pre-defined group nodes!  

Admin: ticketmanager.*  
Moderator: ticketmanager.manage (includes ticketmanager.basic)  
Players: ticketmanager.basic  

# Permissions  
TicketManager has an extensive list of permission nodes, and most behaviour can be altered using these nodes.
NOTE: Any node with a _node.all_ and _node.own_ means the associated command has two different functionalities:  
*_node.all_ will allow the user to execute the command regardless of the ticket creator. Useful for staff.  
*_node.own_ will only allow the command to be executed if the command sender created the ticket in question.  
If a permission node lacks this distinction, ticket ownership is not taken into account.

### Elementary Nodes:  
These nodes are the basis of all other nodes.
| Permission | Usage |
| --- | --- |
| ticketmanager.command.assign | Access to _/ticket assign_ |
| ticketmanager.command.close.all | Access to _/ticket close_ for any ticket |
| ticketmanager.command.close.own | Access to _/ticket close_ only for own tickets |
| ticketmanager.command.closeAll | Access to _/ticket closeall_ |
| ticketmanager.command.comment.all | Access to _/ticket comment for any ticket |
| ticketmanager.command.comment.own | Access to _/ticket comment_ only for own tickets |
| ticketmanager.command.convertDatabase | Access to _/ticket convertdatabase_ |
| ticketmanager.command.create | Access to _/ticket create_ |
| ticketmanager.command.help | Access to _/ticket help_ |
| ticketmanager.command.history.all | Access to _/ticket history_ for any user |
| ticketmanager.command.history.own | Access to _/ticket history_ only for self |
| ticketmanager.command.list | Access to _/ticket list_ and _/ticket listassigned_ |
| ticketmanager.command.reload | Access to _/ticket reload_ |
| ticketmanager.command.reopen | Access to _/ticket reopen_ |
| ticketmanager.command.search | Access to _/ticket search_ |
| ticketmanager.command.setPriority | Access to _/ticket setpriority_ |
| ticketmanager.command.teleport | Access to _/ticket teleport |
| ticketmanager.command.view.all | Access to _/ticket view_ for any ticket |
| ticketmanager.command.view.own | Access to _/ticket view_ only for own tickets |
| ticketmanager.command.viewdeep.all | Access to _/ticket deepview_ for any ticket |
| ticketmanager.command.viewdeep.own | Access to _/ticket deepview_ only for own tickets |
| ticketmanager.commandArg.cooldown.override | Override for command cooldowns (if enabled) |
| ticketmanager.commandArg.silence | Access to silent command versions |
| ticketmanager.commandArg.autotab | Access to autotab |
| ticketmanager.notify.openTickets.onJoin | See number of open and assigned tickets on login |
| ticketmanager.notify.openTickets.scheduled | See number of open and assigned tickets at regular intervals |
| ticketmanager.notify.unreadUpdates.onJoin | See own tickets with unread updates on login |
| ticketmanager.notify.unreadUpdates.scheduled | See own tickets with unread updates at regular intervals |
| ticketmanager.notify.warning | See modified stacktrace in-game on unexpected errors |
| ticketmanager.notify.info | See general plugin information, such as reloads and plugin locks/unlocks |
| ticketmanager.notify.change.comment | See when someone other than creator comments on their ticket |
| ticketmanager.notify.change.close | See when someone other than creator closes their ticket |
| ticketmanager.notify.change.reopen | See when someone other than creator reopens their ticket |
| ticketmanager.notify.massNotify.assign | See all ticket assignment events | 
| ticketmanager.notify.massNotify.close | See all ticket close events |
| ticketmanager.notify.massNotify.comment | See all ticket comment events |
| ticketmanager.notify.massNotify.create | See all ticket creation events |
| ticketmanager.notify.massNotify.massClose | See all ticket mass-close events |
| ticketmanager.notify.massNotify.priority | See all ticket priority change events |
| ticketmanager.notify.massNotify.reopen | See all ticket reopen events |


### ticketmanager.command.*  
This node gives access to all command and commandarg nodes. Permission contains the following:  

| --- |
| ticketmanager.command.assign |
| 
| 


      ticketmanager.command.assign: true
      ticketmanager.command.close.all: true
      ticketmanager.command.close.own: true
      ticketmanager.command.closeAll: true
      ticketmanager.command.comment.all: true
      ticketmanager.command.comment.own: true
      ticketmanager.command.convertDatabase: true
      ticketmanager.command.create: true
      ticketmanager.command.help: true
      ticketmanager.command.history.all: true
      ticketmanager.command.history.own: true
      ticketmanager.command.list: true
      ticketmanager.command.reload: true
      ticketmanager.command.reopen: true
      ticketmanager.command.search: true
      ticketmanager.command.setPriority: true
      ticketmanager.command.teleport: true
      ticketmanager.command.view.all: true
      ticketmanager.command.view.own: true
      ticketmanager.command.viewdeep.all: true
      ticketmanager.command.viewdeep.own: true
    default: false
  ticketmanager.notify.change.*:
    description: Wildcard for all status changes on own ticket
    children:
      ticketmanager.notify.change.comment: true
      ticketmanager.notify.change.close: true
      ticketmanager.notify.change.reopen: true
    default: false
  ticketmanager.massNotify.*:
    description: Wildcard for all mass notifications (except errors and plugin info)
    children:
      ticketmanager.notify.massNotify.assign: true
      ticketmanager.notify.massNotify.close: true
      ticketmanager.notify.massNotify.comment: true
      ticketmanager.notify.massNotify.create: true
      ticketmanager.notify.massNotify.massClose: true
      ticketmanager.notify.massNotify.priority: true
      ticketmanager.notify.massNotify.reopen: true
    default: false
  ticketmanager.notify.*:
    description: Wildcard for all notification permissions
    children:
      ticketmanager.notify.openTickets.onJoin: true
      ticketmanager.notify.openTickets.scheduled: true
      ticketmanager.notify.unreadUpdates.onJoin: true
      ticketmanager.notify.unreadUpdates.scheduled: true
      ticketmanager.notify.warning: true
      ticketmanager.notify.info: true
      ticketmanager.massNotify.*: true
      ticketmanager.notify.change.*: true
    default: false
  ticketmanager.*:
    description: Wildcard for all TicketManager permissions
    children:
      ticketmanager.notify.*: true
      ticketmanager.command.*: true
      ticketmanager.commandArg.cooldown.override: true
      ticketmanager.commandArg.silence: true
      ticketmanager.commandArg.autotab: true
    default: op
  ticketmanager.basic:
    description: Preset for normal users
    children:
      ticketmanager.command.close.own: true
      ticketmanager.command.comment.own: true
      ticketmanager.command.create: true
      ticketmanager.command.help: true
      ticketmanager.command.history.own: true
      ticketmanager.command.view.own: true
      ticketmanager.commandArg.autotab: true
      ticketmanager.notify.unreadUpdates.onJoin: true
      ticketmanager.notify.unreadUpdates.scheduled: true
      ticketmanager.notify.change.*: true
    default: false
  ticketmanager.manage:
    description: Preset for staff (includes ticketmanager.basic)
    children:
      ticketmanager.basic: true
      ticketmanager.command.assign: true
      ticketmanager.command.claim: true
      ticketmanager.command.close.all: true
      ticketmanager.command.comment.all: true
      ticketmanager.command.list: true
      ticketmanager.command.reopen: true
      ticketmanager.command.search: true
      ticketmanager.command.setPriority: true
      ticketmanager.command.view.all: true
      ticketmanager.command.viewdeep.all: true
      ticketmanager.command.viewdeep.own: true
      ticketmanager.command.history.all: true
      ticketmanager.commandArg.cooldown.override: true
      ticketmanager.notify.openTickets.onJoin: true
      ticketmanager.notify.openTickets.scheduled: true
      ticketmanager.notify.info: true
      ticketmanager.massNotify.*: true
    default: false