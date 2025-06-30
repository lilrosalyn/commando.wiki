To start, create a file in the command package you supplied to Commando.<br />
This file needs to be annotated with `@Command`, which supplies information about the command.<br />

Commando is special in that all syntax for your commands
are determined by the functions you write in the file.<br />
Each function is a subcommand, and its parameters
match the parameters of the function.<br />
The exception is if you name a function the same as a command:
Then, the function is the default executor of the command.<br />

Here's an example:
```kt
@file:Command("example", "alias1", "alias2", permission = "example")

package me.honkling.example.command

fun example(sender: CommandSender, count: Int) { /* ... */ }
fun hello(sender: Player) { /* ... */ }
```

The following for this command is valid:<br />
`/example 12` → runs `example(sender, 12)`<br />
`/example hello` → runs `hello(sender)`

Notice how `sender`'s type for the `hello` function is a Player?
Commando takes note of this as well.<br />
As a result, the `sender` type determines who is able to run the command.

Other features are supported as well,
such as default values, vararg parameters,
and function overloading.