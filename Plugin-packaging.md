All XEcmaScript plugins reside in the "scripts" folder inside the main XEcmaScript plugin folder. Each plugin is contained in its own folder, preferably named after the plugin. 

In this folder, there must be a JSON file named plugin.json, with the following content:

     {
         "name": "test",
         "files": [your plugins source files in the order to be loaded in],
         "type": "global"
     }

* `name` is the name of your plugin
* `files` is an array of your plugins source files. _Note: The files will be loaded in the order you list them here_
* `type` is your plugins type. _Note: This has no effect at the moment_