# TicketManager
TicketManager is a powerful Spigot/Paper plugin with an extensive set of permissions available, plus a few pre-made nodes that give access to a number of other nodes. This wiki page serves to give advice on all commands and permissions

# Installation Instructions:
* Drag and drop TicketManager plugin into plugins folder
* Start server and wait for TicketManager folder to generate inside the plugins folder
* Open config file inside TicketManager folder and fill out database information
* Execute the command /ticket reload
* Now you just need to set up permissions! You can either pick the exact permission nodes you need, or you can make use of some pre-defined group nodes!  

Admin: ticketmanager.*  
Moderator: ticketmanager.manage and ticketmanager.basic  
Players: ticketmanager.basic  

# Permissions
TicketManager has an extensive list of permission nodes, and most behaviour can be altered by these nodes.  
Please note that some nodes have two versions: _node.self_ and _node.others_. Commands associated with this style of permission occur when the command has a built in “duality.”  
*_Node.self_ will only allow the command to be performed if the user owns the ticket in question.
*_Node.others_ will allow a command to be performed regardless of the owner.  
If a permission node lacks this sort of distinction, it does not take into account ticket ownership

### All permission Nodes:

| Permission | Usage |
| --- | --- |
| ticketmanager.silentcommands | Gives access to perform silent version of a command. MUST also have permission to perform the command normally |
| ticketmanager.search | Access to perform _/ticket search_ |
| ticketmanager.reload | Access to _/ticket reload_ |
| ticketmanager.teleport | Access to _/ticket teleport_ |
| ticketmanager.closeall | Access to _/ticket closeall_ |
| ticketmanager.create | Access to _/ticket create_ |
| ticketmanager.assign | Access to _/ticket assign_, _/ticket claim_, and _/ticket unassign_ |
| ticketmanager.list | Access to _/ticket list_ |
| ticketmanager.convertdatabase | Access to _/ticket convertdatabase_ |
| ticketmanager.setpriority | Access to _/ticket setpriority_ |
| ticketmanager.view.self | Ability to perform _/ticket view_ on own ticket |
| ticketmanager.view.others | Ability to perform _/ticket view_ on any ticket |
| ticketmanager.close.self | Ability to perform _/ticket close_ on own ticket |
| ticketmanager.close.others | Ability to perform _/ticket close_ on any ticket |
| ticketmanager.comment.self | Ability to perform _/ticket comment_ on own ticket |
| ticketmanager.comment.others | Ability to perform _/ticket comment_ on any ticket |
| ticketmanager.history.self | Ability to perform _/ticket history_ on self |
| ticketmanager.history.others | Ability to perform _/ticket history_ on anyone |
| ticketmanager.help.basic | Ability to perform _/ticket help_ or _/ticket_ and get basic help |
| ticketmanager.help.all | Ability to perform _/ticket help_ or _/ticket_ and get all other commands |
| ticketmanager.notify.warning | See error chat messages. Triggers on unforeseen issues, database problems, or when the database is being converted |
| ticketmanager.notify.scheduledopentickets | See number of open tickets and amount assigned to player at regular intervals |
| ticketmanager.notify.scheduledUpdatedTickets | See IDs of own tickets that have been updated |
| ticketmanager.notify.playerJoinOpenTickets | See number of open tickets and amount assigned to player upon joining |
| ticketmanager.notify.playerJoinUpdatedTickets | See IDs of own tickets that have been updated |
| ticketmanager.notify.onUpdate.self | See when own ticket has been updated |
| ticketmanager.notify.onUpdate.others | See when any ticket has been updated |
| ticketmanager.notify.onClose.self | See when own ticket has been closed |
| ticketmanager.notify.onClose.others | See when any ticket has been closed |
| ticketmanager.notify.onCreate | See when new tickets are created |
| ticketmanager.notify.update | See when a new update is available | 
| ticketmanager.notify.* | wildcard node for ALL notifications |
| ticketmanager.notify.staff | Similar to notify.* but further explained below |
| ticketmanager.manage | Refer to other table |
| ticketmanager.basic | Refer to other table |
| ticketmanager.* | wildcard for ALL TicketManager permission nodes. |  

