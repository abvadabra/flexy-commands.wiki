### Disclaimer

By command usage we usually mean the output of the `/help <command name>` command. 

In pure Forge you have to write it yourself for each command in `getCommandUsage(ICommandSender)` method. But Flexy Cmds framework can automate this by extracting template and flags with parameters from each command.

### How it looks like

Command usage syntax usually looks like this: `/<command name> <template> [<flags>] [<optional parameters>]`

For example, let's assume we have such command:
```
public String getCommandName() { return "warp"; }

/** Command which will create a warp in the world. It will be private if "-p" flag is presented, and public otherwise */
@Command("create {warp}")
public void command(@Arg("warp") String warpArg, @Flag("-p") boolean private){
    //implementation ommited
}
```
So, now, when user executes command `/help warp`, he will see `/warp create <warp> [-p]`

If you have more than one command it will print usage for all of them.

If you do not want command to be printed, you can set `displayable` property inside `@Command` to `false`

