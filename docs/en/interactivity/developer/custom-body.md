# Custom body tutorial

We will make a crate: a box that counts hard hits, remembers the count and can be summoned with a command.

## 1. The body class

```java
public class CrateBody extends Body {
    private volatile int hits;

    public CrateBody(BodyType<? extends Body> type, PhysicsWorld world, UUID uuid) {
        super(type, world, uuid);
    }

    public int getHits() {
        return hits;
    }

    public static int createJoltBody(Body body, RigidBodyFactory factory) {
        try (
                ShapeSettings shape = new BoxShapeSettings(0.5f, 0.5f, 0.5f); // half sizes
                BodyCreationSettings settings = new BodyCreationSettings()
        ) {
            settings.setObjectLayer(ObjectLayer.MOVING.getValue());
            settings.setFriction(0.8f);
            return factory.create(shape, settings);
        }
    }
}
```

You only describe the shape and physical properties. The factory sets the position, rotation, velocity and motion type itself, and creates the body in Jolt. Do not change the user data of the Jolt body, Interactivity uses it.

## 2. Data

Add the writer and the reader to `CrateBody`:

```java
public static void writeData(Body body, FriendlyByteBuf buf) {
    buf.writeVarInt(((CrateBody) body).hits);
}

public static void readData(Body body, FriendlyByteBuf buf) {
    ((CrateBody) body).hits = buf.readVarInt();
}

public static void configureSummon(Body body, CompoundTag data) {
    ((CrateBody) body).hits = data.getInt("hits");
}
```

`configureSummon` handles the data of the summon command. See [Persistent and synced data](./bodies#persistent-and-synced-data) for how the writer and reader work.

## 3. React to hits

Also in `CrateBody`:

```java
@ContactNotifierEvent(minApproachSpeed = 4)
public void onHit(ContactAddedEvent event) {
    if (getPhysicsWorld() instanceof ServerPhysicsWorld) {
        hits++;
        requestDataSync();
    }
}
```

This method is called when the crate hits something fast enough. See [Events](./events).

## 4. Register the type

```java
public final class MyBodies {
    public static BodyType<CrateBody> CRATE;

    @SubscribeEvent
    public static void onRegisterBodyTypes(RegisterBodyTypesEvent event) {
        CRATE = event.register(
                ResourceLocation.fromNamespaceAndPath("mymod", "crate"),
                CrateBody.class,
                CrateBody::new,
                builder -> builder.addBehaviors(
                        new RigidBehavior(CrateBody::createJoltBody),
                        new DataSyncBehavior(CrateBody::writeData, CrateBody::readData),
                        new PersistenceBehavior(),
                        new SummonableBehavior(CrateBody::configureSummon),
                        new EventListenerBehavior(false)
                )
        );
    }
}
```

In your mod initializer (both sides):

```java
InteractivityAPI.getInstance().getEventBus().registerListener(MyBodies.class, false);
```

Register it during initialization. Registration events are fired once, when the game finished loading.

## 5. Try it

```
/interactivity summon mymod:crate
/interactivity summon mymod:crate{hits:3} ~ ~5 ~
```

The crate falls and collides, but you can not see it yet. Next step: [Rendering](./rendering).

To spawn it from code, see [Body manager](./bodies#body-manager).

For a bigger example, look at the built-in [block body](https://github.com/InteractorsMC/Interactivity/tree/master/common/src/main/java/org/clwn/interactivity/builtin).
