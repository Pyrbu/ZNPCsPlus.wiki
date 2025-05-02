## This page provides a list of all NPC types available in ZNPCsPlus, including their supported properties, default values, and version compatibility.

### Common Properties
* **1.8+:** [`fire`](../wiki/Properties#fire), [`invisible`](../wiki/Properties#invisible), [`silent`](../wiki/Properties#silent), [`look`](../wiki/Properties#look), [`look_distance`](../wiki/Properties#look_distance), [`look_return`](../wiki/Properties#look_return), [`view_distance`](../wiki/Properties#view_distance), [`potion_color`](../wiki/Properties#potion_color), [`potion_ambient`](../wiki/Properties#potion_ambient), [`display_name`](../wiki/Properties#display_name), [`permission_required`](../wiki/Properties#permission_required), [`player_knockback`](../wiki/Properties#player_knockback), [`player_knockback_exempt_permission`](../wiki/Properties#player_knockback_exempt_permission), [`player_knockback_distance`](../wiki/Properties#player_knockback_distance), [`player_knockback_vertical`](../wiki/Properties#player_knockback_vertical), [`player_knockback_horizontal`](../wiki/Properties#player_knockback_horizontal), [`player_knockback_cooldown`](../wiki/Properties#player_knockback_cooldown), [`player_knockback_sound`](../wiki/Properties#player_knockback_sound), [`player_knockback_sound_name`](../wiki/Properties#player_knockback_sound_name), [`player_knockback_sound_volume`](../wiki/Properties#player_knockback_sound_volume), [`player_knockback_sound_pitch`](../wiki/Properties#player_knockback_sound_pitch)
* **1.9+:** [`glow`](../wiki/Properties#glow)
* **1.14+:** [`pose`](../wiki/Properties#pose)
* **1.17+:** [`shaking`](../wiki/Properties#shaking)
* **Non `player`:** [`dinnerbone`](../wiki/Properties#dinnerbone)
* **Living Entities (1.8+):** [`health`](../wiki/Properties#health), [`attribute_max_health`](../wiki/Properties#attribute_max_health)
* **Ageable, [Zombie](#zombie) and [Zoglin](#zoglin):** [`baby`](../wiki/Properties#baby)
* **[Horse](#horse), [Donkey](#donkey), [Mule](#mule), [Llama](#llama), [Trader Llama](#trader_llama), [Skeleton Horse](#skeleton_horse), [Zombie Horse](#zombie_horse), [Camel](#camel):** [`is_saddled`](../wiki/Properties#is_saddled), [`is_eating`](../wiki/Properties#is_eating), [`is_rearing`](../wiki/Properties#is_rearing), [`has_mouth_open`](../wiki/Properties#has_mouth_open)

### `player`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`skin_cape`](../wiki/Properties#skin_cape), [`skin_jacket`](../wiki/Properties#skin_jacket), [`skin_left_sleeve`](../wiki/Properties#skin_left_sleeve), [`skin_right_sleeve`](../wiki/Properties#skin_right_sleeve), [`skin_left_leg`](../wiki/Properties#skin_left_leg), [`skin_right_leg`](../wiki/Properties#skin_right_leg), [`skin_hat`](../wiki/Properties#skin_hat), [`shoulder_entity_left`](../wiki/Properties#shoulder_entity_left), [`shoulder_entity_right`](../wiki/Properties#shoulder_entity_right), [`force_body_rotation`](../wiki/Properties#force_body_rotation), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:**
  * [`skin_cape`](../wiki/Properties#skin_cape) - `true`
  * [`skin_jacket`](../wiki/Properties#skin_jacket) - `true`
  * [`skin_left_sleeve`](../wiki/Properties#skin_left_sleeve) - `true`
  * [`skin_right_sleeve`](../wiki/Properties#skin_right_sleeve) - `true`
  * [`skin_left_leg`](../wiki/Properties#skin_left_leg) - `true`
  * [`skin_right_leg`](../wiki/Properties#skin_right_leg) - `true`
  * [`skin_hat`](../wiki/Properties#skin_hat) - `true`

### `armor_stand`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`small`](../wiki/Properties#small), [`arms`](../wiki/Properties#arms), [`base_plate`](../wiki/Properties#base_plate), [`head_rotation`](../wiki/Properties#head_rotation), [`body_rotation`](../wiki/Properties#body_rotation), [`left_arm_rotation`](../wiki/Properties#left_arm_rotation), [`right_arm_rotation`](../wiki/Properties#right_arm_rotation), [`left_leg_rotation`](../wiki/Properties#left_leg_rotation), [`right_leg_rotation`](../wiki/Properties#right_leg_rotation)
* **Default Properties:** None

### `bat`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`hanging`](../wiki/Properties#hanging)
* **Default Properties:** None

### `blaze`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`blaze_on_fire`](../wiki/Properties#blaze_on_fire)
* **Default Properties:** None

### `cave_spider`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `chicken`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `cow`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `creeper`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`creeper_state`](../wiki/Properties#creeper_state), [`creeper_charged`](../wiki/Properties#creeper_charged)
* **Default Properties:** None

### `end_crystal`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`beam_target`](../wiki/Properties#beam_target), [`show_base`](../wiki/Properties#show_base)
* **Default Properties:** None

### `ender_dragon`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `enderman`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`enderman_held_block`](../wiki/Properties#enderman_held_block), [`enderman_screaming`](../wiki/Properties#enderman_screaming), [`enderman_staring`](../wiki/Properties#enderman_staring), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `endermite`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `ghast`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`attacking`](../wiki/Properties#attacking)
* **Default Properties:** None

### `giant`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `guardian`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`is_elder`](../wiki/Properties#is_elder) (1.8-1.10), [`is_retracting_spikes`](../wiki/Properties#is_retracting_spikes)
* **Default Properties:** None

### `horse`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`horse_type`](../wiki/Properties#horse_type), [`horse_style`](../wiki/Properties#horse_style), [`horse_color`](../wiki/Properties#horse_color), [`horse_armor`](../wiki/Properties#horse_armor), [`horse_armor`](../wiki/Properties#horse_armor) (1.8-1.13), [`chestplate`](../wiki/Properties#chestplate) (1.14+)
* **Default Properties:** None

### `iron_golem`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `magma_cube`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`size`](../wiki/Properties#size)
* **Default Properties:** None

### `mooshroom`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`mooshroom_variant`](../wiki/Properties#mooshroom_variant)
* **Default Properties:** None

### `ocelot`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`ocelot_type`](../wiki/Properties#ocelot_type) (1.8-1.13), [`tamed`](../wiki/Properties#tamed) (1.8-1.13), [`sitting`](../wiki/Properties#sitting) (1.8-1.13)
* **Default Properties:** None

### `pig`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`pig_saddled`](../wiki/Properties#pig_saddled)
* **Default Properties:** None

### `rabbit`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`rabbit_type`](../wiki/Properties#rabbit_type)
* **Default Properties:** None

### `sheep`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`sheep_color`](../wiki/Properties#sheep_color), [`sheep_sheared`](../wiki/Properties#sheep_sheared)
* **Default Properties:** None

### `silverfish`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `skeleton`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting), [`skeleton_type`](../wiki/Properties#skeleton_type) (1.8-1.10)
* **Default Properties:** None

### `skeleton_horse`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `slime`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`size`](../wiki/Properties#size)
* **Default Properties:** None

### `snow_golem`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`derpy_snowgolem`](../wiki/Properties#derpy_snowgolem)
* **Default Properties:** None

### `spider`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `squid`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `villager`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`hand`](../wiki/Properties#hand), [`villager_type`](../wiki/Properties#villager_type), [`villager_profession`](../wiki/Properties#villager_profession), [`villager_level`](../wiki/Properties#villager_level)
* **Default Properties:** None

### `witch`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`hand`](../wiki/Properties#hand)
* **Default Properties:** None

### `wither`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`invulnerable_time`](../wiki/Properties#invulnerable_time)
* **Default Properties:** None

### `wolf`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`wolf_begging`](../wiki/Properties#wolf_begging), [`wolf_collar`](../wiki/Properties#wolf_collar), [`wolf_angry`](../wiki/Properties#wolf_angry), [`tamed`](../wiki/Properties#tamed), [`sitting`](../wiki/Properties#sitting), [`wolf_variant`](../wiki/Properties#wolf_variant) (1.20.5+)
* **Default Properties:** None

### `zombie`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `zombie_horse`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** None
* **Default Properties:** None

### `zombified_piglin`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.8+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `shulker`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.9+
* **Available Properties:** [`attach_direction`](../wiki/Properties#attach_direction), [`shield_height`](../wiki/Properties#shield_height), [`shulker_color`](../wiki/Properties#shulker_color)
* **Default Properties:** None

### `polar_bear`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.10+
* **Available Properties:** [`polar_bear_standing`](../wiki/Properties#polar_bear_standing)
* **Default Properties:** None

### `donkey`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`has_chest`](../wiki/Properties#has_chest)
* **Default Properties:** None

### `mule`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`has_chest`](../wiki/Properties#has_chest)
* **Default Properties:** None

### `elder_guardian`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`is_retracting_spikes`](../wiki/Properties#is_retracting_spikes)
* **Default Properties:** None

### `husk`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `stray`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `evoker`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`entity_sitting`](../wiki/Properties#entity_sitting), [`spell`](../wiki/Properties#spell)
* **Default Properties:** None

### `llama`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`carpet_color`](../wiki/Properties#carpet_color), [`llama_variant`](../wiki/Properties#llama_variant), [`body`](../wiki/Properties#body), [`has_chest`](../wiki/Properties#has_chest)
* **Default Properties:** None

### `vex`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand)
* **Default Properties:** None

### `vindicator`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`celebrating`](../wiki/Properties#celebrating), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `wither_skeleton`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `zombie_villager`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.11+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `illusioner`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.12+
* **Available Properties:** [`entity_sitting`](../wiki/Properties#entity_sitting), [`spell`](../wiki/Properties#spell)
* **Default Properties:** None

### `parrot`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.12+
* **Available Properties:** [`parrot_variant`](../wiki/Properties#parrot_variant), [`tamed`](../wiki/Properties#tamed), [`sitting`](../wiki/Properties#sitting)
* **Default Properties:** None

### `cod`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.13+
* **Available Properties:** None
* **Default Properties:** None

### `dolphin`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.13+
* **Available Properties:** [`hand`](../wiki/Properties#hand)
* **Default Properties:** None

### `drowned`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.13+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `phantom`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.13+
* **Available Properties:** [`size`](../wiki/Properties#size)
* **Default Properties:** None

### `pufferfish`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.13+
* **Available Properties:** [`puff_state`](../wiki/Properties#puff_state)
* **Default Properties:** None

### `salmon`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.13+
* **Available Properties:** None
* **Default Properties:** None

### `tropical_fish`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.13+
* **Available Properties:** [`tropical_fish_pattern`](../wiki/Properties#tropical_fish_pattern), [`tropical_fish_body_color`](../wiki/Properties#tropical_fish_body_color), [`tropical_fish_pattern_color`](../wiki/Properties#tropical_fish_pattern_color)
* **Default Properties:** None

### `turtle`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.13+
* **Available Properties:** None
* **Default Properties:** None

### `cat`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.14+
* **Available Properties:** [`cat_variant`](../wiki/Properties#cat_variant), [`cat_laying`](../wiki/Properties#cat_laying), [`cat_relaxed`](../wiki/Properties#cat_relaxed), [`cat_collar`](../wiki/Properties#cat_collar), [`tamed`](../wiki/Properties#tamed), [`sitting`](../wiki/Properties#sitting)
* **Default Properties:** None

### `fox`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.14+
* **Available Properties:** [`hand`](../wiki/Properties#hand), [`fox_variant`](../wiki/Properties#fox_variant), [`fox_sitting`](../wiki/Properties#fox_sitting), [`fox_crouching`](../wiki/Properties#fox_crouching), [`fox_sleeping`](../wiki/Properties#fox_sleeping), [`fox_faceplanted`](../wiki/Properties#fox_faceplanted)
* **Default Properties:** None

### `panda`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.14+
* **Available Properties:** [`panda_main_gene`](../wiki/Properties#panda_main_gene), [`panda_hidden_gene`](../wiki/Properties#panda_hidden_gene), [`panda_sneezing`](../wiki/Properties#panda_sneezing), [`panda_eating`](../wiki/Properties#panda_eating) (1.8-1.14), [`panda_rolling`](../wiki/Properties#panda_rolling) (1.15+), [`panda_sitting`](../wiki/Properties#panda_sitting) (1.15+), [`panda_on_back`](../wiki/Properties#panda_on_back) (1.15+), [`hand`](../wiki/Properties#hand) (1.15+)
* **Default Properties:** None

### `pillager`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.14+
* **Available Properties:** [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`pillager_charging`](../wiki/Properties#pillager_charging), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `ravager`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.14+
* **Available Properties:** None
* **Default Properties:** None

### `trader_llama`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.14+
* **Available Properties:** [`llama_variant`](../wiki/Properties#llama_variant), [`has_chest`](../wiki/Properties#has_chest)
* **Default Properties:** None

### `wandering_trader`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.14+
* **Available Properties:** [`hand`](../wiki/Properties#hand)
* **Default Properties:** None

### `bee`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.15+
* **Available Properties:** [`angry`](../wiki/Properties#angry), [`has_nectar`](../wiki/Properties#has_nectar)
* **Default Properties:** None

### `hoglin`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.16+
* **Available Properties:** [`hoglin_immune_to_zombification`](../wiki/Properties#hoglin_immune_to_zombification)
* **Default Properties:** None

### `piglin`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.16+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`piglin_baby`](../wiki/Properties#piglin_baby), [`piglin_charging_crossbow`](../wiki/Properties#piglin_charging_crossbow), [`piglin_dancing`](../wiki/Properties#piglin_dancing), [`entity_sitting`](../wiki/Properties#entity_sitting), [`piglin_immune_to_zombification`](../wiki/Properties#piglin_immune_to_zombification)
* **Default Properties:** None

### `piglin_brute`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.16+
* **Available Properties:** [`helmet`](../wiki/Properties#helmet), [`chestplate`](../wiki/Properties#chestplate), [`leggings`](../wiki/Properties#leggings), [`boots`](../wiki/Properties#boots), [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand), [`entity_sitting`](../wiki/Properties#entity_sitting), [`piglin_immune_to_zombification`](../wiki/Properties#piglin_immune_to_zombification)
* **Default Properties:** None

### `strider`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.16+
* **Available Properties:** [`strider_shaking`](../wiki/Properties#strider_shaking), [`strider_saddled`](../wiki/Properties#strider_saddled)
* **Default Properties:** None

### `zoglin`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.16+
* **Available Properties:** None
* **Default Properties:** None

### `axolotl`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.17+
* **Available Properties:** [`axolotl_variant`](../wiki/Properties#axolotl_variant), [`playing_dead`](../wiki/Properties#playing_dead)
* **Default Properties:** None

### `glow_squid`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.17+
* **Available Properties:** None
* **Default Properties:** None

### `goat`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.17+
* **Available Properties:** [`has_left_horn`](../wiki/Properties#has_left_horn), [`has_right_horn`](../wiki/Properties#has_right_horn)
* **Default Properties:** None

### `allay`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.19+
* **Available Properties:** [`hand`](../wiki/Properties#hand), [`offhand`](../wiki/Properties#offhand)
* **Default Properties:** None

### `frog`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.19+
* **Available Properties:** [`frog_variant`](../wiki/Properties#frog_variant), [`frog_target_npc`](../wiki/Properties#frog_target_npc)
* **Default Properties:** None

### `tadpole`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.19+
* **Available Properties:** None
* **Default Properties:** None

### `warden`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.19+
* **Available Properties:** [`warden_anger`](../wiki/Properties#warden_anger)
* **Default Properties:** None

### `sniffer`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.20+
* **Available Properties:** [`sniffer_state`](../wiki/Properties#sniffer_state)
* **Default Properties:** None

### `camel`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.20+
* **Available Properties:** [`bashing`](../wiki/Properties#bashing), [`camel_sitting`](../wiki/Properties#camel_sitting)
* **Default Properties:** None

### `armadillo`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.20.5+
* **Available Properties:** [`armadillo_state`](../wiki/Properties#armadillo_state)
* **Default Properties:** None

### `bogged`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.21+
* **Available Properties:** [`bogged_sheared`](../wiki/Properties#bogged_sheared), [`entity_sitting`](../wiki/Properties#entity_sitting)
* **Default Properties:** None

### `breeze`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.21+
* **Available Properties:** None
* **Default Properties:** None

### `creaking`

* **Since Plugin Version:** v2.0.0
* **Minecraft Versions:** 1.21.2+
* **Available Properties:** [`creaking_active`](../wiki/Properties#creaking_active), [`creaking_crumbling`](../wiki/Properties#creaking_crumbling)(1.21.4+)
* **Default Properties:** None