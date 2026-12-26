# Constraints tutorial

A constraint connects two bodies, or a body and the world. They are Jolt constraints, managed by the `ConstraintManager` of a server or integrated world.

## Create a hinge

```java
ConstraintManager constraints = serverWorld.getConstraintManager();
RVec3 pivot = new RVec3(0, 100, 0);

Constraint<HingeConstraint> hinge = constraints.createConstraint(
        door,
        null, // null = attach to the world
        ConstraintType.HINGE,
        settings -> {
            settings.setSpace(EConstraintSpace.WorldSpace);
            settings.setPoint1(pivot);
            settings.setPoint2(pivot);
            settings.setHingeAxis1(0f, 1f, 0f);
            settings.setHingeAxis2(0f, 1f, 0f);
            settings.setNormalAxis1(1f, 0f, 0f);
            settings.setNormalAxis2(1f, 0f, 0f);
        }
);
```

The settings are normal Jolt settings, already filled with Jolt defaults. Interactivity closes them for you.

Creation is queued, so the returned handle is `PENDING` at first. You can create it right after `spawnBody`, because queued tasks run in order.

With `EConstraintSpace.WorldSpace`, points are converted using the poses the bodies have at the moment of creation. With `EConstraintSpace.LocalToBodyCom`, they are relative to the center of mass of each body.

## Types

`ConstraintType` has `FIXED`, `POINT`, `HINGE`, `SLIDER`, `DISTANCE`, `CONE`, `SWING_TWIST` and `SIX_DOF`. See the [Jolt docs](https://jrouwe.github.io/JoltPhysics/#constraints) for what each one does.

## Change it later

`modify` runs your code on the physics thread and wakes the bodies up. This turns the hinge into a motor:

```java
hinge.modify(joint -> {
    joint.setMotorState(EMotorState.Velocity);
    joint.setTargetAngularVelocity(2f);
});
```

If you need such settings from the start, pass a second lambda to `createConstraint`. It gets the created constraint before it is added:

```java
constraints.createConstraint(door, null, ConstraintType.HINGE,
        settings -> { /* as above */ },
        joint -> joint.setMaxFrictionTorque(5f));
```

## Remove it

```java
constraints.removeConstraint(hinge);
```

Constraints are also removed when one of their bodies is removed.

## Finding constraints

Do this on the physics thread:

```java
constraints.getConstraint(hinge.getUuid());
constraints.forEachConstraint(door, constraint -> { });
```

## Saving

Constraints are saved together with their bodies, if those bodies have `PersistenceBehavior`. A constraint to a body that is not saved is not saved either. You do not need any extra code.

## Testing in game

```
/interactivity constraint chain hinge interactivity:block ~ ~10 ~ 5
```
