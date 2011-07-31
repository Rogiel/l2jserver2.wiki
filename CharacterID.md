Instance of [[ActorID]] representing an [[L2Character]] object in the [[Client]], [[Server]] and [[Database]].

[[CharacterID]] objects should never be instantiated manually, instead use [[CharacterIDProvider]] to generate or retrieve IDs.

All [[CharacterID]] objects are [[DAO]]-aware and can be used to retrieve seamlessly the respective object from the [[Database]]. This function is assisted by the [[DatabaseService]].