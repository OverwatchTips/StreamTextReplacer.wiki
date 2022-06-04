# Writing Plugins
## Dependencies
To write your own plugins, you will need the following:
* Maven
* JDK 16
* Git

Since the project is not hosted in any repository yet, you will need to compile and install the project to your own local repository. That is why those dependencies are required.

## Guide
Creating your own plugins is very simple. You need to create a class that extends "ReplacerPlugin", and override all the needed methods.
You can also override ReplacerPlugin#getCommandsToRegister, if you want to register your own commands.
Do **not** use setDataFolder, as that is an internal method and will throw an exception.
Keep the constructor with the Logger object as well. Using any other constructor will throw an exception.

Methods explained:
* getName - Returns the name of the plugin. Used for the console output of the plugins command, and data folders.
* getAuthor - Returns the name of the plugin's author.
* getVersion - Returns the version of the plugin.
* getIdentifier - Returns the identifier for this plugin. Make sure it's unique! The identifier is for placeholders.
* getCommandsToRegister - Returns a map with the command names, and the command objects themselves, which will be registered.
* onEnable - Called when the plugin is enabled.
* onDisable - Called when the plugin is disabled.
* getRefreshTime - Returns how often (in seconds) the placeholder should be fetched from the plugin.
* onRequest(String) - Returns a formatted placeholder. The args string is for anything after the identifier. The bold part would be the args: %overtrack_**rating**%.

After you've compiled your plugin, simply drop it into the plugins folder and it should load.