### ticketmanager.notify.staff Child Permissions:
This permission node contains all the same child permissions as ticketmanager.notify.* with exception to TWO nodes: the warning node and the update node.  
### ticketmanager.manage Child Permissions:
This permission node contains general permissions for moderators. This does NOT contain ticketmanager.basic, so please give your mods that permission too or make them inherit from a permission group that contains it
| Child Permissions: |
| --- |
| ticketmanager.view.others |
| ticketmanager.close.others |
| ticketmanager.comment.others |
| ticketmanager.history.others |
| ticketmanager.notify.staff |
| ticketmanager.help.all |
| ticketmanager.assign |
| ticketmanager.setpriority |
| ticketmanager.list |
| ticketmanager.reopen |
| ticketmanager.search |  
  
### ticketmanager.basic Child Permissions:
This permission node contains basic permission for players. 
| Child Permissions: |
| --- |
| ticketmanager.create |
| ticketmanager.view.self |
| ticketmanager.comment.self |
| ticketmanager.close.self |
| ticketmanager.history.self |
| ticketmanager.help.basic |
| ticketmanager.notify.onClose.self |
| ticketmanager.notify.onUpdate.self |
| ticketmanager.notify.scheduledUpdatedTickets |
| ticketmanager.notify.playerJoinUpdatedTickets |
  
# Commands
Commands are the only way to interact with TicketManager (with exception to clickable text). Note that for the search and history commands, console can be targeted with “console” (case insensitive).  
[] represents optional parameter  
<> represents required parameter  
... inside either [] or <> means the parameter’s length can vary
| Command: | Silent Variation | Usage |
| --- |  --- |   --- |
| /ticket claim \<Ticket ID\> | /ticket s.claim \<Ticket ID\> | Assigns ticket to yourself |
| /ticket reopen \<Ticket ID\> | /ticket s.reopen \<Ticket ID\> | Reopens ticket
| /ticket teleport \<Ticket ID\> || Teleport user to ticket creation location |
| /ticket view \<Ticket ID\> || View full ticket |
| /ticket unassign \<Ticket ID\> | /ticket s.unassign \<Ticket ID\> | Assign ticket back to nobody |
| /ticket assign \<Ticket ID\> \<Assignment> | /ticket s.assign \<Ticket ID\> \<Assignment> | Assign ticket to anything or anyone |
| /ticket close \<Ticket ID\> | /ticket s.close \<Ticket ID\> | Close ticket |
| /ticket closeall \<Lowest Ticket ID\> \<Highest Ticket ID\> | /ticket s.closeall \<Lowest Ticket ID\> \<Highest Ticket ID\> | Closes all tickets between the lower ID and higher ID (includes both bounds) |
| /ticket comment \<Ticket ID\> \<Message...\> | /ticket s.comment \<Ticket ID\> \<Message...\> | Leave a comment on a ticket |
| /ticket create <Message...> || Creates a ticket |
| /ticket history [User] || View a user’s ticket history. If user lacks ability to see other ticket histories but has ability to view their own ticket history, own ticket history will be returned |
| /ticket list || View all currently open tickets |
| /ticket setpriority \<Ticket ID\> \<Priority\> | /ticket s.setpriority \<Ticket ID\> \<Priority\> | Set a ticket’s priority. Level should be between 1 and 5 |
| /ticket convertdatabase \<From\> \<To\> |  | Converts database from one database to another type.  WARNING: if database already exists in target form, contents will be lost |
| /ticket search <Constraints...> || Perform a search for all tickets that match all constraints |
  
### Search command:
The search command is very powerful command that finds all tickets that meet all listed criteria. Criteria order does not matter inside the command and are separated by spaces
| Constraint Types: | Argument Information | Example |
| --- |  --- |  --- |
| assignedto: | Name that ticket was assigned to. “null” targets tickets without an assignment | assignedto:HoshiKurama  assignedto:null |
| creator: | Username of creator | creator:HoshiKurama  creator:console |
| keywords: | Keywords in comments separated by commas | keywords:glitching  keywords:glitching,flight |
| priority: | Priority between 1 and 5 | priority:3 |
| status: | “OPEN” or “CLOSED” | status:OPEN  status:CLOSED |
| time: | Maximum relative age of the ticket. s,m,h,d,w,y are valid time frames to use | time:2d  time:3y34w14d6h14m4s |
|world: | Name of the world the ticket was made in | world:world_THE_END | 
 
**Example:** /ticket search assignedto:Dykam creator:HoshiKurama time:4h priority:3 world:world status:OPEN keywords:Kotlin,learn  
_Searches for all open tickets made by HoshiKurama, assigned to Dykam, made within the past 4 hours, priority level 3, made in world, and contains both keywords “kotlin” and “learn” in the comments_