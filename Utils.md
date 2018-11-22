Boxlin comes with some utilities as documented below.

## Table of contents
- [NBT](#nbt)
- [logger](#logger)
- [setName](#setname)
- [Variants](#variants)
- [String.localize](#stringlocalize)
- [getGuiConfigScreen](#getguiconfigscreen)
- [ConfigurationHandler](#configurationhandler)
- [World](#world)
- [ProxyInjector](#proxyinjector)
- [Capabilities](#capabilities)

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
    val hello1 = tag.get<String>("hello")
    val hello2: String = tag.get("hello")
    val hello3: String = tag["hello"]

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
    tag += otherTag // Merges into tag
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
val block = Block().setName("some_block")
```

[Back to top](#table-of-contents)

## Variants

Get all item variants of a item
```kotlin
itemWithVariants.variants.forEach { /* ... */ }
```

[Back to top](#table-of-contents)

## getGuiConfigScreen

This generates a GuiConfig from your configuration.

What it needs is the parent screen, the configuration, your modid and the title.

```kotlin
val config: Configuration

class GuiFactoryBoxlin : IModGuiFactory {
    
    // ...

    override fun createConfigGui(parentScreen: GuiScreen) =
            getGuiConfigScreen(parentScreen, config, "mod", "Boxlin configurations")

    // ...
}
```

[Back to top](#table-of-contents)

## ConfigurationHandler

ConfigurationHandler makes you write your configuration and not the logic behind it. It requires a modid and and the configuration file. The file is 9/10 times going to be the `suggestedConfigurationFile` from the pre initialization event.

The third argument is a function where you set the configuration properties.

ConfigurationHandler can be extended. When you do you can override the method `config`. It gets the configuration object as a parameter.

ConfigurationHandler registers itself on the changed event as when you save the configuration inside the gui it saves the configuration to file.

It has a method named `guiConfig` that takes the parent screen and a title. And returns the configured GuiConfig. This is to be a shorthand for the getGuiConfigScreen util method.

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

### Added in 1.3.1
You can now run a these as functions (they are inlined). They are extensions on the World class and are used as such.
```kotlin
world.runSided(Side.CLIENT) { /* code */ }
world.runSided(Side.SERVER) { /* code */ }
world.runClientSide { /* code */ }
world.runServerSide { /* code */ }
```

[Back to top](#table-of-contents)

## ProxyInjector

ProxyInjector is a delegate for removing the magic behind the annotation `@SidedProxy`. The proxy classes can also be Kotlin objects as a bonus. The field holding the delegate can be of any visibility type.

```kotlin
// ...
// From
@SidedProxy(clientSide = "path.to.ClientProxy", serverSide = "path.to.ServerProxy")
lateinit var proxy: IProxy

// To
val proxy by useProxy(ClientProxy::class, ServerProxy::class)
```

[Back to top](#table-of-contents)

## Capabilities
I have included a helper function for getting capabilities. The function is an extension on the objects that has capabilities and returns a Optional with a supplier when called gets the capability.

```kotlin
val stack: ItemStack
val optional = stack.capability(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY)
if (optional.isPresent) {
  val itemHandler = optional.get().get()
}

stack.capability(CapabilityItemHandler.ITEM_HANDLER_CAPABILITY).ifPresent { 
  val itemHandler = it.get()
}
```

[Back to top](#table-of-contents)
