Each plugin must define the following two functions:

* `XPluginStart()` - will be called when the plugin is started
* `XPluginStop()` - will be called once the plugin is stopped

XEcmaScript will file an error in the log if these functions are missing.