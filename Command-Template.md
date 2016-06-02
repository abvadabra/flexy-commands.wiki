## Command Template

### Description

Command template is the most important part of the command because it's usually used to map user input to command method. When you create new command method you must include template into `value` property of `@Command` annotation and then this method will be called only if user arguments match given template.

### Template variables

A template is a string which can contain variables. In template variables are defined _in curly braces_.
For example, the template `give {player} {item}` contains the variables `player` and `item` and it will match the following arguments `give Notch apple` in which `player` is set to `Notch` and `item` is set to `apple`. To get the values assigned to variables you can use `@Arg` annotation with `value` property set to name of the variable.

You read more about `@Arg` annotation and it's behavior [[here | Types-of-User-Input#basic-arguments-or-variables]]

#### Variable-length arguments (varargs)

Varargs are template variables which match one or more arguments and should be always at the end of the template. They are useful for any command that needs to deal with an indeterminate number of objects. 

In template varargs are defined in curly braces with the star at the beginning, like this `{*something}`. 
A good example of varargs usage is some kind of command which can print message in chat, so, the template for it can be `print {*message}`. Another real life example - when you need to provider nbt of the item through command, let's take a look at the previous example. If we want to give item with NBT we can use template `give {player} {item} {*nbt}`.
Remember that **vararg should always be the last argument in template**