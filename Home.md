Welcome to the Boxlin wiki! Here you can read about the [[Utils|]] provided by the library. This library also implements a language adapter.

The adapter should be used if you want your entry point to be a Kotlin object instead of a class.
```kotlin
import io.opencubes.boxlin.Boxlin

@Mod(/* ..., */ modLanguageAdapter = Boxlin.ADAPTER, modLanguage = "kotlin")
object MyMod {
  // ...
}
```

## What do I get

The jar size is 3.93MB since `1.4.0` and this is what is included.

- Kotlin 1.3.0 runtime
- Kotlin reflect
- Kotlinx coroutines
- And the various [[Utils]]

------

The [Forgelin](https://minecraft.curseforge.com/projects/shadowfacts-forgelin) project does a similar thing by
implementing a language adapter. This project and Forgelin can exist in the same configuration.
