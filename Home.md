Welcome to the Boxlin wiki! Here you can read about the [[Utils|]] provided by the library. This library also implements a language adapter.

The adapter should be used if you want your entry point to be a kotlin object instead of a class.
```kotlin
import io.opencubes.boxlin.Boxlin

@Mod(/* ..., */ modLanguageAdapter = Boxlin.ADAPTER, modLanguage = "kotlin")
object MyMod {
  // ...
}
```

