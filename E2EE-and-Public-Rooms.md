* Matrix already does use transport encryption.  Those in clients like Riot-Web look at the URL/URI, the protocol is `https://*`, so it is not like legacy IRC on port 6667.  

* Regarding IRC, enabling E2EE in a room will break the integration for bridging with IRC.  Even IRCv3 does not have E2EE.  

* Also it makes things difficult, if not impossible, for other integrations, such as RSS Feed 'Bots. 

* In Rooms that are public, anyone may join, including those who have administrative access on Homeservers, or the American NSA.  

* Calls, video or voice, are not currently supported in Public Rooms with E2EE enabled.  

* Every time you attempt to send a message, after a new person has joined, or after they add a new device, or login again with other devices, you will be asked to verify each and every device key.  Also, room members may send where others may not have keys for decryption.  To see this in action, for testing only, join: [#megolm:matrix.org](https://matrix.to/#/#megolm:matrix.org) - discussion in [#e2ee:matrix.org](https://matrix.to/#/#e2ee:matrix.org) .