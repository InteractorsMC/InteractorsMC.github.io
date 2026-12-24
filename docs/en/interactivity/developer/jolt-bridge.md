# JoltBridge tutorial

The bridge gives you [Jolt](https://jrouwe.github.io/JoltPhysics/) itself, through [Jolt JNI](https://stephengold.github.io/jolt-jni-docs/).

Read [Physics worlds](./physics-worlds#jolt-bridge) first: it explains the difference between `ConstJoltBridge` and `JoltBridge`, and the threads.

## Getting a Jolt body

Jolt knows bodies by an `int` id. The body manager translates between the two:

```java
int joltId = world.getBodyManager().getJoltBodyId(body);
Body found = world.getBodyManager().getBodyByJoltId(joltId); // null for terrain
```

These methods are experimental. A Jolt id is only valid while the body is in the world, so do not store it. Store the body UUID.

## Changing bodies

Only on simulated worlds, and on the physics thread:

```java
if (world instanceof SimulatedPhysicsWorld simulated) {
    simulated.execute(() -> {
        int joltId = simulated.getBodyManager().getJoltBodyId(body);
        if (joltId == Jolt.cInvalidBodyId) {
            return; // not added or already removed
        }

        BodyInterface bodies = simulated.getJoltBridge().getBodyInterface();
        bodies.activateBody(joltId); // sleeping bodies ignore velocity
        bodies.setLinearVelocity(joltId, 0f, 8f, 0f);
    });
}
```

To do something every physics step, listen to `PhysicsTickEvent.PreTick` (see [Events](./events)). You are already on the physics thread there.

## Ray cast

Queries work on every world, including estimated client worlds.

```java
world.execute(() -> {
    try (
            RRayCast ray = new RRayCast(x, y, z, dirX * 10, dirY * 10, dirZ * 10); // direction includes length
            RayCastResult result = new RayCastResult()
    ) {
        if (world.getJoltBridge().getNarrowPhaseQuery().castRay(ray, result)) {
            Body hit = world.getBodyManager().getBodyByJoltId(result.getBodyId()); // null if terrain
            float distance = result.getFraction() * 10;
        }
    }
});
```

## Which method to use

| Method | Thread |
| --- | --- |
| `getBroadPhaseQuery()` | Any, even during a physics step |
| `getNarrowPhaseQuery()`, `getBodyLockInterface()` | Any, locks the bodies it touches |
| `...NoLock()` methods | Physics thread only |

Even where any thread is allowed, running on the thread of the world (`execute`) is the safest choice.

Jolt JNI objects use native memory. Close the ones you create with try-with-resources.

`getPhysicsSystem()` gives the whole Jolt system. It is experimental: avoid adding or removing Jolt bodies yourself, use the [body manager](./bodies#body-manager).
