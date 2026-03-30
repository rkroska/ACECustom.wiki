# Enlightenment tier configuration

Enlightenment **luminance cost**, **consumable items**, and **quest gates** for each target enlightenment level are driven by the shard table **`config_enlightenment_tier`**, not by the old per-band server properties (`enl_*_base_lum_cost`). The server caches those rows at startup and can reload them at runtime without a binary restart.

**Repository:** [ACECustom](https://github.com/rkroska/ACECustom) — table DDL, seeds, and migrations live under `Database/Updates/Shard/`.

---

## Definitions

| Term | Meaning |
|------|--------|
| **T** (target enlightenment) | Player’s **current** `Enlightenment + 1` — the enlightenment level they are **attempting to gain**. |
| **Band / tier row** | One row in `config_enlightenment_tier` with `min_target_enl`, optional `max_target_enl`, and cost/item/quest columns. Rows partition **T** with no gaps or overlaps; only the **last** row uses `max_target_enl = NULL` (open-ended). |

---

## Default layout (stock seed)

After migrations, the high bands are:

| T range | Consumable (seed) | Notes |
|---------|-------------------|--------|
| **301–325** | Enlightenment Sigils (WCID `300101189`) | Armor paragon quest gate on this band (`ParagonArmorCompleted`). |
| **326+** | Crest of Enlightenment (WCID `98769999`) | Open-ended row; same quest stamp as sigil band in seed. |

Examples:

- Current enl **324** → **T = 325** → still **sigils** (last step in the 301–325 band).
- Current enl **325** → **T = 326** → **crests** (first step in the 326+ band).

**Required stacks** (when `item_wcid` is set): `max(0, T - item_count_target_minus)` (seed uses `5`).

**Luminance:** `ceil(T × lum_base_per_target × multiplier)`; if all three step columns are set (`lum_step_anchor`, `lum_step_every`, `lum_step_increment`), a multiplier applies for targets above the anchor. See column comments in the migration SQL.

Legacy server properties **`enl_50_base_lum_cost`**, **`enl_150_base_lum_cost`**, **`enl_300_base_lum_cost`** are **not** used for enlightenment cost anymore (they remain in the properties list as legacy/reference only).

---

## Server behavior

1. **Startup:** `EnlightenmentTierManager.EnsureTableCreated()` creates **`config_enlightenment_tier`** if missing and runs the same **empty-table seed** as the SQL migration (six default rows when the table has no rows). Then `Initialize()` loads all rows into memory.
2. **Reload path:** The same **create-if-missing + seed-if-empty** runs **before** reading rows, then the server loads from the database. On success the log shows: `Loaded N enlightenment tier row(s) from database.`
3. **Validation:** Overlapping bands, gaps, invalid step columns, negative luminance fields, or bad item columns cause a reload to **fail**. If the server **already had** a good load, the **previous** tier snapshot is **kept** and a warning is logged; otherwise the service may fall back to **compiled defaults** (last resort).

Tier resolution picks the **most specific** band: among all rows whose range contains **T**, the row with the **largest** `min_target_enl` wins (so misconfigured overlapping ranges still prefer the narrower band).

---

## Admin command

| Command | Access | Description |
|---------|--------|-------------|
| `/reload-enlightenment-tiers` | **Admin** | Re-runs create/seed (if applicable), reloads `config_enlightenment_tier` from the shard, validates, and refreshes the in-memory cache. Prints status to the invoker; audit channel reflects success or failure (retained DB config vs compiled fallback). |

There is **no** separate player command for viewing tier rows in-game; use MySQL or your tooling to inspect the table.

---

## Database files (source tree)

| File | Purpose |
|------|--------|
| `Database/Updates/Shard/2026-03-28-00-Config-Enlightenment-Tier.sql` | Creates the table and **initial** six-row seed when the table is empty. |
| `Database/Updates/Shard/2026-03-29-00-Enlightenment-Tier-Sigils-Through-325.sql` | **Patch** for shards that already had the older band split (extends sigils through **T = 325**, crests from **T = 326**). |

Edits to costs/items for live shards: `UPDATE` the appropriate row(s), then run **`/reload-enlightenment-tiers`** (or restart after SQL if you prefer).

---

## Related wiki pages

- [Staff & Admin Commands](./Admin-Commands) — full command list (includes `/reload-enlightenment-tiers`).
- [Server Properties Reference](./Server-Properties-Reference) — global server properties (`enl_*` luminance bases are legacy for this system).

---

## Internal references (code)

- `ACE.Server.Entity.EnlightenmentTierManager` — load, validation, tier lookup, luminance formula.
- `ACE.Server.Entity.Enlightenment` — gameplay checks and messages.
- `ACE.Database.EnlightenmentTierDatabase` — `GetAllTiers()` from shard.

For detailed test ideas, see `Database/ENLIGHTENMENT_TIER_TEST_PLAN.md` in the main repo (not duplicated on the wiki).
