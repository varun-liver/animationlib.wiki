# Item pivots

Where the held item sits and pivots, for the `item`, `item_left` and `item_right` bones. Read from the Minecraft 26.3 client jar: the hand transform comes
from `ItemInHandLayer` and the models' `display` blocks.

## How a held item is placed

For an armed mob, in third person, vanilla builds the item's position in this order, and animationlib's item bones
are applied at the end of step 3, right before step 4:

1. **`translateToHand`:** the model root, then the holding arm bone (`right_arm` or `left_arm`), with that arm's
   own pivot and rotation. The slim (Alex) player model also moves the arm 0.5 px toward the body here.
2. **Rotate** -90 degrees about x, then 180 degrees about y.
3. **Translate** `(+1, 2, -10) / 16` blocks for the right hand and `(-1, 2, -10) / 16` for the left, in the rotated
   axes (baby models use `(0, 1, -4.5)`). This is the **hand anchor**. Swing and item-use animations (bow, spear,
   eating) are applied after it. **The `item` bones pivot here.**
4. **The model's display transform** (below): translate, rotate, scale, then the model is centred on its own origin.

So the `item` bone rotates around the hand anchor, not around the item. The item's own origin ends up displaced from the
anchor by the display **translation**, in the item's axes.

## Item axes

With the arm hanging straight (rest pose), the item's axes in the mob's model space (y down, the front is -z) are:

| item axis | points along | in words |
|---|---|---|
| +x | model -x | toward the mob's right |
| +y | model -z | forward |
| +z | model -y | up |

Positions of `item` bones are in pixels along these axes. Rotations are applied in the order x, then y, then z (model
bones use z, y, x). Left-hand display transforms mirror the right-hand ones (x translation and the y and z rotations
change sign) unless the model gives its own, which the tables show.

## The hand anchor on the player

Where the anchor sits in the rest pose, from the arm pivot plus the offset above:

| hand | class (x, y, z) | Blockbench (x, y, z) | Blender (x, y, z) |
|---|---|---|---|
| right | -6, 12, -2 | 6, 12, -2 | -0.375, -0.125, 0.75 |
| left | 6, 12, -2 | -6, 12, -2 | 0.375, -0.125, 0.75 |
| right, slim | -5.5, 12, -2 | 5.5, 12, -2 | -0.3438, -0.125, 0.75 |
| left, slim | 5.5, 12, -2 | -5.5, 12, -2 | 0.3438, -0.125, 0.75 |

The columns mean the same as in MOB_PIVOTS.md: class is model pixels with y down, Blockbench is the Java entity format
(x mirrored, y up from the feet), and Blender is blocks with Z up. This is the middle of the bottom of the arm, on the
arm's front face. Other armed mobs use the same offset from their own arm bone: take the `right_arm` or `left_arm` pivot
in MOB_PIVOTS.md and add `(-1, 10, -2)` for the right hand or `(+1, 10, -2)` for the left (class values).

## The item's own origin

Every item model's origin is the middle of the model, `[8, 8, 8]` in the model's 0 to 16 box:

- **Block items** are the block model, so the origin is the centre of the cube (dirt: 8 px in from every face).
- **Flat items** (`item/generated`, `item/handheld`) are a 16 by 16 sprite one pixel thick, so the origin is the middle of
  the sprite, half way through its thickness. For a sword that is the middle of the blade, not the grip.
- **Special models** (chests, banners, beds, shields, the trident, ...) are placed by their own renderers; the display
  transform below is still what positions them.

The display transform sets where that origin lands: its **translation** is the origin's offset from the hand anchor, in
item axes and unscaled, then it is rotated and scaled about itself. To spin an item around its own middle, rotate the
`item` bone and also add a position that cancels the swing about the anchor: the item's middle is at the
translation in the table, so the position needed is `translation - rotation * translation`.

## Display transforms

The `thirdperson_righthand` display of each item's model, after following its parent chain (an item with several
models, such as a bow while being drawn, is listed under its default model). Rotation is in degrees, translation in
pixels, and scale is a multiplier. Groups are sorted by size.


### Group 1: Flat items (sprite) (697 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 0, 0) | (0, 3, 1) | (0.55, 0.55, 0.55) |
| left hand | mirrors the right hand | | |

Base models: `builtin/generated`

