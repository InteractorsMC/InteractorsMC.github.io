# Setup

Interactivity needs Java 21 and Minecraft 1.21.1. Use Mojang mappings.

## Repositories

```kotlin
repositories {
    maven("https://maven.clwn.org/releases")
    maven("https://maven.midnightdust.eu/releases")
    maven("https://maven.terraformersmc.com/")

    // Jolt JNI (the Java bindings of Jolt) is downloaded from GitHub releases
    ivy {
        url = uri("https://github.com/InteractorsMC/jolt-jni/releases/download/6.1.2-SNAPSHOT-26f3d28/")
        patternLayout { artifact("[artifact]-[revision](-[classifier]).[ext]") }
        metadataSources { artifact() }
        content { includeGroup("interactorsmc") }
    }
}
```

## Dependencies

::: code-group

```kotlin [Fabric]
dependencies {
    modImplementation("org.clwn.interactivity:interactivity-1.21.1-fabric:0.2.2")
    compileOnly("interactorsmc:jolt-jni:6.1.2-SNAPSHOT-26f3d28@jar")
}
```

```kotlin [NeoForge]
dependencies {
    implementation("org.clwn.interactivity:interactivity-1.21.1-neoforge:0.2.2")
    compileOnly("interactorsmc:jolt-jni:6.1.2-SNAPSHOT-26f3d28@jar")
}
```

:::

Common (multiloader) modules use `interactivity-1.21.1-common`.

Do not forget to add `interactivity` to the dependencies in `fabric.mod.json` or `neoforge.mods.toml`.

## API packages

Use classes from `org.clwn.interactivity.api`. Classes in `org.clwn.interactivity.core` are internal and can change at any time.

The entry points are:

```java
InteractivityAPI api = InteractivityAPI.getInstance();             // both sides
InteractivityClientAPI clientApi = InteractivityClientAPI.getInstance(); // client only
```
