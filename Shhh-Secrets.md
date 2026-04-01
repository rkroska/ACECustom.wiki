# Prestige Variant System

ACECustom uses **world variations** (the ACE `Variation` on positions and landblock instances) to host parallel prestige content. Retail-style play uses variations **0–10** (tier **0**). **Prestige** content uses **variation 11** as the canonical “tier 1” baseline and **12+** for higher tiers, with optional **automatic mirroring** when developers place instances so higher tiers stay in sync without hand-duplicating every spawn.

---

## How Variations Map to Tiers

| Concept | Value / rule |
|---------|----------------|
| Retail offset | `PRESTIGE_VAR_OFFSET` = **10** |
| First prestige variation | `PRESTIGE_BASE_VARIATION` = **11** (tier **1**) |
| Tier from variation | `tier = variation - 10` when `variation > 10`; otherwise tier **0** |
| Max configured variation | `10 + max(default cap, highest tier key in allowed-landblock config)` |

- **Null or 0–10**: treated as retail for tier purposes (no prestige landblock restrictions from `PrestigeManager`).
- **11+**: prestige tier for scaling, allowed-landblock checks, and mirroring rules.

---

## What Prestige Affects

### Creature scaling (spawn time)

When a creature is spawned with prestige scaling applied, `PrestigeManager.ApplyPrestigeScaling` uses the **instance’s variation** (or the passed variation) to compute tier and then:

- **HP**: +25% per tier (multiplicative on base).
- **Damage**: +15% per tier, applied as extra **DamageRating** on top of the weenie.
- **PropertyInt.PrestigeLevel**: set to the tier for downstream logic.

### Kill XP, luminance, and loot

`PrestigeManager.GetKillScalingMonsterTier(WorldObject)` uses **only the creature’s `Location.Variation`** (not a stale `PrestigeLevel` on the player). That keeps retail pulls from being scaled as if they were prestige mobs.

Loot scaling (workmanship, mana, value) keys off the same tier model when applied to generated drops.

### Allowed landblocks (“prestige zones”)

For each **tier > 0**, the server can restrict which **landblock IDs** are legal for that variation. If a tier has **no** entries or an **empty** set, that tier is **unrestricted** for landblocks.

- Data lives in table **`prestige_allowed_landblocks`** (created on demand if missing).
- In-code defaults exist as a fallback when the table has no active rows (used heavily during development; production should rely on DB + `/prestigezone`).

### Boundary markers

Loaded landblocks can show **“Prestige Boundary”** markers for debugging and boundary visualization. `/prestigezone refresh` rebuilds markers for loaded landblocks (optionally filtered by variation).

---

## Instance Mirroring (`createinst` / `cin`)

When a developer runs **`/createinst`** (or **`/cin`**) from a **prestige** variation, the server can **clone the new landblock instance** into other target variations **in the world database** with the same coordinates and weenie, but **new static GUIDs** and the target **`VariationId`**.

### When mirroring runs

Mirroring runs only if **all** of the following hold:

1. **Source position** has a prestige variation (`PrestigeManager.IsPrestigeVariation`).
2. **`/createinst` was not given** `-nomirror` or `-nm`.
3. The object is **mirror-eligible** (`PrestigeManager.IsCreateInstMirrorEligible`):
   - Any weenie with **generator profiles** is eligible (encounters / spawners).
   - Otherwise eligibility is limited to common world types: Creature, Vendor, Portal, LifeStone, Door, Chest, Container, PressurePlate, Switch, LightSource, Generic (other types are skipped).

### Default target variations (hybrid “V11 source” model)

- If **`/createinst` is used with `-mirror` / `-mv`**, the next argument is parsed as a **CSV and/or range** (same rules as `/prestige-mirror normalize`), then **normalized**: must be `> 10`, `<= max configured`, **not** equal to the source variation, unique, sorted.
- If **no** `-mirror` list is given, **default targets** are used **only when the source variation is exactly 11** (`PRESTIGE_BASE_VARIATION`). In that case targets are **12 through max configured prestige variation** inclusive.
- If the source is prestige but **not** 11 and you did not pass `-mirror`, **no** automatic mirror targets are applied (empty default list).

### What gets mirrored

For each target variation the server:

1. Allocates the next free static GUID for that **landblock** (shared GUID space across variations; see below).
2. Creates a **new** `LandblockInstance` row with `VariationId = targetVariation` and the same transform as the source.
3. Persists via **`SaveInstanceToWorldDatabase`**.

Mirrored rows are **not** `EnterWorld`’d on the session that ran the command; they appear when players load that landblock in the target variation (normal landblock instance load).

