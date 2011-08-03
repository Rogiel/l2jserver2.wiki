The network service is responsible for communicating the server with the game client. The service can have several different implementations, however only a single one can be active at any given time.

This service is implementation of the Lineage II protocol and will do the following:

* Listen in the network port (default is **7777** for game server);
* Process incoming connections and filter them for blocked IPs (not yet implemented);
* Handshake with the client and enable [[Cryptography]];
* Read incoming packets, decrypt and parse them into a [[ClientPacket]];
* Write outgoing packets [[ServerPacket]] and encrypt them;
* (**_optional_**) Validate [[GameGuard]] responses (see [[GameGuardService]]);

Each connection is represented by [[Lineage2Client]] and will be attached with [[CharacterID]] of the active character (if any), [[Lineage2Session]] with authorization keys from [[LoginServer]] and the raw connection socket (see implementations for more details).

It is also important to note that each [[ClientPacket]] have its own instruction set hard coded in it and they can be injected with any service using [[Guice]] framework.

The service can also be used to resolve [[CharacterID]] or [[L2Character]] to a [[Lineage2Client]] object in order to establish connection between the client connection and a game character.

Packet opcode resolver is implementation specific.

# Official implementations
* [[NettyNetworkService]] **Default**