`abandoned_camp_map`, `acacia_boat`, `acacia_chest_boat`, `acacia_door`, `acacia_hanging_sign`, `acacia_sapling`, `acacia_sign`, `activator_rail`, `allay_spawn_egg`, `allium`, `amethyst_cluster`, `amethyst_shard`, `angler_pottery_sherd`, `apple`, `archer_pottery_sherd`, `armadillo_scute`, `armadillo_spawn_egg`, `armor_stand`, `arms_up_pottery_sherd`, `arrow`, `axolotl_bucket`, `axolotl_spawn_egg`, `azure_bluet`, `baked_potato`, `bamboo_chest_raft`, `bamboo_door`, `bamboo_hanging_sign`, `bamboo_raft`, `bamboo_sign`, `barrier`, `bat_spawn_egg`, `bee_spawn_egg`, `beef`, `beetroot`, `beetroot_seeds`, `beetroot_soup`, `bell`, `birch_boat`, `birch_chest_boat`, `birch_door`, `birch_hanging_sign`, `birch_sapling`, `birch_sign`, `black_bundle`, `black_candle`, `black_cushion`, `black_dye`, `black_harness`, `black_stained_glass_pane`, `blade_pottery_sherd`, `blaze_powder`, `blaze_spawn_egg`, `blue_bundle`, `blue_candle`, `blue_cushion`, `blue_dye`, `blue_egg`, `blue_harness`, `blue_orchid`, `blue_stained_glass_pane`, `bogged_spawn_egg`, `bolt_armor_trim_smithing_template`, `bone_meal`, `book`, `bordure_indented_banner_pattern`, `bowl`, `brain_coral`, `brain_coral_fan`, `bread`, `breeze_spawn_egg`, `brewer_pottery_sherd`, `brewing_stand`, `brick`, `brown_bundle`, `brown_candle`, `brown_cushion`, `brown_dye`, `brown_egg`, `brown_harness`, `brown_mushroom`, `brown_stained_glass_pane`, `bubble_coral`, `bubble_coral_fan`, `bucket`, `bundle`, `buried_ancient_city_map`, `buried_mineshaft_map`, `buried_treasure_map`, `buried_trial_chambers_map`, `burn_pottery_sherd`, `bush`, `cactus_flower`, `cake`, `camel_husk_spawn_egg`, `camel_spawn_egg`, `campfire`, `candle`, `carrot`, `cat_spawn_egg`, `cauldron`, `cave_spider_spawn_egg`, `chainmail_boots`, `chainmail_chestplate`, `chainmail_helmet`, `chainmail_leggings`, `charcoal`, `cherry_boat`, `cherry_chest_boat`, `cherry_door`, `cherry_hanging_sign`, `cherry_sapling`, `cherry_sign`, `chest_minecart`, `chicken`, `chicken_spawn_egg`, `chorus_fruit`, `clay_ball`, `clock`, `closed_eyeblossom`, `coal`, `coast_armor_trim_smithing_template`, `cobweb`, `cocoa_beans`, `cod`, `cod_bucket`, `cod_spawn_egg`, `command_block_minecart`, `comparator`, `compass`, `cooked_beef`, `cooked_chicken`, `cooked_cod`, `cooked_mutton`, `cooked_porkchop`, `cooked_rabbit`, `cooked_salmon`, `cookie`, `copper_bars`, `copper_boots`, `copper_chain`, `copper_chestplate`, `copper_door`, `copper_golem_spawn_egg`, `copper_helmet`, `copper_horse_armor`, `copper_ingot`, `copper_lantern`, `copper_leggings`, `copper_nautilus_armor`, `copper_nugget`, `copper_torch`, `cornflower`, `cow_spawn_egg`, `creaking_spawn_egg`, `creeper_banner_pattern`, `creeper_spawn_egg`, `crimson_door`, `crimson_fungus`, `crimson_hanging_sign`, `crimson_roots`, `crimson_sign`, `cyan_bundle`, `cyan_candle`, `cyan_cushion`, `cyan_dye`, `cyan_harness`, `cyan_stained_glass_pane`, `dandelion`, `danger_pottery_sherd`, `dark_oak_boat`, `dark_oak_chest_boat`, `dark_oak_door`, `dark_oak_hanging_sign`, `dark_oak_sapling`, `dark_oak_sign`, `dead_brain_coral`, `dead_brain_coral_fan`, `dead_bubble_coral`, `dead_bubble_coral_fan`, `dead_bush`, `dead_fire_coral`, `dead_fire_coral_fan`, `dead_horn_coral`, `dead_horn_coral_fan`, `dead_tube_coral`, `dead_tube_coral_fan`, `desert_pyramid_map`, `desert_village_map`, `detector_rail`, `diamond`, `diamond_boots`, `diamond_chestplate`, `diamond_helmet`, `diamond_horse_armor`, `diamond_leggings`, `diamond_nautilus_armor`, `disc_fragment_5`, `dolphin_spawn_egg`, `donkey_spawn_egg`, `dragon_breath`, `dried_kelp`, `drowned_spawn_egg`, `dune_armor_trim_smithing_template`, `echo_shard`, `egg`, `elder_guardian_spawn_egg`, `elytra`, `emerald`, `enchanted_book`, `enchanted_golden_apple`, `end_crystal`, `ender_dragon_spawn_egg`, `ender_eye`, `ender_pearl`, `enderman_spawn_egg`, `endermite_spawn_egg`, `evoker_spawn_egg`, `experience_bottle`, `explorer_pottery_sherd`, `exposed_copper_bars`, `exposed_copper_chain`, `exposed_copper_door`, `exposed_copper_lantern`, `eye_armor_trim_smithing_template`, `feather`, `fermented_spider_eye`, `fern`, `field_masoned_banner_pattern`, `filled_map`, `fire_charge`, `fire_coral`, `fire_coral_fan`, `firefly_bush`, `firework_rocket`, `firework_star`, `flint`, `flint_and_steel`, `flow_armor_trim_smithing_template`, `flow_banner_pattern`, `flow_pottery_sherd`, `flower_banner_pattern`, `flower_pot`, `fox_spawn_egg`, `friend_pottery_sherd`, `frog_spawn_egg`, `frogspawn`, `furnace_minecart`, `ghast_spawn_egg`, `ghast_tear`, `glass_bottle`, `glass_pane`, `glistering_melon_slice`, `globe_banner_pattern`, `glow_berries`, `glow_ink_sac`, `glow_item_frame`, `glow_lichen`, `glow_squid_spawn_egg`, `glowstone_dust`, `goat_spawn_egg`, `gold_ingot`, `gold_nugget`, `golden_apple`, `golden_boots`, `golden_carrot`, `golden_chestplate`, `golden_dandelion`, `golden_helmet`, `golden_horse_armor`, `golden_leggings`, `golden_nautilus_armor`, `gray_bundle`, `gray_candle`, `gray_cushion`, `gray_dye`, `gray_harness`, `gray_stained_glass_pane`, `green_bundle`, `green_candle`, `green_cushion`, `green_dye`, `green_harness`, `green_stained_glass_pane`, `guardian_spawn_egg`, `gunpowder`, `guster_banner_pattern`, `guster_pottery_sherd`, `happy_ghast_spawn_egg`, `heart_of_the_sea`, `heart_pottery_sherd`, `heartbreak_pottery_sherd`, `hoglin_spawn_egg`, `honey_bottle`, `honeycomb`, `hopper`, `hopper_minecart`, `horn_coral`, `horn_coral_fan`, `horse_spawn_egg`, `host_armor_trim_smithing_template`, `howl_pottery_sherd`, `husk_spawn_egg`, `ink_sac`, `iron_bars`, `iron_boots`, `iron_chain`, `iron_chestplate`, `iron_door`, `iron_golem_spawn_egg`, `iron_helmet`, `iron_horse_armor`, `iron_ingot`, `iron_leggings`, `iron_nautilus_armor`, `iron_nugget`, `item_frame`, `jungle_boat`, `jungle_chest_boat`, `jungle_door`, `jungle_hanging_sign`, `jungle_pyramid_map`, `jungle_sapling`, `jungle_sign`, `kelp`, `knowledge_book`, `ladder`, `lantern`, `lapis_lazuli`, `large_fern`, `lava_bucket`, `lead`, `leaf_litter`, `leather`, `leather_boots`, `leather_chestplate`, `leather_helmet`, `leather_horse_armor`, `leather_leggings`, `lever`, `light`, `light_blue_bundle`, `light_blue_candle`, `light_blue_cushion`, `light_blue_dye`, `light_blue_harness`, `light_blue_stained_glass_pane`, `light_gray_bundle`, `light_gray_candle`, `light_gray_cushion`, `light_gray_dye`, `light_gray_harness`, `light_gray_stained_glass_pane`, `lilac`, `lily_of_the_valley`, `lily_pad`, `lime_bundle`, `lime_candle`, `lime_cushion`, `lime_dye`, `lime_harness`, `lime_stained_glass_pane`, `lingering_potion`, `llama_spawn_egg`, `magenta_bundle`, `magenta_candle`, `magenta_cushion`, `magenta_dye`, `magenta_harness`, `magenta_stained_glass_pane`, `magma_cream`, `magma_cube_spawn_egg`, `mangrove_boat`, `mangrove_chest_boat`, `mangrove_door`, `mangrove_hanging_sign`, `mangrove_propagule`, `mangrove_sign`, `map`, `melon_seeds`, `melon_slice`, `milk_bucket`, `minecart`, `miner_pottery_sherd`, `mojang_banner_pattern`, `mooshroom_spawn_egg`, `mourner_pottery_sherd`, `mule_spawn_egg`, `mushroom_stew`, `music_disc_11`, `music_disc_13`, `music_disc_5`, `music_disc_blocks`, `music_disc_bounce`, `music_disc_cat`, `music_disc_chirp`, `music_disc_creator`, `music_disc_creator_music_box`, `music_disc_far`, `music_disc_lava_chicken`, `music_disc_mall`, `music_disc_mellohi`, `music_disc_otherside`, `music_disc_pigstep`, `music_disc_precipice`, `music_disc_relic`, `music_disc_stal`, `music_disc_strad`, `music_disc_tears`, `music_disc_wait`, `music_disc_ward`, `mutton`, `name_tag`, `nautilus_shell`, `nautilus_spawn_egg`, `nether_brick`, `nether_sprouts`, `nether_star`, `nether_wart`, `netherite_boots`, `netherite_chestplate`, `netherite_helmet`, `netherite_horse_armor`, `netherite_ingot`, `netherite_leggings`, `netherite_nautilus_armor`, `netherite_scrap`, `netherite_upgrade_smithing_template`, `oak_boat`, `oak_chest_boat`, `oak_door`, `oak_hanging_sign`, `oak_sapling`, `oak_sign`, `ocean_monument_map`, `ocelot_spawn_egg`, `ominous_bottle`, `ominous_trial_key`, `open_eyeblossom`, `orange_bundle`, `orange_candle`, `orange_cushion`, `orange_dye`, `orange_harness`, `orange_stained_glass_pane`, `orange_tulip`, `oxeye_daisy`, `oxidized_copper_bars`, `oxidized_copper_chain`, `oxidized_copper_door`, `oxidized_copper_lantern`, `painting`, `pale_hanging_moss`, `pale_oak_boat`, `pale_oak_chest_boat`, `pale_oak_door`, `pale_oak_hanging_sign`, `pale_oak_sapling`, `pale_oak_sign`, `panda_spawn_egg`, `paper`, `parched_spawn_egg`, `parrot_spawn_egg`, `peony`, `phantom_membrane`, `phantom_spawn_egg`, `pig_spawn_egg`, `piglin_banner_pattern`, `piglin_brute_spawn_egg`, `piglin_spawn_egg`, `pillager_spawn_egg`, `pink_bundle`, `pink_candle`, `pink_cushion`, `pink_dye`, `pink_harness`, `pink_petals`, `pink_stained_glass_pane`, `pink_tulip`, `pitcher_plant`, `pitcher_pod`, `plains_village_map`, `plenty_pottery_sherd`, `poisonous_potato`, `polar_bear_spawn_egg`, `poplar_boat`, `poplar_chest_boat`, `poplar_door`, `poplar_hanging_sign`, `poplar_sapling`, `poplar_sign`, `popped_chorus_fruit`, `poppy`, `porkchop`, `potato`, `potion`, `powder_snow_bucket`, `powered_rail`, `prismarine_crystals`, `prismarine_shard`, `prize_pottery_sherd`, `pufferfish`, `pufferfish_bucket`, `pufferfish_spawn_egg`, `pumpkin_pie`, `pumpkin_seeds`, `purple_bundle`, `purple_candle`, `purple_cushion`, `purple_dye`, `purple_harness`, `purple_stained_glass_pane`, `quartz`, `rabbit`, `rabbit_foot`, `rabbit_hide`, `rabbit_spawn_egg`, `rabbit_stew`, `rail`, `raiser_armor_trim_smithing_template`, `ravager_spawn_egg`, `raw_copper`, `raw_gold`, `raw_iron`, `recovery_compass`, `red_bundle`, `red_candle`, `red_cushion`, `red_dye`, `red_harness`, `red_mushroom`, `red_shrub`, `red_stained_glass_pane`, `red_tulip`, `redstone`, `redstone_torch`, `repeater`, `resin_brick`, `resin_clump`, `rib_armor_trim_smithing_template`, `rose_bush`, `rotten_flesh`, `saddle`, `salmon`, `salmon_bucket`, `salmon_spawn_egg`, `savanna_village_map`, `scrape_pottery_sherd`, `sculk_vein`, `sea_pickle`, `seagrass`, `sentry_armor_trim_smithing_template`, `shaper_armor_trim_smithing_template`, `sheaf_pottery_sherd`, `shears`, `sheep_spawn_egg`, `shelter_pottery_sherd`, `short_dry_grass`, `short_grass`, `shulker_shell`, `shulker_spawn_egg`, `silence_armor_trim_smithing_template`, `silverfish_spawn_egg`, `skeleton_horse_spawn_egg`, `skeleton_spawn_egg`, `skull_banner_pattern`, `skull_pottery_sherd`, `slime_ball`, `slime_spawn_egg`, `sniffer_egg`, `sniffer_spawn_egg`, `snort_pottery_sherd`, `snout_armor_trim_smithing_template`, `snow_golem_spawn_egg`, `snowball`, `snowy_village_map`, `soul_campfire`, `soul_lantern`, `soul_torch`, `spectral_arrow`, `spider_eye`, `spider_spawn_egg`, `spire_armor_trim_smithing_template`, `splash_potion`, `spruce_boat`, `spruce_chest_boat`, `spruce_door`, `spruce_hanging_sign`, `spruce_sapling`, `spruce_sign`, `squid_spawn_egg`, `stray_spawn_egg`, `strider_spawn_egg`, `string`, `structure_void`, `sugar`, `sugar_cane`, `sulfur_cube_bucket`, `sulfur_cube_spawn_egg`, `sunflower`, `suspicious_stew`, `swamp_hut_map`, `sweet_berries`, `tadpole_bucket`, `tadpole_spawn_egg`, `taiga_village_map`, `tall_dry_grass`, `tall_grass`, `tide_armor_trim_smithing_template`, `tipped_arrow`, `tnt_minecart`, `torch`, `torchflower`, `torchflower_seeds`, `totem_of_undying`, `trader_llama_spawn_egg`, `trial_key`, `tripwire_hook`, `tropical_fish`, `tropical_fish_bucket`, `tropical_fish_spawn_egg`, `tube_coral`, `tube_coral_fan`, `turtle_egg`, `turtle_helmet`, `turtle_scute`, `turtle_spawn_egg`, `twisting_vines`, `vex_armor_trim_smithing_template`, `vex_spawn_egg`, `villager_spawn_egg`, `vindicator_spawn_egg`, `vine`, `wandering_trader_spawn_egg`, `ward_armor_trim_smithing_template`, `warden_spawn_egg`, `warm_ocean_ruins_map`, `warped_door`, `warped_fungus`, `warped_hanging_sign`, `warped_roots`, `warped_sign`, `water_bucket`, `waxed_copper_bars`, `waxed_copper_chain`, `waxed_copper_door`, `waxed_copper_lantern`, `waxed_exposed_copper_bars`, `waxed_exposed_copper_chain`, `waxed_exposed_copper_door`, `waxed_exposed_copper_lantern`, `waxed_oxidized_copper_bars`, `waxed_oxidized_copper_chain`, `waxed_oxidized_copper_door`, `waxed_oxidized_copper_lantern`, `waxed_weathered_copper_bars`, `waxed_weathered_copper_chain`, `waxed_weathered_copper_door`, `waxed_weathered_copper_lantern`, `wayfinder_armor_trim_smithing_template`, `weathered_copper_bars`, `weathered_copper_chain`, `weathered_copper_door`, `weathered_copper_lantern`, `weeping_vines`, `wheat`, `wheat_seeds`, `white_bundle`, `white_candle`, `white_cushion`, `white_dye`, `white_harness`, `white_stained_glass_pane`, `white_tulip`, `wild_armor_trim_smithing_template`, `wildflowers`, `wind_charge`, `witch_spawn_egg`, `wither_rose`, `wither_skeleton_spawn_egg`, `wither_spawn_egg`, `wolf_armor`, `wolf_spawn_egg`, `woodland_mansion_map`, `writable_book`, `written_book`, `yellow_bundle`, `yellow_candle`, `yellow_cushion`, `yellow_dye`, `yellow_harness`, `yellow_stained_glass_pane`, `zoglin_spawn_egg`, `zombie_horse_spawn_egg`, `zombie_nautilus_spawn_egg`, `zombie_spawn_egg`, `zombie_villager_spawn_egg`, `zombified_piglin_spawn_egg`

