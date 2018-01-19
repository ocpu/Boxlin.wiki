Boxlin comes with some utilities as documented below.

## Table of contents
- [NBT](#nbt)
- [logger](#logger)
- [setName](#setname)
- [Variants](#variants)
- [String.localize](#stringlocalize)
- [getGuiConfig](#getguiconfig)
- [ConfigurationHandler](#configurationhandler)
- [World](#world)

## NBT

For NBT there are 5 additions operator functions get, set, contains, plus and plus equals.
So how do they work?

```kotlin
var x: Int = 2

fun tags(tag: NBTTagCompound) {
    // Set
    tag["x"] = 1
    tag.set("hello", "world")

    // Get
    x = tag["x"]
    val hello = tag.get<String>("hello")
    val hello: String = tag.get("hello")

    // If the type is not obvious you have to specify it.

    // Contains

    if ("hello" in tag) {
      // Yap
    } else {
      // Nope
    }

    // Merges

    val otherTag = NBTTagCompound()

    val mergedTag = tag + otherTag // Merges to new tag
    tag += otherTag // Merges to tag
}
```
[Back to top](#table-of-contents)

## logger

The logger property gets a logger with your mod name.

[Back to top](#table-of-contents)

## String.localize

Uses the string to call I18n to fomat the string to the localized version.

```kotlin
val dirtName = "tile.${Blocks.DIRT.unlocalizedName}".localize()
```

[Back to top](#table-of-contents)

## setName

This is a extension method on Item and Block.
What it does is set the registry name and unlocalized name to the name you pass in.
The second parameter is your modid. It gets it from the current container ie. your modid during initialization. If you want to be certain it gets your modid you can pass it here.

```kotlin
val item = Item().setName("some_item")
val block = Block().setName("some_item")
```

[Back to top](#table-of-contents)

## Variants

Get all item variants of a item
```kotlin
itemWithVariants.variants.forEach { /* ... */ }
```

[Back to top](#table-of-contents)

## getGuiConfig

This generates a GuiConfig from your configuration.

What it needs is the parent screen, the configuration, your modid and the title.

```kotlin
val config: Configuration

class GuiFactoryBoxlin : IModGuiFactory {
    
    // ...

    override fun createConfigGui(parentScreen: GuiScreen) =
            getGuiConfig(parentScreen, config, "mod", "Boxlin configurations")

    // ...
}
```

[Back to top](#table-of-contents)

## ConfigurationHandler

ConfigurationHandler makes you write your configuration and not the logic behind it. It requires a modid and and the configuration file. The file is 9/10 times going to be the `suggestedConfigurationFile` from the pre initialization event.

The third argument is a function where you set the configuration properties.

ConfigurationHandler can be extended. When you do you can override the method `config`. It gets the configuration object as a parameter.

ConfigurationHandler registers itself on the changed event as when you save the configuration inside the gui it saves the configuration to file.

It has a method named `guiConfig` that takes the parent screen and a title. And returns the configured GuiConfig.

```kotlin
lateinit var configHandler: ConfigurationHandler
var sayHello = true

@EventHandler
fun preInit(e: FMLPreInitializationEvent) {
    configHandler = ConfigurationHandler("mod", e.suggestedConfigurationFile) {
        sayHello = this["general", "sayHello", sayHello, "Says hello on startup"].boolean
    }

    if (sayHello)
        logger.info("Greetings")
}
```

[Back to top](#table-of-contents)

## World

Boxlin adds two more descriptive properties `isServer` and `isClient`. They are basically `!world.isRemote` and `world.isRemote`.

[Back to top](#table-of-contents)
