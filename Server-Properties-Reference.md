# ACECustom Server Properties Reference

All properties are modified live — no restart required.

```
/showprops                           — List all property names
/fetchbool <property>               — Read a boolean
/modifybool <property> true|false   — Set a boolean
/fetchlong <property>               — Read a long integer
/modifylong <property> <number>     — Set a long integer
/modifydouble <property> <number>   — Set a double/float
/modifystring <property> <value>    — Set a string
```

> Changes are saved to the database and survive restarts.

---

## Boolean Properties (`/modifybool`)

<details>
<summary>🎮 Gameplay</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `account_login_boots_in_use` | `true` | If FALSE, oldest connection is NOT booted when a new one connects |
| `allow_combat_mode_crafting` | `false` | Allow crafting from any stance (forces NonCombat first) |
| `allow_door_hold` | `true` | Standing on a closing door keeps it open until free |
| `allow_fast_chug` | `true` | Consume food/drink faster by breaking animation |
| `allow_jump_loot` | `true` | Loot while jumping, bypassing the crouch animation |
| `allow_negative_dispel_resist` | `true` | Negative dispels (#-#) can be resisted |
| `allow_negative_rating_curve` | `true` | Negative DRR from void dots uses the retail curve (can approach infinity at -100 rating) |
| `allow_pkl_bump` | `true` | `/pkl` checks for entry collisions and bumps the player (enables door skipping) |
| `allow_summoning_killtask_multicredit` | `true` | Summoners can get multiple killtask credits from one monster |
| `assess_creature_mod` | `false` | Non-retail: re-enable old assess creature formula when skill is untrained |
| `attribute_augmentation_safety_cap` | `true` | Block attribute augmentations if innate attribute is ≥ 96 |
| `chess_enabled` | `true` | Enable/disable chess |
| `client_movement_formula` | `false` | Use DoMotion/StopMotion movement instead of apply_raw_movement |
| `container_opener_name` | `false` | Show real player name instead of "someone else" on occupied containers |
| `corpse_decay_tick_logging` | `false` | Log player corpse decay ticks |
| `corpse_destroy_pyreals` | `true` | If FALSE, pyreals are NOT destroyed on death |
| `craft_exact_msg` | `false` | Show exact % chance in crafting dialog |
| `creature_name_check` | `true` | Block player names that match creature names |
| `creatures_drop_createlist_wield` | `false` | If FALSE, wielded CreateList items don't drop |
| `enl_removes_society` | `true` | Enlightenment removes society flags |
| `equipmentsetid_enabled` | `true` | Allow EquipmentSetIDs on loot armor |
| `equipmentsetid_name_decoration` | `false` | Append EquipmentSet name to loot armor name |
| `fastbuff` | `true` | Enable the fast-buff trick from retail |
| `fix_chest_missing_inventory_window` | `false` | Fix client bug: chest opens but inventory window doesn't show under high latency |
| `gateway_ties_summonable` | `true` | Allow summoning ties from gateways |
| `iou_trades` | `false` | Non-retail: allow IOUs to be traded for missing items if later restored |
| `item_dispel` | `false` | Allow players to dispel items (retail: creatures only) |
| `legacy_loot_system` | `false` | Use the previous loot generation system |
| `lifestone_broadcast_death` | `true` | Broadcast deaths to players near the destination lifestone |
| `loot_quality_mod` | `true` | If FALSE, Death Treasure quality modifier doesn't affect loot |
| `myquest_throttle_enabled` | `true` | Throttle the `/myquests` command |
| `npc_hairstyle_fullrange` | `false` | Generated creatures can use all 51 hairstyles (retail used 0–8) |
| `offline_xp_passup_limit` | `true` | If FALSE, unlimited XP passes up to offline allegiance characters |
| `olthoi_play_disabled` | `false` | If TRUE, no Olthoi characters |
| `override_encounter_spawn_rates` | `false` | Override regional spawns with `encounter_delay`/`encounter_regen_interval` |
| `permit_corpse_all` | `false` | `/permit` grants access to ALL corpses (retail: only 1 locked corpse) |
| `persist_movement` | `false` | Persist autonomous turns/sidesteps through server actions |
| `pet_stow_replace` | `false` | Stowing a different pet device also unstows the current one |
| `player_config_command` | `false` | Allow `/config` command for players |
| `player_receive_immediate_save` | `false` | Save player immediately when receiving items from an NPC |
| `quest_info_enabled` | `false` | Enable `/myquests` |
| `rares_real_time` | `true` | Second-chance rare roll based on time since last rare |
| `rares_real_time_v2` | `false` | Rare chances increase the longer since a player found one |
| `reportbug_enabled` | `false` | Enable `/reportbug` |
| `require_spell_comps` | `true` | If FALSE, spell components not required |
| `runrate_add_hooks` | `false` | Add missing retail runrate hooks (exhaustion, raise skill/attr) |
| `safe_spell_comps` | `false` | If TRUE, components never consumed |
| `salvage_handle_overages` | `false` | Lose structure overages when combining salvage bags (retail) |
| `show_ammo_buff` | `false` | Show enchantments on equipped ammo during appraisal |
| `show_aura_buff` | `false` | Show aura enchantments on wielded items during appraisal |
| `show_dat_warning` | `false` | Alert and boot players whose client tries to download DATs |
| `show_dot_messages` | `false` | Show combat messages for DoT damage ticks |
| `show_first_login_gift` | `false` | Show first-login bonus item message |
| `show_mana_conv_bonus_0` | `true` | If FALSE, hide zero mana conversion bonus |
| `smite_uses_takedamage` | `false` | Apply `/smite` via TakeDamage |
| `spellcast_recoil_queue` | `false` | Queue next spell during recoil animation |
| `spell_projectile_ethereal` | `false` | Broadcast spell projectiles as ethereal; send stop velocity on collision |
| `suicide_instant_death` | `false` | `/die` kills instantly |
| `taboo_table` | `true` | Restrict player names using the taboo table |
| `tailoring_intermediate_uieffects` | `false` | Tailoring icons keep magic/elemental highlight of original item |
| `trajectory_alt_solver` | `false` | Use alternate trajectory solver for missiles/spells |
| `universal_masteries` | `true` | TRUE = end-of-retail +5 DR for any weapon. FALSE = heritage-based 2-weapon masteries |
| `use_cloak_proc_custom_scale` | `false` | Use server operator custom cloak proc values |
| `use_generator_rotation_offset` | `true` | Apply generator rotation when offsetting spawn positions |
| `use_turbine_chat` | `true` | Enable global chat channels |
| `use_wield_requirements` | `true` | If FALSE, wield requirements bypassed (dev) |
| `vendor_shop_uses_generator` | `false` | Vendors use generator system for artificial scarcity |
| `version_info_enabled` | `false` | Enable `/aceversion` |
| `world_closed` | `false` | Start world closed to players |

</details>

<details>
<summary>💬 Chat &amp; Global Channels</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `chat_disable_general` | `false` | Disable General channel |
| `chat_disable_lfg` | `false` | Disable LFG channel |
| `chat_disable_olthoi` | `false` | Disable Olthoi channel |
| `chat_disable_roleplay` | `false` | Disable Roleplay channel |
| `chat_disable_trade` | `false` | Disable Trade channel |
| `chat_echo_only` | `false` | Global chat returns to sender only |
| `chat_echo_reject` | `false` | Global chat returned to sender on reject |
| `chat_inform_reject` | `true` | Inform sender of rejection reason |
| `chat_log_abuse` | `false` | Log abuse chat |
| `chat_log_admin` | `false` | Log admin chat |
| `chat_log_advocate` | `false` | Log advocate chat |
| `chat_log_allegiance` | `false` | Log allegiance chat |
| `chat_log_audit` | `true` | Log audit chat |
| `chat_log_debug` | `false` | Log debug chat |
| `chat_log_fellow` | `false` | Log fellowship chat |
| `chat_log_general` | `false` | Log general chat |
| `chat_log_global` | `false` | Log global broadcasts |
| `chat_log_help` | `false` | Log help chat |
| `chat_log_lfg` | `false` | Log LFG chat |
| `chat_log_olthoi` | `false` | Log Olthoi chat |
| `chat_log_qa` | `false` | Log QA chat |
| `chat_log_roleplay` | `false` | Log roleplay chat |
| `chat_log_sentinel` | `false` | Log sentinel chat |
| `chat_log_society` | `false` | Log society chat |
| `chat_log_trade` | `false` | Log trade chat |
| `chat_log_townchans` | `false` | Log advocate town channels |
| `chat_requires_account_15days` | `false` | Require account ≥ 15 days old for global chat |

</details>

<details>
<summary>🏠 Housing</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `house_15day_account` | `true` | If disabled, accounts < 15 days old can buy houses |
| `house_30day_cooldown` | `true` | If disabled, no 30-day wait between purchases |
| `house_hook_limit` | `true` | If disabled, hook limits ignored |
| `house_hookgroup_limit` | `true` | If disabled, hook group limits ignored |
| `house_per_char` | `false` | 1 house per character instead of per account |
| `house_purchase_requirements` | `true` | If disabled, purchase requirements not checked |
| `house_rent_enabled` | `true` | If FALSE, rent not required |

</details>

<details>
<summary>⚔️ PK / Darktide / PKLite</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `pk_server` | `false` | TRUE = Darktide (full PK) server |
| `pk_server_safe_training_academy` | `false` | Disable PK in training academy |
| `pkl_server` | `false` | TRUE = PKLite (pink) server |

</details>

<details>
<summary>🛡️ Defense Scaling</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `defense_scaling_melee_enabled` | `false` | Dynamic scaling for melee defense at high skill levels |
| `defense_scaling_missile_enabled` | `false` | Dynamic scaling for missile defense |
| `defense_scaling_magic_enabled` | `false` | Dynamic scaling for magic defense |

</details>

<details>
<summary>⚙️ Performance &amp; Monitoring</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `action_queue_tracking_enabled` | `false` | Runtime performance tracking for ActionQueue |

</details>

<details>
<summary>🔔 Discord Integration</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `discord_mirror_enabled` | `true` | Mirror in-game chat (General/Trade/LFG/Society) to Discord |

</details>

<details>
<summary>👁️ Misc / Aetheria / Advocate</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `aetheria_heal_color` | `false` | Aetheria HoT messages green instead of red |
| `advocate_fane_auto_bestow` | `false` | Advocate Fane auto-bestows new advocates |
| `siphon_lens_enabled` | `false` | Enable Siphon Lens drops from creature deaths |

</details>

---

## Long / Integer Properties (`/modifylong`)

<details>
<summary>👤 Character &amp; Account</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `char_delete_time` | `3600` | Seconds a deleted character can be restored |
| `default_subscription_level` | `1` | 1 = standard. 4 = grants Asheron's Benediction |
| `max_chars_per_account` | `11` | Retail: 11. Client supports up to 20 |
| `player_save_interval` | `300` | Seconds between auto-saves |
| `teleport_visibility_fix` | `0` | Fix invisible players/mobs: 0=off 1=players 2=creatures 3=all |

</details>

<details>
<summary>💬 Chat Restrictions</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `chat_requires_account_time_seconds` | `0` | Min account age (seconds) for global chat |
| `chat_requires_player_age` | `0` | Min play time (seconds) for global chat |
| `chat_requires_player_level` | `0` | Min level for global chat |

</details>

<details>
<summary>⚔️ Combat</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `pk_timer` | `20` | Seconds after PK battle where teleport etc. is blocked |
| `max_nether_dot_damage_rating` | `50` | Maximum Void DoT damage rating |
| `summoning_killtask_multicredit_cap` | `2` | Max killtask credits from 1 kill |

</details>

<details>
<summary>💀 Corpse &amp; Death</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `corpse_spam_limit` | `15` | Max corpses one player can have on a landblock |
| `empty_corpse_decay_seconds` | `3` | Seconds for an empty/looted corpse to decay |

</details>

<details>
<summary>🗡️ Enlightenment</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `enl_50_base_lum_cost` | `100,000,000` | Base luminance cost per ENL after level 50 (× target ENL level) |
| `enl_150_base_lum_cost` | `1,000,000,000` | Base luminance cost per ENL after level 150 |
| `enl_300_base_lum_cost` | `2,000,000,000` | Base luminance cost per ENL after level 300 |

</details>

<details>
<summary>🤝 Fellowship</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `fellowship_even_share_level` | `50` | Level at which fellowship XP sharing is unrestricted |

</details>

<details>
<summary>🌟 Rares</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `rares_max_days_between` | `45` | (v2) Max days before guaranteed rare on eligible kills |
| `rares_max_seconds_between` | `5256000` | (v1) Max seconds before second-chance rare roll |

</details>

<details>
<summary>📜 Dynamic Quests</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `dynamic_quest_repeat_hours` | `20` | Hours before a player can repeat a dynamic quest |
| `dynamic_quest_max_xp` | `5,000,000,000` | Maximum base XP from a dynamic quest |

</details>

<details>
<summary>⏱️ Cooldowns</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `bank_command_limit` | `5` | Seconds between bank deposit/withdrawal commands |
| `clap_command_limit` | `60` | Seconds between `/clap` uses |
| `qb_command_limit` | `60` | Seconds between `/qb list` uses |

</details>

<details>
<summary>⚙️ Performance Throttling</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `monster_tick_throttle_limit` | `75` | Max monsters to tick per landblock per cycle |
| `action_queue_throttle_limit` | `300` | Max actions per tick |
| `action_queue_track_threshold_ms` | `10` | Min action duration to track (ms) |
| `action_queue_warn_threshold_ms` | `100` | Actions exceeding this (ms) trigger warnings/Discord alerts |
| `action_queue_report_interval_minutes` | `5` | How often to generate aggregated performance reports |
| `action_queue_discord_max_alerts_per_minute` | `3` | Max Discord alerts/min for ActionQueue. 0 = silent |
| `login_block_discord_max_alerts_per_minute` | `3` | Max Discord alerts/min for login blocking |

</details>

<details>
<summary>🗄️ DB Diagnostics</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `db_slow_discord_max_alerts_per_minute` | `5` | Max Discord alerts/min for slow saves |
| `db_slow_threshold_ms` | `1000` | Save duration (ms) that triggers a warning |
| `db_queue_alert_threshold` | `100` | Discord alert when DB queue exceeds this. 0 = silent |
| `db_queue_discord_max_alerts_per_minute` | `2` | Max Discord alerts/min for high DB queue |

</details>

<details>
<summary>🔔 Discord Integration</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `discord_audit_level` | `1` | 0=None 1=Info (Bans/Kicks) 2=Verbose |
| `discord_broadcast_level` | `1` | 0=None 1=Info (@broadcast) 2=Verbose |
| `discord_performance_level` | `1` | 0=None 1=Info (Overload/Queue) 2=Verbose |

</details>

<details>
<summary>🏠 Housing</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `mansion_min_rank` | `-1` | Override allegiance rank required for mansions (-1 = default) |

</details>

---

## Double / Float Properties (`/modifydouble`)

<details>
<summary>📈 XP &amp; Luminance</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `xp_modifier` | `1.0` | Multiplier for all XP received |
| `quest_xp_modifier` | `1.0` | Additional quest XP multiplier (stacks with `xp_modifier`) |
| `luminance_modifier` | `1.0` | Multiplier for all luminance received |
| `quest_lum_modifier` | `1.0` | Additional quest luminance multiplier |
| `lum_passup_mult` | `0.5` | Luminance passed up the allegiance chain |
| `xp_batch_window_seconds` | `5.0` | Collect XP for this many seconds before sending as a batch |

</details>

<details>
<summary>🎁 Loot &amp; Drop Rates</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `cantrip_drop_rate` | `1.0` | Overall cantrip drop rate multiplier |
| `minor_cantrip_drop_rate` | `1.0` | Minor cantrip relative rate |
| `major_cantrip_drop_rate` | `1.0` | Major cantrip relative rate |
| `epic_cantrip_drop_rate` | `1.0` | Epic cantrip relative rate |
| `legendary_cantrip_drop_rate` | `1.0` | Legendary cantrip relative rate |
| `aetheria_drop_rate` | `1.0` | Aetheria drop multiplier |
| `equipmentsetid_drop_rate` | `1.0` | EquipmentSetID (armor set) drop multiplier |
| `trophy_drop_rate` | `1.0` | Trophy drop multiplier |
| `rare_drop_rate_percent` | `0.04` | % chance for a rare. Default = 1 in 2,500. Max = 100 |
| `creature_variant_chance` | `0.0001` | Chance a shiny/variant creature spawns |

</details>

<details>
<summary>🔮 Siphon Lens Drops</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `siphon_lens_flawed_rate` | `0.002` | Flawed Siphon Lens drop rate (~1 in 1,000) |
| `siphon_lens_pristine_rate` | `0.0008` | Pristine Siphon Lens drop rate (~1 in 2,500) |
| `siphon_lens_perfect_rate` | `0.000333` | Perfect Siphon Lens drop rate (~1 in 6,000) |

</details>

<details>
<summary>💰 Economy</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `coin_clap_mult` | `1.0` | Coins deposited via `/clap` multiplier |
| `coin_reward_mult` | `1.0` | Coins from the Give emote multiplier |

</details>

<details>
<summary>💀 Vitae &amp; Death</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `vitae_penalty` | `0.05` | Vitae penalty per death (5%) |
| `vitae_penalty_max` | `0.40` | Maximum vitae penalty (40%) |
| `hardcore_xp_multiplier` | `0.05` | XP multiplier for VPHardcore mode |
| `vitae_per_level` | `5` | Vitae lost per level per death (VPHardcore only) |

</details>

<details>
<summary>⚔️ Combat &amp; PvP</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `void_pvp_modifier` | `0.5` | Void Magic damage scalar in PvP (retail: 0.5) |
| `void_dot_duration_aug_effect` | `0.1` | DoT duration scaling factor by aug level |
| `nether_resist_rating_scalar` | `0.25` | Nether resistance effectiveness (0.25 = 75% less effective) |
| `ignore_magic_armor_pvp_scalar` | `1.0` | IgnoreMagicArmor (hollow) effectiveness in PvP. 0.0 = no effect |
| `ignore_magic_resist_pvp_scalar` | `1.0` | IgnoreMagicResist (hollow) effectiveness in PvP |
| `melee_max_angle` | `0.0` | Max angle before TurnTo required for melee |
| `spellcast_max_angle` | `20.0` | Max angle to release a spell projectile |
| `fast_missile_modifier` | `1.2` | Speed multiplier for fast missiles |

</details>

<details>
<summary>🗡️ Weapon Attribute Multipliers</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `finesse_attribute_multiplier` | `1.5` | Coordination multiplier for finesse weapons |
| `light_attribute_multiplier` | `1.0` | Strength multiplier for light weapons |
| `heavy_attribute_multiplier` | `1.0` | Strength multiplier for heavy weapons |
| `twohanded_attribute_multiplier` | `0.8` | Strength multiplier for two-handed weapons |
| `missile_attribute_multiplier` | `1.0` | Coordination multiplier for missile weapons |
| `melee_missile_aug_crit_modifier` | `0.002` | Max crit damage bonus from melee/missile augmentations |

</details>

<details>
<summary>🛡️ Defense Scaling</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `defense_scaling_melee_agg` | `0.75` | Melee defense aggression factor (0.5–2.0). Higher = lower evasion |
| `defense_scaling_missile_agg` | `0.75` | Missile defense aggression factor |
| `defense_scaling_magic_agg` | `1.75` | Magic defense aggression factor (0.5–2.5) |

</details>

<details>
<summary>🔴 PK Timers</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `pk_respite_timer` | `300` | Seconds of non-PK status after being killed by a PK |
| `pk_new_character_grace_period` | `300` | Extra non-PK seconds after leaving training academy |

</details>

<details>
<summary>🌿 Spawns &amp; Encounters</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `encounter_delay` | `1800` | Seconds before a regional generator returns to free slots |
| `encounter_regen_interval` | `600` | Seconds between regional spawn cycles |
| `mob_awareness_range` | `1.0` | Monster aggro range multiplier |

</details>

<details>
<summary>💜 Life Augmentations</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `new_life_aug_curve_pct` | `0.0` | Blend between old (0) and new (1) Life Aug protection curve |
| `life_aug_prot_tuning_constant` | `0.0034597` | Step size per aug (every 200 augs halves remaining bonus) |
| `life_aug_prot_max_bonus` | `0.32` | Maximum protection bonus from Life Augs (32%) |

</details>

<details>
<summary>🌟 Rares</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `rare_drop_rate_percent` | `0.04` | % chance for a rare drop (1 in 2,500 at default) |

</details>

<details>
<summary>🎭 Cloaks</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `cloak_cooldown_seconds` | `5.0` | Seconds between possible cloak procs |
| `cloak_min_proc_base` | `0.0` | Minimum cloak proc chance |
| `cloak_max_proc_base` | `0.25` | Maximum cloak proc chance |
| `cloak_max_proc_damage_percentage` | `0.30` | Damage % at which proc chance plateaus |

</details>

<details>
<summary>🏪 Misc</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `advocate_fane_auto_bestow_level` | `1` | Level of auto-bestow when `advocate_fane_auto_bestow` is true |
| `chess_ai_start_time` | `-1.0` | Seconds before chess AI starts. -1 = disabled |
| `unlocker_window` | `10.0` | Seconds the unlocker has exclusive first-open access to a chest |
| `vendor_unique_rot_time` | `300` | Seconds before items sold to vendors disappear |

</details>

---

## String Properties (`/modifystring`)

<details>
<summary>📝 All String Properties</summary>

| Property | Default | Description |
|----------|---------|-------------|
| `content_folder` | `Content` | Path to the live-edit content folder |
| `popup_header` | `Welcome to Asheron's Call!` | Login welcome popup header |
| `popup_welcome` | *(training hall text)* | Login welcome popup body (training halls) |
| `popup_welcome_olthoi` | *(olthoi text)* | First-login popup for Olthoi characters |
| `popup_motd` | *(empty)* | Popup message of the day |
| `server_motd` | *(empty)* | Server message of the day |
| `dat_older_warning_msg` | *(DAT warning)* | Shown when client DATs are older than expected |
| `dat_newer_warning_msg` | *(DAT warning)* | Shown when client DATs are newer than expected |

</details>

---

*Properties defined in [`PropertyManager.cs`](https://github.com/rkroska/ACECustom/blob/master/Source/ACE.Server/Managers/PropertyManager.cs).*
