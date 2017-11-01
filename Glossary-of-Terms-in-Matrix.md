
### Bot
A 'bot, short for "robot", is an automated program with a network presence that may seem like a human user which provide functionality that might not yet be built into network specifications.  When well configured they provide helpful or important functions where a human with sufficient Power Level or privileges may not be immediately available.  However they can be seen as annoyances, i.e when a "Trivia 'Bot" interjects questions every few seconds, to produce room activity. 

### Bouncer 
A "bouncer" is actually a term from IRC.  However, it can be useful to describe Matrix as including the functionality of a bouncer where clients do not really need to log room content.  This is done by the user's Homeserver.  And under normal circumstances Homeservers are always connected to rooms where users have joined.  During outages other Homeservers should forward any content missed to the user's Homeserver, once it returns to normal operation.  But, basically, an IRC Bouncer is active on a computer, often a server, and attempts to stay connected to IRC at all times, and the user's client connects to said bouncer, getting scrollback when reconnecting.  
See also: https://en.wikipedia.org/wiki/BNC_(software)#IRC

### Centralized
Centralized is the complete opposite of Decentralized models such as [Federated](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#federated) or [P2P](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#p2p).  A Central Authority has control over much of the User eXperience and can dictate or censor much, subject to their politics or possibly on a whim.  Examples include Facebook™, Twitter™, Reddit™, Youtube™, and many other popular sites.
![Better Overview of Network Topologies, rough draft.](https://user-images.githubusercontent.com/25986477/30628328-3955834c-9dc5-11e7-8351-958a3ec51be3.png)

### Double Bridging
This happens when a user joins both a [Portal Room](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#portal-room) and a [Plumbed Room](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#plumbed-room).  This is annoying for such a user, Matrix room Admin's and other room members.  Messages and notifications can be doubled for one intended content stream.  It is recommended that a native Matrix user only join [Plumbed Rooms](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#plumbed-room) if both might be available, searching the Matrix directory first.

### E2EE 
End to End Encryption.  
See also: [Why is E2EE not recommended in Public Rooms](https://github.com/MilkManzJourDaddy/matrix-org/wiki/FAQ#why-is-e2ee-not-recommended-in-public-rooms).

### Federated
Decentralized connection of servers that are not under the control of a Central Authority, aside from Internet Service Providers or government agencies.  Clients connect to these servers.  A common example of this happens with mailto: protocol for Electronic Mail.  Matrix is Federated, and so is Mastodon.  Compare with [Centralized](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#centralized)
![Better Overview of Network Topologies, rough draft.](https://user-images.githubusercontent.com/25986477/30628328-3955834c-9dc5-11e7-8351-958a3ec51be3.png)

### Homeserver
A homeserver is a Matrix server to which Matrix Clients connect.  They stay connected to other Homeservers by Federation, are responsible for keeping room contents synchronized across federated Homeservers, and user preferences in sync' over multiple Matrix Clients.  At the time of this writing, the only Homeserver with a stable release is Synapse.  
See also: https://matrix.org/docs/projects/try-matrix-now.html#servers

### MXID 
A Matrix ID.  
See also: [What is a MXID?](https://matrix.org/docs/guides/faq.html#what-is-a-mxid)

### Room Alias 
An Alias for a Matrix Room, used instead of a Room ID, can be compared to an internet Domain Name being used instead of an IP address.  They are more human readable, recognizable and might be shared from a person's memory.  They always begin with the sigil `#`.

### Room ID
Room IDs contain a string of characters generated during the room's creation and are generally not assignable by users.  They contain the Homeserver of the MXID of the user who created the room.

### Sigil Identifier Characters
Characters used in Matrix for Identifiers and Aliases i.e.: `#`, `@`, `!`, `+`, and `$`.  
See: [Common Identifier Format](https://matrix.org/docs/spec/appendices.html#common-identifier-format)

### P2P
Decentralized, Peer-to-Peer serverless connections of clients without any control from a Central Authority other than an Internet Service Provider or government agency.  An example of this is GNU Ring. Compare with [Centralized](https://github.com/MilkManzJourDaddy/matrix-org/wiki/Glossary-of-Terms-in-Matrix#centralized)
![Better Overview of Network Topologies, rough draft.](https://user-images.githubusercontent.com/25986477/30628328-3955834c-9dc5-11e7-8351-958a3ec51be3.png)

### Plumbed Room
A room in Matrix that has manually been bridged or linked to another network  This is typically done by a Matrix room Admin' or other with sufficient Power Level.  
See also: https://github.com/matrix-org/matrix-appservice-irc/wiki/Permissioning-in-Portal-vs-Plumbed-rooms#plumbed-rooms

### Portal Room
A room in Matrix that has been automatically created to a bridged network  This is typically done by an "appservice" 'bot from scanning the other network, or when users issue commands to join the other network.  Often this is seen with IRC.  
See also: https://github.com/matrix-org/matrix-appservice-irc/wiki/Permissioning-in-Portal-vs-Plumbed-rooms#portal-rooms

### Power Level
A numerical variable assigned to users in rooms, and settings in rooms, whereas a user requires a sufficient Power Level to manipulate those settings.  Often abbreviated "PL", and given with actual numbers, i.e. "PL-100".  PL-100 is the maximum Power Level in a room, and users at that level are permitted to modify all settings.  Note: Generally a PL-100 may only demote themselves, so caution in giving out that PL is advised. 
