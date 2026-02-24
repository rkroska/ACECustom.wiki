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

<details>
<summary>📈 XP &amp; Luminance</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `xp_modifier` | double | `1.0` | Multiplier for all XP received |
| `quest_xp_modifier` | double | `1.0` | Additional quest XP multiplier (stacks with `xp_modifier`) |
| `luminance_modifier` | double | `1.0` | Multiplier for all luminance received |
| `quest_lum_modifier` | double | `1.0` | Additional quest luminance multiplier (stacks with `luminance_modifier`) |
| `lum_passup_mult` | double | `0.5` | Luminance passed up the allegiance chain |
| `offline_xp_passup_limit` | bool | `true` | If FALSE, unlimited XP passes up to offline allegiance characters |
| `xp_batch_window_seconds` | double | `5.0` | Collect XP for N seconds before sending as a batch |

</details>

<details>
<summary>🌟 Rares</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `rare_drop_rate_percent` | double | `0.04` | % chance for a rare drop (default = 1 in 2,500; max = 100) |
| `rares_real_time` | bool | `true` | Enable second-chance rare roll based on time since last rare |
| `rares_max_seconds_between` | long | `5256000` | Max seconds before a second-chance roll is allowed *(rares_real_time)* |
| `rares_real_time_v2` | bool | `false` | Rare chances scale up the longer a player goes without one |
| `rares_max_days_between` | long | `45` | Max days before a guaranteed rare *(rares_real_time_v2)* |

</details>

<details>
<summary>🎁 Loot &amp; Drop Rates</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `loot_quality_mod` | bool | `true` | If FALSE, Death Treasure quality modifier doesn't affect loot generation |
| `legacy_loot_system` | bool | `false` | Use the previous loot generation system |
| `cantrip_drop_rate` | double | `1.0` | Overall cantrip drop rate multiplier |
| `minor_cantrip_drop_rate` | double | `1.0` | Minor cantrip relative drop rate |
| `major_cantrip_drop_rate` | double | `1.0` | Major cantrip relative drop rate |
| `epic_cantrip_drop_rate` | double | `1.0` | Epic cantrip relative drop rate |
| `legendary_cantrip_drop_rate` | double | `1.0` | Legendary cantrip relative drop rate |
| `aetheria_drop_rate` | double | `1.0` | Aetheria drop rate multiplier |
| `equipmentsetid_enabled` | bool | `true` | Allow EquipmentSetIDs on loot armor |
| `equipmentsetid_name_decoration` | bool | `false` | Append the EquipmentSet name to loot armor names |
| `equipmentsetid_drop_rate` | double | `1.0` | EquipmentSetID drop rate multiplier |
| `trophy_drop_rate` | double | `1.0` | Trophy drop rate multiplier |
| `creature_variant_chance` | double | `0.0001` | Chance a shiny/variant creature spawns |

</details>

<details>
<summary>🔮 Siphon Lens</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `siphon_lens_enabled` | bool | `false` | Enable Siphon Lens drops from all creature deaths |
| `siphon_lens_flawed_rate` | double | `0.002` | Flawed Siphon Lens drop rate (~1 in 1,000 kills) |
| `siphon_lens_pristine_rate` | double | `0.0008` | Pristine Siphon Lens drop rate (~1 in 2,500 kills) |
| `siphon_lens_perfect_rate` | double | `0.000333` | Perfect Siphon Lens drop rate (~1 in 6,000 kills) |

</details>

