# Conversions

Physics code meets three kinds of math types: Interactivity, Jolt and Minecraft (plus JOML). Use `org.clwn.interactivity.api.util.math.Conversions` to move between them.

| Type | Precision | Used for |
| --- | --- | --- |
| `Vec3d` | double | Positions (Interactivity) |
| `Vec3f`, `Quat` | float | Velocities and rotations (Interactivity) |
| `RVec3` | double | Positions (Jolt) |
| `Vec3`, `Quat` | float | Vectors and rotations (Jolt) |

```java
RVec3 jolt = Conversions.toJolt(body.getPosition());
net.minecraft.world.phys.Vec3 minecraft = Conversions.toMinecraft(body.getPosition());
Vector3d joml = Conversions.toJoml(body.getPosition());
```

Watch your imports: `Vec3`, `Quat` and `Body` exist in more than one of these libraries.

To write Jolt types into packets or [body data](./bodies#persistent-and-synced-data), use `InteractivityCodecs`:

```java
InteractivityCodecs.writeRVec3(buf, position);
RVec3 position = InteractivityCodecs.readRVec3(buf);
```
