# Boss bars

Call these on the **server**. The bar follows a `LivingEntity`, and its fill is the entity's health.

## Adding a boss bar

### In code

`com.animationlib.api.BossBar.bossbar` has three overloads:

```java
import com.animationlib.api.BossBar;
import net.minecraft.resources.Identifier;
import net.minecraft.world.BossEvent;
import net.minecraft.world.entity.LivingEntity;

// With an image
BossBar.bossbar("boss1", BossEvent.BossBarColor.RED, "My Boss",
        Identifier.fromNamespaceAndPath("<modid>", "<imagename>"), entity);

// With the vanilla texture
BossBar.bossbar("boss1", BossEvent.BossBarColor.RED, "My Boss", entity);

// No id: the id is the entity's UUID
BossBar.bossbar(BossEvent.BossBarColor.RED, "My Boss", entity);
```

Colors: `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE`.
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
### With the command (operators only)

```
/animationbossbar show <id> <target> <color> <image|none> <title>
```

Example: `/animationbossbar show boss1 @e[type=zombie,limit=1] red <modid>:<imagename> My Boss`

`<target>` must be one living entity, `<color>` is lowercase, `none` means the vanilla texture,
and the title is the rest of the line.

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
