Welcome to the Boxlin wiki!

The following is a representation of the ExampleMod java file in Kotlin.

```kotlin
import net.minecraft.init.Blocks
import net.minecraftforge.fml.common.Mod
import net.minecraftforge.fml.common.event.FMLInitializationEvent

@Mod(modid = ExampleMod.MOD_ID, version = ExampleMod.MOD_VERSION)
class ExampleMod {
    
    fun init(event: FMLInitializationEvent) {
        println("DIRT BLOCK >> " + Blocks.DIRT.unlocalizedName)
    }
    
    companion object {
        const val MOD_ID = "examplemod"
        const val MOD_VERSION = "1.0.0"
    }
}
```

This works fine, but since this is going to be a singelton class we could in Kotlin write something like this.

```kotlin
import net.minecraft.init.Blocks
import net.minecraftforge.fml.common.Mod
import net.minecraftforge.fml.common.event.FMLInitializationEvent

@Mod(modid = ExampleMod.MOD_ID, version = ExampleMod.MOD_VERSION)
object ExampleMod {
    
    const val MOD_ID = "examplemod"
    const val MOD_VERSION = "1.0.0"

    fun init(event: FMLInitializationEvent) {
        println("DIRT BLOCK >> " + Blocks.DIRT.unlocalizedName)
    }
}
```

This creates a singleton instance of our mod but the modloader does not like this. As we see with this error message:
```
java.lang.IllegalAccessException: Class net.minecraftforge.fml.common.ILanguageAdapter$JavaAdapter can not access a member of class {package}.ExampleMod with modifiers "private"
```
(╯°□°)╯︵ ┻━┻

As there is no way to expose the instance we are kind of stuck. Unless we create and supply our own language adapter. (How can I make this not sound cheesy ಠ_ಠ).

Well you could make your own language adapter or you could use this one.

```kotlin
import net.minecraft.init.Blocks
import net.minecraftforge.fml.common.Mod
import net.minecraftforge.fml.common.event.FMLInitializationEvent

@Mod(modid = ExampleMod.MOD_ID, version = ExampleMod.MOD_VERSION, modLanguage = "kotlin", modLanguageAdapter = Boxlin.ADAPTER)
object ExampleMod {
    
    const val MOD_ID = "examplemod"
    const val MOD_VERSION = "1.0.0"

    fun init(event: FMLInitializationEvent) {
        println("DIRT BLOCK >> " + Blocks.DIRT.unlocalizedName)
    }
}
```

This will run fine and dandy and we both can be happy. ＼(＾O＾)／
