# Data Updating General Information

TicketManager has the ability to migrate older databases to newer databases! This means users will be able to carry over any previous data from past versions and continue where they left off. The process is entirely automatic, but there are a few things to consider before updating:
* While TicketManager tries its best to preserve data during the migration, it cannot guarantee all data will be properly converted. The extent data can be effectively transferred depends on the TicketManager database version and the TicketManager plugin version. By running a newer version of TicketManager with a newer database version, you agree to the following: _TicketManager will try its best to convert your data to the newest database version, but like any other type of data conversion, data validity may or may not be maintained. You agree that you, the consumer, is liable for any sort of potential data errors._

### Note of Clarification: Database Version and Semantics
* Throughout this page, the phrase "database version" is frequently used. This phrase does not refer to the actual database type version (eg: MySQL 8.0.25 or SQLite 3.35.5). This phrase instead refers to data layout being used by TicketManager to store ticket information. The version name comes from the version of TicketManager where a particular database version first appeared (with a single exception). For example, Since TicketManager V4 stores information in a way that is incompatible with previous versions of TicketManager, it is considered as using a new database version. Since it's first seen in plugin version 4, the database is thus expressed as having database version 4.
* Database versions will not always match the plugin version. If TicketManager V5 uses the same data storage layout as version 4, TicketManager V5 would still be considered as using database version 4
* The naming scheme has a single exception. In the event a new database storage format is added, and takes on the same type of storage layout,  it will use the same version as the current in-operation version. For example, if TicketManager V5 introduces H2 support and uses the same general layout as database version 4, it will receive the name version 4 as well. This ensures that all database types of a given version are compatible with any TicketManager plugin using that version.
* TicketManager plugin versioning generally follows a major.minor.patch system. TicketManager will ALWAYS use the same database version within the same major version. If a database layout change is made, the plugin version will immediately increase by a major version. This ensures a database for plugin version 4.0.0 uses the same database as plugin version 4.9.9

### TicketManager Plugin Version to Database Version

| Plugin Major Version | Database Version |
| --- | --- |
| TicketManager 7 | V4 |
| TicketManager 6 | V4 |
| TicketManager 5 | V4 |
| TicketManager 4 | V4 |
| TicketManager 3 | v2 |
| TicketManager 2 | v2 |
| TicketManager 1 | v1 |

_NOTE: TicketManager 1 was never released to the general public. Has no impact on updating_

# Specific Database Update Information

## V2 -> V4
* V2 uses UUIDs to store creator IDs but comments with a string name. V4 uses UUIDs to store both creator IDs and action IDs. V4-running plugins will attempt to convert the comment creator's name to a UUID. If the player's UUID cannot be found, the user will instead be treated as Console. This might result in the comment history changing a comment by a certain user to a comment by Console.
* V4 now stores ticket changes as actions. Users can look at a ticket's history and see who made what changes to the ticket. V2 had no such support, so converted tickets will only have a history of comments (the first comment is marked as an opening comment for search purposes).
* V4 also stores timestamps for individual actions. V2 only stored the timestamp of the creation time. As a result, V4 will compromise and record each converted comment with the corresponding ticket's creation time.