<details>
<summary>💀 Vitae &amp; Death</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `vitae_penalty` | double | `0.05` | Vitae penalty applied per death (5%) |
| `vitae_penalty_max` | double | `0.40` | Maximum vitae penalty a player can accumulate (40%) |
| `corpse_destroy_pyreals` | bool | `true` | If FALSE, pyreals are NOT destroyed on player death |
| `corpse_spam_limit` | long | `15` | Max corpses a player can leave on one landblock |
| `empty_corpse_decay_seconds` | long | `3` | Seconds for an empty/looted corpse to decay |
| `corpse_decay_tick_logging` | bool | `false` | Log player corpse decay ticks |
| `permit_corpse_all` | bool | `false` | `/permit` grants access to ALL permitter corpses (retail: only 1 locked corpse) |
| `suicide_instant_death` | bool | `false` | `/die` kills the player instantly |
| `vitae_per_level` | long | `5` | Vitae lost per level per death *(VPHardcore mode only)* |
| `hardcore_xp_multiplier` | double | `0.05` | XP multiplier for VPHardcore mode |

</details>

<details>
<summary>🗡️ Enlightenment</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enl_removes_society` | bool | `true` | Enlightenment removes society flags |
| `enl_50_base_lum_cost` | long | `100,000,000` | Base luminance cost per ENL after level 50 (× target ENL level) |
| `enl_150_base_lum_cost` | long | `1,000,000,000` | Base luminance cost per ENL after level 150 |
| `enl_300_base_lum_cost` | long | `2,000,000,000` | Base luminance cost per ENL after level 300 |

</details>

<details>
<summary>💜 Life Augmentations</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `new_life_aug_curve_pct` | double | `0.0` | Blend between old (0.0) and new (1.0) Life Aug protection curve |
| `life_aug_prot_tuning_constant` | double | `0.0034597` | Step size per aug — `0.0034597` = every 200 augs halves remaining bonus |
| `life_aug_prot_max_bonus` | double | `0.32` | Max protection bonus from Life Augs (32% allows capping with T8 spells) |

</details>

<details>
<summary>⚔️ Combat</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `universal_masteries` | bool | `true` | TRUE = end-of-retail +5 DR for most weapons. FALSE = heritage-based 2-weapon masteries |
| `melee_max_angle` | double | `0.0` | Max angle before a TurnTo is required for melee attacks |
| `spellcast_max_angle` | double | `20.0` | Max angle to release a spell projectile |
| `fast_missile_modifier` | double | `1.2` | Speed multiplier for fast missiles (retail: 1.2) |
| `spellcast_recoil_queue` | bool | `false` | Allow queuing the next spell during recoil animation |
| `spell_projectile_ethereal` | bool | `false` | Broadcast spell projectiles as ethereal; manually send stop velocity on collision |
| `max_nether_dot_damage_rating` | long | `50` | Maximum damage rating from Void DoTs |
| `void_dot_duration_aug_effect` | double | `0.1` | DoT duration scaling factor by aug level |
| `void_pvp_modifier` | double | `0.5` | Void Magic damage scalar in PvP (retail: 0.5) |
| `nether_resist_rating_scalar` | double | `0.25` | Nether resistance rating effectiveness (0.25 = 75% less effective) |
| `ignore_magic_armor_pvp_scalar` | double | `1.0` | IgnoreMagicArmor (hollow weapons) effectiveness in PvP. 0.0 = no effect |
| `ignore_magic_resist_pvp_scalar` | double | `1.0` | IgnoreMagicResist (hollow weapons) effectiveness in PvP |
| `melee_missile_aug_crit_modifier` | double | `0.002` | Max crit damage bonus from melee/missile augmentations |
| `finesse_attribute_multiplier` | double | `1.5` | Coordination multiplier for finesse weapon damage |
| `light_attribute_multiplier` | double | `1.0` | Strength multiplier for light weapon damage |
| `heavy_attribute_multiplier` | double | `1.0` | Strength multiplier for heavy weapon damage |
| `twohanded_attribute_multiplier` | double | `0.8` | Strength multiplier for two-handed weapon damage |
| `missile_attribute_multiplier` | double | `1.0` | Coordination multiplier for missile weapon damage |
| `require_spell_comps` | bool | `true` | If FALSE, spell components not required in inventory |
| `safe_spell_comps` | bool | `false` | If TRUE, spell components are never consumed |

</details>

<details>
<summary>🛡️ Defense Scaling</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `defense_scaling_melee_enabled` | bool | `false` | Enable dynamic scaling for melee defense at high skill levels |
| `defense_scaling_melee_agg` | double | `0.75` | Melee aggression factor (range 0.5–2.0). Higher = lower evasion |
| `defense_scaling_missile_enabled` | bool | `false` | Enable dynamic scaling for missile defense |
| `defense_scaling_missile_agg` | double | `0.75` | Missile aggression factor (range 0.5–2.0) |
| `defense_scaling_magic_enabled` | bool | `false` | Enable dynamic scaling for magic defense |
| `defense_scaling_magic_agg` | double | `1.75` | Magic aggression factor (range 0.5–2.5) |

</details>

<details>
<summary>🔴 PK / Darktide</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `pk_server` | bool | `false` | TRUE = Darktide (full PK) server |
| `pk_server_safe_training_academy` | bool | `false` | Disable PK fighting in training academy |
| `pk_timer` | long | `20` | Seconds after a PK battle where teleport etc. is blocked |
| `pk_respite_timer` | double | `300` | Seconds of non-PK status after dying to a player killer |
| `pk_new_character_grace_period` | double | `300` | Extra non-PK seconds after leaving training academy (on top of `pk_respite_timer`) |

</details>

<details>
<summary>🩷 PKLite</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `pkl_server` | bool | `false` | TRUE = PKLite (pink) server |
| `allow_pkl_bump` | bool | `true` | `/pkl` checks for entry collisions and bumps the player (enables portal door skipping) |

</details>

<details>
<summary>🤝 Fellowship</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `fellow_busy_no_recruit` | bool | `true` | If FALSE, players can be recruited while busy |
| `fellow_kt_killer` | bool | `true` | If FALSE, kill tasks share with fellowship even if killer lacks the quest |
| `fellow_kt_landblock` | bool | `false` | If TRUE, kill tasks share across the entire landblock |
| `fellow_quest_bonus` | bool | `false` | Apply EvenShare formula to fellowship quest XP (max 300% bonus) |
| `fellowship_additive` | bool | `false` | Change how fellowship XP sharing is calculated |
| `fellowship_even_share_level` | long | `50` | Level at which fellowship XP sharing is no longer restricted |
| `fellowship_xp_debug_logging` | bool | `false` | Log fellowship XP distance check stats every 10 seconds |

</details>

<details>
<summary>🏠 Housing</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `house_per_char` | bool | `false` | If TRUE, 1 house per character instead of per account |
| `house_purchase_requirements` | bool | `true` | If FALSE, purchase requirements are not checked |
| `house_15day_account` | bool | `true` | If FALSE, accounts < 15 days old can buy houses |
| `house_30day_cooldown` | bool | `true` | If FALSE, no 30-day wait between house purchases |
| `house_rent_enabled` | bool | `true` | If FALSE, rent is not required |
| `house_hook_limit` | bool | `true` | If FALSE, hook limits are ignored |
| `house_hookgroup_limit` | bool | `true` | If FALSE, hook group limits are ignored |
| `mansion_min_rank` | long | `-1` | Override allegiance rank required for mansions (-1 = use default) |

</details>

<details>
<summary>📜 Dynamic Quests</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `dynamic_quest_repeat_hours` | long | `20` | Hours before a player can repeat a dynamic quest |
| `dynamic_quest_max_xp` | long | `5,000,000,000` | Maximum base XP rewarded from a dynamic quest |

</details>

<details>
<summary>🎭 Cloaks</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `use_cloak_proc_custom_scale` | bool | `false` | Use server custom values for cloak proc chance (requires the values below) |
| `cloak_cooldown_seconds` | double | `5.0` | Seconds between possible cloak procs |
| `cloak_min_proc_base` | double | `0.0` | Minimum cloak proc chance |
| `cloak_max_proc_base` | double | `0.25` | Maximum cloak proc chance |
| `cloak_max_proc_damage_percentage` | double | `0.30` | Damage % at which proc chance plateaus |

</details>

<details>
<summary>🌿 Encounter Spawns</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `override_encounter_spawn_rates` | bool | `false` | Override regional spawn rates with the values below |
| `encounter_delay` | double | `1800` | Seconds before a regional generator returns to free slots |
| `encounter_regen_interval` | double | `600` | Seconds between regional generator spawn cycles |
| `mob_awareness_range` | double | `1.0` | Monster aggro/alert range multiplier |

</details>

<details>
<summary>🌀 Aetheria</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `aetheria_heal_color` | bool | `false` | Change Aetheria HoT messages from red (retail) to green |
| `aetheria_drop_rate` | double | `1.0` | Aetheria drop rate multiplier |

</details>

<details>
<summary>🎯 Summoning & Kill Tasks</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `allow_summoning_killtask_multicredit` | bool | `true` | Summoners can get multiple killtask credits from one monster |
| `summoning_killtask_multicredit_cap` | long | `2` | Max killtask credits from 1 kill (when above is enabled) |

</details>

<details>
<summary>🎰 Blackjack / Economy</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `coin_clap_mult` | double | `1.0` | Multiplier for coins deposited via `/clap` |
| `coin_reward_mult` | double | `1.0` | Multiplier for coins earned via the Give emote |

</details>

<details>
<summary>🏪 Vendors</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `vendor_shop_uses_generator` | bool | `false` | Vendors use generator system for artificial scarcity |
| `vendor_unique_rot_time` | double | `300` | Seconds before items sold to vendors disappear |

</details>

<details>
<summary>💬 Chat &amp; Global Channels</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `use_turbine_chat` | bool | `true` | Enable all global chat channels |
| `chat_disable_general` | bool | `false` | Disable General channel |
| `chat_disable_lfg` | bool | `false` | Disable LFG channel |
| `chat_disable_olthoi` | bool | `false` | Disable Olthoi channel |
| `chat_disable_roleplay` | bool | `false` | Disable Roleplay channel |
| `chat_disable_trade` | bool | `false` | Disable Trade channel |
| `chat_echo_only` | bool | `false` | Global chat returns to sender only |
| `chat_echo_reject` | bool | `false` | Return global chat to sender on reject |
| `chat_inform_reject` | bool | `true` | Inform sender of rejection reason |
| `chat_requires_account_15days` | bool | `false` | Require account ≥ 15 days old for global chat |
| `chat_requires_account_time_seconds` | long | `0` | Further minimum account age (seconds) for global chat |
| `chat_requires_player_age` | long | `0` | Minimum play time (seconds) for global chat |
| `chat_requires_player_level` | long | `0` | Minimum level for global chat |
| `chat_log_abuse` | bool | `false` | Log abuse chat |
| `chat_log_admin` | bool | `false` | Log admin chat |
| `chat_log_advocate` | bool | `false` | Log advocate chat |
| `chat_log_allegiance` | bool | `false` | Log allegiance chat |
| `chat_log_audit` | bool | `true` | Log audit chat |
| `chat_log_debug` | bool | `false` | Log debug chat |
| `chat_log_fellow` | bool | `false` | Log fellowship chat |
| `chat_log_general` | bool | `false` | Log general chat |
| `chat_log_global` | bool | `false` | Log global broadcasts |
| `chat_log_help` | bool | `false` | Log help chat |
| `chat_log_lfg` | bool | `false` | Log LFG chat |
| `chat_log_olthoi` | bool | `false` | Log Olthoi chat |
| `chat_log_qa` | bool | `false` | Log QA chat |
| `chat_log_roleplay` | bool | `false` | Log roleplay chat |
| `chat_log_sentinel` | bool | `false` | Log sentinel chat |
| `chat_log_society` | bool | `false` | Log society chat |
| `chat_log_trade` | bool | `false` | Log trade chat |
| `chat_log_townchans` | bool | `false` | Log advocate town channels |

</details>

<details>
<summary>🔔 Discord Integration</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `discord_mirror_enabled` | bool | `true` | Mirror in-game chat (General/Trade/LFG/Society) to Discord |
| `discord_audit_level` | long | `1` | Admin audit logs: 0=None, 1=Info (Bans/Kicks), 2=Verbose |
| `discord_broadcast_level` | long | `1` | World broadcasts: 0=None, 1=Info (@broadcast/@event), 2=Verbose |
| `discord_performance_level` | long | `1` | Performance alerts: 0=None, 1=Info (Overload/Queue), 2=Verbose |

</details>

<details>
<summary>⚙️ Performance &amp; Throttling</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `monster_tick_throttle_limit` | long | `75` | Max monsters to process per tick per landblock |
| `action_queue_throttle_limit` | long | `300` | Max actions per tick |
| `action_queue_tracking_enabled` | bool | `false` | Enable runtime performance tracking for ActionQueue |
| `action_queue_track_threshold_ms` | long | `10` | Min action duration to track (ms) |
| `action_queue_warn_threshold_ms` | long | `100` | Actions exceeding this (ms) trigger warnings and Discord alerts |
| `action_queue_report_interval_minutes` | long | `5` | How often to generate aggregated performance reports (minutes) |
| `action_queue_discord_max_alerts_per_minute` | long | `3` | Max Discord alerts/min for ActionQueue. 0 = silent |
| `login_block_discord_max_alerts_per_minute` | long | `3` | Max Discord alerts/min for login blocking. 0 = silent |

</details>

<details>
<summary>🗄️ DB Diagnostics</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `db_slow_threshold_ms` | long | `1000` | Save duration (ms) that triggers a warning/Discord alert |
| `db_slow_discord_max_alerts_per_minute` | long | `5` | Max Discord alerts/min for slow saves. 0 = silent |
| `db_queue_alert_threshold` | long | `100` | Discord alert when DB queue exceeds this count. 0 = silent |
| `db_queue_discord_max_alerts_per_minute` | long | `2` | Max Discord alerts/min for high DB queue |

</details>

<details>
<summary>👤 Account &amp; Login</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `account_login_boots_in_use` | bool | `true` | If FALSE, oldest connection is NOT booted on new login |
| `max_chars_per_account` | long | `11` | Max characters per account (client supports up to 20) |
| `char_delete_time` | long | `3600` | Seconds a deleted character can be restored |
| `default_subscription_level` | long | `1` | 1 = standard. 4 = grants Asheron's Benediction |
| `player_save_interval` | long | `300` | Seconds between automatic player saves |
| `teleport_visibility_fix` | long | `0` | Fix invisible players/mobs: 0=off, 1=players, 2=creatures, 3=all |
| `player_receive_immediate_save` | bool | `false` | Immediately save player when receiving items from an NPC |
| `world_closed` | bool | `false` | Start world closed to players |

</details>

<details>
<summary>⏱️ Rate Limiting (Player Cooldowns)</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `bank_command_limit` | long | `5` | Seconds between bank deposit/withdrawal commands |
| `clap_command_limit` | long | `60` | Seconds between `/clap` uses |
| `qb_command_limit` | long | `60` | Seconds between `/qb list` uses |
| `myquest_throttle_enabled` | bool | `true` | Enable throttling on `/myquests` |

</details>

<details>
<summary>⚠️ DAT File Warning</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `show_dat_warning` | bool | `false` | Alert and boot players whose client tries to download DATs |
| `dat_older_warning_msg` | string | *(default text)* | Message shown when client DATs are older than expected |
| `dat_newer_warning_msg` | string | *(default text)* | Message shown when client DATs are newer than expected |

</details>

<details>
<summary>📝 Server Messages</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `popup_header` | string | `Welcome to Asheron's Call!` | Login welcome popup header |
| `popup_welcome` | string | *(training text)* | Welcome popup body (training halls) |
| `popup_welcome_olthoi` | string | *(olthoi text)* | First-login popup for Olthoi characters |
| `popup_motd` | string | *(empty)* | Popup message of the day |
| `server_motd` | string | *(empty)* | Server message of the day |