### Group 2: Block items (634 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (75, 45, 0) | (0, 2.5, 0) | (0.375, 0.375, 0.375) |
| left hand | mirrors the right hand | | |

Base models: `block/block`

`acacia_button`, `acacia_fence`, `acacia_fence_gate`, `acacia_leaves`, `acacia_log`, `acacia_planks`, `acacia_slab`, `acacia_wood`, `amethyst_block`, `ancient_debris`, `andesite`, `andesite_slab`, `andesite_wall`, `anvil`, `azalea`, `azalea_leaves`, `bamboo_block`, `bamboo_button`, `bamboo_fence`, `bamboo_fence_gate`, `bamboo_mosaic`, `bamboo_mosaic_slab`, `bamboo_planks`, `bamboo_slab`, `barrel`, `basalt`, `beacon`, `bedrock`, `bee_nest`, `beehive`, `birch_button`, `birch_fence`, `birch_fence_gate`, `birch_leaves`, `birch_log`, `birch_planks`, `birch_slab`, `birch_wood`, `black_concrete`, `black_concrete_powder`, `black_concrete_slab`, `black_glazed_terracotta`, `black_stained_glass`, `black_terracotta`, `black_wool`, `black_wool_slab`, `blackstone`, `blackstone_slab`, `blackstone_wall`, `blast_furnace`, `blue_concrete`, `blue_concrete_powder`, `blue_concrete_slab`, `blue_glazed_terracotta`, `blue_ice`, `blue_stained_glass`, `blue_terracotta`, `blue_wool`, `blue_wool_slab`, `bone_block`, `bookshelf`, `brain_coral_block`, `brick_slab`, `brick_wall`, `bricks`, `brown_concrete`, `brown_concrete_powder`, `brown_concrete_slab`, `brown_glazed_terracotta`, `brown_mushroom_block`, `brown_stained_glass`, `brown_terracotta`, `brown_wool`, `brown_wool_slab`, `bubble_coral_block`, `budding_amethyst`, `cactus`, `calcite`, `cartography_table`, `carved_pumpkin`, `chain_command_block`, `cherry_button`, `cherry_fence`, `cherry_fence_gate`, `cherry_leaves`, `cherry_log`, `cherry_planks`, `cherry_slab`, `cherry_wood`, `chipped_anvil`, `chiseled_bookshelf`, `chiseled_cinnabar`, `chiseled_copper`, `chiseled_deepslate`, `chiseled_nether_bricks`, `chiseled_polished_blackstone`, `chiseled_quartz_block`, `chiseled_red_sandstone`, `chiseled_resin_bricks`, `chiseled_sandstone`, `chiseled_stone_bricks`, `chiseled_sulfur`, `chiseled_tuff`, `chiseled_tuff_bricks`, `chorus_flower`, `chorus_plant`, `cinnabar`, `cinnabar_brick_slab`, `cinnabar_brick_wall`, `cinnabar_bricks`, `cinnabar_slab`, `cinnabar_wall`, `clay`, `coal_block`, `coal_ore`, `coarse_dirt`, `cobbled_deepslate`, `cobbled_deepslate_slab`, `cobbled_deepslate_wall`, `cobblestone`, `cobblestone_slab`, `cobblestone_wall`, `command_block`, `composter`, `copper_block`, `copper_bulb`, `copper_grate`, `copper_ore`, `cracked_deepslate_bricks`, `cracked_deepslate_tiles`, `cracked_nether_bricks`, `cracked_polished_blackstone_bricks`, `cracked_stone_bricks`, `crafter`, `crafting_table`, `creaking_heart`, `crimson_button`, `crimson_fence`, `crimson_fence_gate`, `crimson_hyphae`, `crimson_nylium`, `crimson_planks`, `crimson_slab`, `crimson_stem`, `crying_obsidian`, `cut_copper`, `cut_copper_slab`, `cut_red_sandstone`, `cut_red_sandstone_slab`, `cut_sandstone`, `cut_sandstone_slab`, `cyan_concrete`, `cyan_concrete_powder`, `cyan_concrete_slab`, `cyan_glazed_terracotta`, `cyan_stained_glass`, `cyan_terracotta`, `cyan_wool`, `cyan_wool_slab`, `damaged_anvil`, `dark_oak_button`, `dark_oak_fence`, `dark_oak_fence_gate`, `dark_oak_leaves`, `dark_oak_log`, `dark_oak_planks`, `dark_oak_slab`, `dark_oak_wood`, `dark_prismarine`, `dark_prismarine_slab`, `dead_brain_coral_block`, `dead_bubble_coral_block`, `dead_fire_coral_block`, `dead_horn_coral_block`, `dead_tube_coral_block`, `deepslate`, `deepslate_brick_slab`, `deepslate_brick_wall`, `deepslate_bricks`, `deepslate_coal_ore`, `deepslate_copper_ore`, `deepslate_diamond_ore`, `deepslate_emerald_ore`, `deepslate_gold_ore`, `deepslate_iron_ore`, `deepslate_lapis_ore`, `deepslate_redstone_ore`, `deepslate_tile_slab`, `deepslate_tile_wall`, `deepslate_tiles`, `diamond_block`, `diamond_ore`, `diorite`, `diorite_slab`, `diorite_wall`, `dirt`, `dirt_path`, `dispenser`, `dragon_egg`, `dried_ghast`, `dried_kelp_block`, `dripstone_block`, `dropper`, `emerald_block`, `emerald_ore`, `enchanting_table`, `end_portal_frame`, `end_stone`, `end_stone_brick_slab`, `end_stone_brick_wall`, `end_stone_bricks`, `exposed_chiseled_copper`, `exposed_copper`, `exposed_copper_bulb`, `exposed_copper_grate`, `exposed_cut_copper`, `exposed_cut_copper_slab`, `farmland`, `fire_coral_block`, `fletching_table`, `flowering_azalea`, `flowering_azalea_leaves`, `furnace`, `gilded_blackstone`, `glass`, `glowstone`, `gold_block`, `gold_ore`, `granite`, `granite_slab`, `granite_wall`, `grass_block`, `gravel`, `gray_concrete`, `gray_concrete_powder`, `gray_concrete_slab`, `gray_glazed_terracotta`, `gray_stained_glass`, `gray_terracotta`, `gray_wool`, `gray_wool_slab`, `green_concrete`, `green_concrete_powder`, `green_concrete_slab`, `green_glazed_terracotta`, `green_stained_glass`, `green_terracotta`, `green_wool`, `green_wool_slab`, `grindstone`, `hay_block`, `honey_block`, `honeycomb_block`, `horn_coral_block`, `ice`, `infested_chiseled_stone_bricks`, `infested_cobblestone`, `infested_cracked_stone_bricks`, `infested_deepslate`, `infested_mossy_stone_bricks`, `infested_stone`, `infested_stone_bricks`, `iron_block`, `iron_ore`, `jack_o_lantern`, `jigsaw`, `jukebox`, `jungle_button`, `jungle_fence`, `jungle_fence_gate`, `jungle_leaves`, `jungle_log`, `jungle_planks`, `jungle_slab`, `jungle_wood`, `lapis_block`, `lapis_ore`, `lectern`, `light_blue_concrete`, `light_blue_concrete_powder`, `light_blue_concrete_slab`, `light_blue_glazed_terracotta`, `light_blue_stained_glass`, `light_blue_terracotta`, `light_blue_wool`, `light_blue_wool_slab`, `light_gray_concrete`, `light_gray_concrete_powder`, `light_gray_concrete_slab`, `light_gray_glazed_terracotta`, `light_gray_stained_glass`, `light_gray_terracotta`, `light_gray_wool`, `light_gray_wool_slab`, `lime_concrete`, `lime_concrete_powder`, `lime_concrete_slab`, `lime_glazed_terracotta`, `lime_stained_glass`, `lime_terracotta`, `lime_wool`, `lime_wool_slab`, `lodestone`, `loom`, `magenta_concrete`, `magenta_concrete_powder`, `magenta_concrete_slab`, `magenta_glazed_terracotta`, `magenta_stained_glass`, `magenta_terracotta`, `magenta_wool`, `magenta_wool_slab`, `magma_block`, `mangrove_button`, `mangrove_fence`, `mangrove_fence_gate`, `mangrove_leaves`, `mangrove_log`, `mangrove_planks`, `mangrove_roots`, `mangrove_slab`, `mangrove_wood`, `melon`, `moss_block`, `mossy_cobblestone`, `mossy_cobblestone_slab`, `mossy_cobblestone_wall`, `mossy_stone_brick_slab`, `mossy_stone_brick_wall`, `mossy_stone_bricks`, `mud`, `mud_brick_slab`, `mud_brick_wall`, `mud_bricks`, `muddy_mangrove_roots`, `mushroom_stem`, `mycelium`, `nether_brick_fence`, `nether_brick_slab`, `nether_brick_wall`, `nether_bricks`, `nether_gold_ore`, `nether_quartz_ore`, `nether_wart_block`, `netherite_block`, `netherrack`, `note_block`, `oak_button`, `oak_fence`, `oak_fence_gate`, `oak_leaves`, `oak_log`, `oak_planks`, `oak_slab`, `oak_wood`, `observer`, `obsidian`, `ochre_froglight`, `orange_concrete`, `orange_concrete_powder`, `orange_concrete_slab`, `orange_glazed_terracotta`, `orange_poplar_leaves`, `orange_stained_glass`, `orange_terracotta`, `orange_wool`, `orange_wool_slab`, `oxidized_chiseled_copper`, `oxidized_copper`, `oxidized_copper_bulb`, `oxidized_copper_grate`, `oxidized_cut_copper`, `oxidized_cut_copper_slab`, `packed_ice`, `packed_mud`, `pale_moss_block`, `pale_oak_button`, `pale_oak_fence`, `pale_oak_fence_gate`, `pale_oak_leaves`, `pale_oak_log`, `pale_oak_planks`, `pale_oak_slab`, `pale_oak_wood`, `pearlescent_froglight`, `petrified_oak_slab`, `pink_concrete`, `pink_concrete_powder`, `pink_concrete_slab`, `pink_glazed_terracotta`, `pink_stained_glass`, `pink_terracotta`, `pink_wool`, `pink_wool_slab`, `piston`, `podzol`, `polished_andesite`, `polished_andesite_slab`, `polished_basalt`, `polished_blackstone`, `polished_blackstone_brick_slab`, `polished_blackstone_brick_wall`, `polished_blackstone_bricks`, `polished_blackstone_button`, `polished_blackstone_slab`, `polished_blackstone_wall`, `polished_cinnabar`, `polished_cinnabar_slab`, `polished_cinnabar_wall`, `polished_deepslate`, `polished_deepslate_slab`, `polished_deepslate_wall`, `polished_diorite`, `polished_diorite_slab`, `polished_granite`, `polished_granite_slab`, `polished_sulfur`, `polished_sulfur_slab`, `polished_sulfur_wall`, `polished_tuff`, `polished_tuff_slab`, `polished_tuff_wall`, `poplar_button`, `poplar_fence`, `poplar_fence_gate`, `poplar_log`, `poplar_planks`, `poplar_slab`, `poplar_wood`, `potent_sulfur`, `prismarine`, `prismarine_brick_slab`, `prismarine_bricks`, `prismarine_slab`, `prismarine_wall`, `pumpkin`, `purple_concrete`, `purple_concrete_powder`, `purple_concrete_slab`, `purple_glazed_terracotta`, `purple_stained_glass`, `purple_terracotta`, `purple_wool`, `purple_wool_slab`, `purpur_block`, `purpur_pillar`, `purpur_slab`, `quartz_block`, `quartz_bricks`, `quartz_pillar`, `quartz_slab`, `raw_copper_block`, `raw_gold_block`, `raw_iron_block`, `red_concrete`, `red_concrete_powder`, `red_concrete_slab`, `red_glazed_terracotta`, `red_mushroom_block`, `red_nether_brick_slab`, `red_nether_brick_wall`, `red_nether_bricks`, `red_poplar_leaves`, `red_sand`, `red_sandstone`, `red_sandstone_slab`, `red_sandstone_wall`, `red_stained_glass`, `red_terracotta`, `red_wool`, `red_wool_slab`, `redstone_block`, `redstone_lamp`, `redstone_ore`, `reinforced_deepslate`, `repeating_command_block`, `resin_block`, `resin_brick_slab`, `resin_brick_wall`, `resin_bricks`, `respawn_anchor`, `rooted_dirt`, `sand`, `sandstone`, `sandstone_slab`, `sandstone_wall`, `scaffolding`, `sculk`, `sculk_catalyst`, `sculk_sensor`, `sculk_shrieker`, `sea_lantern`, `shroomlight`, `slime_block`, `smithing_table`, `smoker`, `smooth_basalt`, `smooth_quartz`, `smooth_quartz_slab`, `smooth_red_sandstone`, `smooth_red_sandstone_slab`, `smooth_sandstone`, `smooth_sandstone_slab`, `smooth_stone`, `smooth_stone_slab`, `snow_block`, `soul_sand`, `soul_soil`, `spawner`, `sponge`, `spore_blossom`, `spruce_button`, `spruce_fence`, `spruce_fence_gate`, `spruce_leaves`, `spruce_log`, `spruce_planks`, `spruce_slab`, `spruce_wood`, `sticky_piston`, `stone`, `stone_brick_slab`, `stone_brick_wall`, `stone_bricks`, `stone_button`, `stone_slab`, `stonecutter`, `stripped_acacia_log`, `stripped_acacia_wood`, `stripped_bamboo_block`, `stripped_birch_log`, `stripped_birch_wood`, `stripped_cherry_log`, `stripped_cherry_wood`, `stripped_crimson_hyphae`, `stripped_crimson_stem`, `stripped_dark_oak_log`, `stripped_dark_oak_wood`, `stripped_jungle_log`, `stripped_jungle_wood`, `stripped_mangrove_log`, `stripped_mangrove_wood`, `stripped_oak_log`, `stripped_oak_wood`, `stripped_pale_oak_log`, `stripped_pale_oak_wood`, `stripped_poplar_log`, `stripped_poplar_wood`, `stripped_spruce_log`, `stripped_spruce_wood`, `stripped_warped_hyphae`, `stripped_warped_stem`, `structure_block`, `sulfur`, `sulfur_brick_slab`, `sulfur_brick_wall`, `sulfur_bricks`, `sulfur_slab`, `sulfur_wall`, `suspicious_gravel`, `suspicious_sand`, `target`, `terracotta`, `test_block`, `test_instance_block`, `tinted_glass`, `tnt`, `trial_spawner`, `tube_coral_block`, `tuff`, `tuff_brick_slab`, `tuff_brick_wall`, `tuff_bricks`, `tuff_slab`, `tuff_wall`, `vault`, `verdant_froglight`, `warped_button`, `warped_fence`, `warped_fence_gate`, `warped_hyphae`, `warped_nylium`, `warped_planks`, `warped_slab`, `warped_stem`, `warped_wart_block`, `waxed_chiseled_copper`, `waxed_copper_block`, `waxed_copper_bulb`, `waxed_copper_grate`, `waxed_cut_copper`, `waxed_cut_copper_slab`, `waxed_exposed_chiseled_copper`, `waxed_exposed_copper`, `waxed_exposed_copper_bulb`, `waxed_exposed_copper_grate`, `waxed_exposed_cut_copper`, `waxed_exposed_cut_copper_slab`, `waxed_oxidized_chiseled_copper`, `waxed_oxidized_copper`, `waxed_oxidized_copper_bulb`, `waxed_oxidized_copper_grate`, `waxed_oxidized_cut_copper`, `waxed_oxidized_cut_copper_slab`, `waxed_weathered_chiseled_copper`, `waxed_weathered_copper`, `waxed_weathered_copper_bulb`, `waxed_weathered_copper_grate`, `waxed_weathered_cut_copper`, `waxed_weathered_cut_copper_slab`, `weathered_chiseled_copper`, `weathered_copper`, `weathered_copper_bulb`, `weathered_copper_grate`, `weathered_cut_copper`, `weathered_cut_copper_slab`, `wet_sponge`, `white_concrete`, `white_concrete_powder`, `white_concrete_slab`, `white_glazed_terracotta`, `white_stained_glass`, `white_terracotta`, `white_wool`, `white_wool_slab`, `yellow_concrete`, `yellow_concrete_powder`, `yellow_concrete_slab`, `yellow_glazed_terracotta`, `yellow_poplar_leaves`, `yellow_stained_glass`, `yellow_terracotta`, `yellow_wool`, `yellow_wool_slab`

