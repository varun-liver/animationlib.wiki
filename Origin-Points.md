# Mob pivot points

The pivot (rotation origin) of every bone of every mob model, from the baked model layers of Minecraft 26.3.
Bones are the same ones as in [MOB_BONE_NAMES.md](MOB_BONE_NAMES.md). Only the default model of each class is
listed; variants (baby, no-hat, poses) have their own pivots, and are named under each class.

## Columns

All values are in model pixels (16 to a block) unless noted. The feet are at `y = 24` in every model.

- **class pivot** is the part's `PartPose.offset(x, y, z)` in the Java model class: relative to its parent
  bone, with y pointing down. This is what `ModelPart.x/y/z` hold.
- **class rotation** is the part's `PartPose` rotation in degrees (`xRot, yRot, zRot`) when it isn't zero.
  Some bones are built rotated (e.g. the pig's `body` is turned 90 degrees).
- **Blockbench pivot** is the bone's origin as the Blockbench Java/Modded Entity format shows it: absolute, y
  up from the feet, x mirrored: `(-sum x, 24 - sum y, sum z)`, where each sum adds the offsets of the bone and
  all its parents, ignoring rotations (Blockbench keeps child origins in their parent's unrotated space).
  In that format a rotation is `(-xRot, -yRot, zRot)`. If your Blockbench shows x un-mirrored, flip the sign.
- **Blender pivot** is where the pivot really sits in the rest pose, with every parent's rotation applied, in
  **blocks**, using Blender's own axes (Z up, as exported to glTF by the standard exporter, which animationlib's
  loader maps back to model space): `(x / 16, z / 16, (24 - y) / 16)` of the model-space position. A mob faces
  Blender's -Y.
- **parent** `root` means the model's unnamed root node, which is where the model's own origin sits. A `root` row
  is only listed when the model puts a pose on it.


## `player.Player` (12 bones)

The slim (Alex) model, `player_slim`, has the same pivots; only the arm boxes are narrower.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `right_sleeve` | `right_arm` | 0, 0, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 1.9, 12, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_pants` | `left_leg` | 0, 0, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `left_sleeve` | `left_arm` | 0, 0, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -1.9, 12, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `right_pants` | `right_leg` | 0, 0, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `jacket` | `body` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `monster.cubemob.SulfurCube` (1 bones)

Variants with their own pivots: `sulfur_cube_small`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `cube` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `animal.frog.Tadpole` (2 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `tail` | `root` | 0, 22, 0 | — | 0, 2, 0 | 0, 0, 0.125 |
| `body` | `root` | 0, 22, -3 | — | 0, 2, -3 | 0, -0.1875, 0.125 |

## `monster.Shulker` (3 bones)

Variants with their own pivots: `shulker_box`, `shulker_bullet`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 12, 0 | — | 0, 12, 0 | 0, 0, 0.75 |
| `lid` | `root` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |
| `base` | `root` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |

## `monster.Endermite` (4 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `segment2` | `root` | 0, 21, 3 | — | 0, 3, 3 | 0, 0.1875, 0.1875 |
| `segment1` | `root` | 0, 20, 0 | — | 0, 4, 0 | 0, 0, 0.25 |
| `segment0` | `root` | 0, 21, -3.5 | — | 0, 3, -3.5 | 0, -0.2188, 0.1875 |
| `segment3` | `root` | 0, 22, 4 | — | 0, 2, 4 | 0, 0.25, 0.125 |

## `monster.cubemob.Slime` (4 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `right_eye` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `mouth` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `left_eye` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `cube` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `animal.golem.SnowGolem` (5 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 4, 0 | — | 0, 20, 0 | 0, 0, 1.25 |
| `right_arm` | `root` | -5, 6, -1 | 0, 180, -57.3 | 5, 18, -1 | -0.3125, -0.0625, 1.125 |
| `upper_body` | `root` | 0, 13, 0 | — | 0, 11, 0 | 0, 0, 0.6875 |
| `left_arm` | `root` | 5, 6, 1 | 0, 0, 57.3 | -5, 18, 1 | 0.3125, 0.0625, 1.125 |
| `lower_body` | `root` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |

## `animal.fish.TropicalFish` (5 bones)

`tropical_fish_small`

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `left_fin` | `root` | 1, 22.5, 0 | 0, -45, 0 | -1, 1.5, 0 | 0.0625, 0, 0.0938 |
| `top_fin` | `root` | 0, 20.5, -3 | — | 0, 3.5, -3 | 0, -0.1875, 0.2188 |
| `tail` | `root` | 0, 22, 3 | — | 0, 2, 3 | 0, 0.1875, 0.125 |
| `right_fin` | `root` | -1, 22.5, 0 | 0, 45, 0 | 1, 1.5, 0 | -0.0625, 0, 0.0938 |
| `body` | `root` | 0, 22, 0 | — | 0, 2, 0 | 0, 0, 0.125 |

`tropical_fish_large`

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `left_fin` | `root` | 1, 20, 0 | 0, -45, 0 | -1, 4, 0 | 0.0625, 0, 0.25 |
| `top_fin` | `root` | 0, 16, -3 | — | 0, 8, -3 | 0, -0.1875, 0.5 |
| `tail` | `root` | 0, 19, 3 | — | 0, 5, 3 | 0, 0.1875, 0.3125 |
| `right_fin` | `root` | -1, 20, 0 | 0, 45, 0 | 1, 4, 0 | -0.0625, 0, 0.25 |
| `body` | `root` | 0, 19, 0 | — | 0, 5, 0 | 0, 0, 0.3125 |
| `bottom_fin` | `root` | 0, 22, -3 | — | 0, 2, -3 | 0, -0.1875, 0.125 |

## `animal.cow.Cow` (6 bones)

Variants with their own pivots: `cow_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 4, -8 | — | 0, 20, -8 | 0, -0.5, 1.25 |
| `right_front_leg` | `root` | -4, 12, -5 | — | 4, 12, -5 | -0.25, -0.3125, 0.75 |
| `right_hind_leg` | `root` | -4, 12, 7 | — | 4, 12, 7 | -0.25, 0.4375, 0.75 |
| `left_hind_leg` | `root` | 4, 12, 7 | — | -4, 12, 7 | 0.25, 0.4375, 0.75 |
| `body` | `root` | 0, 5, 2 | 90, 0, 0 | 0, 19, 2 | 0, 0.125, 1.1875 |
| `left_front_leg` | `root` | 4, 12, -5 | — | -4, 12, -5 | 0.25, -0.3125, 0.75 |

## `animal.cow.MushroomCow` (6 bones)

Variants with their own pivots: `mooshroom_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 4, -8 | — | 0, 20, -8 | 0, -0.5, 1.25 |
| `right_front_leg` | `root` | -4, 12, -5 | — | 4, 12, -5 | -0.25, -0.3125, 0.75 |
| `right_hind_leg` | `root` | -4, 12, 7 | — | 4, 12, 7 | -0.25, 0.4375, 0.75 |
| `left_hind_leg` | `root` | 4, 12, 7 | — | -4, 12, 7 | 0.25, 0.4375, 0.75 |
| `body` | `root` | 0, 5, 2 | 90, 0, 0 | 0, 19, 2 | 0, 0.125, 1.1875 |
| `left_front_leg` | `root` | 4, 12, -5 | — | -4, 12, -5 | 0.25, -0.3125, 0.75 |

## `animal.golem.CopperGolem` (6 bones)

Variants with their own pivots: `copper_golem_running`, `copper_golem_sitting`, `copper_golem_star`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |
| `left_leg` | `root` | 0, -5, 0 | — | 0, 5, 0 | 0, 0, 0.3125 |
| `right_leg` | `root` | 0, -5, 0 | — | 0, 5, 0 | 0, 0, 0.3125 |
| `body` | `root` | 0, -5, 0 | — | 0, 5, 0 | 0, 0, 0.3125 |
| `head` | `body` | 0, -6, 0 | — | 0, 11, 0 | 0, 0, 0.6875 |
| `right_arm` | `body` | -4, -6, 0 | — | 4, 11, 0 | -0.25, 0, 0.6875 |
| `left_arm` | `body` | 4, -6, 0 | — | -4, 11, 0 | 0.25, 0, 0.6875 |

## `monster.Creeper` (6 bones)

Variants with their own pivots: `creeper_head`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 6, 0 | — | 0, 18, 0 | 0, 0, 1.125 |
| `right_front_leg` | `root` | -2, 18, -4 | — | 2, 6, -4 | -0.125, -0.25, 0.375 |
| `right_hind_leg` | `root` | -2, 18, 4 | — | 2, 6, 4 | -0.125, 0.25, 0.375 |
| `left_hind_leg` | `root` | 2, 18, 4 | — | -2, 6, 4 | 0.125, 0.25, 0.375 |
| `body` | `root` | 0, 6, 0 | — | 0, 18, 0 | 0, 0, 1.125 |
| `left_front_leg` | `root` | 2, 18, -4 | — | -2, 6, -4 | 0.125, -0.25, 0.375 |

## `animal.golem.IronGolem` (6 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, -7, -2 | — | 0, 31, -2 | 0, -0.125, 1.9375 |
| `right_arm` | `root` | 0, -7, 0 | — | 0, 31, 0 | 0, 0, 1.9375 |
| `left_leg` | `root` | 5, 11, 0 | — | -5, 13, 0 | 0.3125, 0, 0.8125 |
| `left_arm` | `root` | 0, -7, 0 | — | 0, 31, 0 | 0, 0, 1.9375 |
| `right_leg` | `root` | -4, 11, 0 | — | 4, 13, 0 | -0.25, 0, 0.8125 |
| `body` | `root` | 0, -7, 0 | — | 0, 31, 0 | 0, 0, 1.9375 |

## `animal.nautilus.Nautilus` (6 bones)

Variants with their own pivots: `nautilus_armor`, `nautilus_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | `root` | 0, 29, -6 | — | 0, -5, -6 | 0, -0.375, -0.3125 |
| `shell` | `root` | 0, -13, 5 | — | 0, 8, -1 | 0, -0.0625, 0.5 |
| `body` | `root` | 0, -8.5, 12.3 | — | 0, 3.5, 6.3 | 0, 0.3937, 0.2188 |
| `lower_mouth` | `body` | 0, 1.49, 7 | — | 0, 2.01, 13.3 | 0, 0.8313, 0.1256 |
| `upper_mouth` | `body` | 0, -2.51, 7 | — | 0, 6.01, 13.3 | 0, 0.8313, 0.3756 |
| `inner_mouth` | `body` | 0, -0.51, 7.5 | — | 0, 4.01, 13.8 | 0, 0.8625, 0.2506 |

## `animal.nautilus.ZombieNautilus` (6 bones)

Variants with their own pivots: `zombie_nautilus_coral`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | `root` | 0, 29, -6 | — | 0, -5, -6 | 0, -0.375, -0.3125 |
| `shell` | `root` | 0, -13, 5 | — | 0, 8, -1 | 0, -0.0625, 0.5 |
| `body` | `root` | 0, -8.5, 12.3 | — | 0, 3.5, 6.3 | 0, 0.3937, 0.2188 |
| `lower_mouth` | `body` | 0, 1.49, 7 | — | 0, 2.01, 13.3 | 0, 0.8313, 0.1256 |
| `upper_mouth` | `body` | 0, -2.51, 7 | — | 0, 6.01, 13.3 | 0, 0.8313, 0.3756 |
| `inner_mouth` | `body` | 0, -0.51, 7.5 | — | 0, 4.01, 13.8 | 0, 0.8625, 0.2506 |

## `animal.panda.Panda` (6 bones)

Variants with their own pivots: `panda_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 11.5, -17 | — | 0, 12.5, -17 | 0, -1.0625, 0.7812 |
| `right_front_leg` | `root` | -5.5, 15, -9 | — | 5.5, 9, -9 | -0.3438, -0.5625, 0.5625 |
| `right_hind_leg` | `root` | -5.5, 15, 9 | — | 5.5, 9, 9 | -0.3438, 0.5625, 0.5625 |
| `left_hind_leg` | `root` | 5.5, 15, 9 | — | -5.5, 9, 9 | 0.3438, 0.5625, 0.5625 |
| `body` | `root` | 0, 10, 0 | 90, 0, 0 | 0, 14, 0 | 0, 0, 0.875 |
| `left_front_leg` | `root` | 5.5, 15, -9 | — | -5.5, 9, -9 | 0.3438, -0.5625, 0.5625 |

## `animal.pig.Pig` (6 bones)

Variants with their own pivots: `pig_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 12, -6 | — | 0, 12, -6 | 0, -0.375, 0.75 |
| `right_front_leg` | `root` | -3, 18, -5 | — | 3, 6, -5 | -0.1875, -0.3125, 0.375 |
| `right_hind_leg` | `root` | -3, 18, 7 | — | 3, 6, 7 | -0.1875, 0.4375, 0.375 |
| `left_hind_leg` | `root` | 3, 18, 7 | — | -3, 6, 7 | 0.1875, 0.4375, 0.375 |
| `body` | `root` | 0, 11, 2 | 90, 0, 0 | 0, 13, 2 | 0, 0.125, 0.8125 |
| `left_front_leg` | `root` | 3, 18, -5 | — | -3, 6, -5 | 0.1875, -0.3125, 0.375 |

## `animal.polarbear.PolarBear` (6 bones)

Variants with their own pivots: `polar_bear_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, -4.803, 0 | — | 0, 28.803, 0 | 0, 0, 1.8002 |
| `head` | `root` | 0, 10, -16 | — | 0, 18.803, -16 | 0, -1.2, 1.0502 |
| `right_front_leg` | `root` | -3.5, 14, -8 | — | 3.5, 14.803, -8 | -0.2625, -0.6, 0.7502 |
| `right_hind_leg` | `root` | -4.5, 14, 6 | — | 4.5, 14.803, 6 | -0.3375, 0.45, 0.7502 |
| `left_hind_leg` | `root` | 4.5, 14, 6 | — | -4.5, 14.803, 6 | 0.3375, 0.45, 0.7502 |
| `body` | `root` | -2, 9, 12 | 90, 0, 0 | 2, 19.803, 12 | -0.15, 0.9, 1.1252 |
| `left_front_leg` | `root` | 3.5, 14, -8 | — | -3.5, 14.803, -8 | 0.2625, -0.6, 0.7502 |

## `animal.sheep.Sheep` (6 bones)

Variants with their own pivots: `sheep_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 6, -8 | — | 0, 18, -8 | 0, -0.5, 1.125 |
| `right_front_leg` | `root` | -3, 12, -5 | — | 3, 12, -5 | -0.1875, -0.3125, 0.75 |
| `right_hind_leg` | `root` | -3, 12, 7 | — | 3, 12, 7 | -0.1875, 0.4375, 0.75 |
| `left_hind_leg` | `root` | 3, 12, 7 | — | -3, 12, 7 | 0.1875, 0.4375, 0.75 |
| `body` | `root` | 0, 5, 2 | 90, 0, 0 | 0, 19, 2 | 0, 0.125, 1.1875 |
| `left_front_leg` | `root` | 3, 12, -5 | — | -3, 12, -5 | 0.1875, -0.3125, 0.75 |

## `boss.wither.WitherBoss` (6 bones)

Variants with their own pivots: `wither_skull`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `shoulders` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `ribcage` | `root` | -2, 6.9, -0.5 | 11.7, 0, 0 | 2, 17.1, -0.5 | -0.125, -0.0312, 1.0688 |
| `tail` | `root` | -2, 16.692, 1.527 | 47.7, 0, 0 | 2, 7.308, 1.527 | -0.125, 0.0954, 0.4567 |
| `left_head` | `root` | 10, 4, 0 | — | -10, 20, 0 | 0.625, 0, 1.25 |
| `right_head` | `root` | -8, 4, 0 | — | 8, 20, 0 | -0.5, 0, 1.25 |
| `center_head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `animal.fish.Pufferfish` (6 bones)

`pufferfish_small`

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `right_eye` | `root` | 0, 20, 0 | — | 0, 4, 0 | 0, 0, 0.25 |
| `left_fin` | `root` | 1.5, 22, -1.5 | — | -1.5, 2, -1.5 | 0.0938, -0.0938, 0.125 |
| `right_fin` | `root` | -1.5, 22, -1.5 | — | 1.5, 2, -1.5 | -0.0938, -0.0938, 0.125 |
| `left_eye` | `root` | 0, 20, 0 | — | 0, 4, 0 | 0, 0, 0.25 |
| `body` | `root` | 0, 23, 0 | — | 0, 1, 0 | 0, 0, 0.0625 |
| `back_fin` | `root` | 0, 22, 1.5 | — | 0, 2, 1.5 | 0, 0.0938, 0.125 |

`pufferfish_medium`

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `left_blue_fin` | `root` | 2.5, 18, -1.5 | — | -2.5, 6, -1.5 | 0.1562, -0.0938, 0.375 |
| `top_back_fin` | `root` | 0, 17, 2.5 | -45, 0, 0 | 0, 7, 2.5 | 0, 0.1562, 0.4375 |
| `left_back_fin` | `root` | 2.5, 22, 2.5 | 0, -45, 0 | -2.5, 2, 2.5 | 0.1562, 0.1562, 0.125 |
| `left_front_fin` | `root` | 2.5, 22, -2.5 | 0, 45, 0 | -2.5, 2, -2.5 | 0.1562, -0.1562, 0.125 |
| `bottom_front_fin` | `root` | 0, 22, -2.5 | -45, 0, 0 | 0, 2, -2.5 | 0, -0.1562, 0.125 |
| `right_front_fin` | `root` | -2.5, 22, -2.5 | 0, -45, 0 | 2.5, 2, -2.5 | -0.1562, -0.1562, 0.125 |
| `right_back_fin` | `root` | -2.5, 22, 2.5 | 0, 45, 0 | 2.5, 2, 2.5 | -0.1562, 0.1562, 0.125 |
| `body` | `root` | 0, 22, 0 | — | 0, 2, 0 | 0, 0, 0.125 |
| `top_front_fin` | `root` | 0, 17, -2.5 | 45, 0, 0 | 0, 7, -2.5 | 0, -0.1562, 0.4375 |
| `bottom_back_fin` | `root` | -2.5, 22, 2.5 | 45, 0, 0 | 2.5, 2, 2.5 | -0.1562, 0.1562, 0.125 |
| `right_blue_fin` | `root` | -2.5, 18, -1.5 | — | 2.5, 6, -1.5 | -0.1562, -0.0938, 0.375 |

`pufferfish_big`

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `left_blue_fin` | `root` | 4, 15, -2 | — | -4, 9, -2 | 0.25, -0.125, 0.5625 |
| `top_back_fin` | `root` | 0, 14, 4 | -45, 0, 0 | 0, 10, 4 | 0, 0.25, 0.625 |
| `top_middle_fin` | `root` | 0, 14, 0 | — | 0, 10, 0 | 0, 0, 0.625 |
| `bottom_front_fin` | `root` | 0, 22, -4 | -45, 0, 0 | 0, 2, -4 | 0, -0.25, 0.125 |
| `right_front_fin` | `root` | -4, 22, -4 | 0, -45, 0 | 4, 2, -4 | -0.25, -0.25, 0.125 |
| `body` | `root` | 0, 22, 0 | — | 0, 2, 0 | 0, 0, 0.125 |
| `bottom_back_fin` | `root` | 0, 22, 4 | 45, 0, 0 | 0, 2, 4 | 0, 0.25, 0.125 |
| `right_blue_fin` | `root` | -4, 15, -2 | — | 4, 9, -2 | -0.25, -0.125, 0.5625 |
| `left_front_fin` | `root` | 4, 22, -4 | 0, 45, 0 | -4, 2, -4 | 0.25, -0.25, 0.125 |
| `bottom_middle_fin` | `root` | 0, 22, 0 | — | 0, 2, 0 | 0, 0, 0.125 |
| `left_back_fin` | `root` | 4, 22, 4 | 0, -45, 0 | -4, 2, 4 | 0.25, 0.25, 0.125 |
| `right_back_fin` | `root` | -4, 22, 4 | 0, 45, 0 | 4, 2, 4 | -0.25, 0.25, 0.125 |
| `top_front_fin` | `root` | 0, 14, -4 | 45, 0, 0 | 0, 10, -4 | 0, -0.25, 0.625 |

## `animal.allay.Allay` (7 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | `root` | 0, 23.5, 0 | — | 0, 0.5, 0 | 0, 0, 0.0312 |
| `head` | `root` | 0, -3.99, 0 | — | 0, 4.49, 0 | 0, 0, 0.2806 |
| `body` | `root` | 0, -4, 0 | — | 0, 4.5, 0 | 0, 0, 0.2812 |
| `right_arm` | `body` | -1.75, 0.5, 0 | — | 1.75, 4, 0 | -0.1094, 0, 0.25 |
| `left_arm` | `body` | 1.75, 0.5, 0 | — | -1.75, 4, 0 | 0.1094, 0, 0.25 |
| `right_wing` | `body` | -0.5, 0, 0.6 | — | 0.5, 4.5, 0.6 | -0.0312, 0.0375, 0.2812 |
| `left_wing` | `body` | 0.5, 0, 0.6 | — | -0.5, 4.5, 0.6 | 0.0312, 0.0375, 0.2812 |

## `animal.fish.Cod` (7 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 22, 0 | — | 0, 2, 0 | 0, 0, 0.125 |
| `nose` | `root` | 0, 22, -3 | — | 0, 2, -3 | 0, -0.1875, 0.125 |
| `left_fin` | `root` | 1, 23, 0 | 0, 0, 45 | -1, 1, 0 | 0.0625, 0, 0.0625 |
| `top_fin` | `root` | 0, 20, 0 | — | 0, 4, 0 | 0, 0, 0.25 |
| `right_fin` | `root` | -1, 23, 0 | 0, 0, -45 | 1, 1, 0 | -0.0625, 0, 0.0625 |
| `body` | `root` | 0, 22, 0 | — | 0, 2, 0 | 0, 0, 0.125 |
| `tail_fin` | `root` | 0, 22, 7 | — | 0, 2, 7 | 0, 0.4375, 0.125 |

## `monster.Enderman` (7 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, -13, 0 | — | 0, 37, 0 | 0, 0, 2.3125 |
| `hat` | `head` | 0, 0, 0 | — | 0, 37, 0 | 0, 0, 2.3125 |
| `right_arm` | `root` | -5, -12, 0 | — | 5, 36, 0 | -0.3125, 0, 2.25 |
| `left_leg` | `root` | 2, -5, 0 | — | -2, 29, 0 | 0.125, 0, 1.8125 |
| `left_arm` | `root` | 5, -12, 0 | — | -5, 36, 0 | 0.3125, 0, 2.25 |
| `right_leg` | `root` | -2, -5, 0 | — | 2, 29, 0 | -0.125, 0, 1.8125 |
| `body` | `root` | 0, -14, 0 | — | 0, 38, 0 | 0, 0, 2.375 |

## `monster.Giant` (7 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, -120.08, 0 | — | 0, 144.08, 0 | 0, 0, 9.005 |
| `head` | `root` | 0, 0, 0 | — | 0, 144.08, 0 | 0, 0, 9.005 |
| `hat` | `head` | 0, 0, 0 | — | 0, 144.08, 0 | 0, 0, 9.005 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 142.08, 0 | -1.875, 0, 8.255 |
| `left_leg` | `root` | 1.9, 12, 0 | — | -1.9, 132.08, 0 | 0.7125, 0, 4.505 |
| `body` | `root` | 0, 0, 0 | — | 0, 144.08, 0 | 0, 0, 9.005 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 142.08, 0 | 1.875, 0, 8.255 |
| `right_leg` | `root` | -1.9, 12, 0 | — | 1.9, 132.08, 0 | -0.7125, 0, 4.505 |

## `monster.skeleton.Parched` (7 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_arm` | `root` | -5.5, 2, 0 | — | 5.5, 22, 0 | -0.3438, 0, 1.375 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 12, 0 | 0.125, 0, 0.75 |
| `left_arm` | `root` | 5.5, 2, 0 | — | -5.5, 22, 0 | 0.3438, 0, 1.375 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 12, 0 | -0.125, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `monster.skeleton.Skeleton` (7 bones)

Variants with their own pivots: `skeleton_skull`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 12, 0 | 0.125, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 12, 0 | -0.125, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `monster.skeleton.Stray` (7 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 12, 0 | 0.125, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 12, 0 | -0.125, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `animal.turtle.Turtle` (7 bones)

Variants with their own pivots: `turtle_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 19, -10 | — | 0, 5, -10 | 0, -0.625, 0.3125 |
| `right_front_leg` | `root` | -5, 21, -4 | — | 5, 3, -4 | -0.3125, -0.25, 0.1875 |
| `right_hind_leg` | `root` | -3.5, 22, 11 | — | 3.5, 2, 11 | -0.2188, 0.6875, 0.125 |
| `egg_belly` | `root` | 0, 11, -10 | 90, 0, 0 | 0, 13, -10 | 0, -0.625, 0.8125 |
| `left_hind_leg` | `root` | 3.5, 22, 11 | — | -3.5, 2, 11 | 0.2188, 0.6875, 0.125 |
| `body` | `root` | 0, 11, -10 | 90, 0, 0 | 0, 13, -10 | 0, -0.625, 0.8125 |
| `left_front_leg` | `root` | 5, 21, -4 | — | -5, 3, -4 | 0.3125, -0.25, 0.1875 |

## `monster.Vex` (7 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | `root` | 0, -2.5, 0 | — | 0, 26.5, 0 | 0, 0, 1.6562 |
| `head` | `root` | 0, 20, 0 | — | 0, 6.5, 0 | 0, 0, 0.4062 |
| `body` | `root` | 0, 20, 0 | — | 0, 6.5, 0 | 0, 0, 0.4062 |
| `right_arm` | `body` | -1.75, 0.25, 0 | — | 1.75, 6.25, 0 | -0.1094, 0, 0.3906 |
| `left_arm` | `body` | 1.75, 0.25, 0 | — | -1.75, 6.25, 0 | 0.1094, 0, 0.3906 |
| `right_wing` | `body` | -0.5, 1, 1 | — | 0.5, 5.5, 1 | -0.0312, 0.0625, 0.3438 |
| `left_wing` | `body` | 0.5, 1, 1 | — | -0.5, 5.5, 1 | 0.0312, 0.0625, 0.3438 |

## `monster.skeleton.WitherSkeleton` (7 bones)

Variants with their own pivots: `wither_skeleton_skull`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, -4.803, 0 | — | 0, 28.803, 0 | 0, 0, 1.8002 |
| `head` | `root` | 0, 0, 0 | — | 0, 28.803, 0 | 0, 0, 1.8002 |
| `hat` | `head` | 0, 0, 0 | — | 0, 28.803, 0 | 0, 0, 1.8002 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 26.803, 0 | -0.375, 0, 1.6502 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 16.803, 0 | 0.15, 0, 0.9002 |
| `body` | `root` | 0, 0, 0 | — | 0, 28.803, 0 | 0, 0, 1.8002 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 26.803, 0 | 0.375, 0, 1.6502 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 16.803, 0 | -0.15, 0, 0.9002 |

## `monster.zombie.Zombie` (7 bones)

Variants with their own pivots: `zombie_baby`, `zombie_head`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 1.9, 12, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -1.9, 12, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `monster.zombie.Husk` (7 bones)

Variants with their own pivots: `husk_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, -1.501, 0 | — | 0, 25.501, 0 | 0, 0, 1.5938 |
| `head` | `root` | 0, 0, 0 | — | 0, 25.501, 0 | 0, 0, 1.5938 |
| `hat` | `head` | 0, 0, 0 | — | 0, 25.501, 0 | 0, 0, 1.5938 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 23.501, 0 | -0.332, 0, 1.461 |
| `left_leg` | `root` | 1.9, 12, 0 | — | -1.9, 13.501, 0 | 0.1262, 0, 0.7969 |
| `body` | `root` | 0, 0, 0 | — | 0, 25.501, 0 | 0, 0, 1.5938 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 23.501, 0 | 0.332, 0, 1.461 |
| `right_leg` | `root` | -1.9, 12, 0 | — | 1.9, 13.501, 0 | -0.1262, 0, 0.7969 |

## `monster.zombie.Drowned` (7 bones)

Variants with their own pivots: `drowned_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 1.9, 12, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -1.9, 12, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `animal.feline.Cat` (8 bones)

Variants with their own pivots: `cat_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 4.803, 0 | — | 0, 19.197, 0 | 0, 0, 1.1998 |
| `head` | `root` | 0, 15, -9 | — | 0, 4.197, -9 | 0, -0.45, 0.4498 |
| `tail1` | `root` | 0, 15, 8 | 51.6, 0, 0 | 0, 4.197, 8 | 0, 0.4, 0.4498 |
| `right_front_leg` | `root` | -1.2, 14.1, -5 | — | 1.2, 5.097, -5 | -0.06, -0.25, 0.4948 |
| `tail2` | `root` | 0, 20, 14 | — | 0, -0.803, 14 | 0, 0.7, 0.1998 |
| `right_hind_leg` | `root` | -1.1, 18, 5 | — | 1.1, 1.197, 5 | -0.055, 0.25, 0.2998 |
| `left_hind_leg` | `root` | 1.1, 18, 5 | — | -1.1, 1.197, 5 | 0.055, 0.25, 0.2998 |
| `body` | `root` | 0, 12, -10 | 90, 0, 0 | 0, 7.197, -10 | 0, -0.5, 0.5998 |
| `left_front_leg` | `root` | 1.2, 14.1, -5 | — | -1.2, 5.097, -5 | 0.06, -0.25, 0.4948 |

## `animal.chicken.Chicken` (8 bones)

Variants with their own pivots: `chicken_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 15, -4 | — | 0, 9, -4 | 0, -0.25, 0.5625 |
| `beak` | `head` | 0, 0, 0 | — | 0, 9, -4 | 0, -0.25, 0.5625 |
| `red_thing` | `head` | 0, 0, 0 | — | 0, 9, -4 | 0, -0.25, 0.5625 |
| `left_leg` | `root` | 1, 19, 1 | — | -1, 5, 1 | 0.0625, 0.0625, 0.3125 |
| `right_leg` | `root` | -2, 19, 1 | — | 2, 5, 1 | -0.125, 0.0625, 0.3125 |
| `right_wing` | `root` | -4, 13, 0 | — | 4, 11, 0 | -0.25, 0, 0.6875 |
| `left_wing` | `root` | 4, 13, 0 | — | -4, 11, 0 | 0.25, 0, 0.6875 |
| `body` | `root` | 0, 16, 0 | 90, 0, 0 | 0, 8, 0 | 0, 0, 0.5 |

## `monster.creaking.Creaking` (8 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | `root` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |
| `upper_body` | `root` | -1, -19, 0 | — | 1, 19, 0 | -0.0625, 0, 1.1875 |
| `head` | `upper_body` | -3, -11, 0 | — | 4, 30, 0 | -0.25, 0, 1.875 |
| `right_arm` | `upper_body` | -7, -9.5, 1.5 | — | 8, 28.5, 1.5 | -0.5, 0.0938, 1.7812 |
| `left_arm` | `upper_body` | 6, -9, 0.5 | — | -5, 28, 0.5 | 0.3125, 0.0312, 1.75 |
| `body` | `upper_body` | 0, -7, 1 | — | 1, 26, 1 | -0.0625, 0.0625, 1.625 |
| `left_leg` | `root` | 1.5, -16, 0.5 | — | -1.5, 16, 0.5 | 0.0938, 0.0312, 1 |
| `right_leg` | `root` | -1, -17.5, 0.5 | — | 1, 17.5, 0.5 | -0.0625, 0.0312, 1.0938 |

## `animal.dolphin.Dolphin` (8 bones)

Variants with their own pivots: `dolphin_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `body` | `root` | 0, 22, -5 | — | 0, 2, -5 | 0, -0.3125, 0.125 |
| `head` | `body` | 0, -4, -3 | — | 0, 6, -8 | 0, -0.5, 0.375 |
| `nose` | `head` | 0, 0, 0 | — | 0, 6, -8 | 0, -0.5, 0.375 |
| `left_fin` | `body` | 2, -2, 4 | 60, 0, 120 | -2, 4, -1 | 0.125, -0.0625, 0.25 |
| `right_fin` | `body` | -2, -2, 4 | 60, 0, -120 | 2, 4, -1 | -0.125, -0.0625, 0.25 |
| `tail` | `body` | 0, -2.5, 11 | -6, 0, 0 | 0, 4.5, 6 | 0, 0.375, 0.2812 |
| `tail_fin` | `tail` | 0, 0, 9 | — | 0, 4.5, 15 | 0, 0.9344, 0.2225 |
| `back_fin` | `body` | 0, 0, 0 | 60, 0, 0 | 0, 2, -5 | 0, -0.3125, 0.125 |

## `animal.equine.Llama` (8 bones)

Variants with their own pivots: `llama_baby`, `llama_spit`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 7, -6 | — | 0, 17, -6 | 0, -0.375, 1.0625 |
| `right_front_leg` | `root` | -3.5, 10, -5 | — | 3.5, 14, -5 | -0.2188, -0.3125, 0.875 |
| `right_hind_leg` | `root` | -3.5, 10, 6 | — | 3.5, 14, 6 | -0.2188, 0.375, 0.875 |
| `right_chest` | `root` | -8.5, 3, 3 | 0, 90, 0 | 8.5, 21, 3 | -0.5312, 0.1875, 1.3125 |
| `left_hind_leg` | `root` | 3.5, 10, 6 | — | -3.5, 14, 6 | 0.2188, 0.375, 0.875 |
| `body` | `root` | 0, 5, 2 | 90, 0, 0 | 0, 19, 2 | 0, 0.125, 1.1875 |
| `left_front_leg` | `root` | 3.5, 10, -5 | — | -3.5, 14, -5 | 0.2188, -0.3125, 0.875 |
| `left_chest` | `root` | 5.5, 3, 3 | 0, 90, 0 | -5.5, 21, 3 | 0.3438, 0.1875, 1.3125 |

## `animal.feline.Ocelot` (8 bones)

Variants with their own pivots: `ocelot_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 15, -9 | — | 0, 9, -9 | 0, -0.5625, 0.5625 |
| `tail1` | `root` | 0, 15, 8 | 51.6, 0, 0 | 0, 9, 8 | 0, 0.5, 0.5625 |
| `right_front_leg` | `root` | -1.2, 14.1, -5 | — | 1.2, 9.9, -5 | -0.075, -0.3125, 0.6188 |
| `tail2` | `root` | 0, 20, 14 | — | 0, 4, 14 | 0, 0.875, 0.25 |
| `right_hind_leg` | `root` | -1.1, 18, 5 | — | 1.1, 6, 5 | -0.0688, 0.3125, 0.375 |
| `left_hind_leg` | `root` | 1.1, 18, 5 | — | -1.1, 6, 5 | 0.0688, 0.3125, 0.375 |
| `body` | `root` | 0, 12, -10 | 90, 0, 0 | 0, 12, -10 | 0, -0.625, 0.75 |
| `left_front_leg` | `root` | 1.2, 14.1, -5 | — | -1.2, 9.9, -5 | 0.075, -0.3125, 0.6188 |

## `monster.Phantom` (8 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `body` | `root` | 0, 0, 0 | -5.7, 0, 0 | 0, 24, 0 | 0, 0, 1.5 |
| `head` | `body` | 0, 1, -7 | 11.5, 0, 0 | 0, 23, -7 | 0, -0.4416, 1.4815 |
| `right_wing_base` | `body` | -3, -2, -8 | 0, 0, -5.7 | 3, 26, -8 | -0.1875, -0.485, 1.6743 |
| `right_wing_tip` | `right_wing_base` | -6, 0, 0 | 0, 0, -5.7 | 9, 26, -8 | -0.5606, -0.4888, 1.637 |
| `tail_base` | `body` | 0, -2, 1 | — | 0, 26, 1 | 0, 0.0747, 1.6181 |
| `tail_tip` | `tail_base` | 0, 0.5, 6 | — | 0, 25.5, 7 | 0, 0.4447, 1.5496 |
| `left_wing_base` | `body` | 2, -2, -8 | 0, 0, 5.7 | -2, 26, -8 | 0.125, -0.485, 1.6743 |
| `left_wing_tip` | `left_wing_base` | 6, 0, 0 | 0, 0, 5.7 | -8, 26, -8 | 0.4981, -0.4888, 1.637 |

## `animal.fish.Salmon` (8 bones)

Variants with their own pivots: `salmon_large`, `salmon_small`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 20, -7.2 | — | 0, 4, -7.2 | 0, -0.45, 0.25 |
| `left_fin` | `root` | 1.5, 21.5, -7.2 | 0, 0, 45 | -1.5, 2.5, -7.2 | 0.0938, -0.45, 0.1562 |
| `body_back` | `root` | 0, 20, 0.8 | — | 0, 4, 0.8 | 0, 0.05, 0.25 |
| `top_back_fin` | `body_back` | 0, -4.5, -1 | — | 0, 8.5, -0.2 | 0, -0.0125, 0.5312 |
| `back_fin` | `body_back` | 0, 0, 8 | — | 0, 4, 8.8 | 0, 0.55, 0.25 |
| `right_fin` | `root` | -1.5, 21.5, -7.2 | 0, 0, -45 | 1.5, 2.5, -7.2 | -0.0938, -0.45, 0.1562 |
| `body_front` | `root` | 0, 20, -7.2 | — | 0, 4, -7.2 | 0, -0.45, 0.25 |
| `top_front_fin` | `body_front` | 0, -4.5, 5 | — | 0, 8.5, -2.2 | 0, -0.1375, 0.5312 |

## `animal.equine.TraderLlama` (8 bones)

Variants with their own pivots: `trader_llama_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 7, -6 | — | 0, 17, -6 | 0, -0.375, 1.0625 |
| `right_front_leg` | `root` | -3.5, 10, -5 | — | 3.5, 14, -5 | -0.2188, -0.3125, 0.875 |
| `right_hind_leg` | `root` | -3.5, 10, 6 | — | 3.5, 14, 6 | -0.2188, 0.375, 0.875 |
| `right_chest` | `root` | -8.5, 3, 3 | 0, 90, 0 | 8.5, 21, 3 | -0.5312, 0.1875, 1.3125 |
| `left_hind_leg` | `root` | 3.5, 10, 6 | — | -3.5, 14, 6 | 0.2188, 0.375, 0.875 |
| `body` | `root` | 0, 5, 2 | 90, 0, 0 | 0, 19, 2 | 0, 0.125, 1.1875 |
| `left_front_leg` | `root` | 3.5, 10, -5 | — | -3.5, 14, -5 | 0.2188, -0.3125, 0.875 |
| `left_chest` | `root` | 5.5, 3, 3 | 0, 90, 0 | -5.5, 21, 3 | 0.3438, 0.1875, 1.3125 |

## `monster.zombie.ZombieVillager` (8 bones)

Variants with their own pivots: `zombie_villager_baby`, `zombie_villager_baby_no_hat`, `zombie_villager_no_hat`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `hat_rim` | `hat` | 0, 0, 0 | -90, 0, 0 | 0, 24, 0 | 0, 0, 1.5 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 12, 0 | 0.125, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 12, 0 | -0.125, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `ambient.Bat` (9 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 17, 0 | — | 0, 7, 0 | 0, 0, 0.4375 |
| `right_ear` | `head` | -1.5, -2, 0 | — | 1.5, 9, 0 | -0.0938, 0, 0.5625 |
| `left_ear` | `head` | 1.1, -3, 0 | — | -1.1, 10, 0 | 0.0688, 0, 0.625 |
| `body` | `root` | 0, 17, 0 | — | 0, 7, 0 | 0, 0, 0.4375 |
| `feet` | `body` | 0, 5, 0 | — | 0, 2, 0 | 0, 0, 0.125 |
| `right_wing` | `body` | -1.5, 0, 0 | — | 1.5, 7, 0 | -0.0938, 0, 0.4375 |
| `right_wing_tip` | `right_wing` | -2, 0, 0 | — | 3.5, 7, 0 | -0.2188, 0, 0.4375 |
| `left_wing` | `body` | 1.5, 0, 0 | — | -1.5, 7, 0 | 0.0938, 0, 0.4375 |
| `left_wing_tip` | `left_wing` | 2, 0, 0 | — | -3.5, 7, 0 | 0.2188, 0, 0.4375 |

## `animal.goat.Goat` (9 bones)

Variants with their own pivots: `goat_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 1, 14, 0 | — | -1, 10, 0 | 0.0625, 0, 0.625 |
| `nose` | `head` | 0, -8, -8 | 55, 0, 0 | -1, 18, -8 | 0.0625, -0.5, 1.125 |
| `right_horn` | `head` | 0, 0, 0 | — | -1, 10, 0 | 0.0625, 0, 0.625 |
| `left_horn` | `head` | 0, 0, 0 | — | -1, 10, 0 | 0.0625, 0, 0.625 |
| `right_front_leg` | `root` | -3, 14, -6 | — | 3, 10, -6 | -0.1875, -0.375, 0.625 |
| `right_hind_leg` | `root` | -3, 14, 4 | — | 3, 10, 4 | -0.1875, 0.25, 0.625 |
| `left_hind_leg` | `root` | 1, 14, 4 | — | -1, 10, 4 | 0.0625, 0.25, 0.625 |
| `body` | `root` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |
| `left_front_leg` | `root` | 1, 14, -6 | — | -1, 10, -6 | 0.0625, -0.375, 0.625 |

## `animal.squid.GlowSquid` (9 bones)

Variants with their own pivots: `glow_squid_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `tentacle0` | `root` | 5, 15, 0 | 0, 90, 0 | -5, 9, 0 | 0.3125, 0, 0.5625 |
| `tentacle1` | `root` | 3.536, 15, 3.536 | 0, 45, 0 | -3.536, 9, 3.536 | 0.221, 0.221, 0.5625 |
| `tentacle6` | `root` | 0, 15, -5 | 0, -180, 0 | 0, 9, -5 | 0, -0.3125, 0.5625 |
| `tentacle7` | `root` | 3.536, 15, -3.536 | 0, -225, 0 | -3.536, 9, -3.536 | 0.221, -0.221, 0.5625 |
| `body` | `root` | 0, 8, 0 | — | 0, 16, 0 | 0, 0, 1 |
| `tentacle4` | `root` | -5, 15, 0 | 0, -90, 0 | 5, 9, 0 | -0.3125, 0, 0.5625 |
| `tentacle5` | `root` | -3.536, 15, -3.536 | 0, -135, 0 | 3.536, 9, -3.536 | -0.221, -0.221, 0.5625 |
| `tentacle2` | `root` | 0, 15, 5 | — | 0, 9, 5 | 0, 0.3125, 0.5625 |
| `tentacle3` | `root` | -3.536, 15, 3.536 | 0, -45, 0 | 3.536, 9, 3.536 | -0.221, 0.221, 0.5625 |

## `monster.cubemob.MagmaCube` (9 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `cube0` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `cube2` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `cube1` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `cube4` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `cube3` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `cube6` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `cube5` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `cube7` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `inside_cube` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `animal.squid.Squid` (9 bones)

Variants with their own pivots: `squid_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `tentacle0` | `root` | 5, 15, 0 | 0, 90, 0 | -5, 9, 0 | 0.3125, 0, 0.5625 |
| `tentacle1` | `root` | 3.536, 15, 3.536 | 0, 45, 0 | -3.536, 9, 3.536 | 0.221, 0.221, 0.5625 |
| `tentacle6` | `root` | 0, 15, -5 | 0, -180, 0 | 0, 9, -5 | 0, -0.3125, 0.5625 |
| `tentacle7` | `root` | 3.536, 15, -3.536 | 0, -225, 0 | -3.536, 9, -3.536 | 0.221, -0.221, 0.5625 |
| `body` | `root` | 0, 8, 0 | — | 0, 16, 0 | 0, 0, 1 |
| `tentacle4` | `root` | -5, 15, 0 | 0, -90, 0 | 5, 9, 0 | -0.3125, 0, 0.5625 |
| `tentacle5` | `root` | -3.536, 15, -3.536 | 0, -135, 0 | 3.536, 9, -3.536 | -0.221, -0.221, 0.5625 |
| `tentacle2` | `root` | 0, 15, 5 | — | 0, 9, 5 | 0, 0.3125, 0.5625 |
| `tentacle3` | `root` | -3.536, 15, 3.536 | 0, -45, 0 | 3.536, 9, 3.536 | -0.221, 0.221, 0.5625 |

## `monster.Strider` (9 bones)

Variants with their own pivots: `strider_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `left_leg` | `root` | 4, 8, 0 | — | -4, 16, 0 | 0.25, 0, 1 |
| `right_leg` | `root` | -4, 8, 0 | — | 4, 16, 0 | -0.25, 0, 1 |
| `body` | `root` | 0, 1, 0 | — | 0, 23, 0 | 0, 0, 1.4375 |
| `right_top_bristle` | `body` | -8, -5, -8 | 0, 0, -50 | 8, 28, -8 | -0.5, -0.5, 1.75 |
| `right_bottom_bristle` | `body` | -8, 4, -8 | 0, 0, -70 | 8, 19, -8 | -0.5, -0.5, 1.1875 |
| `left_top_bristle` | `body` | 8, -6, -8 | 0, 0, 50 | -8, 29, -8 | 0.5, -0.5, 1.8125 |
| `left_bottom_bristle` | `body` | 8, 3, -8 | 0, 0, 70 | -8, 20, -8 | 0.5, -0.5, 1.25 |
| `right_middle_bristle` | `body` | -8, -1, -8 | 0, 0, -65 | 8, 24, -8 | -0.5, -0.5, 1.5 |
| `left_middle_bristle` | `body` | 8, -2, -8 | 0, 0, 65 | -8, 25, -8 | 0.5, -0.5, 1.5625 |

## `npc.villager.Villager` (9 bones)

Variants with their own pivots: `villager_baby`, `villager_baby_no_hat`, `villager_no_hat`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 1.501, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `head` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `nose` | `head` | 0, -2, 0 | — | 0, 24.499, 0 | 0, 0, 1.5234 |
| `hat` | `head` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `hat_rim` | `hat` | 0, 0, 0 | -90, 0, 0 | 0, 22.499, 0 | 0, 0, 1.4062 |
| `arms` | `root` | 0, 3, -1 | -43, 0, 0 | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 10.499, 0 | 0.1172, 0, 0.7031 |
| `body` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `jacket` | `body` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 10.499, 0 | -0.1172, 0, 0.7031 |

## `npc.wanderingtrader.WanderingTrader` (9 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 1.501, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `head` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `nose` | `head` | 0, -2, 0 | — | 0, 24.499, 0 | 0, 0, 1.5234 |
| `hat` | `head` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `hat_rim` | `hat` | 0, 0, 0 | -90, 0, 0 | 0, 22.499, 0 | 0, 0, 1.4062 |
| `arms` | `root` | 0, 3, -1 | -43, 0, 0 | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 10.499, 0 | 0.1172, 0, 0.7031 |
| `body` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `jacket` | `body` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 10.499, 0 | -0.1172, 0, 0.7031 |

## `animal.axolotl.Axolotl` (10 bones)

Variants with their own pivots: `axolotl_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `body` | `root` | 0, 19.5, 5 | — | 0, 4.5, 5 | 0, 0.3125, 0.2812 |
| `head` | `body` | 0, 0, -9 | — | 0, 4.5, -4 | 0, -0.25, 0.2812 |
| `top_gills` | `head` | 0, -3, -1 | — | 0, 7.5, -5 | 0, -0.3125, 0.4688 |
| `left_gills` | `head` | -4, 0, -1 | — | 4, 4.5, -5 | -0.25, -0.3125, 0.2812 |
| `right_gills` | `head` | 4, 0, -1 | — | -4, 4.5, -5 | 0.25, -0.3125, 0.2812 |
| `right_front_leg` | `body` | -3.5, 1, -8 | — | 3.5, 3.5, -3 | -0.2188, -0.1875, 0.2188 |
| `right_hind_leg` | `body` | -3.5, 1, -1 | — | 3.5, 3.5, 4 | -0.2188, 0.25, 0.2188 |
| `tail` | `body` | 0, 0, 1 | — | 0, 4.5, 6 | 0, 0.375, 0.2812 |
| `left_hind_leg` | `body` | 3.5, 1, -1 | — | -3.5, 3.5, 4 | 0.2188, 0.25, 0.2188 |
| `left_front_leg` | `body` | 3.5, 1, -8 | — | -3.5, 3.5, -3 | 0.2188, -0.1875, 0.2188 |

## `animal.bee.Bee` (10 bones)

Variants with their own pivots: `bee_baby`, `bee_stinger`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `bone` | `root` | 0, 19, 0 | — | 0, 5, 0 | 0, 0, 0.3125 |
| `front_legs` | `bone` | 1.5, 3, -2 | — | -1.5, 2, -2 | 0.0938, -0.125, 0.125 |
| `right_wing` | `bone` | -1.5, -4, -3 | 0, -15, 0 | 1.5, 9, -3 | -0.0938, -0.1875, 0.5625 |
| `left_wing` | `bone` | 1.5, -4, -3 | 0, 15, 0 | -1.5, 9, -3 | 0.0938, -0.1875, 0.5625 |
| `middle_legs` | `bone` | 1.5, 3, 0 | — | -1.5, 2, 0 | 0.0938, 0, 0.125 |
| `body` | `bone` | 0, 0, 0 | — | 0, 5, 0 | 0, 0, 0.3125 |
| `right_antenna` | `body` | 0, -2, -5 | — | 0, 7, -5 | 0, -0.3125, 0.4375 |
| `stinger` | `body` | 0, 0, 0 | — | 0, 5, 0 | 0, 0, 0.3125 |
| `left_antenna` | `body` | 0, -2, -5 | — | 0, 7, -5 | 0, -0.3125, 0.4375 |
| `back_legs` | `bone` | 1.5, 3, 2 | — | -1.5, 2, 2 | 0.0938, 0.125, 0.125 |

## `animal.camel.Camel` (10 bones)

Variants with their own pivots: `camel_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `right_front_leg` | `root` | -4.9, 1, -10.5 | — | 4.9, 23, -10.5 | -0.3063, -0.6562, 1.4375 |
| `right_hind_leg` | `root` | -4.9, 1, 9.5 | — | 4.9, 23, 9.5 | -0.3063, 0.5938, 1.4375 |
| `left_hind_leg` | `root` | 4.9, 1, 9.5 | — | -4.9, 23, 9.5 | 0.3063, 0.5938, 1.4375 |
| `body` | `root` | 0, 4, 9.5 | — | 0, 20, 9.5 | 0, 0.5938, 1.25 |
| `head` | `body` | 0, -3, -19.5 | — | 0, 23, -10 | 0, -0.625, 1.4375 |
| `right_ear` | `head` | -2.5, -21, -9.5 | — | 2.5, 44, -19.5 | -0.1562, -1.2188, 2.75 |
| `left_ear` | `head` | 2.5, -21, -9.5 | — | -2.5, 44, -19.5 | 0.1562, -1.2188, 2.75 |
| `hump` | `body` | 0, -12, -10 | — | 0, 32, -0.5 | 0, -0.0312, 2 |
| `tail` | `body` | 0, -9, 3.5 | — | 0, 29, 13 | 0, 0.8125, 1.8125 |
| `left_front_leg` | `root` | 4.9, 1, -10.5 | — | -4.9, 23, -10.5 | 0.3063, -0.6562, 1.4375 |

## `monster.illager.Evoker` (10 bones)

Variants with their own pivots: `evoker_fangs`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 1.501, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `head` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `nose` | `head` | 0, -2, 0 | — | 0, 24.499, 0 | 0, 0, 1.5234 |
| `hat` | `head` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 10.499, 0 | 0.1172, 0, 0.7031 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 20.499, 0 | -0.293, 0, 1.289 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 10.499, 0 | -0.1172, 0, 0.7031 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 20.499, 0 | 0.293, 0, 1.289 |
| `arms` | `root` | 0, 3, -1 | -43, 0, 0 | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `left_shoulder` | `arms` | 0, 0, 0 | — | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `body` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |

## `animal.fox.Fox` (10 bones)

Variants with their own pivots: `fox_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | -1, 16.5, -3 | — | 1, 7.5, -3 | -0.0625, -0.1875, 0.4688 |
| `nose` | `head` | 0, 0, 0 | — | 1, 7.5, -3 | -0.0625, -0.1875, 0.4688 |
| `right_ear` | `head` | 0, 0, 0 | — | 1, 7.5, -3 | -0.0625, -0.1875, 0.4688 |
| `left_ear` | `head` | 0, 0, 0 | — | 1, 7.5, -3 | -0.0625, -0.1875, 0.4688 |
| `right_front_leg` | `root` | -5, 17.5, 0 | — | 5, 6.5, 0 | -0.3125, 0, 0.4062 |
| `right_hind_leg` | `root` | -5, 17.5, 7 | — | 5, 6.5, 7 | -0.3125, 0.4375, 0.4062 |
| `left_hind_leg` | `root` | -1, 17.5, 7 | — | 1, 6.5, 7 | -0.0625, 0.4375, 0.4062 |
| `body` | `root` | 0, 16, -6 | 90, 0, 0 | 0, 8, -6 | 0, -0.375, 0.5 |
| `tail` | `body` | -4, 15, -1 | -3, 0, 0 | 4, -7, -7 | -0.25, 0.5625, 0.4375 |
| `left_front_leg` | `root` | -1, 17.5, 0 | — | 1, 6.5, 0 | -0.0625, 0, 0.4062 |

## `monster.Ghast` (10 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, -84.056, 0 | — | 0, 108.056, 0 | 0, 0, 6.7535 |
| `tentacle0` | `root` | -3.75, 24.6, -5 | — | 3.75, 83.456, -5 | -1.0547, -1.4062, -0.1653 |
| `tentacle1` | `root` | 1.25, 24.6, -5 | — | -1.25, 83.456, -5 | 0.3516, -1.4062, -0.1653 |
| `tentacle8` | `root` | 6.25, 24.6, 5 | — | -6.25, 83.456, 5 | 1.7578, 1.4062, -0.1653 |
| `tentacle6` | `root` | -3.75, 24.6, 5 | — | 3.75, 83.456, 5 | -1.0547, 1.4062, -0.1653 |
| `tentacle7` | `root` | 1.25, 24.6, 5 | — | -1.25, 83.456, 5 | 0.3516, 1.4062, -0.1653 |
| `body` | `root` | 0, 17.6, 0 | — | 0, 90.456, 0 | 0, 0, 1.8035 |
| `tentacle4` | `root` | -1.25, 24.6, 0 | — | 1.25, 83.456, 0 | -0.3516, 0, -0.1653 |
| `tentacle5` | `root` | 3.75, 24.6, 0 | — | -3.75, 83.456, 0 | 1.0547, 0, -0.1653 |
| `tentacle2` | `root` | 6.25, 24.6, -5 | — | -6.25, 83.456, -5 | 1.7578, -1.4062, -0.1653 |
| `tentacle3` | `root` | -6.25, 24.6, 0 | — | 6.25, 83.456, 0 | -1.7578, 0, -0.1653 |

## `animal.happyghast.HappyGhast` (10 bones)

Variants with their own pivots: `happy_ghast_baby`, `happy_ghast_baby_harness`, `happy_ghast_baby_ropes`, `happy_ghast_harness`, `happy_ghast_ropes`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, -72.048, 0 | — | 0, 96.048, 0 | 0, 0, 6.003 |
| `body` | `root` | 0, 16, 0 | — | 0, 80.048, 0 | 0, 0, 2.003 |
| `tentacle0` | `body` | -3.75, 7, -5 | — | 3.75, 73.048, -5 | -0.9375, -1.25, 0.253 |
| `tentacle1` | `body` | 1.25, 7, -5 | — | -1.25, 73.048, -5 | 0.3125, -1.25, 0.253 |
| `tentacle8` | `body` | 6.25, 7, 5 | — | -6.25, 73.048, 5 | 1.5625, 1.25, 0.253 |
| `tentacle6` | `body` | -3.75, 7, 5 | — | 3.75, 73.048, 5 | -0.9375, 1.25, 0.253 |
| `tentacle7` | `body` | 1.25, 7, 5 | — | -1.25, 73.048, 5 | 0.3125, 1.25, 0.253 |
| `tentacle4` | `body` | -1.25, 7, 0 | — | 1.25, 73.048, 0 | -0.3125, 0, 0.253 |
| `tentacle5` | `body` | 3.75, 7, 0 | — | -3.75, 73.048, 0 | 0.9375, 0, 0.253 |
| `tentacle2` | `body` | 6.25, 7, -5 | — | -6.25, 73.048, -5 | 1.5625, -1.25, 0.253 |
| `tentacle3` | `body` | -6.25, 7, 0 | — | 6.25, 73.048, 0 | -1.5625, 0, 0.253 |

## `monster.illager.Illusioner` (10 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 1.501, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `head` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `nose` | `head` | 0, -2, 0 | — | 0, 24.499, 0 | 0, 0, 1.5234 |
| `hat` | `head` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 10.499, 0 | 0.1172, 0, 0.7031 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 20.499, 0 | -0.293, 0, 1.289 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 10.499, 0 | -0.1172, 0, 0.7031 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 20.499, 0 | 0.293, 0, 1.289 |
| `arms` | `root` | 0, 3, -1 | -43, 0, 0 | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `left_shoulder` | `arms` | 0, 0, 0 | — | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `body` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |

## `monster.illager.Pillager` (10 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 1.501, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `head` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `nose` | `head` | 0, -2, 0 | — | 0, 24.499, 0 | 0, 0, 1.5234 |
| `hat` | `head` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 10.499, 0 | 0.1172, 0, 0.7031 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 20.499, 0 | -0.293, 0, 1.289 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 10.499, 0 | -0.1172, 0, 0.7031 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 20.499, 0 | 0.293, 0, 1.289 |
| `arms` | `root` | 0, 3, -1 | -43, 0, 0 | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `left_shoulder` | `arms` | 0, 0, 0 | — | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `body` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |

## `monster.Ravager` (10 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `right_front_leg` | `root` | -8, -13, -5 | — | 8, 37, -5 | -0.5, -0.3125, 2.3125 |
| `right_hind_leg` | `root` | -8, -13, 18 | — | 8, 37, 18 | -0.5, 1.125, 2.3125 |
| `left_hind_leg` | `root` | 8, -13, 18 | — | -8, 37, 18 | 0.5, 1.125, 2.3125 |
| `neck` | `root` | 0, -7, 5.5 | — | 0, 31, 5.5 | 0, 0.3438, 1.9375 |
| `head` | `neck` | 0, 16, -17 | — | 0, 15, -11.5 | 0, -0.7188, 0.9375 |
| `right_horn` | `head` | -10, -14, -8 | 63, 0, 0 | 10, 29, -19.5 | -0.625, -1.2188, 1.8125 |
| `mouth` | `head` | 0, -2, 2 | — | 0, 17, -9.5 | 0, -0.5938, 1.0625 |
| `left_horn` | `head` | 8, -14, -8 | 63, 0, 0 | -8, 29, -19.5 | 0.5, -1.2188, 1.8125 |
| `body` | `root` | 0, 1, 2 | 90, 0, 0 | 0, 23, 2 | 0, 0.125, 1.4375 |
| `left_front_leg` | `root` | 8, -13, -5 | — | -8, 37, -5 | 0.5, -0.3125, 2.3125 |

## `monster.Silverfish` (10 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `segment2` | `root` | 0, 20, 1 | — | 0, 4, 1 | 0, 0.0625, 0.25 |
| `segment1` | `root` | 0, 21, -1.5 | — | 0, 3, -1.5 | 0, -0.0938, 0.1875 |
| `segment0` | `root` | 0, 22, -3.5 | — | 0, 2, -3.5 | 0, -0.2188, 0.125 |
| `layer0` | `root` | 0, 16, 1 | — | 0, 8, 1 | 0, 0.0625, 0.5 |
| `layer1` | `root` | 0, 20, 7 | — | 0, 4, 7 | 0, 0.4375, 0.25 |
| `layer2` | `root` | 0, 19, -1.5 | — | 0, 5, -1.5 | 0, -0.0938, 0.3125 |
| `segment6` | `root` | 0, 23, 11.5 | — | 0, 1, 11.5 | 0, 0.7188, 0.0625 |
| `segment5` | `root` | 0, 23, 9.5 | — | 0, 1, 9.5 | 0, 0.5938, 0.0625 |
| `segment4` | `root` | 0, 22, 7 | — | 0, 2, 7 | 0, 0.4375, 0.125 |
| `segment3` | `root` | 0, 21, 4 | — | 0, 3, 4 | 0, 0.25, 0.1875 |

## `monster.illager.Vindicator` (10 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 1.501, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `head` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `nose` | `head` | 0, -2, 0 | — | 0, 24.499, 0 | 0, 0, 1.5234 |
| `hat` | `head` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 10.499, 0 | 0.1172, 0, 0.7031 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 20.499, 0 | -0.293, 0, 1.289 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 10.499, 0 | -0.1172, 0, 0.7031 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 20.499, 0 | 0.293, 0, 1.289 |
| `arms` | `root` | 0, 3, -1 | -43, 0, 0 | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `left_shoulder` | `arms` | 0, 0, 0 | — | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `body` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |

## `animal.wolf.Wolf` (10 bones)

Variants with their own pivots: `wolf_armor`, `wolf_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | -1, 13.5, -7 | — | 1, 10.5, -7 | -0.0625, -0.4375, 0.6562 |
| `real_head` | `head` | 0, 0, 0 | — | 1, 10.5, -7 | -0.0625, -0.4375, 0.6562 |
| `right_front_leg` | `root` | -2.5, 16, -4 | — | 2.5, 8, -4 | -0.1562, -0.25, 0.5 |
| `right_hind_leg` | `root` | -2.5, 16, 7 | — | 2.5, 8, 7 | -0.1562, 0.4375, 0.5 |
| `upper_body` | `root` | -1, 14, -3 | 90, 0, 0 | 1, 10, -3 | -0.0625, -0.1875, 0.625 |
| `tail` | `root` | -1, 12, 8 | 36, 0, 0 | 1, 12, 8 | -0.0625, 0.5, 0.75 |
| `real_tail` | `tail` | 0, 0, 0 | — | 1, 12, 8 | -0.0625, 0.5, 0.75 |
| `left_hind_leg` | `root` | 0.5, 16, 7 | — | -0.5, 8, 7 | 0.0312, 0.4375, 0.5 |
| `body` | `root` | 0, 14, 2 | 90, 0, 0 | 0, 10, 2 | 0, 0.125, 0.625 |
| `left_front_leg` | `root` | 0.5, 16, -4 | — | -0.5, 8, -4 | 0.0312, -0.25, 0.5 |

## `monster.breeze.Breeze` (11 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `head` | `body` | 0, 4, 0 | — | 0, 20, 0 | 0, 0, 1.25 |
| `eyes` | `head` | 0, 0, 0 | — | 0, 20, 0 | 0, 0, 1.25 |
| `rods` | `body` | 0, 8, 0 | — | 0, 16, 0 | 0, 0, 1 |
| `rod_2` | `rods` | -2.598, -3, 1.5 | -157.5, 60, 180 | 2.598, 19, 1.5 | -0.1624, 0.0938, 1.1875 |
| `rod_3` | `rods` | 0, -3, -3 | 22.5, 0, 0 | 0, 19, -3 | 0, -0.1875, 1.1875 |
| `rod_1` | `rods` | 2.598, -3, 1.5 | -157.5, -60, 180 | -2.598, 19, 1.5 | 0.1624, 0.0938, 1.1875 |
| `wind_body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `wind_bottom` | `wind_body` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |
| `wind_mid` | `wind_bottom` | 0, -7, 0 | — | 0, 7, 0 | 0, 0, 0.4375 |
| `wind_top` | `wind_mid` | 0, -6, 0 | — | 0, 13, 0 | 0, 0, 0.8125 |

## `monster.spider.CaveSpider` (11 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 7.205, 0 | — | 0, 16.795, 0 | 0, 0, 1.0497 |
| `head` | `root` | 0, 15, -3 | — | 0, 1.795, -3 | 0, -0.1313, 0.3935 |
| `right_front_leg` | `root` | -4, 15, -1 | 0, -45, -45 | 4, 1.795, -1 | -0.175, -0.0437, 0.3935 |
| `right_hind_leg` | `root` | -4, 15, 2 | 0, 45, -45 | 4, 1.795, 2 | -0.175, 0.0875, 0.3935 |
| `left_middle_front_leg` | `root` | 4, 15, 0 | 0, 22.5, 33.3 | -4, 1.795, 0 | 0.175, 0, 0.3935 |
| `body0` | `root` | 0, 15, 0 | — | 0, 1.795, 0 | 0, 0, 0.3935 |
| `body1` | `root` | 0, 15, 9 | — | 0, 1.795, 9 | 0, 0.3937, 0.3935 |
| `left_hind_leg` | `root` | 4, 15, 2 | 0, -45, 45 | -4, 1.795, 2 | 0.175, 0.0875, 0.3935 |
| `right_middle_hind_leg` | `root` | -4, 15, 1 | 0, 22.5, -33.3 | 4, 1.795, 1 | -0.175, 0.0437, 0.3935 |
| `right_middle_front_leg` | `root` | -4, 15, 0 | 0, -22.5, -33.3 | 4, 1.795, 0 | -0.175, 0, 0.3935 |
| `left_middle_hind_leg` | `root` | 4, 15, 1 | 0, -22.5, 33.3 | -4, 1.795, 1 | 0.175, 0.0437, 0.3935 |
| `left_front_leg` | `root` | 4, 15, -1 | 0, 45, 45 | -4, 1.795, -1 | 0.175, -0.0437, 0.3935 |

## `monster.hoglin.Hoglin` (11 bones)

Variants with their own pivots: `hoglin_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 2, -12 | 50, 0, 0 | 0, 22, -12 | 0, -0.75, 1.375 |
| `right_horn` | `head` | -7, 2, -12 | — | 7, 20, -24 | -0.4375, -1.1363, 0.7201 |
| `left_horn` | `head` | 7, 2, -12 | — | -7, 20, -24 | 0.4375, -1.1363, 0.7201 |
| `right_ear` | `head` | -6, -2, -3 | 0, 0, -40 | 6, 24, -15 | -0.375, -0.9663, 1.3117 |
| `left_ear` | `head` | 6, -2, -3 | 0, 0, 40 | -6, 24, -15 | 0.375, -0.9663, 1.3117 |
| `right_front_leg` | `root` | -4, 10, -8.5 | — | 4, 14, -8.5 | -0.25, -0.5312, 0.875 |
| `right_hind_leg` | `root` | -5, 13, 10 | — | 5, 11, 10 | -0.3125, 0.625, 0.6875 |
| `left_hind_leg` | `root` | 5, 13, 10 | — | -5, 11, 10 | 0.3125, 0.625, 0.6875 |
| `body` | `root` | 0, 7, 0 | — | 0, 17, 0 | 0, 0, 1.0625 |
| `mane` | `body` | 0, -14, -7 | — | 0, 31, -7 | 0, -0.4375, 1.9375 |
| `left_front_leg` | `root` | 4, 10, -8.5 | — | -4, 14, -8.5 | 0.25, -0.5312, 0.875 |

## `animal.parrot.Parrot` (11 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 15.69, -2.76 | — | 0, 8.31, -2.76 | 0, -0.1725, 0.5194 |
| `beak1` | `head` | 0, -0.5, -1.5 | — | 0, 8.81, -4.26 | 0, -0.2662, 0.5506 |
| `beak2` | `head` | 0, -1.75, -2.45 | — | 0, 10.06, -5.21 | 0, -0.3256, 0.6288 |
| `feather` | `head` | 0, -2.15, 0.15 | -12.7, 0, 0 | 0, 10.46, -2.61 | 0, -0.1631, 0.6538 |
| `head2` | `head` | 0, -2, -1 | — | 0, 10.31, -3.76 | 0, -0.235, 0.6444 |
| `left_leg` | `root` | 1, 22, -1.05 | -1.7, 0, 0 | -1, 2, -1.05 | 0.0625, -0.0656, 0.125 |
| `right_wing` | `root` | -1.5, 16.94, -2.76 | -40, -180, 0 | 1.5, 7.06, -2.76 | -0.0938, -0.1725, 0.4412 |
| `right_leg` | `root` | -1, 22, -1.05 | -1.7, 0, 0 | 1, 2, -1.05 | -0.0625, -0.0656, 0.125 |
| `tail` | `root` | 0, 21.07, 1.16 | 58.2, 0, 0 | 0, 2.93, 1.16 | 0, 0.0725, 0.1831 |
| `left_wing` | `root` | 1.5, 16.94, -2.76 | -40, -180, 0 | -1.5, 7.06, -2.76 | 0.0938, -0.1725, 0.4412 |
| `body` | `root` | 0, 16.5, -3 | 28.3, 0, 0 | 0, 7.5, -3 | 0, -0.1875, 0.4688 |

## `monster.spider.Spider` (11 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 15, -3 | — | 0, 9, -3 | 0, -0.1875, 0.5625 |
| `right_front_leg` | `root` | -4, 15, -1 | 0, -45, -45 | 4, 9, -1 | -0.25, -0.0625, 0.5625 |
| `right_hind_leg` | `root` | -4, 15, 2 | 0, 45, -45 | 4, 9, 2 | -0.25, 0.125, 0.5625 |
| `left_middle_front_leg` | `root` | 4, 15, 0 | 0, 22.5, 33.3 | -4, 9, 0 | 0.25, 0, 0.5625 |
| `body0` | `root` | 0, 15, 0 | — | 0, 9, 0 | 0, 0, 0.5625 |
| `body1` | `root` | 0, 15, 9 | — | 0, 9, 9 | 0, 0.5625, 0.5625 |
| `left_hind_leg` | `root` | 4, 15, 2 | 0, -45, 45 | -4, 9, 2 | 0.25, 0.125, 0.5625 |
| `right_middle_hind_leg` | `root` | -4, 15, 1 | 0, 22.5, -33.3 | 4, 9, 1 | -0.25, 0.0625, 0.5625 |
| `right_middle_front_leg` | `root` | -4, 15, 0 | 0, -22.5, -33.3 | 4, 9, 0 | -0.25, 0, 0.5625 |
| `left_middle_hind_leg` | `root` | 4, 15, 1 | 0, -22.5, 33.3 | -4, 9, 1 | 0.25, 0.0625, 0.5625 |
| `left_front_leg` | `root` | 4, 15, -1 | 0, 45, 45 | -4, 9, -1 | 0.25, -0.0625, 0.5625 |

## `monster.warden.Warden` (11 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `bone` | `root` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |
| `left_leg` | `bone` | 5.9, -13, 0 | — | -5.9, 13, 0 | 0.3688, 0, 0.8125 |
| `right_leg` | `bone` | -5.9, -13, 0 | — | 5.9, 13, 0 | -0.3688, 0, 0.8125 |
| `body` | `bone` | 0, -21, 0 | — | 0, 21, 0 | 0, 0, 1.3125 |
| `head` | `body` | 0, -13, 0 | — | 0, 34, 0 | 0, 0, 2.125 |
| `right_tendril` | `head` | -8, -12, 0 | — | 8, 46, 0 | -0.5, 0, 2.875 |
| `left_tendril` | `head` | 8, -12, 0 | — | -8, 46, 0 | 0.5, 0, 2.875 |
| `right_arm` | `body` | -13, -13, 1 | — | 13, 34, 1 | -0.8125, 0.0625, 2.125 |
| `left_arm` | `body` | 13, -13, 1 | — | -13, 34, 1 | 0.8125, 0.0625, 2.125 |
| `left_ribcage` | `body` | 7, -2, -4 | — | -7, 23, -4 | 0.4375, -0.25, 1.4375 |
| `right_ribcage` | `body` | -7, -2, -4 | — | 7, 23, -4 | -0.4375, -0.25, 1.4375 |

## `monster.Zoglin` (11 bones)

Variants with their own pivots: `zoglin_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 2, -12 | 50, 0, 0 | 0, 22, -12 | 0, -0.75, 1.375 |
| `right_horn` | `head` | -7, 2, -12 | — | 7, 20, -24 | -0.4375, -1.1363, 0.7201 |
| `left_horn` | `head` | 7, 2, -12 | — | -7, 20, -24 | 0.4375, -1.1363, 0.7201 |
| `right_ear` | `head` | -6, -2, -3 | 0, 0, -40 | 6, 24, -15 | -0.375, -0.9663, 1.3117 |
| `left_ear` | `head` | 6, -2, -3 | 0, 0, 40 | -6, 24, -15 | 0.375, -0.9663, 1.3117 |
| `right_front_leg` | `root` | -4, 10, -8.5 | — | 4, 14, -8.5 | -0.25, -0.5312, 0.875 |
| `right_hind_leg` | `root` | -5, 13, 10 | — | 5, 11, 10 | -0.3125, 0.625, 0.6875 |
| `left_hind_leg` | `root` | 5, 13, 10 | — | -5, 11, 10 | 0.3125, 0.625, 0.6875 |
| `body` | `root` | 0, 7, 0 | — | 0, 17, 0 | 0, 0, 1.0625 |
| `mane` | `body` | 0, -14, -7 | — | 0, 31, -7 | 0, -0.4375, 1.9375 |
| `left_front_leg` | `root` | 4, 10, -8.5 | — | -4, 14, -8.5 | 0.25, -0.5312, 0.875 |

## `animal.equine.Horse` (12 bones)

Variants with their own pivots: `horse_armor`, `horse_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, -2.402, 0 | — | 0, 26.402, 0 | 0, 0, 1.6501 |
| `right_front_leg` | `root` | -4, 14, -10 | — | 4, 12.402, -10 | -0.275, -0.6875, 0.6876 |
| `right_hind_leg` | `root` | -4, 14, 7 | — | 4, 12.402, 7 | -0.275, 0.4813, 0.6876 |
| `head_parts` | `root` | 0, 4, -12 | 30, 0, 0 | 0, 22.402, -12 | 0, -0.825, 1.3751 |
| `head` | `head_parts` | 0, 0, 0 | — | 0, 22.402, -12 | 0, -0.825, 1.3751 |
| `right_ear` | `head` | 0, 0, 0 | — | 0, 22.402, -12 | 0, -0.825, 1.3751 |
| `left_ear` | `head` | 0, 0, 0 | — | 0, 22.402, -12 | 0, -0.825, 1.3751 |
| `mane` | `head_parts` | 0, 0, 0 | — | 0, 22.402, -12 | 0, -0.825, 1.3751 |
| `upper_mouth` | `head_parts` | 0, 0, 0 | — | 0, 22.402, -12 | 0, -0.825, 1.3751 |
| `left_hind_leg` | `root` | 4, 14, 7 | — | -4, 12.402, 7 | 0.275, 0.4813, 0.6876 |
| `body` | `root` | 0, 11, 5 | — | 0, 15.402, 5 | 0, 0.3438, 0.8939 |
| `tail` | `body` | 0, -5, 2 | 30, 0, 0 | 0, 20.402, 7 | 0, 0.4813, 1.2376 |
| `left_front_leg` | `root` | 4, 14, -10 | — | -4, 12.402, -10 | 0.275, -0.6875, 0.6876 |

## `animal.equine.SkeletonHorse` (12 bones)

Variants with their own pivots: `skeleton_horse_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `right_front_leg` | `root` | -4, 14, -10 | — | 4, 10, -10 | -0.25, -0.625, 0.625 |
| `right_hind_leg` | `root` | -4, 14, 7 | — | 4, 10, 7 | -0.25, 0.4375, 0.625 |
| `head_parts` | `root` | 0, 4, -12 | 30, 0, 0 | 0, 20, -12 | 0, -0.75, 1.25 |
| `head` | `head_parts` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `right_ear` | `head` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `left_ear` | `head` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `mane` | `head_parts` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `upper_mouth` | `head_parts` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `left_hind_leg` | `root` | 4, 14, 7 | — | -4, 10, 7 | 0.25, 0.4375, 0.625 |
| `body` | `root` | 0, 11, 5 | — | 0, 13, 5 | 0, 0.3125, 0.8125 |
| `tail` | `body` | 0, -5, 2 | 30, 0, 0 | 0, 18, 7 | 0, 0.4375, 1.125 |
| `left_front_leg` | `root` | 4, 14, -10 | — | -4, 10, -10 | 0.25, -0.625, 0.625 |

## `animal.equine.ZombieHorse` (12 bones)

Variants with their own pivots: `zombie_horse_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `right_front_leg` | `root` | -4, 14, -10 | — | 4, 10, -10 | -0.25, -0.625, 0.625 |
| `right_hind_leg` | `root` | -4, 14, 7 | — | 4, 10, 7 | -0.25, 0.4375, 0.625 |
| `head_parts` | `root` | 0, 4, -12 | 30, 0, 0 | 0, 20, -12 | 0, -0.75, 1.25 |
| `head` | `head_parts` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `right_ear` | `head` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `left_ear` | `head` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `mane` | `head_parts` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `upper_mouth` | `head_parts` | 0, 0, 0 | — | 0, 20, -12 | 0, -0.75, 1.25 |
| `left_hind_leg` | `root` | 4, 14, 7 | — | -4, 10, 7 | 0.25, 0.4375, 0.625 |
| `body` | `root` | 0, 11, 5 | — | 0, 13, 5 | 0, 0.3125, 0.8125 |
| `tail` | `body` | 0, -5, 2 | 30, 0, 0 | 0, 18, 7 | 0, 0.4375, 1.125 |
| `left_front_leg` | `root` | 4, 14, -10 | — | -4, 10, -10 | 0.25, -0.625, 0.625 |

## `animal.armadillo.Armadillo` (13 bones)

Variants with their own pivots: `armadillo_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `right_front_leg` | `root` | -2, 21, -4 | — | 2, 3, -4 | -0.125, -0.25, 0.1875 |
| `right_hind_leg` | `root` | -2, 21, 4 | — | 2, 3, 4 | -0.125, 0.25, 0.1875 |
| `left_hind_leg` | `root` | 2, 21, 4 | — | -2, 3, 4 | 0.125, 0.25, 0.1875 |
| `cube` | `root` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |
| `body` | `root` | 0, 21, 4 | — | 0, 3, 4 | 0, 0.25, 0.1875 |
| `head` | `body` | 0, -2, -11 | — | 0, 5, -7 | 0, -0.4375, 0.3125 |
| `head_cube` | `head` | 0, 0, 0 | -22.5, 0, 0 | 0, 5, -7 | 0, -0.4375, 0.3125 |
| `right_ear` | `head` | -1, -1, 0 | — | 1, 6, -7 | -0.0625, -0.4375, 0.375 |
| `right_ear_cube` | `right_ear` | -0.5, 0, -0.6 | 10.8, -22.1, -4.1 | 1.5, 6, -7.6 | -0.0938, -0.475, 0.375 |
| `left_ear` | `head` | 1, -2, 0 | — | -1, 7, -7 | 0.0625, -0.4375, 0.4375 |
| `left_ear_cube` | `left_ear` | 0.5, 1, -0.6 | 10.8, 22.1, 4.1 | -1.5, 6, -7.6 | 0.0938, -0.475, 0.375 |
| `tail` | `body` | 0, -3, 1 | 29, 0, 0 | 0, 6, 5 | 0, 0.3125, 0.375 |
| `left_front_leg` | `root` | 2, 21, -4 | — | -2, 3, -4 | 0.125, -0.25, 0.1875 |

## `monster.Blaze` (13 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `part0` | `root` | 9, -1, 0 | — | -9, 25, 0 | 0.5625, 0, 1.5625 |
| `part1` | `root` | 0, -1.122, 9 | — | 0, 25.122, 9 | 0, 0.5625, 1.5702 |
| `part2` | `root` | -9, -1.46, 0 | — | 9, 25.46, 0 | -0.5625, 0, 1.5912 |
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `part3` | `root` | 0, -1.929, -9 | — | 0, 25.929, -9 | 0, -0.5625, 1.6206 |
| `part11` | `root` | 2.27, 10.614, -4.455 | — | -2.27, 13.386, -4.455 | 0.1419, -0.2784, 0.8366 |
| `part4` | `root` | 4.95, 1.584, 4.95 | — | -4.95, 22.416, 4.95 | 0.3094, 0.3094, 1.401 |
| `part10` | `root` | -4.455, 11.347, -2.27 | — | 4.455, 12.653, -2.27 | -0.2784, -0.1419, 0.7908 |
| `part5` | `root` | -4.95, 1.199, 4.95 | — | 4.95, 22.801, 4.95 | -0.3094, 0.3094, 1.4251 |
| `part6` | `root` | -4.95, 1.01, -4.95 | — | 4.95, 22.99, -4.95 | -0.3094, -0.3094, 1.4369 |
| `part7` | `root` | 4.95, 1.064, -4.95 | — | -4.95, 22.936, -4.95 | 0.3094, -0.3094, 1.4335 |
| `part8` | `root` | 4.455, 11.96, 2.27 | — | -4.455, 12.04, 2.27 | 0.2784, 0.1419, 0.7525 |
| `part9` | `root` | -2.27, 11.893, 4.455 | — | 2.27, 12.107, 4.455 | -0.1419, 0.2784, 0.7567 |

## `animal.rabbit.Rabbit` (13 bones)

Variants with their own pivots: `rabbit_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `backlegs` | `root` | 0, 23, 4 | — | 0, 1, 4 | 0, 0.25, 0.0625 |
| `right_hind_leg` | `backlegs` | -3, 0.5, 0 | — | 3, 0.5, 4 | -0.1875, 0.25, 0.0312 |
| `right_haunch` | `right_hind_leg` | 0, -0.5, 0 | 0, 22.5, 0 | 3, 1, 4 | -0.1875, 0.25, 0.0625 |
| `left_hind_leg` | `backlegs` | 3, 0.5, 0 | — | -3, 0.5, 4 | 0.1875, 0.25, 0.0312 |
| `left_haunch` | `left_hind_leg` | 0, -0.5, 0 | 0, -22.5, 0 | -3, 1, 4 | 0.1875, 0.25, 0.0625 |
| `body` | `root` | 0, 23, 4 | -22.5, 0, 0 | 0, 1, 4 | 0, 0.25, 0.0625 |
| `head` | `body` | 0, -5.293, -8.121 | 22.5, 0, 0 | 0, 6.293, -4.121 | 0, -0.0923, 0.5624 |
| `right_ear` | `head` | -1.5, -3.707, -0.879 | — | 1.5, 10, -5 | -0.0938, -0.1473, 0.7941 |
| `left_ear` | `head` | 1.5, -3.707, -0.879 | — | -1.5, 10, -5 | 0.0938, -0.1473, 0.7941 |
| `tail` | `body` | 0, -4.992, 0.013 | — | 0, 5.992, 4.013 | 0, 0.3701, 0.3504 |
| `frontlegs` | `body` | 0, -1.535, -6.311 | — | 0, 2.535, -2.311 | 0, -0.0777, 0.3021 |
| `right_front_leg` | `frontlegs` | -2, 1.924, 0.383 | 22.5, 0, 0 | 2, 0.611, -1.928 | -0.125, -0.1016, 0.1818 |
| `left_front_leg` | `frontlegs` | 2, 1.924, 0.483 | 22.5, 0, 0 | -2, 0.611, -1.828 | 0.125, -0.0958, 0.1794 |

## `animal.sniffer.Sniffer` (13 bones)

Variants with their own pivots: `sniffer_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `bone` | `root` | 0, 5, 0 | — | 0, 19, 0 | 0, 0, 1.1875 |
| `right_front_leg` | `bone` | -7.5, 10, -15 | — | 7.5, 9, -15 | -0.4688, -0.9375, 0.5625 |
| `right_hind_leg` | `bone` | -7.5, 10, 15 | — | 7.5, 9, 15 | -0.4688, 0.9375, 0.5625 |
| `right_mid_leg` | `bone` | -7.5, 10, 0 | — | 7.5, 9, 0 | -0.4688, 0, 0.5625 |
| `left_hind_leg` | `bone` | 7.5, 10, 15 | — | -7.5, 9, 15 | 0.4688, 0.9375, 0.5625 |
| `body` | `bone` | 0, 0, 0 | — | 0, 19, 0 | 0, 0, 1.1875 |
| `head` | `body` | 0, 6.5, -19.48 | — | 0, 12.5, -19.48 | 0, -1.2175, 0.7812 |
| `nose` | `head` | 0, -4.5, -11.5 | — | 0, 17, -30.98 | 0, -1.9363, 1.0625 |
| `lower_beak` | `head` | 0, 2.5, -12.5 | — | 0, 10, -31.98 | 0, -1.9988, 0.625 |
| `right_ear` | `head` | -6.51, -7.5, -4.51 | — | 6.51, 20, -23.99 | -0.4069, -1.4994, 1.25 |
| `left_ear` | `head` | 6.51, -7.5, -4.51 | — | -6.51, 20, -23.99 | 0.4069, -1.4994, 1.25 |
| `left_mid_leg` | `bone` | 7.5, 10, 0 | — | -7.5, 9, 0 | 0.4688, 0, 0.5625 |
| `left_front_leg` | `bone` | 7.5, 10, -15 | — | -7.5, 9, -15 | 0.4688, -0.9375, 0.5625 |

## `monster.Witch` (13 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 1.501, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `head` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `nose` | `head` | 0, -2, 0 | — | 0, 24.499, 0 | 0, 0, 1.5234 |
| `mole` | `nose` | 0, -2, 0 | — | 0, 26.499, 0 | 0, 0, 1.6406 |
| `hat` | `head` | -5, -10.031, -5 | — | 5, 32.53, -5 | -0.293, -0.293, 1.994 |
| `hat_rim` | `hat` | 0, 0, 0 | -90, 0, 0 | 5, 32.53, -5 | -0.293, -0.293, 1.994 |
| `hat2` | `hat` | 1.75, -4, 2 | -3, 0, 1.5 | 3.25, 36.53, -3 | -0.1904, -0.1758, 2.2283 |
| `hat3` | `hat2` | 1.75, -4, 2 | -6, 0, 3 | 1.5, 40.53, -1 | -0.082, -0.0465, 2.4535 |
| `hat4` | `hat3` | 1.75, -2, 2 | -12, 0, 6 | -0.25, 42.53, 1 | 0.0283, 0.0873, 2.5425 |
| `arms` | `root` | 0, 3, -1 | -43, 0, 0 | 0, 19.499, -1 | 0, -0.0586, 1.2304 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 10.499, 0 | 0.1172, 0, 0.7031 |
| `body` | `root` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `jacket` | `body` | 0, 0, 0 | — | 0, 22.499, 0 | 0, 0, 1.4062 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 10.499, 0 | -0.1172, 0, 0.7031 |

## `monster.skeleton.Bogged` (14 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `mushrooms` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `brown_mushroom_3` | `mushrooms` | -2, -1, 4 | -90, 0, 45 | 2, 25, 4 | -0.125, 0.25, 1.5625 |
| `brown_mushroom_2` | `mushrooms` | -3, -8, -3 | 0, 135, 0 | 3, 32, -3 | -0.1875, -0.1875, 2 |
| `brown_mushroom_4` | `mushrooms` | -2, -1, 4 | -90, 0, 135 | 2, 25, 4 | -0.125, 0.25, 1.5625 |
| `red_mushroom_1` | `mushrooms` | 3, -8, 3 | 0, 45, 0 | -3, 32, 3 | 0.1875, 0.1875, 2 |
| `red_mushroom_2` | `mushrooms` | 3, -8, 3 | 0, 135, 0 | -3, 32, 3 | 0.1875, 0.1875, 2 |
| `brown_mushroom_1` | `mushrooms` | -3, -8, -3 | 0, 45, 0 | 3, 32, -3 | -0.1875, -0.1875, 2 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 2, 12, 0 | — | -2, 12, 0 | 0.125, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -2, 12, 0 | — | 2, 12, 0 | -0.125, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `animal.equine.Donkey` (14 bones)

Variants with their own pivots: `donkey_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 3.122, 0 | — | 0, 20.878, 0 | 0, 0, 1.3049 |
| `right_front_leg` | `root` | -4, 14, -10 | — | 4, 6.878, -10 | -0.2175, -0.5437, 0.5436 |
| `right_hind_leg` | `root` | -4, 14, 7 | — | 4, 6.878, 7 | -0.2175, 0.3806, 0.5436 |
| `head_parts` | `root` | 0, 4, -12 | 30, 0, 0 | 0, 16.878, -12 | 0, -0.6525, 1.0874 |
| `head` | `head_parts` | 0, 0, 0 | — | 0, 16.878, -12 | 0, -0.6525, 1.0874 |
| `right_ear` | `head` | -1.25, -10, 4 | 15, 0, -15 | 1.25, 26.878, -8 | -0.068, -0.736, 1.667 |
| `left_ear` | `head` | 1.25, -10, 4 | 15, 0, 15 | -1.25, 26.878, -8 | 0.068, -0.736, 1.667 |
| `mane` | `head_parts` | 0, 0, 0 | — | 0, 16.878, -12 | 0, -0.6525, 1.0874 |
| `upper_mouth` | `head_parts` | 0, 0, 0 | — | 0, 16.878, -12 | 0, -0.6525, 1.0874 |
| `left_hind_leg` | `root` | 4, 14, 7 | — | -4, 6.878, 7 | 0.2175, 0.3806, 0.5436 |
| `body` | `root` | 0, 11, 5 | — | 0, 9.878, 5 | 0, 0.2719, 0.7067 |
| `right_chest` | `body` | -6, -8, 0 | 0, 90, 0 | 6, 17.878, 5 | -0.3263, 0.2719, 1.1417 |
| `tail` | `body` | 0, -5, 2 | 30, 0, 0 | 0, 14.878, 7 | 0, 0.3806, 0.9786 |
| `left_chest` | `body` | 6, -8, 0 | 0, -90, 0 | -6, 17.878, 5 | 0.3263, 0.2719, 1.1417 |
| `left_front_leg` | `root` | 4, 14, -10 | — | -4, 6.878, -10 | 0.2175, -0.5437, 0.5436 |

## `animal.equine.Mule` (14 bones)

Variants with their own pivots: `mule_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, 1.921, 0 | — | 0, 22.079, 0 | 0, 0, 1.3799 |
| `right_front_leg` | `root` | -4, 14, -10 | — | 4, 8.079, -10 | -0.23, -0.575, 0.5749 |
| `right_hind_leg` | `root` | -4, 14, 7 | — | 4, 8.079, 7 | -0.23, 0.4025, 0.5749 |
| `head_parts` | `root` | 0, 4, -12 | 30, 0, 0 | 0, 18.079, -12 | 0, -0.69, 1.1499 |
| `head` | `head_parts` | 0, 0, 0 | — | 0, 18.079, -12 | 0, -0.69, 1.1499 |
| `right_ear` | `head` | -1.25, -10, 4 | 15, 0, -15 | 1.25, 28.079, -8 | -0.0719, -0.7783, 1.7629 |
| `left_ear` | `head` | 1.25, -10, 4 | 15, 0, 15 | -1.25, 28.079, -8 | 0.0719, -0.7783, 1.7629 |
| `mane` | `head_parts` | 0, 0, 0 | — | 0, 18.079, -12 | 0, -0.69, 1.1499 |
| `upper_mouth` | `head_parts` | 0, 0, 0 | — | 0, 18.079, -12 | 0, -0.69, 1.1499 |
| `left_hind_leg` | `root` | 4, 14, 7 | — | -4, 8.079, 7 | 0.23, 0.4025, 0.5749 |
| `body` | `root` | 0, 11, 5 | — | 0, 11.079, 5 | 0, 0.2875, 0.7474 |
| `right_chest` | `body` | -6, -8, 0 | 0, 90, 0 | 6, 19.079, 5 | -0.345, 0.2875, 1.2074 |
| `tail` | `body` | 0, -5, 2 | 30, 0, 0 | 0, 16.079, 7 | 0, 0.4025, 1.0349 |
| `left_chest` | `body` | 6, -8, 0 | 0, -90, 0 | -6, 19.079, 5 | 0.345, 0.2875, 1.2074 |
| `left_front_leg` | `root` | 4, 14, -10 | — | -4, 8.079, -10 | 0.23, -0.575, 0.5749 |

## `monster.piglin.Piglin` (14 bones)

Variants with their own pivots: `piglin_baby`, `piglin_head`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_ear` | `head` | -4.5, -6, 0 | 0, 0, 30 | 4.5, 30, 0 | -0.2812, 0, 1.875 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `left_ear` | `head` | 4.5, -6, 0 | 0, 0, -30 | -4.5, 30, 0 | 0.2812, 0, 1.875 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `right_sleeve` | `right_arm` | 0, 0, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 1.9, 12, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_pants` | `left_leg` | 0, 0, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `left_sleeve` | `left_arm` | 0, 0, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -1.9, 12, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `right_pants` | `right_leg` | 0, 0, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `jacket` | `body` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `monster.piglin.PiglinBrute` (14 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_ear` | `head` | -4.5, -6, 0 | 0, 0, 30 | 4.5, 30, 0 | -0.2812, 0, 1.875 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `left_ear` | `head` | 4.5, -6, 0 | 0, 0, -30 | -4.5, 30, 0 | 0.2812, 0, 1.875 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `right_sleeve` | `right_arm` | 0, 0, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 1.9, 12, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_pants` | `left_leg` | 0, 0, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `left_sleeve` | `left_arm` | 0, 0, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -1.9, 12, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `right_pants` | `right_leg` | 0, 0, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `jacket` | `body` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `monster.zombie.ZombifiedPiglin` (14 bones)

Variants with their own pivots: `zombified_piglin_baby`.

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `right_ear` | `head` | -4.5, -6, 0 | 0, 0, 30 | 4.5, 30, 0 | -0.2812, 0, 1.875 |
| `hat` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `left_ear` | `head` | 4.5, -6, 0 | 0, 0, -30 | -4.5, 30, 0 | 0.2812, 0, 1.875 |
| `right_arm` | `root` | -5, 2, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `right_sleeve` | `right_arm` | 0, 0, 0 | — | 5, 22, 0 | -0.3125, 0, 1.375 |
| `left_leg` | `root` | 1.9, 12, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_pants` | `left_leg` | 0, 0, 0 | — | -1.9, 12, 0 | 0.1187, 0, 0.75 |
| `left_arm` | `root` | 5, 2, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `left_sleeve` | `left_arm` | 0, 0, 0 | — | -5, 22, 0 | 0.3125, 0, 1.375 |
| `right_leg` | `root` | -1.9, 12, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `right_pants` | `right_leg` | 0, 0, 0 | — | 1.9, 12, 0 | -0.1187, 0, 0.75 |
| `body` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `jacket` | `body` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |

## `animal.frog.Frog` (16 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | `root` | 0, 24, 0 | — | 0, 0, 0 | 0, 0, 0 |
| `left_leg` | `root` | 3.5, -3, 4 | — | -3.5, 3, 4 | 0.2188, 0.25, 0.1875 |
| `left_foot` | `left_leg` | 2, 3, 0 | — | -5.5, 0, 4 | 0.3438, 0.25, 0 |
| `right_leg` | `root` | -3.5, -3, 4 | — | 3.5, 3, 4 | -0.2188, 0.25, 0.1875 |
| `right_foot` | `right_leg` | -2, 3, 0 | — | 5.5, 0, 4 | -0.3438, 0.25, 0 |
| `body` | `root` | 0, -2, 4 | — | 0, 2, 4 | 0, 0.25, 0.125 |
| `head` | `body` | 0, -2, -1 | — | 0, 4, 3 | 0, 0.1875, 0.25 |
| `eyes` | `head` | -0.5, 0, 2 | — | 0.5, 4, 5 | -0.0312, 0.3125, 0.25 |
| `right_eye` | `eyes` | -1.5, -3, -6.5 | — | 2, 7, -1.5 | -0.125, -0.0938, 0.4375 |
| `left_eye` | `eyes` | 2.5, -3, -6.5 | — | -2, 7, -1.5 | 0.125, -0.0938, 0.4375 |
| `right_arm` | `body` | -4, -1, -6.5 | — | 4, 3, -2.5 | -0.25, -0.1562, 0.1875 |
| `right_hand` | `right_arm` | 0, 3, 0 | — | 4, 0, -2.5 | -0.25, -0.1562, 0 |
| `tongue` | `body` | 0, -1.01, 1 | — | 0, 3.01, 5 | 0, 0.3125, 0.1881 |
| `left_arm` | `body` | 4, -1, -6.5 | — | -4, 3, -2.5 | 0.25, -0.1562, 0.1875 |
| `left_hand` | `left_arm` | 0, 3, -1 | — | -4, 0, -3.5 | 0.25, -0.2188, 0 |
| `croaking_body` | `body` | 0, -1, -5 | — | 0, 3, -1 | 0, -0.0625, 0.1875 |

## `monster.ElderGuardian` (17 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `root` | — | 0, -32.422, 0 | — | 0, 56.422, 0 | 0, 0, 3.5263 |
| `head` | `root` | 0, 0, 0 | — | 0, 56.422, 0 | 0, 0, 3.5263 |
| `spike10` | `head` | 7.933, 23.933, 0 | 0, 0, 135 | -7.933, 32.489, 0 | 1.1651, 0, 0.0112 |
| `spike11` | `head` | -8, 24, 0 | 0, 0, 225 | 8, 32.421, 0 | -1.1751, 0, 0.0013 |
| `spike6` | `head` | 8.077, 16, 8.077 | 90, 225, 0 | -8.077, 40.422, 8.077 | 1.1863, 1.1863, 1.1764 |
| `spike7` | `head` | -8.06, 16, 8.06 | 90, 135, 0 | 8.06, 40.422, 8.06 | -1.1839, 1.1839, 1.1764 |
| `spike8` | `head` | 0, 23.988, 7.988 | 225, 0, 0 | 0, 32.433, 7.988 | 0, 1.1733, 0.0031 |
| `spike9` | `head` | 0, 23.927, -7.927 | 135, 0, 0 | 0, 32.494, -7.927 | 0, -1.1643, 0.0121 |
| `eye` | `head` | 0, 0, -8.25 | — | 0, 56.422, -8.25 | 0, -1.2117, 3.5263 |
| `tail0` | `head` | 0, 0, 0 | — | 0, 56.422, 0 | 0, 0, 3.5263 |
| `tail1` | `tail0` | -1.5, 0.5, 14 | — | 1.5, 55.922, 14 | -0.2203, 2.0562, 3.4529 |
| `tail2` | `tail1` | 0.5, 0.5, 6 | — | 1, 55.422, 20 | -0.1469, 2.9375, 3.3795 |
| `spike0` | `head` | 0, 7.92, 8.08 | 315, 0, 0 | 0, 48.502, 8.08 | 0, 1.1867, 2.3631 |
| `spike1` | `head` | 0, 7.957, -8.043 | 45, 0, 0 | 0, 48.465, -8.043 | 0, -1.1813, 2.3577 |
| `spike2` | `head` | 7.967, 8.033, 0 | 0, 0, 45 | -7.967, 48.388, 0 | 1.1701, 0, 2.3465 |
| `spike3` | `head` | -7.921, 8.079, 0 | 0, 0, 315 | 7.921, 48.342, 0 | -1.1634, 0, 2.3397 |
| `spike4` | `head` | -7.948, 16, -7.948 | 90, 45, 0 | 7.948, 40.422, -7.948 | -1.1673, -1.1673, 1.1764 |
| `spike5` | `head` | 8.023, 16, -8.023 | 90, 315, 0 | -8.023, 40.422, -8.023 | 1.1783, -1.1783, 1.1764 |

## `monster.Guardian` (17 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `head` | `root` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `spike10` | `head` | 7.933, 23.933, 0 | 0, 0, 135 | -7.933, 0.067, 0 | 0.4958, 0, 0.0042 |
| `spike11` | `head` | -8, 24, 0 | 0, 0, 225 | 8, 0, 0 | -0.5, 0, 0 |
| `spike6` | `head` | 8.077, 16, 8.077 | 90, 225, 0 | -8.077, 8, 8.077 | 0.5048, 0.5048, 0.5 |
| `spike7` | `head` | -8.06, 16, 8.06 | 90, 135, 0 | 8.06, 8, 8.06 | -0.5038, 0.5038, 0.5 |
| `spike8` | `head` | 0, 23.988, 7.988 | 225, 0, 0 | 0, 0.012, 7.988 | 0, 0.4993, 0.0007 |
| `spike9` | `head` | 0, 23.927, -7.927 | 135, 0, 0 | 0, 0.073, -7.927 | 0, -0.4954, 0.0046 |
| `eye` | `head` | 0, 0, -8.25 | — | 0, 24, -8.25 | 0, -0.5156, 1.5 |
| `tail0` | `head` | 0, 0, 0 | — | 0, 24, 0 | 0, 0, 1.5 |
| `tail1` | `tail0` | -1.5, 0.5, 14 | — | 1.5, 23.5, 14 | -0.0938, 0.875, 1.4688 |
| `tail2` | `tail1` | 0.5, 0.5, 6 | — | 1, 23, 20 | -0.0625, 1.25, 1.4375 |
| `spike0` | `head` | 0, 7.92, 8.08 | 315, 0, 0 | 0, 16.08, 8.08 | 0, 0.505, 1.005 |
| `spike1` | `head` | 0, 7.957, -8.043 | 45, 0, 0 | 0, 16.043, -8.043 | 0, -0.5027, 1.0027 |
| `spike2` | `head` | 7.967, 8.033, 0 | 0, 0, 45 | -7.967, 15.967, 0 | 0.4979, 0, 0.9979 |
| `spike3` | `head` | -7.921, 8.079, 0 | 0, 0, 315 | 7.921, 15.921, 0 | -0.4951, 0, 0.9951 |
| `spike4` | `head` | -7.948, 16, -7.948 | 90, 45, 0 | 7.948, 8, -7.948 | -0.4967, -0.4967, 0.5 |
| `spike5` | `head` | 8.023, 16, -8.023 | 90, 315, 0 | -8.023, 8, -8.023 | 0.5014, -0.5014, 0.5 |

## `boss.enderdragon.EnderDragon` (36 bones)

| bone | parent | class pivot (x, y, z) | class rotation | Blockbench pivot | Blender pivot |
|---|---|---|---|---|---|
| `neck4` | `root` | 0, 20, -52 | — | 0, 4, -52 | 0, -3.25, 0.25 |
| `neck3` | `root` | 0, 20, -42 | — | 0, 4, -42 | 0, -2.625, 0.25 |
| `tail11` | `root` | 0, 10, 170 | — | 0, 14, 170 | 0, 10.625, 0.875 |
| `neck0` | `root` | 0, 20, -12 | — | 0, 4, -12 | 0, -0.75, 0.25 |
| `body` | `root` | 0, 20, 8 | — | 0, 4, 8 | 0, 0.5, 0.25 |
| `right_front_leg` | `body` | -12, 0, -6 | 74.5, 0, 0 | 12, 4, 2 | -0.75, 0.125, 0.25 |
| `right_front_leg_tip` | `right_front_leg` | 0, 20, -1 | -28.6, 0, 0 | 12, -16, 1 | -0.75, 1.3127, -0.1446 |
| `right_front_foot` | `right_front_leg_tip` | 0, 23, 0 | 43, 0, 0 | 12, -39, 1 | -0.75, 2.3439, -1.1461 |
| `right_hind_leg` | `body` | -16, -4, 34 | 57.3, 0, 0 | 16, 8, 42 | -1, 2.625, 0.5 |
| `right_hind_leg_tip` | `right_hind_leg` | 0, 32, -4 | 28.6, 0, 0 | 16, -24, 38 | -1, 4.1729, -0.791 |
| `right_hind_foot` | `right_hind_leg_tip` | 0, 31, 4 | 43, 0, 0 | 16, -55, 42 | -1, 6.1232, -0.6787 |
| `right_wing` | `body` | -12, -15, -6 | — | 12, 19, 2 | -0.75, 0.125, 1.1875 |
| `right_wing_tip` | `right_wing` | -56, 0, 0 | — | 68, 19, 2 | -4.25, 0.125, 1.1875 |
| `left_wing` | `body` | 12, -15, -6 | — | -12, 19, 2 | 0.75, 0.125, 1.1875 |
| `left_wing_tip` | `left_wing` | 56, 0, 0 | — | -68, 19, 2 | 4.25, 0.125, 1.1875 |
| `left_hind_leg` | `body` | 16, -4, 34 | 57.3, 0, 0 | -16, 8, 42 | 1, 2.625, 0.5 |
| `left_hind_leg_tip` | `left_hind_leg` | 0, 32, -4 | 28.6, 0, 0 | -16, -24, 38 | 1, 4.1729, -0.791 |
| `left_hind_foot` | `left_hind_leg_tip` | 0, 31, 4 | 43, 0, 0 | -16, -55, 42 | 1, 6.1232, -0.6787 |
| `left_front_leg` | `body` | 12, 0, -6 | 74.5, 0, 0 | -12, 4, 2 | 0.75, 0.125, 0.25 |
| `left_front_leg_tip` | `left_front_leg` | 0, 20, -1 | -28.6, 0, 0 | -12, -16, 1 | 0.75, 1.3127, -0.1446 |
| `left_front_foot` | `left_front_leg_tip` | 0, 23, 0 | 43, 0, 0 | -12, -39, 1 | 0.75, 2.3439, -1.1461 |
| `neck2` | `root` | 0, 20, -32 | — | 0, 4, -32 | 0, -2, 0.25 |
| `neck1` | `root` | 0, 20, -22 | — | 0, 4, -22 | 0, -1.375, 0.25 |
| `head` | `root` | 0, 20, -62 | — | 0, 4, -62 | 0, -3.875, 0.25 |
| `jaw` | `head` | 0, 4, -8 | — | 0, 0, -70 | 0, -4.375, 0 |
| `tail0` | `root` | 0, 10, 60 | — | 0, 14, 60 | 0, 3.75, 0.875 |
| `tail1` | `root` | 0, 10, 70 | — | 0, 14, 70 | 0, 4.375, 0.875 |
| `tail2` | `root` | 0, 10, 80 | — | 0, 14, 80 | 0, 5, 0.875 |
| `tail3` | `root` | 0, 10, 90 | — | 0, 14, 90 | 0, 5.625, 0.875 |
| `tail4` | `root` | 0, 10, 100 | — | 0, 14, 100 | 0, 6.25, 0.875 |
| `tail5` | `root` | 0, 10, 110 | — | 0, 14, 110 | 0, 6.875, 0.875 |
| `tail10` | `root` | 0, 10, 160 | — | 0, 14, 160 | 0, 10, 0.875 |
| `tail6` | `root` | 0, 10, 120 | — | 0, 14, 120 | 0, 7.5, 0.875 |
| `tail7` | `root` | 0, 10, 130 | — | 0, 14, 130 | 0, 8.125, 0.875 |
| `tail8` | `root` | 0, 10, 140 | — | 0, 14, 140 | 0, 8.75, 0.875 |
| `tail9` | `root` | 0, 10, 150 | — | 0, 14, 150 | 0, 9.375, 0.875 |
