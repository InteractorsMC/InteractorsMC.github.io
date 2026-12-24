# Physics worlds

Every dimension has its own physics world, with its own Jolt physics system.

```java
PhysicsWorld world = InteractivityAPI.getInstance().getPhysicsPipeline().getPhysicsWorld(level);
```

It can be `null`, for example if the level is not loaded.

## Sides

| World | Where | Simulates | Interface |
| --- | --- | --- | --- |
| Server | Dedicated server | Yes | `ServerPhysicsWorld` |
| Client, estimated | Player connected to a server | No | `EstimatedClientPhysicsWorld` |
| Client, simulated | Client-side prediction (coming) | Yes | `SimulatedClientPhysicsWorld` |
| Integrated | Singleplayer and LAN host | Yes | `IntegratedPhysicsWorld` |

**Server world** is the authority. It simulates bodies, saves them and sends them to players. Only here you can spawn and remove bodies or create constraints.

**Estimated client world** does not simulate anything itself. It mirrors the bodies the server sends as kinematic Jolt bodies, so you can still run ray casts and other queries against them. Its bodies are separate Java objects: they only know the fields you [sync](./bodies#persistent-and-synced-data).

**Simulated client world** will run a simulation on the client for client-side prediction, so your own actions do not have to wait for the server. It is not implemented yet: for now, clients connected to a server always get an estimated world.

**Integrated world** is one world that is both at once: it is a `ServerPhysicsWorld` and a `ClientPhysicsWorld`, and the host renders it directly without packets. Players who join over LAN get a normal client world.

::: warning
Do not check the side with `getSide() == Side.SERVER`: the integrated world returns `Side.BOTH`. Use `instanceof` instead:

```java
if (world instanceof ServerPhysicsWorld serverWorld) {
    // dedicated server and integrated world
}
```
:::

The integrated world can be turned off with the `integratedPhysicsWorld` config option. Then singleplayer works like a server and a client that are connected.
## Jolt bridge

The Jolt bridge is the way to reach Jolt itself. There are two versions:

- `ConstJoltBridge` is read-only: queries (ray casts, shape casts) and reading bodies. **Every** world has it.
- `JoltBridge` extends it and can also change things. Only **simulated** worlds have it.

```java
ConstJoltBridge readOnly = world.getJoltBridge();

if (world instanceof SimulatedPhysicsWorld simulated) {
    JoltBridge full = simulated.getJoltBridge();
}
```

The split exists because changing a body in an estimated world makes no sense: the next server update would overwrite it.

See the [JoltBridge tutorial](./jolt-bridge) for usage.

## Threading

| What | Thread |
| --- | --- |
| Server and integrated worlds | Its own physics thread, one per dimension, 90 ticks per second by default |
| Estimated client world | Minecraft client thread |
| Rendering | Minecraft render thread |

The physics thread is **not** the Minecraft server thread. A physics world is an `Executor`, so use it to move code to the thread that owns the world:

```java
world.execute(() -> {
    // safe to work with physics here
});
```

The task runs before the next physics step. It is never run right away, even if you already are on the physics thread.

To go back from the physics thread to the game, use the server:

```java
serverWorld.getServerLevel().getServer().execute(() -> {
    // safe to work with the Minecraft world here
});
```

Physics tick and body events of a simulated world are called on its physics thread. Fields that are written on one thread and read on another one should be `volatile`.
