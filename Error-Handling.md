#### ExceptionHandler

`@ExceptionHandler` allows to define method that should be called when some Throwable is thrown during command invocation.
In parameters of such methods you can use all the types like it is a `@Command` method, that includes arguments, flags and optional parameters. You can also use type `ResolveResult` which will contain all the information about user input.

Example usage:
```
@Command
public void command(ICommandSender sender){
    if(!sender.getName().equals("Notch")
         throw new NotNotchException(); //if sender doesn't match the requirements command will throw an exception
}

@ExceptionHandler(NotNotchException.class) //this method will be called right after NotNotchException is thrown
public void handleSenderNotNotch(ICommandSender sender){
     sender.addChatMessage(new TextComponentString("Only Notch is allowed to use that command"));
}
```