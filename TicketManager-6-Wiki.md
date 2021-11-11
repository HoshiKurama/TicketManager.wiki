# TicketManager
TicketManager is a powerful Spigot/Paper plugin designed for both the end-user and staff alike. Extensive customization exists through the config file and through permissions, so a variety of servers can tailor the plugin to suit their needs!  

# Installation Instructions:
* Download the correct jar file based on the server type you run. Spigot servers should download the Spigot version, designated by “Spigot” in the file name. Paper servers should download the Paper version, designated by “Paper” in the file name.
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

## Elementary Nodes:  
These nodes are the basis of all other nodes.
| Permission | Usage |
| --- | --- |
| **Commands** | |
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
| **Command Related** | |
| ticketmanager.commandArg.cooldown.override | Override for command cooldowns (if enabled) |
| ticketmanager.commandArg.silence | Access to silent command versions |
| ticketmanager.commandArg.autotab | Access to auto-tab |
| **Overall Status** | |
| ticketmanager.notify.openTickets.onJoin | See number of open and assigned tickets on login |
| ticketmanager.notify.openTickets.scheduled | See number of open and assigned tickets at regular intervals |
| ticketmanager.notify.unreadUpdates.onJoin | See own tickets with unread updates on login |
| ticketmanager.notify.unreadUpdates.scheduled | See own tickets with unread updates at regular intervals |
| ticketmanager.notify.error.* | Wildcard for all errors |
| ticketmanager.notify.error.stacktrace | See modified stacktrace in-game |
| ticketmanager.notify.error.message | See alerts that something went wrong |
| ticketmanager.notify.info | See general plugin information, such as reloads and plugin locks/unlocks |
| ticketmanager.notify.pluginUpdate | See when there's a plugin update on login |
| **Individual Ticket Changes (Creator-Side)** | |
| ticketmanager.notify.change.comment | See when someone other than creator comments on their ticket |
| ticketmanager.notify.change.close | See when someone other than creator closes their ticket |
| ticketmanager.notify.change.reopen | See when someone other than creator reopens their ticket |
| **Mass Notify Ticket Events** | |
| ticketmanager.notify.massNotify.assign | See all ticket assignment events | 
| ticketmanager.notify.massNotify.close | See all ticket close events |
| ticketmanager.notify.massNotify.comment | See all ticket comment events |
| ticketmanager.notify.massNotify.create | See all ticket creation events |
| ticketmanager.notify.massNotify.massClose | See all ticket mass-close events |
| ticketmanager.notify.massNotify.priority | See all ticket priority change events |
| ticketmanager.notify.massNotify.reopen | See all ticket reopen events |

## Composition Permissions Nodes
These permission nodes contain other permissions nodes inside of them.

| ticketmanager.command.* |
| --- |
| Gives access to all command and commandarg nodes |
| **============ Included Nodes ============** |
| ticketmanager.command.assign |
| ticketmanager.command.close.all |
| ticketmanager.command.close.own |
| ticketmanager.command.closeAll |
| ticketmanager.command.comment.all |
| ticketmanager.command.comment.own |
| ticketmanager.command.convertDatabase |
| ticketmanager.command.create |
| ticketmanager.command.help |
| ticketmanager.command.history.all |
| ticketmanager.command.history.own |
| ticketmanager.command.list |
| ticketmanager.command.reload |
| ticketmanager.command.reopen |
| ticketmanager.command.search |
| ticketmanager.command.setPriority |
| ticketmanager.command.teleport |
| ticketmanager.command.view.all |
| ticketmanager.command.view.own |
| ticketmanager.command.viewdeep.all |
| ticketmanager.command.viewdeep.own | 


| ticketmanager.notify.change.* |
| --- |
| All status changes for end player instant status updates |
| **============= Included Nodes ============** |
| ticketmanager.notify.change.comment |
| ticketmanager.notify.change.close |
| ticketmanager.notify.change.reopen |  


