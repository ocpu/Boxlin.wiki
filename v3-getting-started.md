To get started using Boxlin you have to first install Kotlin and Boxlin and then choose how to define your entrypoint.

## Installing

Installing Boxlin is quite easy only really having you setup Kotlin for your project and adding Boxlin as a dependency.

### Setting up Kotlin

If you never modified the `build.gradle` file too heavily after unpacking the MDK  it might start with something like this.
```gradle
buildscript {
    repositories {
        jcenter()
        mavenCentral()
        maven { url = 'https://files.minecraftforge.net/maven' }
    }
    dependencies {
        classpath group: 'net.minecraftforge.gradle', name: 'ForgeGradle', version: '3.+', changing: true
    }
}
apply plugin: 'net.minecraftforge.gradle'
// Only edit below this line, the above code adds and enables the necessary things for Forge to be setup.
apply plugin: 'eclipse'
apply plugin: 'maven-publish'
```

What we have to do is add the Kotlin gradle plugin to the classpath to the buildscript dependencies and then apply the Kotlin plugin. Something like the following.

```diff
 buildscript {
     repositories {
         jcenter()
         mavenCentral()
         maven { url = 'https://files.minecraftforge.net/maven' }
     }
     dependencies {
         classpath group: 'net.minecraftforge.gradle', name: 'ForgeGradle', version: '3.+', changing: true
+        classpath group: 'org.jetbrains.kotlin', name: 'kotlin-gradle-plugin', version: '1.3.41'
     }
 }

 apply plugin: 'net.minecraftforge.gradle'
+apply plugin: 'kotlin'
 // Only edit below this line, the above code adds and enables the necessary things for Forge to be setup.
 apply plugin: 'eclipse'
 apply plugin: 'maven-publish'
```

If you are using the **`plugins`** groovy function to specify the plugins you are using you can instead add the following line to the plugins body.
```gradle
id 'org.jetbrains.kotlin.jvm' version '1.3.41'
```
```kotlin
// or if you are using the gradle Kotlin DSL
id(kotlin("jvm")) version "1.3.41"
```

### Adding Boxlin as a dependency

Boxlin has a few versions and would recommend of using the latest release. The versions can be found in the [releases tab](https://github.com/ocpu/Boxlin/releases) here in GitHub. Here comes the little trick part as **after** Boxlin version 3.0.2 the version of Minecraft is a part of the version number. If you are using the latest version you can just add the Minecraft version with a dash (`-`) between.

After you have the version you want you can locate the dependencies block in the `build.gradle` file and add Boxlin as an `implementation` dependency. Here is also where you add the Kotlin dependency if you have not yet. As Boxlin is in both the maven central and jcenter maven repositories either of them has to be found in the repositories block.

```gradle
repositories {
  mavenCentral()
  jcenter()
}

def mcVersion = "1.15.2"

dependencies {
  implementation "io.opencubes:boxlin:3.1.0-$mcVersion"
  implementation 'org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.3.41'
  implementation 'org.jetbrains.kotlin:kotlin-reflect:1.3.41' // Optional
}
```

```kotlin
// Equivalent in gradle Kotlin DSL

repositories {
  mavenCentral()
  jcenter()
}

val mcVersion = "1.15.2"

dependencies {
  implementation("io.opencubes:boxlin:3.1.0-$mcVersion")
  implementation(kotlin("stdlib-jdk8", "1.3.41"))
  implementation(kotlin("reflect", "1.3.41")) // Optional
}
```

## Specifying entrypoint and loader

In order to use Boxlin instead of the default Java FML loader to load the mod we have to modify the `mods.toml` in `src/main/resources/META-INF`. Change the following properties in the file.

```toml
modLoader="boxlin"
loaderVersion="[3,)"
```

Next is choosing the entrypoint. I am going to use the functional one. Something like this might the result look like.
```kotlin
package my.new.mod.example

import io.opencubes.boxlin.adapter.FunctionalMod
import io.opencubes.boxlin.adapter.BoxlinContext
import net.minecraft.item.Item
import net.minecraft.block.Block
import net.minecraftforge.event.RegistryEvent

@FunctionalMod("example")
// The function does not have to be named entrypoint
fun entrypoint() {
  with (BoxlinContext.get()) {
    addListener<RegistryEvent.Register<Item>> {
      println("REGISTER ITEMS WITH EVENT")
    }
    addListener(listener = ::registerBlocks)
  }
}

fun registerBlocks(event: RegistryEvent.Register<Block>) {
  println("REGISTER BLOCKS WITH EVENT")
}

```

## Next up

1. [Specifying the Mod Entry][entry-page]
2. [All the Features][features-page]

[features-page]: v3-features
[entry-page]: v3-entry
