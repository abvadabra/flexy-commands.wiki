### Command annotation

`@Command` is the core element of the whole framework which usually serves as a designation of method, which should be called when a user executes some command.

##### Default behavior
When new command, which inherits `FlexyCommand` class, is registered, it's class scanned, and all methods, which have `@Command` annotation are collected in memory. When user executes command with the proper name, all collected commands checked whether or not their template matches user's arguments and those who do, are invoked.

##### Possible properties

* _value_ - this property is for the [template](https://github.com/FRedEnergy/flexy-commands/wiki/command-template) of the command
* _permission_ - permission node which will be checked right before command execution. The default `IPermissionProvider` will be used to check permission
* _disabled_ - whether or not this command is disabled, if true it will not be collected. It can be useful if command not yet implemented.
* _displayable_ - whether or not command should be seen in [usage output](https://github.com/FRedEnergy/flexy-commands/wiki/automated-usage)