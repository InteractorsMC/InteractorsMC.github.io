# What InteractiveMC provides

Entry point:

```java
InteractiveMCApi api = InteractiveMCApi.getInstance();
```

## Avatars

Every player has an **avatar**: a physical body made of Interactivity bodies, one for each `PlayerAvatarPart` (head, waist, shoulders, forearms, wrists, hips and shins). It follows the VR tracking and collides with the world.

```java
PlayerAvatar<?> avatar = api.getPlayerAvatarManager().getPlayerBody(player); // may be null
if (avatar != null) {
    Body rightHand = avatar.getBodyPart(PlayerAvatarPart.RIGHT_WRIST);
}
```

All avatar bodies implement `PlayerAvatarBody`, which tells you the player and the part.

## Grabbing

Players grab bodies with their hands. Nearby bodies are grabbed directly, far ones can be pulled. The `GrabManager` lets you read and control this:

```java
GrabManager grab = api.getGrabManager();

Body held = grab.getGrabbedBody(player, PlayerAvatarPart.RIGHT_WRIST);
grab.attemptRelease(serverWorld, player, PlayerAvatarPart.RIGHT_WRIST); // on the physics thread
```

## Events

| Event | When | Can cancel |
| --- | --- | --- |
| `GrabEvent` | Before a body is grabbed | Yes, and you can change the grab point |
| `GrabReleaseEvent` | Before a held body is released | Yes, the body stays in the hand |
| `RemotePullStartEvent` | Before a far body is pulled | Yes |
| `TriggerStateUpdateEvent` | The trigger changes while holding a body | No |

All of them have `getBody()` (the grabbed body), `getPlayer()` and `getBodyPart()`. See [Supporting InteractiveMC](./support) for examples.

## Custom providers

You can replace the avatar (`PlayerAvatarProvider`, with a priority above 1000 to win over the default one) or add support for another VR mod (`VRProvider`). Both are loaded with Java's `ServiceLoader`.

For an example, see the [Visor provider](https://github.com/InteractorsMC/InteractiveMC/blob/master/common/src/main/java/org/clwn/interactivemc/core/vr/provider/visor/VisorProvider.java).
