This service is responsible for spawning, unspawning and teleporting [[Actor]] and [[Item]] objects. If you [[spawn]] an [[Item]] object it will be the same as dropping it on the ground.

This service allows to be used synchronously or asynchronously if you wish to schedule an [[spawn]]/[[unspawn]] to happen at another time. However, teleporting must be done synchronously.

Although the service supports teleporting [[Item]] objects, it has the same effect of an [[unspawn]] and [[spawn]].

## Usage of SpawnService with NPC/Monsters
Although is possible to use this service to [[unspawn]] [[NPC]] objects, it is not recommended. If you do, the [[NPC]] will not be respawned. The only possible way to respawn it is through an forced spawn (manual) or server restart. See [[NPCService]] if you wish to correctly unspawn an [[NPC]].