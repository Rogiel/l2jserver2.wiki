This service is responsible for spawning, unspawning and teleporting [[Actor]] and [[Item]] objects. If you [[spawn]] an [[Item]] object it will be the same as dropping it on the ground.

This service allows to be used synchronously or asynchronously if you wish to schedule an [[spawn]]/[[unspawn]] to happen at another time. However, teleporting must be done synchronously.

Although the service supports teleporting [[Item]] objects, it has the same effect of an [[Unspawn]] and [[Spawn]].