### Group 3: Block items (97 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (75, 45, 0) | (0, 2.5, 0) | (0.375, 0.375, 0.375) |
| left hand | (75, -135, 0) | (0, 2.5, 0) | (0.375, 0.375, 0.375) |

Base models: `block/block`

`acacia_stairs`, `andesite_stairs`, `bamboo_mosaic_stairs`, `bamboo_stairs`, `birch_stairs`, `black_concrete_stairs`, `black_wool_stairs`, `blackstone_stairs`, `blue_concrete_stairs`, `blue_wool_stairs`, `brick_stairs`, `brown_concrete_stairs`, `brown_wool_stairs`, `cherry_stairs`, `cinnabar_brick_stairs`, `cinnabar_stairs`, `cobbled_deepslate_stairs`, `cobblestone_stairs`, `crimson_stairs`, `cut_copper_stairs`, `cyan_concrete_stairs`, `cyan_wool_stairs`, `dark_oak_stairs`, `dark_prismarine_stairs`, `deepslate_brick_stairs`, `deepslate_tile_stairs`, `diorite_stairs`, `end_stone_brick_stairs`, `exposed_cut_copper_stairs`, `granite_stairs`, `gray_concrete_stairs`, `gray_wool_stairs`, `green_concrete_stairs`, `green_wool_stairs`, `jungle_stairs`, `light_blue_concrete_stairs`, `light_blue_wool_stairs`, `light_gray_concrete_stairs`, `light_gray_wool_stairs`, `lime_concrete_stairs`, `lime_wool_stairs`, `magenta_concrete_stairs`, `magenta_wool_stairs`, `mangrove_stairs`, `mossy_cobblestone_stairs`, `mossy_stone_brick_stairs`, `mud_brick_stairs`, `nether_brick_stairs`, `oak_stairs`, `orange_concrete_stairs`, `orange_wool_stairs`, `oxidized_cut_copper_stairs`, `pale_oak_stairs`, `pink_concrete_stairs`, `pink_wool_stairs`, `polished_andesite_stairs`, `polished_blackstone_brick_stairs`, `polished_blackstone_stairs`, `polished_cinnabar_stairs`, `polished_deepslate_stairs`, `polished_diorite_stairs`, `polished_granite_stairs`, `polished_sulfur_stairs`, `polished_tuff_stairs`, `poplar_stairs`, `prismarine_brick_stairs`, `prismarine_stairs`, `purple_concrete_stairs`, `purple_wool_stairs`, `purpur_stairs`, `quartz_stairs`, `red_concrete_stairs`, `red_nether_brick_stairs`, `red_sandstone_stairs`, `red_wool_stairs`, `resin_brick_stairs`, `sandstone_stairs`, `smooth_quartz_stairs`, `smooth_red_sandstone_stairs`, `smooth_sandstone_stairs`, `spruce_stairs`, `stone_brick_stairs`, `stone_stairs`, `sulfur_brick_stairs`, `sulfur_stairs`, `tuff_brick_stairs`, `tuff_stairs`, `warped_stairs`, `waxed_cut_copper_stairs`, `waxed_exposed_cut_copper_stairs`, `waxed_oxidized_cut_copper_stairs`, `waxed_weathered_cut_copper_stairs`, `weathered_cut_copper_stairs`, `white_concrete_stairs`, `white_wool_stairs`, `yellow_concrete_stairs`, `yellow_wool_stairs`