| ticketmanager.massNotify.* |
| --- |
| All mass notifications for any ticket events |
| **========= Included Nodes ========** |
| ticketmanager.notify.massNotify.assign |
| ticketmanager.notify.massNotify.close |
| ticketmanager.notify.massNotify.comment |
| ticketmanager.notify.massNotify.create |
| ticketmanager.notify.massNotify.massClose |
| ticketmanager.notify.massNotify.priority |
| ticketmanager.notify.massNotify.priority |


| ticketmanager.notify.*  |
| --- |
| All notification permissions |
| **========== Included Nodes =========** |
| ticketmanager.notify.openTickets.onJoin |
| ticketmanager.notify.openTickets.scheduled |
| ticketmanager.notify.unreadUpdates.onJoin |
| ticketmanager.notify.unreadUpdates.scheduled |
| ticketmanager.notify.warning |
| ticketmanager.notify.info |
| ticketmanager.massNotify.* |
| ticketmanager.notify.pluginUpdate |
| ticketmanager.notify.change.* |  


| ticketmanager.* |
| --- |
| All TicketManager permissions |
| **========= Included Nodes =========** |
| ticketmanager.notify.* |
| ticketmanager.command.* |
| ticketmanager.commandArg.cooldown.override |
| ticketmanager.commandArg.silence |
| ticketmanager.commandArg.autotab |  


| ticketmanager.basic |
| --- |
| Preset for what I believe most servers will give normal players |
| **============== Included Nodes ==============** |
| ticketmanager.command.close.own |
| ticketmanager.command.comment.own |
| ticketmanager.command.create |
| ticketmanager.command.help |
| ticketmanager.command.history.own |
| ticketmanager.command.view.own |
| ticketmanager.commandArg.autotab |
| ticketmanager.notify.unreadUpdates.onJoin |
| ticketmanager.notify.unreadUpdates.scheduled |
| ticketmanager.notify.change.* |


| ticketmanager.manage |
| --- |
| Preset for what I believe most servers will give to moderators |
| **============== Included Nodes ==============** |
| ticketmanager.basic |
| ticketmanager.command.assign |
| ticketmanager.command.close.all |
| ticketmanager.command.comment.all |
| ticketmanager.command.list |
| ticketmanager.command.reopen |
| ticketmanager.command.search |
| ticketmanager.command.setPriority |
| ticketmanager.command.view.all |
| ticketmanager.command.viewdeep.all |
| ticketmanager.command.viewdeep.own |
| ticketmanager.command.history.all |
| ticketmanager.commandArg.cooldown.override |
| ticketmanager.notify.openTickets.onJoin |
| ticketmanager.notify.openTickets.scheduled |
| ticketmanager.notify.info |
| ticketmanager.massNotify.* |  

