# Monster Capture — Staff Reference

Technical reference for managing, testing, and troubleshooting the monster capture system.

---

## System Overview

```
Player uses Siphon Lens near creature (≤5 units, ≤20% HP)
  └─► CalculateSuccessRate() → success or fail
        ├─► Success: CreateCapturedAppearance() → Siphoned Essence in inventory
        │             creature dies normally (XP, loot, respawn all work)
        └─► Fail:    Creature enrages (2× damage, 67% DR), heals to full
                      lens consumed, creature permanently immune to capture
```

---

## Siphon Lens Tiers

| Tier | `CrystalTier` property | Name | Base | Cap | Notes |
|------|------------------------|------|------|-----|-------|
| 1 | 1 | Flawed | 5% | 10% | |
| 2 | 2 | Pristine | 10% | 20% | |
| 3 | 3 | Perfect | 15% | 30% | |
| 4 | 4 | Debug Lens | 100% | 100% | Never consumed, bypasses health check & enrage check |

The Debug Lens (tier 4) is identified by `PropertyInt.CrystalTier = 4` and is admin-only. It bypasses the 20% health threshold, never gets consumed, and guarantees success — useful for testing specific creatures.

A world object is identified as a capture crystal via `PropertyBool.IsCaptureCrystal = true`.

---

## Success Rate Formula

```
rawRate = (baseRate + skillBonus + specializationBonus + healthBonus - difficultyPenalty) * difficultyMultiplier
finalRate = Clamp(rawRate, 0.01, tierCap)
```

| Factor | Value |
|--------|-------|
| `skillBonus` | `min(AssessCreature.Current / 10000, 0.10)` — max +10% |
| `specializationBonus` | +0.05 if Assess Creature is Specialized |
| `healthBonus` | `(1 - healthPercent) * 0.05` — max +5% at 0 HP |
| `difficultyPenalty` | `min((creatureLevel - playerLevel) / 400, 0.25)` — max −25% |
| `difficultyMultiplier` | `PropertyFloat.CaptureDifficulty` on creature (default 1.0) |

To make a creature harder or easier to capture without changing its level, set `CaptureDifficulty` on the weenie:

- `0.5` = half the calculated rate (harder)
- `2.0` = double the rate (easier)
- `0.0` = uncapturable via rate (but blacklist is cleaner for that)

---

## Blacklist

The blacklist controls which WCIDs cannot be captured at all. Managed via `/blacklist`:

```
/blacklist add <wcid> capture|shiny|both [reason]
/blacklist remove <wcid>
/blacklist list
```

- `capture` — prevents `UseCaptureCrystal` from succeeding
- `shiny` — prevents the creature from spawning as a shiny variant
- `both` — blocks both

Checked via `BlacklistManager.IsNoCapture(wcid)`. A blacklisted creature returns an error without consuming the lens.

---

## Essence Items

| Item | WCID | Identified by |
|------|------|---------------|
| Siphoned Essence | `78780004` | `PropertyBool.IsCapturedAppearance = true` |
| Hollow Essence | `78780006` | `PropertyBool.IsCapturedAppearance = true` |

**Hollow Essences** are created when a Siphoned Essence is registered or applied to a crate. They cannot be turned in for QB (`RegisterEssence` rejects WCID 78780006).

### Properties stored on an Essence

| Property | Type | Content |
|----------|------|---------|
| `CapturedCreatureWCID` | PropertyInt | Creature's WCID |
| `CapturedCreatureName` | PropertyString | Base name (ownership prefixes stripped) |
| `CapturedCreatureType` | PropertyInt | `CreatureType` enum value |
| `CapturedCreatureVariant` | PropertyInt | `CreatureVariant` enum value (shiny = 1) |
| `CapturedSetup` | PropertyDataId | Model setup table |
| `CapturedMotionTable` | PropertyDataId | Motion table |
| `CapturedSoundTable` | PropertyDataId | Sound table |
| `CapturedPaletteBase` | PropertyDataId | Palette base |
| `CapturedClothingBase` | PropertyDataId | Clothing base |
| `CapturedPaletteTemplate` | PropertyInt | Palette template ID |
| `CapturedShade` | PropertyFloat | Shade value |
| `CapturedScale` | PropertyFloat | Normalized scale for pet display |
| `CapturedObjDescAnimParts` | PropertyString | Serialized anim part overrides |
| `CapturedObjDescPalettes` | PropertyString | Serialized sub-palettes |
| `CapturedObjDescTextures` | PropertyString | Serialized texture overrides |
| `CapturedItems` | PropertyString | Serialized equipped item WCIDs |
| `IconOverlayId` | (direct) | Creature's icon displayed as overlay |

