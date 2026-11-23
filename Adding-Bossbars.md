# Boss bars

Call these on the **server**. The bar follows a `LivingEntity`, and its fill is the entity's health.

## Adding a boss bar

### In code

`com.animationlib.api.BossBar.bossbar` has these overloads:

```java
import com.animationlib.api.BossBar;
import net.minecraft.resources.Identifier;
import net.minecraft.world.BossEvent;
import net.minecraft.world.entity.LivingEntity;

// With an image
BossBar.bossbar("boss1", BossEvent.BossBarColor.RED, "My Boss",
        Identifier.fromNamespaceAndPath("<modid>", "<imagename>"), entity);

// With an image, tinted by an RGB color
BossBar.bossbar("boss1", BossEvent.BossBarColor.RED, "My Boss",
        Identifier.fromNamespaceAndPath("<modid>", "<imagename>"), 0xff8800, entity);

// With the vanilla texture
BossBar.bossbar("boss1", BossEvent.BossBarColor.RED, "My Boss", entity);

// No id: the id is the entity's UUID
BossBar.bossbar(BossEvent.BossBarColor.RED, "My Boss", entity);
```

Colors: `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE`. This is vanilla's own color
for the bar, used as-is for the vanilla texture; a client with animationlib replaces it with an
image and/or RGB color if either is given (see below), so for those clients it mostly only matters
as the fallback for players without this mod.

Calling again with the same id updates that bar instead of adding a second one.

### Images

Put a PNG at `assets/<modid>/animationlib/bossbar/<imagename>.png`. It is drawn 182 px wide
(height follows its proportions): bright where the bar is full, dimmed where it is empty.
If the image is missing, the vanilla bar is shown.
### Layers
To add Layers, name your image files in this way:
```
<name>layer<number>.png
```
Layer 0 is the bottom, the last layer is the top.
PNG files are needed.

### RGB color

The `rgb` overload above takes a packed `0xRRGGBB` int (e.g. `0xff8800`):

- **With an image**, it tints that image.
- **Without an image**, it replaces the vanilla bar texture with a solid bar in that color
  instead (182x5 px, matching vanilla's own size).

`0xffffff` means no tint (with an image) or the plain vanilla texture (without one) — the
behavior of the plain overloads above.

### With the command (operators only)

```
/animationbossbar show <id> <target> <color> <image|none> <title>
```

Example: `/animationbossbar show boss1 @e[type=zombie,limit=1] red <modid>:<imagename> My Boss`

`<target>` must be one living entity, and the title is the rest of the line.

`<color>` is either one of the named colors above (lowercase), or a 6-digit hex RGB value with
no `#` (e.g. `ff8800`, not `#ff8800` — the argument can't contain that character). A hex color
tints `<image>`, or, with `none`, draws a solid bar in that color instead of the vanilla texture:

```
/animationbossbar show boss1 @e[type=zombie,limit=1] ff8800 <modid>:<imagename> My Boss
/animationbossbar show boss1 @e[type=zombie,limit=1] ff8800 none My Boss
```

## Removing a boss bar

Bars are removed automatically when the entity dies or is discarded. They are saved with the
world, and hidden while their entity is unloaded.

```java
BossBar.remove("boss1");   // by id; returns true if it existed
BossBar.remove(entity);    // only for bars made without an id
```

```
/animationbossbar remove <id>
```
