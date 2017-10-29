
### Bot
A 'bot, short for "robot", is an automated program with a network presence that may seem like a human user which provide functionality that might not yet be built into network specifications.  When well configured they provide helpful or important functions where a human with sufficient Power Level or privileges may not be immediately available.  However they can be seen as annoyances, i.e when a "Trivia 'Bot" interjects questions every few seconds, to produce room activity. 

### Double Bridging
This happens when a user joins both a [Portal Room](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#portal-room) and a [Plumbed Room](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#plumbed-room).  This is annoying for such a user, Matrix room Admin's and other room members.  Messages and notifications can be doubled for one intended content stream.  It is recommended that a native Matrix user only join [Plumbed Rooms](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#plumbed-room) if both might be available, searching the Matrix directory first.

### E2EE 
End to End Encryption.
See also: [Why is E2EE not recommended in Public Rooms](https://github.com/MilkManzJourDaddy/matrix-org/wiki/FAQ#why-is-e2ee-not-recommended-in-public-rooms).

### MXID 
A Matrix ID  

See also: [What is a MXID?](https://matrix.org/docs/guides/faq.html#what-is-a-mxid)

### Room Alias 
An Alias for a Matrix Room, used instead of a Room ID, can be compared to an internet Domain Name being used instead of an IP address.  They are more human readable, recognizable and might be shared from a person's memory.  They always begin with the sigil `#`.

### Room ID
Room IDs contain a string of characters generated during the room's creation and are generally not assignable by users.  They contain the Homeserver of the MXID of the user who created the room.

### Sigil Identifier Characters
Characters used in Matrix for Identifiers and Aliases i.e.: `#`, `@`, `!`, `+`, and `$`. 
See: [Common Identifier Format](https://matrix.org/docs/spec/appendices.html#common-identifier-format)

### Plumbed Room
A room in Matrix that has manually been bridged or linked to another network  This is typically done by a Matrix room Admin' or other with sufficient Power Level.

### Portal Room
A room in Matrix that has been automatically created to a bridged network  This is typically done by an "appservice" 'bot from scanning the other network, or when users issue commands to join the other network.  Often this is seen with IRC.

### Power Level
A numerical variable assigned to users in rooms, and settings in rooms, whereas a user requires a sufficient Power Level to manipulate those settings.  Often abbreviated "PL", and given with actual numbers, i.e. "PL-100".  PL-100 is the maximum Power Level in a room, and users at that level are permitted to modify all settings.  Note: Generally a PL-100 may only demote themselves, so caution in giving out that PL is advised. 
