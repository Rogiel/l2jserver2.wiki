One of the most important services in the whole server. It is responsible for keeping track of *all* [[WorldObject]]s in the game virtual world: positioning, status, life and attributes.

As an example, once a new [[NPC]] is spawned, it is registered within this service and it can be broadcasted (using [[BroadcastService]]) to all nearby clients (see [[Lineage2Client]]).

## Other tasks

World event dispatching is handled by [[WorldEventDispatcher]].

[[ObjectID]] object management is done through [[WorldIDService]] that can be used to cache those IDs.

# Official implementations
* [[WorldServiceImpl]] **Default**