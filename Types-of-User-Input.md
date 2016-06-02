User input is anything which you can extract from command arguments. In fact, there different types of input.

### Basic arguments (or variables)
Basic variables are those which you define in curly braces in [[template | command-template]]. If you want to get value of the variable you should define parameter with annotation `@Arg("<variable name>")`. 

Keep in mind that the name of the variable can not contains spaces

By default `Arg` supports all primitives (int, double, boolean, etc.) and String.

Example usage:
```
@Command("{par}" //template contains only variable with name "par"
public void command(@Arg("par") String parArg){ //getting value of the variable with name "par"
    //implementation omitted
}
```

### Flags
Flag is the argument of the command that modifies it's behavior rather than providing any data. You can define flag by defining parameter with annotation `@Flag("<flag name>")`.

Flag name can be any word (without spaces), but it's preferable to start with "-" (like in Unix) or "/" (like in MS-DOS) followed by a single letter or digit. Like these: `-f`, `/f`, `-x`.

`Flag` supports only `boolean` type and it will be `true` if flag has appeared in command arguments and `false` if it hasn't.

Example usage:
```
@Command
public void command(@Flag("-x") boolean xFlag){ //xFlag will be set to true only if user ran command with -x flag 
    //implementation omitted                    //like that /"<command-name> -x"
}
```