Announcements over DST/TLS provide:

 1) Authentication, in that the client cannot fake a device ID.

 2) Privacy, in that queries and other client-server traffic is encrypted.

 3) NAT traversal, in that the source port for the announcement connection can be used to reach the DST mux used by that client. (Usually. But the same mechanism is used by Xbox Live and similar services to achive client-to-client communication so it's fairly standard.)

General Idea
------------

- Client establishes a DST connection to any announce server.

- Client starts TLS over DST, exchanging certificates with server.

- The server is authenticated per normal TLS rules (i.e follows CA root, etc.).

> XXX: This may be a weak point. Logs show plenty of connections to data.syncthing.net fail due to clients refusing the server certificate. Sometimes the root certificate store is not available. Authenticate by well known device ID? Doesn't work well with round robin DNS and adding servers on the fly...

- Server records the client source address/port (taken from the actual connection) and device ID (calculated from the presented certificate). Any old records for the same client and address family are purged.

- The connection is kept open with the help of periodic keepalive messages.

- As long as the connection is established, the client is confirmed online. Server keeps the record for the client as long as the connection is established, plus a short grace period in case of temporary disconnections.

- Client uses open connection for QUERY messages. These are protected by TLS, so private to the client and server.

Server Redundancy
-----------------

Multiple announce servers may exist, and clients may connect to any of them. Servers can be configured to connect to each other, specified by address/port. Connections between servers are authenticated by either public TLS certificates or device ID.

Server to server connections use ANNOUNCE and WITHDRAW messages to mirror announcements and disconnects from their local clients. When a server to server connection is established, ANNOUNCE message are sent for all current client records.

Servers mirror ANNOUNCE and WITHDRAW messages to other servers - the connection topology must be loop free. Servers may be configured with multiple peer servers, though will connect to only one at any given time.

Possible Issues
---------------

The server may become overloaded due to too many DST connections, or too much DST traffic.

We may implement support for the CEASE message, which the server may send when in overload followed by terminating the connection. The record is kept server side and the client should reconnect in a specified time frame, say in 60 minutes or when a discovery query needs to be performed. This becomes roughly equivalent to the current setup, with slightly more packets exchanged at each query/announce.

That said, DST sessions are only userspace memory (a few KB each) and CPU time for processing keepalives, so the resource usage should not be too heavy. It's also ameliorated by distributing over more servers.

The server should rate limit traffic received per DST connection.

IPv4 vs IPv6
------------

A client may (should, if possible) connect over both IPv4 and IPv6. The mechanism and protocol is identical for each. Queries over IPv4 are only responded to with IPv4 results, and correspondingly for IPv6.

Server to server connections mirror all records, regardless of address family.
