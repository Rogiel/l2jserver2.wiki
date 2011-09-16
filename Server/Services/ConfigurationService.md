The configuration service is responsible for loading configuration files,
processing them and return them when used with the [[Configuration]] 
interface.

## The Configuration Interface
The interface declares no methods. Instead of implementing it, you will be
required to create a new interface extending the older one. Look at this
example:

	public interface ExampleConfiguration extends Configuration {
		@ConfigurationPropertyGetter(defaultValue = "default!")
		String getValue();

		@ConfigurationPropertySetter
		void setValue(String value);
	}
	
This, however, is incomplete. You will have to add a few more annotations
that are implementation specific. See each implementation page for more
details about that.

You will not be required to actually implement this interface. Each service
implementation will automatically proxy this interface and use the backing
storage engine in order to retrieve or update the property.

# Official implementations
* [[ProxyConfigurationService]] **Default**
* [[XMLConfigurationService]] uses a single XML file for all configuration