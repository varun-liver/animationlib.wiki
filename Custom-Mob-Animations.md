# Animating a custom mob

How to make animations for a mob that your own mod adds, written in Java (for example one exported from Blockbench as
a Modded Entity model). Vanilla mobs need none of the model steps here: their bones are already hooked.

GeckoLib and Bedrock `.geo.json` models can't be animated. They use their own renderer, not `ModelPart`.

The steps:

1. [Name your bones](#1-name-your-bones)
2. [Hook your model](#2-hook-your-model)
3. [Make the animation file](#3-make-the-animation-file)
4. [Play it](#4-play-it)

## 1. Name your bones

A bone is a `ModelPart`. Its name is the string you pass to `addOrReplaceChild` in your model's layer definition:

```java
PartDefinition root = mesh.getRoot();
root.addOrReplaceChild("head", CubeListBuilder.create()..., PartPose.offset(0, 12, -6));
root.addOrReplaceChild("left_wing", CubeListBuilder.create()..., PartPose.offset(4, 8, 0));
```

This model has the bones `head` and `left_wing`. Blockbench Modded Entity exports use your group names as these
strings.

- Bones are found **by name anywhere in the part tree**, so a `left_wing` under `body` is just `left_wing`.
- Names must be **unique** in the model. If two parts share a name, only one of them is animated.
- A bone name in an animation that the model doesn't have is skipped, and a warning is logged once per entity.

The pivot of a bone is its `PartPose.offset(x, y, z)`: rotations swing around it. Blockbench's pivot box shows the same
point, with its own sign convention (see the Blockbench column in [MOB_PIVOTS.md](MOB_PIVOTS.md)).

## 2. Hook your model

animationlib applies bones in a hook on the model's `setupAnim`. It already covers `HumanoidModel` and
`QuadrupedModel` models that don't override `setupAnim`, so if your model extends one of those and doesn't override it,
**skip this step**.

For any other model, add a mixin in your own mod that runs at the end of `setupAnim`, after the mob has set its own
pose:

```java
package com.yourmod.mixin.client;

import com.animationlib.client.ModelBoneApplier;
import com.yourmod.client.DragonModel;
import net.minecraft.client.model.Model;
import net.minecraft.client.renderer.entity.state.LivingEntityRenderState;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

@Mixin(DragonModel.class)
abstract class DragonModelMixin {
    @Inject(method = "setupAnim(Lnet/minecraft/client/renderer/entity/state/LivingEntityRenderState;)V",
            at = @At("TAIL"))
    private void animate(LivingEntityRenderState state, CallbackInfo ci) {
        ModelBoneApplier.apply((Model<?>) (Object) this, state, "DragonModel");
    }
}
```

What to fill in:

| part | what it is |
|---|---|
| `DragonModel` | your model class |
| `LivingEntityRenderState` | the type inside `EntityModel<...>` in your model's `extends` line. It can be a vanilla type or your own render state class. Use the same type in the descriptor and in the parameter. |
| `Lnet/minecraft/.../LivingEntityRenderState;` | that type as a descriptor: `L`, the package with `/` instead of `.`, the class name, `;`. The method ends in `)V`. |
| `"DragonModel"` | any label. It only appears in the "bone not found" warning. |
| `DragonModelMixin` | the mixin class name. It has to be listed in your client mixins json. |

Also:

- The mixin is client-only, so it goes in the `"client"` list of your mixins json.
- `com.animationlib.client.ModelBoneApplier` must be on your client compile classpath, so animationlib needs to be a
  dependency of the client source set, not only of main.
- Copy the real `setupAnim` signature from your model. If the descriptor is wrong, the game stops at launch with a mixin
  error, which tells you what it expected.
- The hook is needed once per model class. A subclass that overrides `setupAnim` and calls `super` is fine; a subclass
  that sets its pose after `super` needs its own hook, or the animation is overwritten.

## 3. Make the animation file

Put the file in your mod's resources:

```
src/main/resources/assets/<modid>/animationlib/animations/
```

Two formats work.

### Blockbench / Bedrock `.json`

Animate in Blockbench with the same group names as the bones, then export or save the animation file:

```json
{
  "animations": {
    "dragon_roar": {
      "animation_length": 2.0,
      "loop": false,
      "bones": {
        "head": {
          "rotation": {
            "0.0": [0, 0, 0],
            "1.0": [-30, 0, 0],
            "2.0": [0, 0, 0]
          }
        },
        "left_wing": {
          "rotation": { "0.0": [0, 0, 0], "1.0": [0, 0, 60], "2.0": [0, 0, 0] },
          "position": { "0.0": [0, 0, 0], "2.0": [0, 2, 0] }
        }
      }
    }
  }
}
```

- Keyframe times are seconds. Rotations are degrees, `[x, y, z]`. Positions are pixels (16 to a block).
- Values are **changes from the bone's rest pose**, added on top of it. `[0, 0, 0]` means "the way the model stands".
- The animation's id is `<modid>:<animation name>`, lowercased: here `yourmod:dragon_roar`. One file can hold several
  animations.
- A file that is invalid is skipped and the reason is logged (`Skipping animation file ...`), so check the log if an
  animation doesn't show up.

### glTF `.glb` / `.gltf` (from Blender)

Build the rig in Blender with the same bone (node) names, animate it, and export as glTF 2.0:

- The id is the **file name**: `dragon_roar.glb` is `yourmod:dragon_roar`. File names must be lowercase with no spaces.
- All the file's actions are merged into that one animation.
- Each node's rest pose is subtracted, so only the change from rest plays. Keep each node's origin on the bone's pivot.
- Z is up in Blender. The loader converts it to the model's axes, so use the Blender column of
  [MOB_PIVOTS.md](MOB_PIVOTS.md) as a guide to where pivots go.
- Extra nodes with special names do special things: `camera` (see [Camera](#camera)), and `item`, `item_left` and
  `item_right` (see [ITEM_PIVOTS.md](ITEM_PIVOTS.md)).

## 4. Play it

### From code

Declare a handle once, then play it on any entity on the server:

```java
public final class DragonAnimations {
    public static final Animation ROAR = Animation.init("yourmod:dragon_roar");
}

DragonAnimations.ROAR.play(dragon);
```

Options chain on the handle:

| option | effect |
|---|---|
| `.cameraFollowsPlayer("bone")` | the camera looks at that bone of the entity the animation plays on |
| `.cameraFollowsEntity(entity, "bone")` | the camera looks at that bone of another entity |
| `.forceThirdPerson(true)` | switches to third person while it plays |
| `.hideInventory(true)` | blocks the inventory screen and hides the hotbar and status bars of the local player while it plays |
| `.item(...)` / `.itemNum(slot)` | shows a held item for the duration |

The same animation can be stopped with `AnimationPlayer.stop(entity)`, and `AnimationPlayer.isPlaying(entity)` tells you
whether it still plays.

`play` works on any entity, not only players, and the bones just have to exist on that entity's model.

### From a command

```
/animation play <targets> yourmod:dragon_roar
/animation play <targets> yourmod:dragon_roar thirdperson
/animation stop <targets>
```

Needs operator permission. Ids are tab-completed. A handle declared in code plays with its own options.

## Camera

A node (or bone) named `camera` isn't drawn. In a glTF file, its translation is where the camera sits, in blocks, from the
feet of the entity; the loader takes the standing eye height off. With `cameraFollowsPlayer("bone")` the camera looks at
that bone instead.

## Checklist when it doesn't move

1. Is the animation listed? `/animation play` suggests the ids it loaded. If yours is missing, read the log for
   `Skipping animation file`.
2. Is the mob's model hooked (step 2)? A model with no hook ignores every bone.
3. Does the log say a bone wasn't found? Compare the name to your `addOrReplaceChild` strings. They are case-sensitive.
4. Does something in the mob's own code set the pose after your hook? Move the hook to the end of that method.
5. Is the animation running on the same side as the render? Play it on the server, so every nearby player sees it.

I haven't tested this on a custom mob yet. The mixin example is written against the way vanilla models are hooked, so
check the `setupAnim` descriptor for your own model.
