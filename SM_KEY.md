**Opcode**: 0x2e

**Format**: (c) cbddcd

# Fields
* **ProtocolOK**: Correct version of protocol (0 incorrect, 1 correct)
* **Key**: The cryptography key to be used
* _Unknown_
* **[[ServerID]]**: The [[GameServer]] ID (ID registered in [[LoginServer]])
* _Unknown_
* **ObfuscationKey**: Used to obfuscate headers. Unknown algorithm.

# Sample

> `2E` `01` `41 E7 43 52 94 15 0F 52` `01` `00 00 00 01` `00`

> `00 00` `01` `00 00 00 00`