### Group 4: Block items (59 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (75, 45, 0) | (0, 2.5, 2) | (0.375, 0.375, 0.375) |
| left hand | mirrors the right hand | | |

Base models: `block/block`

`acacia_pressure_plate`, `acacia_trapdoor`, `bamboo_pressure_plate`, `bamboo_trapdoor`, `birch_pressure_plate`, `birch_trapdoor`, `black_carpet`, `blue_carpet`, `brown_carpet`, `cherry_pressure_plate`, `cherry_trapdoor`, `copper_trapdoor`, `crimson_pressure_plate`, `crimson_trapdoor`, `cyan_carpet`, `dark_oak_pressure_plate`, `dark_oak_trapdoor`, `daylight_detector`, `exposed_copper_trapdoor`, `gray_carpet`, `green_carpet`, `heavy_weighted_pressure_plate`, `iron_trapdoor`, `jungle_pressure_plate`, `jungle_trapdoor`, `light_blue_carpet`, `light_gray_carpet`, `light_weighted_pressure_plate`, `lime_carpet`, `magenta_carpet`, `mangrove_pressure_plate`, `mangrove_trapdoor`, `moss_carpet`, `oak_pressure_plate`, `oak_trapdoor`, `orange_carpet`, `oxidized_copper_trapdoor`, `pale_moss_carpet`, `pale_oak_pressure_plate`, `pale_oak_trapdoor`, `pink_carpet`, `polished_blackstone_pressure_plate`, `poplar_pressure_plate`, `poplar_trapdoor`, `purple_carpet`, `red_carpet`, `snow`, `spruce_pressure_plate`, `spruce_trapdoor`, `stone_pressure_plate`, `warped_pressure_plate`, `warped_trapdoor`, `waxed_copper_trapdoor`, `waxed_exposed_copper_trapdoor`, `waxed_oxidized_copper_trapdoor`, `waxed_weathered_copper_trapdoor`, `weathered_copper_trapdoor`, `white_carpet`, `yellow_carpet`