</details>

<details>
<summary>🗂️ Miscellaneous</summary>

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `content_folder` | string | `Content` | Path to the live-edit content folder |
| `chess_enabled` | bool | `true` | Enable/disable chess |
| `chess_ai_start_time` | double | `-1.0` | Seconds before chess AI starts. -1 = disabled |
| `advocate_fane_auto_bestow` | bool | `false` | Advocate Fane auto-bestows new advocates |
| `advocate_fane_auto_bestow_level` | double | `1` | Level to bestow (when auto_bestow is true) |
| `quest_info_enabled` | bool | `false` | Enable `/myquests` command |
| `quest_mindelta_rate` | double | `1.0` | Scale all quest min-delta (cooldown) times |
| `reportbug_enabled` | bool | `false` | Enable `/reportbug` command |
| `version_info_enabled` | bool | `false` | Enable `/aceversion` command |
| `olthoi_play_disabled` | bool | `false` | If TRUE, no Olthoi characters allowed |
| `iou_trades` | bool | `false` | Non-retail: allow IOUs to trade for missing-DB items if later restored |
| `salvage_handle_overages` | bool | `false` | Lose structure overages when combining salvage bags over 100 (retail behavior) |
| `npc_hairstyle_fullrange` | bool | `false` | Generated creatures can use all 51 hairstyles (retail used 0–8) |
| `persist_movement` | bool | `false` | Persist autonomous turns/sidesteps through server actions |
| `show_mana_conv_bonus_0` | bool | `true` | If FALSE, hide zero mana conversion bonus during appraisal |
| `show_ammo_buff` | bool | `false` | Show enchantments on equipped ammo during appraisal |
| `show_aura_buff` | bool | `false` | Show aura enchantments on wielded items during appraisal |
| `trajectory_alt_solver` | bool | `false` | Use alternate trajectory solver for missiles/spells |
| `unlocker_window` | double | `10.0` | Seconds the unlocker has exclusive first-open access to a chest |
| `fix_chest_missing_inventory_window` | bool | `false` | Fix client bug: chest opens but inventory panel doesn't appear under high latency |
| `gateway_ties_summonable` | bool | `true` | Allow summoning ties from gateways |
| `use_generator_rotation_offset` | bool | `true` | Apply generator rotation when offsetting spawn positions |
| `lifestone_broadcast_death` | bool | `true` | Broadcast player deaths to players near the destination lifestone |
| `taboo_table` | bool | `true` | Restrict player names using the taboo table |
| `creature_name_check` | bool | `true` | Block player names matching creature names |
| `pet_stow_replace` | bool | `false` | Stowing a different pet device also unstows the current one |
| `fastbuff` | bool | `true` | Enable the retail fast-buff trick |
| `use_wield_requirements` | bool | `true` | If FALSE, wield requirements are bypassed (dev) |
| `player_config_command` | bool | `false` | Allow players to use `/config` for settings via text commands |
| `container_opener_name` | bool | `false` | Show real player name instead of "someone else" on occupied containers |
| `item_dispel` | bool | `false` | Allow players to dispel items (retail: creatures only) |
| `smite_uses_takedamage` | bool | `false` | Apply `/smite` damage via TakeDamage |
| `client_movement_formula` | bool | `false` | Use DoMotion/StopMotion movement instead of apply_raw_movement |

</details>

---

*Properties defined in [`PropertyManager.cs`](https://github.com/rkroska/ACECustom/blob/master/Source/ACE.Server/Managers/PropertyManager.cs).*
