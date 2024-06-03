## Basic Commands

Commando treats each file as a command, with the functions being subcommands. The file just needs to be marked as a command.<br>
This can be done using the `Command` annotation, or a `registerCommando` function.

### Annotation

<details>
<summary>Kotlin</summary>

```kt
@file:Command("example")

package me.honkling.example.commands

private fun example(player: Player) {
  // ...
}
```
</details>

<details>
<summary>Java</summary>

```java
@Command("example")
public class Example {
  public void example(Player player) {
    // ...
  }
}
```
</details>

### Method

<details>
<summary>Kotlin</summary>

```kt
private fun registerCommando(manager: CommandManager) {
  manager.registerCommand("example")
}
```
</details>

<details>
<summary>Java</summary>

```java
public class Example {
  public void registerCommando(CommandManager manager) {
    manager.registerCommand("example");
  }
}
```
</details>

## Command properties

You may set various properties of the command, such as description, permissions, etc., using the annotation or `registerCommando` function mentioned above. They are just properties in the constructor.

<details>
<summary>Aliases</summary>

**Annotation:** `@Command("example", "alias1", "alias2", ...)`<br>
**Method:** `manager.registerCommand("example", "alias1", "alias2", ...)`
</details>

<details>
<summary>Description</summary>

**Annotation:** `@Command("example", description = "hello")`<br>
**Method:** `manager.registerCommand("example", description = "hello")`
</details>

<details>
<summary>Usage</summary>

**Annotation:** `@Command("example", usage = "you ran it wrong")`<br>
**Method:** `manager.registerCommand("example", usage = "you ran it wrong")`<br>
**Usage handler (method exclusive):** `manager.registerCommand("example", usageHandler = { command: PluginCommand -> /* ... */ })`
</details>

<details>
<summary>Permission</summary>

**Annotation:** `@Command("example", permission = "commando.example")`<br>
**Method:** `manager.registerCommand("example", permission = "commando.example")`
</details>

<details>
<summary>Permission Message</summary>

**Annotation:** `@Command("example", permissionMessage = "You don't have permission")`<br>
**Method:** `manager.registerCommand("example", permissionMessage = "You don't have permission")`
</details>

## Creating subcommands

Commando treats every function as a subcommand, using the name of the function to name the subcommand.<br>
Do note, if the function is named the same as the command itself, then it is treated as the **default subcommand**, meaning it can be executed with just `/<command name>`, as opposed to `/<command name> <function name>`.