Store key/value data in the Jira database:

```groovy
import com.atlassian.jira.component.ComponentAccessor
import com.atlassian.sal.api.pluginsettings.PluginSettingsFactory
import com.atlassian.sal.api.pluginsettings.PluginSettings

PluginSettingsFactory pluginSettingsFactory = (PluginSettingsFactory) ComponentAccessor.getOSGiComponentInstanceOfType( PluginSettingsFactory.class )
PluginSettings settings = pluginSettingsFactory.createGlobalSettings()

pluginSettingsFactory.createSettingsForKey( "DurableKey" )
settings.put("DurableKey", "theValue")
def value = settings.get("DurableKey")

log.warn(value)
```