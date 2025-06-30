## Installation

Commando is currently available from [Jitpack](https://jitpack.io/#honkling/commando). For platforms like Spigot, it also serves as a plugin which you can depend on.

<details>
<summary>Maven</summary>

```xml
<dependency>
  <groupId>com.github.honkling.commando</groupId>
  <artifactId>{platform}</artifactId> <!-- ex. "spigot", "minestom" -->
  <version>{commit id}</version> <!-- latest commit ID in Jitpack -->
```
</dependency>
</details>

<details>
<summary>Gradle (Groovy DSL)</summary>

```groovy
dependencies {
  // platform: ex. "spigot", "minestom"
  // commit id: latest commit id in Jitpack
  implementation "com.github.honkling.commando:{platform}:{commit id}"
}
```
</details>

<details>
<summary>Gradle (Kotlin DSL)</summary>

```kts
dependencies {
  // platform: ex. "spigot", "minestom"
  // commit id: latest commit id in Jitpack
  implementation("com.github.honkling.commando:{platform}:{commit id}")
}
```
</details>

## Usage

Setting up Commando is easy. Just instantiate the appropriate Commando manager for your platform, and point it at the package containing your commands.

<details>
<summary>Spigot</summary>

```kt
val commando = SpigotCommando(this)
commando.register("me.honkling.example", "command")
```
</details>

<details>
<summary>Minestom</summary>

MinestomCommando requires a class that is contained in your jar.
This is so that Commando is able to grab your JAR file and scan its classes for commands.<br />
It additionally requires a function that will tell Commando if a player has permission
to run a specific command.

```kt
val commando = MinestomCommando(Main::class) { sender, command, permission ->
  // return if `sender` has permission `permission`
}

commando.register("me.honkling.example", "command")
```
</details>