# Networking

Bodies are synced for you. Use this page only for your own packets, for example player input.

## Packets

```java
public record PunchPacket(UUID body) implements NetworkPacket {
    public static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath("mymod", "punch");

    public static PunchPacket decode(FriendlyByteBuf buf) {
        return new PunchPacket(buf.readUUID());
    }

    @Override
    public ResourceLocation getIdentifier() {
        return ID;
    }

    @Override
    public void encode(FriendlyByteBuf buf) {
        buf.writeUUID(body);
    }

    @Override
    public void handle(@Nullable PacketContext context) {
        if (context == null) return;

        PhysicsWorld world = InteractivityAPI.getInstance().getPhysicsPipeline()
                .getPhysicsWorld(context.player().level());

        if (world instanceof ServerPhysicsWorld serverWorld) {
            serverWorld.execute(() -> {
                // check that the player is allowed to do this, then change physics
            });
        }
    }
}
```

Register it during mod initialization, then send it:

```java
NetworkManager network = InteractivityAPI.getInstance().getNetworkManager();

network.registerC2S(PunchPacket.ID, PunchPacket::decode); // client to server
// network.registerS2C(...) for server to client

network.sendPacketToServer(new PunchPacket(uuid));
network.sendPacketToPlayer(serverPlayer, packet);
```

A packet must not be bigger than `NetworkPacket.BYTEBUFFER_CAPACITY` (1350 bytes).

With the built-in transport `handle` runs on the main Minecraft thread. A custom transport may use its own thread, so always move physics work to the world with `execute`.

## Custom transports

A transport decides **how** packets travel. The only built-in one sends them through normal Minecraft networking (TCP).

::: warning
The transport API is internal and unfinished: connection setup and fallback between transports are not done yet. Expect changes.
:::

To add one, implement `NetworkTransport`:

| Method | Purpose |
| --- | --- |
| `startListening`, `stopListening` | Receive packets and pass them to the handler |
| `sendPacketToPlayer`, `sendPacketToServer` | Send |
| `canBeUsedForPlayer` | Whether this player can use it |
| `initializeConnection` | Connect a player (not called yet) |
| `getPriority` | Higher is preferred by the client, `-1` disables it |

Then list the class in `META-INF/services/org.clwn.interactivity.api.network.NetworkTransport`. A transport should use its own thread, unless it works on top of an existing network thread.
