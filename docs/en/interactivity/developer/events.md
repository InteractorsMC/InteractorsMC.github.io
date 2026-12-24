# Events

Interactivity has its own event bus. Listeners are methods with an annotation.

## Global listeners

Methods must be `public static`, return `void` and take one event:

```java
public final class MyListener {
    @SubscribeEvent
    public static void onTick(PhysicsTickEvent.PreTick event) {
        if (event.getPhysicsWorld() instanceof ServerPhysicsWorld world) {
            // runs on the physics thread, before every step
        }
    }
}
```

```java
InteractivityAPI.getInstance().getEventBus().registerListener(MyListener.class, false);
```

The second argument says if the class also receives [custom events](#custom-events).

Only methods declared in the class itself are found, not inherited ones.

## Body listeners

Add `EventListenerBehavior` to a body type and put **non static** public methods into the body class. No registration needed.

- Body events are sent only to the body they are about.
- World events, like physics ticks, are sent to every such body in that world.

## Built-in events

| Event | When |
| --- | --- |
| `PhysicsWorldLifecycleEvent.Created`, `Removed` | A physics world appears or closes |
| `PhysicsTickEvent.PreTick`, `PostTick` | Before and after a physics step (simulated worlds) |
| `BodyLifecycleEvent.Added` | A body is added. `getAddReason()`: spawned, loaded or tracked (client) |
| `BodyLifecycleEvent.Removed` | A body is removed. `getRemovalReason()` |
| `RegisterBehaviorsEvent`, `RegisterBodyTypesEvent`, `RegisterBodyRenderersEvent` | Once, during loading |

`BodyLifecycleEvent.Activated` and `Deactivated` exist, but are not fired yet.

## Contact events

Contacts use their own annotation, `@ContactNotifierEvent`, because they need filters. The events are `ContactAddedEvent`, `ContactPersistedEvent` and `ContactRemovedEvent`, on simulated worlds only. They are delivered on the physics thread after the step.

In a body class you get the contacts of that body. In a global listener you select bodies by type id:

```java
@ContactNotifierEvent(bodyType1 = "mymod:crate", terrainOnly = true, minApproachSpeed = 2)
public static void onCrateLands(ContactAddedEvent event) {
    Body crate = event.getBody();
    RVec3Arg point = event.getPoint();
}
```

For contacts with terrain, `getOther()` is `null` and `isTerrain()` is `true`. `ContactRemovedEvent` has no contact point.

You can also add and remove notifiers at runtime, and turn off collisions between two bodies:

```java
ContactManager contacts = serverWorld.getContactManager();

ContactNotifier notifier = contacts.addNotifier(
        ContactAddedEvent.class,
        filter -> filter.body1(crate).minApproachSpeed(2),
        event -> { }
);
contacts.removeNotifier(notifier);

contacts.ignoreCollision(crateA, crateB);
contacts.unignoreCollision(crateA, crateB);
```

## Custom events

Extend `Event` and implement `CustomEvent`:

```java
public class CrateBrokenEvent extends BodyEvent implements CustomEvent {
    public CrateBrokenEvent(PhysicsWorld world, Body body) {
        super(world, body);
    }
}
```

```java
InteractivityAPI.getInstance().getEventBus().publishEvent(new CrateBrokenEvent(world, crate));
```

Listeners get custom events only if they ask for them: `registerListener(MyListener.class, true)` or `new EventListenerBehavior(true)`.

The event is delivered right away, on the thread that publishes it.
