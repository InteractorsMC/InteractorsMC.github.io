# Rendering

A body is drawn by a `BodyRenderer`. It works in two steps, like the newer Minecraft renderers:

1. `extract`: copy what you need from the body into a render state.
2. `submit`: draw using only that state.

## Renderer

```java
public class CrateRenderer implements BodyRenderer<CrateRenderer.State> {
    public static class State {
        int hits;
        int light;
    }

    @Override
    public State createState() {
        return new State();
    }

    @Override
    public void extract(ExtractionContext context, Body body, State state) {
        state.hits = ((CrateBody) body).getHits();
        state.light = context.getPackedLight();
    }

    @Override
    public void submit(State state, RenderContext context) {
        PoseStack pose = context.lowLevel().getPoseStack();
        pose.translate(-0.5, -0.5, -0.5); // block models start at a corner, the body is centered

        Minecraft.getInstance().getBlockRenderer().renderSingleBlock(
                (state.hits < 3 ? Blocks.OAK_PLANKS : Blocks.STRIPPED_OAK_LOG).defaultBlockState(),
                pose,
                context.lowLevel().getBufferSource(),
                state.light,
                OverlayTexture.NO_OVERLAY
        );
    }
}
```

Rules:

- The pose stack in `submit` is **already** moved and rotated to the body. Draw around zero.
- If you need the position, use `context.getPose()` in `extract`. It is smoothed for the current frame, `body.getPosition()` is not.
- Take buffers from the context, not from `Minecraft`.

## Registration

This class is client only:

```java
public final class MyRenderers {
    @SubscribeEvent
    public static void onRegisterRenderers(RegisterBodyRenderersEvent event) {
        event.register(MyBodies.CRATE, new CrateRenderer());
    }
}
```

In your **client** initializer:

```java
InteractivityAPI.getInstance().getEventBus().registerListener(MyRenderers.class, false);
```

## High level and low level context

`RenderContext` has two parts:

- `lowLevel()`: pose stack, buffers and game renderer. It depends on the Minecraft version and is marked as experimental.
- `highLevel()`: a version independent API.

::: warning
The high level context is **not implemented yet**. It has no methods, so use `lowLevel()` for now.
:::
