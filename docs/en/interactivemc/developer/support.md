# Supporting InteractiveMC

Any Interactivity body can already be grabbed. To support InteractiveMC you only need to react to its [events](./provides#events), if the default behavior is not what you want.

Start with the [custom body tutorial](/interactivity/developer/custom-body), the examples below use its crate.

## Add the dependency

InteractiveMC needs Interactivity and [Visor](https://modrinth.com/mod/visor). The current version is not published yet, so build it from source and publish it to your local Maven:

```sh
git clone https://github.com/InteractorsMC/InteractiveMC
cd InteractiveMC
./gradlew publishToMavenLocal
```

Then, together with the [Interactivity setup](/interactivity/developer/setup):

::: code-group

```kotlin [Fabric]
repositories {
    mavenLocal()
}

dependencies {
    modImplementation("org.clwn.interactivemc:interactivemc-fabric-1.21.1:0.1.0")
}
```

```kotlin [NeoForge]
repositories {
    mavenLocal()
}

dependencies {
    implementation("org.clwn.interactivemc:interactivemc-neoforge-1.21.1:0.1.0")
}
```

:::

If InteractiveMC is optional for your mod, keep the code below in a separate class and register it only when InteractiveMC is loaded.

## Listen in a body class

InteractiveMC events are [custom events](/interactivity/developer/events#custom-events), so the body type needs `EventListenerBehavior(true)`.

```java
@SubscribeEvent
public void onGrab(GrabEvent event) {
    // hold the crate by a handle on its top, aligned with the hand
    event.setGrabPoint(new GrabPoint(new RVec3(0, 0.5, 0), Quat.sIdentity(), true));
}
```

Here `RVec3` and `Quat` are from Jolt (`com.github.stephengold.joltjni`).

A `GrabPoint` is:

- `position`: where to hold the body, relative to its center of mass.
- `rotation`: how the body is turned compared to the hand.
- `lockRotation`: if `false`, the body can rotate freely around the grab point.

By default the body is held where it was touched, without turning.

## Block a grab

```java
@SubscribeEvent
public void onGrab(GrabEvent event) {
    if (getHits() >= 3) {
        event.setCanceled(true); // too damaged to hold
    }
}
```

## React to the trigger

```java
@SubscribeEvent
public void onTrigger(TriggerStateUpdateEvent event) {
    if (event.getTriggerState() == TriggerState.PRESS) {
        // shoot, open, light up...
    }
}
```

## Listen for any body

Use a global listener to handle bodies you do not own:

```java
public final class VrListener {
    @SubscribeEvent
    public static void onRelease(GrabReleaseEvent event) {
        Body body = event.getBody();
        Player player = event.getPlayer();
    }
}
```

```java
InteractivityAPI.getInstance().getEventBus().registerListener(VrListener.class, true);
```

These events are called on the server, on the physics thread. See [Threading](/interactivity/developer/physics-worlds#threading) before touching the Minecraft world from them.
