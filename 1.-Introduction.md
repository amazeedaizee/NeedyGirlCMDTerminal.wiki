This page will focus on the basic for writing commands, and describe how each command will be formatted and presented in this very wiki.

When interacting with the server, commands can usually be typed on their own, but can sometimes require some extra parameters.

When looking through this wiki, you will know if something represents a command if it is written like this:

```
> help
```

The above represents the help command, for instance.

Some commands might have more than one version of them; in that case their functionality might differ than normal. Some of these might also require some extra parameters. When looking through this page and in using the `help` command, each parameter *might* be wrapped with special brackets. Here's what each bracket means:

`{option1 | option2}`:   
Mandatory parameter where you have to write down any of the options in the brackets, each separated by the vertical bar symbol | .

`<any number option>`:   
Mandatory parameter where you have to write down an option that matches the criteria in the brackets. Usually what you have to write down is located at the end of each command's version's description.

`[option1 | option2]`:   
Optional parameter where you can write down any of the options in the brackets, each separated by the vertical bar symbol | .

`/any number option/`:   
Optional parameter where you can write down an option that matches the criteria in the brackets. Usually what you can write down is located at the end of the command's description.

You might also find a legend corelating to a specific parameter. Here's what this would usually look like: 

```
<option>: one
          {two | 2}
          {three | tres | 3}
```

Each option on the right is meant to represent a valid parameter substituting the parameter on the left.

As an example, let's take a look at the help command again:

```
> help
```

While the `help` command can be typed down by itself, it can also be typed out like this:

```
> help command
```

Notice there are no special brackets when this was typed out. This means that when accessing this version of `help`, this version can only be done when it is written in this exact same way.

However, that's not the only version of the `help` command. It can also be written like this:

```
> help <command>
```

In this case, command does not literally mean the word **command**. Instead it refers the a command already mentioned in the Table Of Contents at the top of this page. Therefore each of these:

```
> help action
> help jine
> help stream
```

...are also valid when using the `help` command. These open up their own respective `help` pages in the terminal, depending on the `<command>` inputted.

> [!important]
> All main commands (the first command you type into the terminal per line) have to be in lower-case. All other parameters are dependent on the command itself.

Main commands can also have short-form alias. In this page you will know if a main command can be written more than one way if they are listed at the top of their own respective section like this:

```
NOTIFICATION | NOTIF | N
```

As per the example above, the `notification` command can be written normally or as `notif`, or `n`, and they would all do the same thing.

> [!note]
> The upper-case is for emphasis, you still need to write these in lower-case.

All other valid commands related to the main will be shown after.
