# Defense Scaling

The Defense Scaling system is a configurable combat balance feature that dynamically adjusts skill check curves at high skill levels. This prevents extreme evasion rates while maintaining the original formula feel at lower/mid skill levels.

---

## How It Works

When enabled, the system modifies the sigmoid factor used in skill check calculations based on the average skill level of combatants. At skill levels above 500, the curve becomes progressively flatter, making evasion rates converge toward 50% rather than extreme values.

### Base Formula (Unchanged)

```
chance = 1.0 - (1.0 / (1.0 + exp(factor * (skill - difficulty))))
```

Where:
- `factor = 0.03` for melee/missile combat
- `factor = 0.07` for magic combat

### Scaling Formula

When scaling is enabled:

```
avgSkill = (attackerSkill + defenderSkill) / 2
scalingFactor = (500 / max(500, avgSkill))^aggression
adjustedFactor = baseFactor × scalingFactor
```

---

## Scaling Factor Tables

### Melee/Missile Scaling (Base Factor: 0.03)

| avgSkill | Scaling Factor (agg=0.75) | Adjusted Factor | Scaling Factor (agg=1.0) | Adjusted Factor |
|----------|---------------------------|-----------------|--------------------------|-----------------|
| 500 | 1.000 | 0.0300 | 1.000 | 0.0300 |
| 750 | 0.760 | 0.0228 | 0.667 | 0.0200 |
| 1000 | 0.594 | 0.0178 | 0.500 | 0.0150 |
| 1500 | 0.437 | 0.0131 | 0.333 | 0.0100 |
| 2000 | 0.354 | 0.0106 | 0.250 | 0.0075 |
| 2500 | 0.299 | 0.0090 | 0.200 | 0.0060 |
| 3000 | 0.260 | 0.0078 | 0.167 | 0.0050 |
| 3500 | 0.230 | 0.0069 | 0.143 | 0.0043 |
| 4000 | 0.210 | 0.0063 | 0.125 | 0.0038 |
| 5000 | 0.178 | 0.0053 | 0.100 | 0.0030 |

### Magic Scaling (Base Factor: 0.07)

| avgSkill | Scaling Factor (agg=1.75) | Adjusted Factor | Scaling Factor (agg=2.0) | Adjusted Factor |
|----------|---------------------------|-----------------|--------------------------|-----------------|
| 500 | 1.000 | 0.0700 | 1.000 | 0.0700 |
| 750 | 0.507 | 0.0355 | 0.444 | 0.0311 |
| 1000 | 0.297 | 0.0208 | 0.250 | 0.0175 |
| 1500 | 0.159 | 0.0111 | 0.111 | 0.0078 |
| 2000 | 0.106 | 0.0074 | 0.063 | 0.0044 |
| 2500 | 0.072 | 0.0050 | 0.040 | 0.0028 |
| 3000 | 0.050 | 0.0035 | 0.028 | 0.0020 |
| 3500 | 0.036 | 0.0025 | 0.020 | 0.0014 |
| 4000 | 0.027 | 0.0019 | 0.016 | 0.0011 |
| 5000 | 0.018 | 0.0013 | 0.010 | 0.0007 |

---

## Evasion Rate Tables

### Defender +500 Skill Advantage (Melee/Missile)

Attacker has 500 less skill than defender.

| Avg Skill | No Scaling | Scaling (agg=0.75) | Scaling (agg=1.0) |
|-----------|------------|--------------------|--------------------|
| 500 | 90.0% | 90.0% | 90.0% |
| 1000 | 99.3% | 91.8% | 88.1% |
| 1500 | 99.99% | 93.5% | 86.5% |
| 2000 | ~100% | 95.3% | 85.3% |
| 2500 | ~100% | 96.4% | 84.3% |
| 3000 | ~100% | 97.1% | 83.5% |
| 3500 | ~100% | 97.5% | 82.8% |
| 4000 | ~100% | 97.9% | 82.2% |
| 5000 | ~100% | 98.4% | 81.2% |

### Defender +1000 Skill Advantage (Melee/Missile)

Attacker has 1000 less skill than defender. Extreme case.