### Group 5: Flat items (sprite) (41 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, -90, 55) | (0, 4, 0.5) | (0.85, 0.85, 0.85) |
| left hand | (0, 90, -55) | (0, 4, 0.5) | (0.85, 0.85, 0.85) |

Base models: `builtin/generated`

`bamboo`, `blaze_rod`, `bone`, `breeze_rod`, `copper_axe`, `copper_hoe`, `copper_pickaxe`, `copper_shovel`, `copper_sword`, `debug_stick`, `diamond_axe`, `diamond_hoe`, `diamond_pickaxe`, `diamond_shovel`, `diamond_sword`, `golden_axe`, `golden_hoe`, `golden_pickaxe`, `golden_shovel`, `golden_sword`, `iron_axe`, `iron_hoe`, `iron_pickaxe`, `iron_shovel`, `iron_sword`, `netherite_axe`, `netherite_hoe`, `netherite_pickaxe`, `netherite_shovel`, `netherite_sword`, `stick`, `stone_axe`, `stone_hoe`, `stone_pickaxe`, `stone_shovel`, `stone_sword`, `wooden_axe`, `wooden_hoe`, `wooden_pickaxe`, `wooden_shovel`, `wooden_sword`

### Group 6: Special models (28 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (75, 315, 0) | (0, 2.5, 0) | (0.375, 0.375, 0.375) |
| left hand | mirrors the right hand | | |

