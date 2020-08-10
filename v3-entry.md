
## Class

The class method is the "normal" way as this method reflects the Java entry point. If you plan on only using this method of entry you don't even need Boxlin. The instance of your mod retrieved from `BoxlinContext.get().instance` or casted to your class like `BoxlinContext.get().instance<ExampleMod>()`.

```kotlin
import net.minecraftforge.fml.common.Mod

@Mod("examplemod")
class ExampleMod {
  init {
    // Your init code like registering event listeners
  }
}
```

## Object

The object method has the advantage to the class method that the object is the instance of your mod. You can read up on objects [here][kt-o].

```kotlin
import net.minecraftforge.fml.common.Mod

@Mod("examplemod")
object ExampleMod {
  init {
    // Your init code like registering event listeners
  }
}
```

## Function

With the function you do not even declare a class or object as a entry point it is just a function. This can give you a fully functional based start to your mod. The instance of your mod retrieved from `BoxlinContext.get().instance`.

```kotlin
import io.opencubes.boxlin.adapter.FunctionalMod

@FunctionalMod("examplemod")
fun exampleMod() {
  // Your init code like registering event listeners
}
```

## Next up

1. [Getting Started][getting-started-page]
2. [All the Features][features-page]

[features-page]: v3-features
[getting-started-page]: v3-getting-started
[kt-o]: https://kotlinlang.org/docs/reference/object-declarations.html