| Avg Skill | No Scaling | Scaling (agg=0.75) | Scaling (agg=1.0) |
|-----------|------------|--------------------|--------------------|
| 500 | 95.3% | 95.3% | 95.3% |
| 1000 | 99.99% | 93.8% | 90.0% |
| 1500 | ~100% | 97.2% | 93.3% |
| 2000 | ~100% | 98.4% | 95.3% |
| 2500 | ~100% | 98.9% | 96.4% |
| 3000 | ~100% | 99.0% | 97.1% |
| 3500 | ~100% | 99.3% | 97.5% |
| 4000 | ~100% | 99.4% | 97.9% |
| 5000 | ~100% | 99.6% | 98.4% |

---

## High-Skill Combat Examples

### Example 1: Tank vs Boss (3000 vs 3500)

**Scenario:** High-level player (3000 melee attack) fighting boss with superior defense (3500 melee defense)

| Metric | Value |
|--------|-------|
| Attacker Skill | 3000 |
| Defender Skill | 3500 |
| Skill Difference | -500 |
| Average Skill | 3250 |

| Mode | Factor | Hit Chance | Evade Chance |
|------|--------|------------|--------------|
| **No Scaling** | 0.0300 | 0.003% | **99.997%** |
| **Scaling (agg=0.75)** | 0.0070 | 2.9% | **97.1%** |
| **Scaling (agg=1.0)** | 0.0051 | 7.4% | **92.6%** |

### Example 2: Evenly Matched (3000 vs 3000)

**Scenario:** Two high-level characters with equal skills

| Metric | Value |
|--------|-------|
| Attacker Skill | 3000 |
| Defender Skill | 3000 |
| Skill Difference | 0 |
| Average Skill | 3000 |

| Mode | Hit Chance | Evade Chance |
|------|------------|--------------|
| **All Modes** | 50% | **50%** |

> **Note:** When skills are equal, scaling has no effect. The 50/50 outcome is preserved.

### Example 3: Buffed Player vs Unbuffed Mob (4000 vs 2000)

**Scenario:** Heavily buffed player attacking weaker creature

| Metric | Value |
|--------|-------|
| Attacker Skill | 4000 |
| Defender Skill | 2000 |
| Skill Difference | +2000 |
| Average Skill | 3000 |

| Mode | Factor | Hit Chance | Evade Chance |
|------|--------|------------|--------------|
| **No Scaling** | 0.0300 | ~100% | **~0%** |
| **Scaling (agg=0.75)** | 0.0078 | 99.998% | **0.002%** |
| **Scaling (agg=1.0)** | 0.0050 | 99.995% | **0.005%** |

> Attacker still dominates, but not by the mathematically infinite margin of vanilla.

### Example 4: Extreme High-End (5000 vs 4000)

**Scenario:** End-game player with max buffs (5000 attack) vs elite creature (4000 defense)

| Metric | Value |
|--------|-------|
| Attacker Skill | 5000 |
| Defender Skill | 4000 |
| Skill Difference | +1000 |
| Average Skill | 4500 |

| Mode | Factor | Hit Chance | Evade Chance |
|------|--------|------------|--------------|
| **No Scaling** | 0.0300 | ~100% | **~0%** |
| **Scaling (agg=0.75)** | 0.0057 | 99.7% | **0.3%** |
| **Scaling (agg=1.0)** | 0.0033 | 96.4% | **3.6%** |

### Example 5: Magic Spell Resist (3000 vs 3500)

**Scenario:** War mage (3000 war magic) casting on creature with high magic defense (3500)

| Metric | Value |
|--------|-------|
| Caster Skill | 3000 |
| Target Magic D | 3500 |
| Skill Difference | -500 |
| Average Skill | 3250 |

| Mode | Factor | Land Chance | Resist Chance |
|------|--------|-------------|---------------|
| **No Scaling** | 0.0700 | ~0% | **~100%** |
| **Scaling (agg=1.75)** | 0.0026 | 21.3% | **78.7%** |
| **Scaling (agg=2.0)** | 0.0015 | 32.0% | **68.0%** |

> Magic scaling is more aggressive by default to account for its steeper base curve.

### Example 6: Super High Magic Combat (5000 vs 5000)

**Scenario:** Two max-skilled mages in PvP

| Metric | Value |
|--------|-------|
| Caster Skill | 5000 |
| Target Magic D | 5000 |
| Skill Difference | 0 |

| Mode | Land Chance | Resist Chance |
|------|-------------|---------------|
| **All Modes** | 50% | **50%** |

### Example 7: Magic Overwhelm (5000 vs 3000)

**Scenario:** Max mage overwhelming lower-skilled target

| Metric | Value |
|--------|-------|
| Caster Skill | 5000 |
| Target Magic D | 3000 |
| Skill Difference | +2000 |
| Average Skill | 4000 |

