### Getting started:
 1. Downloading from Maven
 2. Custom permission providers
 3. Creating command class
 4. Declaring simple commands
 5. Registering commands

#### Downloading from Maven

We are hosting our releases on free Maven repository called Bintray, so, in order to get Flexy Commands artifact you should at first add Bintray repo to your `build.gradle`.
To do it simply put this line inside your `repositories` section after plugins declaration
```
maven { url 'http://dl.bintray.com/fredenergy/maven/' }
```
After that in the `dependencies` section you should add 
```
compile 'ru.redenergy:flexy-commands:XXX:dev'
```
`dev` classifier means that version of artifact is unobfuscated

Replace XXX with the current version.

**Current version** - 1.2.0-1

That's how the result must look like:

```
//buildscript tag ...
apply plugin: 'net.minecraftforge.gradle.forge'

repositories {
    maven { url = "https://dl.bintray.com/fredenergy/maven/"}
}
//other stuff...

dependencies {
    compile "ru.redenergy:flexy-commands:1.2.0-1:dev"
}

```

After that  execute `gradlew dependencies` command and you will see flexy-commands artifact in the dependency tree

#### Custom permission providers
Flexy Commands supports permission management from different sources. By default, it will use vanilla permission provider which check whether or not player is operator. But if you're planning to use your commands on Sponge or Bukkit environment (on KCauldron or Thermos) Flexy framework will adapt to your needs by checking mods list. 

Note that in order to use Sponge permissions you should have Sponge mod installed. If you want to use Bukkit permissions you should have [`forge-vault`](https://github.com/FRedEnergy/forge-vault) installed.

If you want to make your own permission provider you can do it by implementing `IPermissionProvider` and using `CommandBackend#setProvider` static setter to install it globally

#### Creating command class

Each command started by creating a class which extends `FlexyCommand`, in which all invocation logic is contained.
Like in original Forge, before you can start you should implement `String getCommandName()` method, which must return the unique identifier of your command, it means that user will execute your commands by typing `/<command name> [args]`. For this example let's name it `hello`.
Currently, that's how our command class looks like 

```
public class HelloCommand extends FlexyCommand {

    @Override
    public String getCommandName(){
        return "hello";
    }
}
```

#### Declaring commands

Now we can actually start making our commands. It's usually done by creating a method and annotation it with `@Command` annotation. As a value for annotation you should provide a command template, in which all variables are wrapped in curly braces. For this example let's implement command with one variable. Keep in mind that your command method must be public

```
@Command("{var}")
public void hello(){}
```
That's it. But wait... How can we access user input? We can do it by adding a parameter in our method and annotating it by `@Arg` annotation. As a value for annotation we should provid a name of the variable in the template. *Important*: As a parameter type you can use all primitives (String, int, double, boolean etc.) and some other classes, which will be discussed later.  In this example type of parameter will be `String`

```
@Command("{var}")
public void hello(@Arg("var") String varInput){}
```
Yeah, but how can we get a sender? Simply add a parameter of `ICommanSender` type, you don't even have to add annotations

```
@Command("{var}")
public void hello(ICommandSender sender, @Arg("var") String varInput){} //it's not necessary to be a first parameter
```

Now we can finally do something with our command. Let's print `Hello <var>` back to sender

```
@Command("{var}")
public void hello(ICommandSender sender, @Arg("var") String varInput){
    sender.addChatMessage(new TextComponentString("Hello " + varInput + "!"));
}
```

Now, the user can execute `/hello World` and get a "Hello World" in response. We've just forgotten one last thing...

#### Registering command

All commands preferably should be registered on `FMLServerStartingEvent`. *Important:* Do not use mod state events (Such as FMLPreInitializationEvent/FMLInitializationEvent/FMLPostInitializationEvent).

In order to register a command you can call `FlexyCommand.register(new HelloCommand())` - that's all.

That's how our mod class may look like

```
@Mod(modid = "example")
public void ExampleMod{
    @Mod.Instance
    public static ExampleMod instance;

    @Mod.EventHandler
    public void onServerStart(FMLServerStartingEvent event){
        FlexyCommand.register(new HelloCommand());
    }
}

```
