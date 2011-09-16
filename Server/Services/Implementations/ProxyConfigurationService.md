This Configuration Service implementation uses the Java standard
.properties files as the backing storage engine. Each Configuration
Interface uses a separate configuration file and must be defined
through a annotation. See the syntax below:

	@ConfigurationName("example")
	public interface ExampleConfiguration extends Configuration {
		@ConfigurationPropertyGetter(defaultValue = "default!")
		@ConfigurationPropertiesKey("example.key")
		String getValue();

		@ConfigurationPropertySetter
		@ConfigurationPropertiesKey("example.key")
		void setValue(String value);
	}
	
As stated in [[ConfigurationService]] each configuration interface
requires implementation-specific annotations. This implementation 
defines two mandatory annotations:

`@ConfigurationName` Defines sets the name of the `.properties` file.
The service will try to locate that file in the `config` folder.

`@ConfigurationPropertiesKey` Defines the property name, inside
the `.properties` file. If the key does not exists, it will use 
`defaultValue`