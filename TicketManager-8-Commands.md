NOTE: THIS PAGE IS OUT OF DATE AS OF 10.0.0. Much is the content below is the same with exception to /ticket assign and /ticket search. Expect new documentation soon!

***

TicketManager has many commands. Sometimes text is clickable, but usually users must interact with the plugin via commands. The remainder of this page provides details on each TM command.


# `assign`
Assigns a ticket to a specified user, phrase, or group.

| Format |
| --- |
| `/ticket assign [Ticket ID] [Assignment...]` (Regular) |
| `/ticket s.assign [ID] [Assignment...]` (Silent) |

User or Group assignments appear as tab-completion options and affect assignment count.

Group Assignments use the format "*::Group_Name*". For example, 
- *Developer* → *::Developer*
- *Mod* → *::Mod*
# `claim`
Asssigns a ticket to yourself.

| Format |
| --- |
| `/ticket claim [Ticket ID]` (Regular) |
| `/ticket s.claim [Ticket ID]` (Silent) |

# `close`
Closes a ticket with or without a comment.

| Format |
| --- |
| `/ticket close [Ticket ID]` (Regular + Without Comment) |
| `/ticket close [Ticket ID] [Comment...]` (Regular + With Comment) |
| `/ticket s.close [Ticket ID]` (Silent + Without Comment) |
| `/ticket s.close [Ticket ID] [Comment...]` (Silent + With Comment) |

# `closeall`
Closes all tickets between the bounds inclusively.

| Format |
| --- |
| `/ticket closeall [Lower ID] [Upper ID]` (Regular) |
| `/ticket s.closeall [Lower ID] [Upper ID]` (Silent) |

# `comment`
Comments on a ticket.

| Format |
| --- |
| `/ticket comment [Ticket ID] [Comment...]` (Regular) |
| `/ticket s.comment [Ticket ID] [Comment...]` (Silent) |

# `convertdatabase`
Writes all data from the active database to the specified database. Plugin does not clear target database, so duplicate data will occur if command runs more than once without clearing previous data on target.

[This page](https://github.com/HoshiKurama/TicketManager/wiki/TicketManager-8-Database-Types) covers database types

Format: `/ticket convertdatabase <Target Type>`

# `create`
Creates a ticket.

Format: `/ticket create [Message...]`

# `deepview`
View ticket information with full action history

Format: `/ticket deepview [Ticket ID]`

# `help`
View the help page with command information in-game.

Format: `/ticket help`

# `history`
View a user's ticket creation history.

| Format |
| --- |
| `/ticket history` (Own history) |
| `/ticket history [User]` (History of specified user) |
| `/ticket history [User] [Page]` (History of specific user at the specified page) |

# `list`
Lists all open tickets.

| Format |
| --- |
| `/ticket list` (Page 1) |
| `/ticket list [Page]` (Specified Page) |

# `listassigned`
Lists all open tickets assigned to you. This includes tickets assigned to any permission group you belong to.

| Format |
| --- |
| `/ticket listassigned` (Page 1) |
| `/ticket listassigned [Page]` (Specified Page) |

# `listunassigned`
List all unassigned open tickets.

| Format |
| --- |
| `/ticket listunassigned` (Page 1) |
| `/ticket listunassigned [Page]` (Specified Page) |

# `reload`
Reloads plugin. Allows new config and locale file changes to take effect without restarting the server.

Format: `/ticket reload`

# `reopen`
Reopens a ticket.

| Format |
| --- |
| `/ticket reopen [Ticket ID]` (Regular) |
| `/ticket s.reopen [Ticket ID]` (Silent) |

# `search`
Searches for all tickets in the database that meet the specified constraints.

Format: `/ticket search [Constraints...]`

A few helpful notes about this command:
- Constraint order can does not matter. Example:
	- `creator:HoshiKurama time:4h priority:3`
	- `time:4h priority:3 creator:HoshiKurama`
	- Both yield identical results
- Repeated criteria override the searched value. Example:
	- `creator:HoshiKurama priority:1 priority:3`
	- `creator:HoshiKurama priority:3`
	- Both yield identical results.
- Constraints take 2 forms:
	- "*Constraint:Value*" for single-value constraints (SVC)
	- "*Constraint:Value,Value,...*" for multi-value constraints (MVC)
- Unsupported constraints are filtered out
- Console may be targeted where applicable.

| Keyword | Type | Description | Examples |
| --- | --- | --- | --- |
| `assignedto` | SVC | Ticket assignment | `assignedto:HoshiKurama`, `assignedto:::Developer`, |
| `closedby` | SVC | User who has closed the ticket before | `closedby:HoshiKurama` |
| `creator` | SVC | Creator's name | `creator:HoshiKurama` |
| `keywords` | SVC or MVC | Keywords within the initial ticket and subsequent comments. Keywords may or may not be in the same comment | `keywords:Kotlin`, `keywords:Kotlin,Java` |
| `lastclosedby` | SVC | Last user to close ticket | `lastclosedby:HoshiKurama` |
| `priority` | SVC | Priority between 1 and 5 | `priority:3` |
| `status` | SVC | Ticket Status | `status:OPEN`,`status:CLOSED` |
| `time` | SVC | Ticket's maximum age. s, m, h, d, w, y are valid timeframes | `time:2d`, `time:3y34w14d6h14m4s` |
| `world` | SVC | name of world ticket was created in | `world:world_THE_END` |

# `setpriority`
Sets a ticket's priority.

| Format |
| --- |
| `/ticket setpriority [Ticket ID] [Priority]` (Regular) |
| `/ticket s.setpriority [Ticket ID] [Priority]` (Silent) |

Priority values should be between 1 and 5 inclusive, with
- 1: lowest priority
- 5: highest priority

# `teleport`
Teleport to a ticket's creation location

Format: `/ticket teleport [Ticket ID]`

# `version`
View plugin version and the wiki link. This is always viewable by all users.

Format: `/ticket version`

# `view`
View ticket information with comments.

Format: `/ticket view [Ticket ID]`

# `unassign`
Assign a ticket back to no one.
| Format |
| --- |
| `/ticket unassign [Ticket ID]` (Regular) |
| `/ticket S.unassign [Ticket ID]` (Silent) |