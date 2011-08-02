Instance of [[ActorID]] representing an [[L2Character]] object in the [[Client]], [[Server]] and [[Database]].

[[CharacterID]] objects should never be instantiated manually, instead use [[CharacterIDProvider]] to generate or retrieve IDs.

All [[CharacterID]] objects are [[DAO]]-aware and can be used to retrieve seamlessly the respective object from the [[Database]]. This function is assisted by the [[DatabaseService]].

# Usage
## Inside a service
	public class CharacterIDUsageDemoService extends [[AbstractService]] {
		private final [[CharacterIDProvider]] provider;
	
		@Inject
		private CharacterIDUsageDemoService(final [[CharacterIDProvider]] provider) {
			this.provider = provider;
		}
	
		public void setHP(int id, int value) {
			final [[CharacterID]] id = provider.resolveID(rawId);
			final [[L2Character]] character = id.getObject();
			character.setHP(value);
		}
	}
**Note 1**: This is for demonstration purposes only-you should never use any [[ID]] as an `int` reference, instead request the [[ID]] object directly.

**Note 2**: You should always check if `id` and `character` are not `null`, if the [[L2Character]] cannot be found, `null` will be returned.