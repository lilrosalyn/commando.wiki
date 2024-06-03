## Installation

Commando is currently available from [Jitpack](https://jitpack.io/#honkling/commando). For platforms like Spigot, it also serves as a plugin which you can depend on.

<details>
<summary>Maven</summary>

```xml
<dependency>
  <groupId>com.github.honkling.commando</groupId>
  <artifactId>{platform}</artifactId> <!-- ex. "spigot", "fabric" -->
  <version>{commit id}</version> <!-- latest commit ID in Jitpack -->
```
</dependency>
</details>

<details>
<summary>Gradle (Groovy DSL)</summary>

```groovy
dependencies {
  // platform: ex. "spigot", "fabric"
  // commit id: latest commit id in Jitpack
  implementation "com.github.honkling.commando:{platform}:{commit id}"
}
```
</details>

<details>
<summary>Gradle (Kotlin DSL)</summary>

```kts
dependencies {
  // platform: ex. "spigot", "fabric"
  // commit id: latest commit id in Jitpack
  implementation("com.github.honkling.commando:{platform}:{commit id}")
}
```
</details>

## Usage

Setting up commando is easy. Just create the command manager for your platform and point it to your commands package.<br>
Using Spigot, for example:

<details>
<summary>Java</summary>

```java
@Override
public void onEnable() {
    // Replace with manager for your platform
    SpigotCommandManager commandManager = new SpigotCommandManager(this);
    commandManager.registerCommands("me.honkling.example.commands");
}
```
</details>

<details>
<summary>Kotlin</summary>

```kt
override fun onEnable() {
    // Replace with manager for your platform
    val commandManager = SpigotCommandManager(this)
    commandManager.registerCommands("me.honkling.example.commands")
}
```
</details>