Base models: `item/template_chest`, `item/template_shulker_box`

`black_shulker_box`, `blue_shulker_box`, `brown_shulker_box`, `chest`, `copper_chest`, `cyan_shulker_box`, `ender_chest`, `exposed_copper_chest`, `gray_shulker_box`, `green_shulker_box`, `light_blue_shulker_box`, `light_gray_shulker_box`, `lime_shulker_box`, `magenta_shulker_box`, `orange_shulker_box`, `oxidized_copper_chest`, `pink_shulker_box`, `purple_shulker_box`, `red_shulker_box`, `shulker_box`, `trapped_chest`, `waxed_copper_chest`, `waxed_exposed_copper_chest`, `waxed_oxidized_copper_chest`, `waxed_weathered_copper_chest`, `weathered_copper_chest`, `white_shulker_box`, `yellow_shulker_box`

### Group 7: Special models (17 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 90, 0) | (0, 2, 0.5) | (0.375, 0.375, 0.375) |
| left hand | mirrors the right hand | | |

Base models: `minecraft:item/decorated_pot`, `minecraft:item/template_banner`

`black_banner`, `blue_banner`, `brown_banner`, `cyan_banner`, `decorated_pot`, `gray_banner`, `green_banner`, `light_blue_banner`, `light_gray_banner`, `lime_banner`, `magenta_banner`, `orange_banner`, `pink_banner`, `purple_banner`, `red_banner`, `white_banner`, `yellow_banner`

### Group 8: Special models (17 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (30, 340, 0) | (0, 3, -2) | (0.23, 0.23, 0.23) |
| left hand | mirrors the right hand | | |

Base models: `block/template_bed`, `minecraft:block/straw_bed_head`

`black_bed`, `blue_bed`, `brown_bed`, `cyan_bed`, `gray_bed`, `green_bed`, `light_blue_bed`, `light_gray_bed`, `lime_bed`, `magenta_bed`, `orange_bed`, `pink_bed`, `purple_bed`, `red_bed`, `straw_bed`, `white_bed`, `yellow_bed`

### Group 9: Block items (13 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (75, 135, 0) | (-3, 1, 0) | (0.4, 0.4, 0.4) |
| left hand | mirrors the right hand | | |

Base models: `block/block`

`acacia_shelf`, `bamboo_shelf`, `birch_shelf`, `cherry_shelf`, `crimson_shelf`, `dark_oak_shelf`, `jungle_shelf`, `mangrove_shelf`, `oak_shelf`, `pale_oak_shelf`, `poplar_shelf`, `spruce_shelf`, `warped_shelf`