| Mode | Factor | Land Chance | Resist Chance |
|------|--------|-------------|---------------|
| **No Scaling** | 0.0700 | ~100% | **~0%** |
| **Scaling (agg=1.75)** | 0.0019 | 97.8% | **2.2%** |
| **Scaling (agg=2.0)** | 0.0011 | 90.0% | **10.0%** |

---

## Server Configuration

These properties can be modified via `/modifyserverbool` and `/modifyserverdouble`:

### Enable/Disable Toggles

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `defense_scaling_melee_enabled` | bool | `false` | Enables dynamic scaling for melee defense |
| `defense_scaling_missile_enabled` | bool | `false` | Enables dynamic scaling for missile defense |
| `defense_scaling_magic_enabled` | bool | `false` | Enables dynamic scaling for magic defense |

### Aggression Factors

| Property | Type | Default | Recommended Range | Description |
|----------|------|---------|-------------------|-------------|
| `defense_scaling_melee_agg` | double | `0.75` | 0.5 - 2.0 | Higher = lower evasion at high skills |
| `defense_scaling_missile_agg` | double | `0.75` | 0.5 - 2.0 | Higher = lower evasion at high skills |
| `defense_scaling_magic_agg` | double | `1.75` | 0.5 - 2.5 | Higher = lower resist at high skills |

---

## Example Usage

### Enable All Defense Scaling

```
/modifyserverbool defense_scaling_melee_enabled true
/modifyserverbool defense_scaling_missile_enabled true
/modifyserverbool defense_scaling_magic_enabled true
```

### Adjust Aggression

```
/modifyserverdouble defense_scaling_melee_agg 1.0
/modifyserverdouble defense_scaling_missile_agg 1.0
/modifyserverdouble defense_scaling_magic_agg 2.0
```

---

## Combat Type Routing

The system uses combat-specific methods to ensure correct scaling is applied:

| Combat Type | Skill Check Method | Config Properties Used |
|-------------|-------------------|------------------------|
| Melee | `GetMeleeCombatSkillChance()` | `defense_scaling_melee_enabled`, `defense_scaling_melee_agg` |
| Missile | `GetMissileCombatSkillChance()` | `defense_scaling_missile_enabled`, `defense_scaling_missile_agg` |
| Magic | `GetMagicSkillChance()` | `defense_scaling_magic_enabled`, `defense_scaling_magic_agg` |

### Non-Combat Checks (Unaffected)

The following skill checks use the original formula and are **not** affected by defense scaling:

- Lockpicking
- Deception
- Healing
- Crafting / Tinkering
- Mana Conversion
- Salvaging

---

## Technical Details

### Code Locations

| File | Purpose |
|------|---------|
| `WorldObjects/SkillCheck.cs` | Core scaling logic and combat-specific methods |
| `Entity/DamageEvent.cs` | Routes melee/missile evade checks to correct method |
| `WorldObjects/Player_Magic.cs` | Uses `GetMagicSkillChance()` for spell resist |
| `Managers/PropertyManager.cs` | Server config property definitions |

### Key Method: ApplyScalingAndCompute

```csharp
private static double ApplyScalingAndCompute(int skill, int difficulty, 
    float factor, bool scalingEnabled, double aggression)
{
    if (scalingEnabled)
    {
        var avgSkill = (skill + difficulty) / 2.0;
        var scalingFactor = Math.Pow(500.0 / Math.Max(500.0, avgSkill), aggression);
        factor = (float)(factor * scalingFactor);
    }

    var chance = 1.0 - (1.0 / (1.0 + Math.Exp(factor * (skill - difficulty))));
    return Math.Min(1.0, Math.Max(0.0, chance));
}
```

---

## Design Notes

1. **Per-Type Control** - Each defense type can be independently enabled/disabled for fine-grained balance control.

2. **Aggression Tuning** - Operators can adjust how aggressively the system compresses high-skill outcomes.

3. **500 Threshold** - Scaling only activates above avgSkill 500, preserving vanilla feel for low/mid-level combat.

4. **Disabled by Default** - All toggles default to `false` for backward compatibility. Servers must opt-in.

5. **Non-Combat Isolation** - Lockpicking, crafting, etc. remain unaffected by this system.

6. **Equal Skills Unaffected** - When attacker and defender skills are equal, the result is always 50/50 regardless of scaling settings.

---

*See also: [Server Properties Reference](Server-Properties-Reference)*