# Commands 
With exception to clickable text, commands are currently the only way to interact with TicketManager. There are a few important things to note:  
* TicketManager 4+ has multi-language support. This means that when a user interacts with TicketManager, the plugin will attempt to tailor the experience (commands, responses, auto-tab, etc) to the language set by the client. However, if this language is not found, the server will default to the preferred language set in config. If the preferred language is not found, Canadian English is used.
* By default multi-language support is enabled. This can be changed by forcing a particular locale in the config.
* In multi-language mode, users **MUST** perform commands in the way the active locale expects. For example, if TicketManager decides to use German for a particular user, then that user must use German. This prevents any scenario where two languages use the same word but mean different commands (eg: "bapple" in A translates to "comment" while "bapple" in B translates to "close") This may sound like it would make commands difficult, but since auto-tab is also localized, using auto-tab will ensure the proper command is used. If this feature is undesired, a particular locale may be enforced in config, making all users abide by that locale.
* Usernames (except console), ticket assignments, permissions, and ticket comments are the only parts not localized.
* To target console in a command, use the localized word for console. (English uses "Console" exactly and is available for auto-tab where applicable)
* TicketManager now supports group assignments! To assign a ticket to a group, use the format "::\<Group\>". For example, assigning to group Developer would be _::Developer_ and assigning to group Moderator would be _::Moderator_.
### Format:
[] represents optional parameter  
<> represents required parameter  
... inside either [] or <> means the parameter’s length can vary  
| Command: | Silent Variation | Usage |
| --- |  --- |   --- |
| /ticket assign \<ID\> \<Assignment...> | /ticket s.assign \<ID\> \<Assignment...> | Assign ticket to target. Can be a user, phrase, or group |
| /ticket claim \<ID\> | /ticket s.claim \<ID\> | Assigns ticket to yourself |
| /ticket close \<ID\> | /ticket s.close \<ID\> | Close ticket |
| /ticket closeall \<Lower ID\> \<Upper ID\> | /ticket s.closeall \<Lower ID\> \<Upper ID\> | Closes all tickets between the bounds inclusive |
| /ticket comment \<ID\> \<Message...\> | /ticket s.comment \<ID\> \<Message...\> | Comment on a ticket |
| /ticket convertdatabase \<Target Type\> |  | Converts database from the active type to another type. Database will be created if needed. If target database table already exists, data will be added to data already in table |
| /ticket create <Message...> | | Creates a ticket |
| /ticket help | | Lists help page, and only shows commands user has access to |
| /ticket history [User] [Page] | | View a user’s ticket history |
| /ticket list | | View all currently open tickets |
| /ticket listassigned | | View all currently open tickets assigned to you |
| /ticket listunassigned | | View all currently open tickets not assigned to anything/anyone |
| /ticket reload | | Reload plugin |
| /ticket reopen \<ID\> | /ticket s.reopen \<ID\> | Reopens ticket |
| /ticket search <Constraints...> | | Perform a search for all tickets that match all constraints |
| /ticket setpriority \<ID\> \<Priority\> | /ticket s.setpriority \<TID\> \<Priority\> | Set a ticket’s priority. Priority should be between 1 and 5 inclusive |
| /ticket teleport \<ID\> | | Teleport to ticket creation location |
| /ticket version | | Get plugin version and wiki link |
| /ticket view \<ID\> | | View ticket information with comments |
| /ticket deepview \<ID\> | | View ticket information along with all actions |
| /ticket unassign \<ID\> | /ticket s.unassign \<ID\> | Assign ticket back to nobody |


## Search Command  
The search command is a powerful staff tool to find all tickets that meet certain criteria. A few things to note about this command:
* Individual criteria order does not matter (this will make more sense later).
* In the event the same criteria type is used more than once in a given search, only the last instance of the given criteria type will be taken.
* Locale-specific, so using auto-tab is your best friend.
* Only exact constraint matches will make it to the search; any non-supported constraints are filtered out.
* Console can be targeted where applicable using locale specific word for console (English uses "Console" exact and may be auto-completed).
* Constraint type and value are separated by a colon (:). When multiple values are supported, a comma (,) is used to separate values.  

| Constraint Types | Argument Information | Example |
| --- |  --- |  --- |
| assignedto | String ticket is assigned to | assignedto:HoshiKurama  assignedto:Console  assignedto:::Developer |
| closedby | Username of user who has closed the ticket before | closedby:HoshiKurama |
| creator | Username of creator | creator:HoshiKurama  creator:Console |
| keywords | Ticket must contain all keywords in its comment, not necessarily inside the same comment | keywords:Kotlin  keywords:Kotlin,rewrite |
| lastclosedby | Username of user who was last to close ticket | lastclosedby:HoshiKurama |
| priority | Priority between 1 and 5 | priority:3 |
| status | “OPEN” or “CLOSED” | status:OPEN  status:CLOSED |
| time | Maximum relative age of the ticket. s,m,h,d,w,y are valid time frames to use | time:2d  time:3y34w14d6h14m4s |
| world | Name of the world the ticket was made in | world:world_THE_END | 
 
**Example:**  
_Same search but different constraint order. Order does not matter._  
/ticket search creator:HoshiKurama time:4h priority:3  
/ticket search time:4h creator:HoshiKurama priority:3