### Group 10: Special models (8 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, -45, 180) | (0, 5, 0) | (0.5, 0.5, 0.5) |
| left hand | mirrors the right hand | | |

Base models: `minecraft:item/template_copper_golem_statue`

`copper_golem_statue`, `exposed_copper_golem_statue`, `oxidized_copper_golem_statue`, `waxed_copper_golem_statue`, `waxed_exposed_copper_golem_statue`, `waxed_oxidized_copper_golem_statue`, `waxed_weathered_copper_golem_statue`, `weathered_copper_golem_statue`

### Group 11: Block items (8 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 0, 0) | (0, 2, 0.5) | (0.4, 0.4, 0.4) |
| left hand | mirrors the right hand | | |

Base models: `block/block`

`exposed_lightning_rod`, `lightning_rod`, `oxidized_lightning_rod`, `waxed_exposed_lightning_rod`, `waxed_lightning_rod`, `waxed_oxidized_lightning_rod`, `waxed_weathered_lightning_rod`, `weathered_lightning_rod`

### Group 12: Flat items (sprite) (7 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (5, 270, -40) | (0, 2, 2) | (1.7, 1.7, 0.85) |
| left hand | (5, -270, 40) | (0, 2, 2) | (1.7, 1.7, 0.85) |

Base models: `builtin/generated`

`copper_spear`, `diamond_spear`, `golden_spear`, `iron_spear`, `netherite_spear`, `stone_spear`, `wooden_spear`

### Group 13: Special models (7 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (45, 45, 0) | (0, 3, 0) | (0.5, 0.5, 0.5) |
| left hand | mirrors the right hand | | |

Base models: `minecraft:block/heavy_core`, `minecraft:item/template_skull`

`creeper_head`, `heavy_core`, `piglin_head`, `player_head`, `skeleton_skull`, `wither_skeleton_skull`, `zombie_head`

### Group 14: Special models (4 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 0, 0) | (0, 4, 1) | (0.55, 0.55, 0.55) |
| left hand | mirrors the right hand | | |

Base models: `block/block`, `builtin/generated`

`large_amethyst_bud`, `medium_amethyst_bud`, `small_amethyst_bud`, `small_dripleaf`

### Group 15: Flat items (sprite) (3 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 90, 55) | (0, 4, 2.5) | (0.85, 0.85, 0.85) |
| left hand | (0, -90, -55) | (0, 4, 2.5) | (0.85, 0.85, 0.85) |

Base models: `builtin/generated`

`carrot_on_a_stick`, `fishing_rod`, `warped_fungus_on_a_stick`

### Group 16: Flat items (sprite) (2 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 100, 0) | (-1, -1, 0) | (0.9, 0.9, 0.9) |
| left hand | mirrors the right hand | | |

Base models: `builtin/generated`

`pointed_dripstone`, `sulfur_spike`

### Group 17: Special models (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | none | none | none |
| left hand | mirrors the right hand | | |

Base models: `minecraft:item/air`

`air`

### Group 18: Block items (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 0, 0) | (0, 1, 0) | (0.55, 0.55, 0.55) |
| left hand | mirrors the right hand | | |

Base models: `block/block`

`big_dripleaf`

### Group 19: Flat items (sprite) (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (-80, 260, -40) | (-1, -2, 2.5) | (0.9, 0.9, 0.9) |
| left hand | (-80, -280, 40) | (-1, -2, 2.5) | (0.9, 0.9, 0.9) |

Base models: `builtin/generated`

`bow`

### Group 20: Flat items (sprite) (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 0, 45) | (0, 4, 0) | (0.9, 0.9, 0.9) |
| left hand | (0, 0, -45) | (0, 4, 0) | (0.9, 0.9, 0.9) |

Base models: `builtin/generated`

`brush`

### Group 21: Block items (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (75, 45, 0) | (0, 2.5, 0) | (0.375, 0.375, 0.375) |
| left hand | (75, -45, 0) | (0, 2.5, 0) | (0.375, 0.375, 0.375) |

Base models: `block/block`

`calibrated_sculk_sensor`

### Group 22: Special models (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (75, 315, 0) | (0, 2.5, 0) | (0.5, 0.5, 0.5) |
| left hand | mirrors the right hand | | |

Base models: `minecraft:item/conduit`

`conduit`

### Group 23: Flat items (sprite) (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (-90, 0, -60) | (2, 0.1, -3) | (0.9, 0.9, 0.9) |
| left hand | (-90, 0, 30) | (2, 0.1, -3) | (0.9, 0.9, 0.9) |

Base models: `builtin/generated`

`crossbow`

### Group 24: Special models (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 180, 0) | (0, -1, 2) | (0.5, 0.5, 0.5) |
| left hand | mirrors the right hand | | |

Base models: `item/template_skull`

`dragon_head`

### Group 25: Block items (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 0, 0) | (0, 0, 0) | (0.375, 0.375, 0.375) |
| left hand | mirrors the right hand | | |

Base models: `block/block`

`end_rod`

### Group 26: Flat items (sprite) (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 180, 0) | (0, 3, 1) | (0.55, 0.55, 0.55) |
| left hand | (0, 0, 0) | (0, 3, 1) | (0.55, 0.55, 0.55) |

Base models: `builtin/generated`

`goat_horn`

### Group 27: Flat items (sprite) (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 0, 0) | (0, 0, 1) | (0.55, 0.55, 0.55) |
| left hand | mirrors the right hand | | |

Base models: `builtin/generated`

`hanging_roots`

### Group 28: Flat items (sprite) (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, -90, 55) | (0, 4, 1) | (1, 1, 1) |
| left hand | (0, 90, -55) | (0, 4, 1) | (1, 1, 1) |

Base models: `builtin/generated`

`mace`

### Group 29: Special models (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (53, 0, 0) | (0, 2.25, 0.25) | (0.375, 0.375, 0.375) |
| left hand | mirrors the right hand | | |

Base models: `minecraft:block/shelf_mushroom_stage0`

`shelf_mushroom`

### Group 30: Special models (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 90, 0) | (10, 6, -4) | (1, 1, 1) |
| left hand | (0, 90, 0) | (10, 6, 12) | (1, 1, 1) |

Base models: `minecraft:item/shield`

`shield`

### Group 31: Special models (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 0, 0) | (0, -2, 0) | (1, 1, 1) |
| left hand | mirrors the right hand | | |

Base models: `minecraft:item/spyglass_in_hand`

`spyglass`

### Group 32: Special models (1 items)

| | rotation | translation | scale |
|---|---|---|---|
| right hand | (0, 60, 0) | (11, 17, -2) | (1, 1, 1) |
| left hand | (0, 60, 0) | (3, 17, 12) | (1, 1, 1) |

Base models: `minecraft:item/trident_in_hand`

`trident`
