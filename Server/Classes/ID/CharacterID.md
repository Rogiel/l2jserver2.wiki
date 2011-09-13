Instance of [[ActorID]] representing an [[L2Character]] object in the [[Client]], [[Server]] and [[Database]].

[[CharacterID]] objects should never be instantiated manually, instead use [[CharacterIDProvider]] to generate or retrieve IDs.

All [[CharacterID]] objects are [[DAO]]-aware and can be used to retrieve seamlessly the respective object from the [[Database]]. This function is assisted by the [[DatabaseService]].

# Usage
This section will present a quick overview of how to use [[CharacterID]] objects correctly. Please read with attention the *Notes* section.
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
### Notes

* This is for demonstration purposes only-you should never use any [[ID]] as an `int` reference, instead request the [[ID]] object directly.
* You should always check if `id` and `character` are not `null`, if the [[L2Character]] cannot be found, `null` will be returned.
* If might feel tempted to create a new [[CharacterID]] using the Java `new` keyword, but you will find that is way more harder because you have to manually provide the [[DAO]] instance. Using the provider is easier (you don't have to worry about those dependencies), shorter (much less code needed, a single line only) and backwards compatible (even if the constructor signature changes, code using provider will remain the same).