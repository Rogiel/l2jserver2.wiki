This service hooks to the [[WorldEventDispatcher]] from [[WorldService]] and captures world events near the character requesting broadcast messages. It will capture server-side world events and convert them into an network packet and send them though [[NetworkService]].

It can broadcast several types of [[WorldObject]] types, including, but not restricted to:

* [[L2Character]] - user playable character
* [[NPC]] - not playable characters and monsters
* [[Item]] - dropped items

# Official implementations

* [[BroadcastServiceImpl]] **Default**