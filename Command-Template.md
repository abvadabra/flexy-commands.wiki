## Command Template

### Description

Command template is the most important part of the command because it's usually used to map user input to command method. When you create new command method you must include template into `value` property of `@Command` annotation and then this method will be called only if user arguments matches given template.

### Template variables

A template is a string which can contain variables.
For example, the template `give {player} {item}` contains the variables `player` and `item` and it will match the following arguments `give Notch apple` in which `player` is set to `Notch` and `item` is set to `apple`. To get the values assigned to variables you can use `@Arg` annotation with `value` property set to name of the variable.

You read more about `@Arg` annotation and it's behavior [[here | arguments]]

