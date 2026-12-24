# Bodies

A **body** is a physical object: a Java object of yours plus a Jolt body in a physics world.

## Body types and behaviors

Every body has a `BodyType`, like entities have an `EntityType`. A type is an id, a body class and a set of **behaviors** that say what the body can do.

| Behavior | What it does |
| --- | --- |
| `RigidBehavior` | Creates the Jolt body (shape, layer, mass and so on). Needed for every body. |
| `DataSyncBehavior` | Writes and reads your custom data, for clients and for saves. |
| `PersistenceBehavior` | Saves the body with its chunk. |
| `SummonableBehavior` | Allows `/interactivity summon`, optionally with data. |
| `EventListenerBehavior` | Calls the [event](./events) methods of the body class. |

Each behavior can be added to a type only once.

## Body manager

Each world has a body manager.

- `ConstBodyManager` (every world) only finds bodies.
- `BodyManager` (server and integrated worlds) can also spawn and remove them.

```java
Body body = world.getBodyManager().getBody(uuid);
```

```java
if (world instanceof ServerPhysicsWorld serverWorld) {
    BodyManager bodies = serverWorld.getBodyManager();

    MyBody spawned = bodies.spawnBody(
            MyBodies.MY_BODY,
            new RVec3(0, 100, 0),
            Quat.sIdentity(),
            myBody -> { /* set fields before the body is added */ }
    );

    bodies.removeBody(spawned, RemovalReason.DISCARD);
}
```

Here `Quat` is `com.github.stephengold.joltjni.Quat`.

Spawning and removing are **queued** and happen on the physics thread. `spawnBody` returns the object immediately, but it is not in the world yet: do not ask for its position until it is added. Queued tasks run in order.

`RemovalReason.DISCARD` deletes the body for good. `UNLOAD` is used when chunks unload.

On estimated client worlds, spawning and removing throws an exception.

## Reading the state

```java
Vec3d position = body.getPosition();
Quat rotation = body.getRotation();          // org.clwn.interactivity.api.util.math.Quat
Vec3f velocity = body.getLinearVelocity();
Vec3f angular = body.getAngularVelocity();
```

To move or push a body, use the [JoltBridge](./jolt-bridge).

## Persistent and synced data

Add your own fields to the body class, then tell Interactivity how to write and read them with `DataSyncBehavior`:

```java
new DataSyncBehavior(MyBody::writeData, MyBody::readData)
```

```java
private volatile int charge;

public void setCharge(int charge) {
    this.charge = charge;
    requestDataSync(); // send the new value to clients
}

public static void writeData(Body body, FriendlyByteBuf buf) {
    buf.writeVarInt(((MyBody) body).charge);
}

public static void readData(Body body, FriendlyByteBuf buf) {
    ((MyBody) body).charge = buf.readVarInt();
}
```

The same bytes are used in two places:

- **Sync:** sent to clients when they start to see the body, and again after `requestDataSync()`.
- **Saves:** written to disk, if the type also has `PersistenceBehavior`.

Keep in mind:

- The writer runs on the physics thread, so the fields it reads should be `volatile` or otherwise thread safe.
- Old saves keep old data. If you add a field, check `buf.isReadable()` before reading it.

## What is saved

With `PersistenceBehavior`, a body is saved with its position, rotation, velocities, sleep state and custom data. [Constraints](./constraints) between saved bodies are saved automatically. Connected bodies are loaded together, once all their chunks are loaded.