**Link children** (`-p` / `-c` parent modes): the primary instance supports parent/child links as before. Mirroring uses **`isLinkChild: false`** only; it does not replicate parent/child link graphs to mirror variations in this path.

### GUID override vs flags

- If the **second parameter** does **not** start with `-`, it is treated as an optional **hex instance GUID** override (same landblock static range), not as a mirror flag.
- Mirror flags are recognized anywhere in the parameter list: **`-nomirror`**, **`-nm`**, **`-mirror`**, **`-mv`** (the latter require the following token to be the list).

### Examples

```
/createinst 12345
```

From variation **11**: mirrors to **12..max** if eligible.

```
/createinst 12345 -nomirror
```

No mirrors.

```
/createinst 12345 -mirror 12,14,15
```

Explicit targets (normalized); works from any prestige source variation.

```
/createinst 12345 -mv 12-15
```

Range expansion (inclusive).

---

## Admin and Developer Commands

### `/createinst` / `/cin`

- **Access**: Developer, requires world.
- **Behavior**: Spawns a new landblock instance at the player’s position (variation taken from player location), saves primary instance, then runs mirroring per rules above.

### `/prestige-mirror`

- **Access**: Admin.
- **`targets [sourceVariation]`**: Prints base variation (11), max configured variation, and **default** mirror targets for the given or current player variation.
- **`normalize <sourceVariation> <list>`**: Shows how a CSV/range list is parsed and normalized (drops non-prestige IDs, source, duplicates, out-of-range).

### `/prestige-mirror-check [wcid]`

- **Access**: Admin.
- With **no args**: uses **selected target** (appraised / selected).
- With **wcid**: looks up that weenie.
- Prints weenie type, whether generator profiles exist, and **`Mirror Eligible: True/False`**.

### `/prestige-debug`

- **Access**: Admin, requires world.
- Prints current landblock, variation, derived tier, whether the landblock is allowed for that variation, world object count, and up to a few **“Prestige Boundary”** marker positions.

### `/prestigezone` (alias `/pz`)

- **Access**: Admin, requires world (except subcommands that only touch DB/managers).
- **`add <tier> <landblock>`** / **`remove <tier> <landblock>`**: Update `prestige_allowed_landblocks` (landblock accepts hex `0x####` or decimal).
- **`list [tier]`**: Dump allowed landblocks.
- **`reload`**: Reload allowed sets from DB.
- **`refresh [variation]`**: Refresh prestige boundary markers on loaded landblocks (`LandblockManager.RefreshLoadedPrestigeBoundaryMarkers`).

Other prestige-related commands (player tier, scaling tests, etc.) are documented on **[Admin Commands](Admin-Commands)**.

---

## Static GUID space per landblock

Static instance GUIDs are allocated per **landblock** from a fixed range. **All variations share the same GUID namespace for that landblock** in the mirror loop: each mirrored instance consumes the next free GUID. If the landblock is full (`0xFFF` instances), mirroring stops early and fewer than the requested targets may be written.

---

## Database and content workflow

- Instances are stored in **`landblock_instance`** with **`variation_Id`** set appropriately.
- **`SyncInstances`** (developer tooling) can emit **`{landblock:X4}_{variation}.sql`** when a variation is specified, or the legacy `{landblock:X4}.sql` when not.
- Clearing cache: `createinst` clears cached instances for `(landblock, variation)` before reading fresh rows.

---

## Technical Details

### Code locations

| File | Purpose |
|------|---------|
| `Managers/PrestigeManager.cs` | Tier math, allowed landblocks, scaling, mirror target lists, `IsCreateInstMirrorEligible`, DB bootstrap for `prestige_allowed_landblocks` |
| `Command/Handlers/DeveloperContentCommands.cs` | `/createinst`, `/cin`, mirror options parsing, `TryCreateMirroredInstances`, `SyncInstances`, instance create/save |
| `Command/Handlers/AdminCommands.cs` | `/prestige-mirror`, `/prestige-mirror-check`, `/prestige-debug`, `/prestigezone`, `/pz`, related prestige admin handlers |
| `Managers/LandblockManager.cs` | `RefreshLoadedPrestigeBoundaryMarkers` (boundary marker refresh) |

### Persistence and runtime isolation

- Each variation’s instances are separate rows; **generator-driven spawns** in different variations have **independent** runtime state once loaded.
- Mirroring only duplicates **static instance definitions** at author time; it does not tie runtime AI or loot state across variations.

---

*See also: [Admin Commands](Admin-Commands), [Enlightenment Tiers](Enlightenment-Tiers)*