The scale is **normalized** to target ~0.75m physical height for consistent pet size regardless of original creature size (e.g. a 50m giant will shrink to roughly human-sized).

---

## Pet Registry Database

Table: `pet_registry` (shard DB, auto-created on startup)

| Column | Type | Notes |
|--------|------|-------|
| `account_id` | INT UNSIGNED | Shared across all characters on the account |
| `wcid` | INT UNSIGNED | Creature WCID |
| `creature_name` | VARCHAR(100) | Base name without "Shiny " prefix for lookups |
| `creature_type` | INT UNSIGNED NULL | `CreatureType` enum — used for species QB |
| `registered_at` | DATETIME | Timestamp |
| `is_shiny` | TINYINT(1) | 0 = normal, 1 = shiny |

**Primary key:** `(account_id, wcid, is_shiny)` — allows one normal + one shiny per WCID per account.

---

## Quest Bonus Quest Names

These quest flag names are stamped on the player when QB milestones are reached:

| Trigger | Quest name format | Example |
|---------|-------------------|---------|
| First capture of a species | `CapturedEssence{CreatureType}` | `CapturedEssenceDrudge` |
| First **shiny** of a species | `ShinyEssence{CreatureType}` | `ShinyEssenceBanderling` |
| Collection milestone | `PetRegistry{Count}` | `PetRegistry25` |

Milestones fire at: **1, 5, 10**, then every **25** (25, 50, 75, 100...).

`CreatureType` names come from the `CreatureType` enum with spaces inserted between pascal-case words (e.g. `OlthoisSoldier` → `Olthoi Soldier`).

To check or manually stamp these on a player:

```
/qst list                          ← view all quest flags on target
/qst bestow PetRegistry25          ← manually stamp milestone
/qst erase CapturedEssenceDrudge   ← reset a species capture flag
```

---

## Admin & Dev Commands

### Spawn a shiny for testing

```
/spawnshiny <wcid>            ← spawns shiny in front of you
/spawnshiny <wcid> <count>    ← spawns multiple
```

### Capture with guaranteed success

Equip a Debug Lens (CrystalTier=4) — guaranteed 100%, never consumed, bypasses health/enrage checks. Admins with any access level above Player also bypass the enrage check on regular lenses.

### Inspect an essence

```
/propertydump    ← appraise the essence first, then run this
```

Shows all `Captured*` properties and their values.

### Check a player's registry

```
/pets            ← opens your Monster-Dex book
```

No admin command to view another player's registry directly — query the `pet_registry` table in the shard DB instead:

```sql
SELECT pr.*, c.name 
FROM pet_registry pr
JOIN character c ON c.account_id = pr.account_id
WHERE c.name = 'PlayerName'
ORDER BY registered_at;
```

### Blacklist management

```
/blacklist add <wcid> capture|shiny|both [reason]
/blacklist remove <wcid>
/blacklist list
```

---

## Troubleshooting

| Symptom | Likely Cause |
|---------|-------------|
| "No creatures nearby to siphon!" | Player not within 5 units of an attackable creature |
| "The creature is too strong!" | Creature HP > 20% and HP > 20 absolute |
| "This creature cannot be captured!" | WCID is on the blacklist |
| "This creature is already being captured!" | Creature is `Invincible` (already mid-capture sequence) |
| "The creature is in a blind rage" | Creature is enraged — one-chance rule already used |
| Essence corrupted / null setup | `CapturedSetup` not stored — model had no SetupTableId |
| Pet appears invisible after applying essence | Creature had an unusual or unsupported model type |
| QB not awarded after registration | Check `creature_type` column — null type = no species QB |
| Hollow Essence rejected for QB | Expected — by design, WCID 78780006 cannot be re-registered |

---

*Source: [`MonsterCapture.cs`](https://github.com/rkroska/ACECustom/blob/master/Source/ACE.Server/Entity/MonsterCapture.cs) · [`PetRegistryManager.cs`](https://github.com/rkroska/ACECustom/blob/master/Source/ACE.Server/Entity/PetRegistryManager.cs)*
