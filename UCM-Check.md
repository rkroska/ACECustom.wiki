# UCM Check System

The UCM (Unattended Client Monitor) Check system is an anti-AFK/bot measure that presents players with a simple math verification popup. Players must answer correctly within a time limit or face consequences.

---

## How It Works

When a UCM check is triggered, the player receives a Yes/No confirmation popup with a simple addition problem:

> **Is 3 + 5 = 8?**
> 
> You have 60 seconds to respond.

- The answer shown may be correct or off by 1
- Player must click **Yes** if the equation is correct, **No** if incorrect
- Failing to respond or answering wrong results in punishment

---

## Triggering a UCM Check

### Manual Trigger (Admin Command)

Admins can manually initiate a UCM check on any player:

```
/ucmcheck
```

**Requirements:**
- Must have Admin access level
- Must have a player selected (appraised)

**Usage:**
1. Select/appraise the target player
2. Run `/ucmcheck`
3. The target receives the math verification popup

A message is broadcast to the audit channel when an admin initiates a check.

### Automatic Triggers

UCM checks can trigger automatically for players who meet **all** of these conditions:

| Condition | Default | Config Property |
|-----------|---------|-----------------|
| Took a combat action within the last N seconds | 60s | `ucm_check_combat_eligibility_seconds` |
| Not checked recently (cooldown period) | 1 hour | `ucm_check_cooldown_seconds` |
| Currently in an eligible landblock | See below | Hardcoded |
| Random probability roll succeeds | ~50% per 3 hours | `ucm_check_spawn_chance` |

#### Eligible Landblocks

Automatic UCM checks only occur in these specific areas:

<details>
<summary>Valley of Death Landblocks</summary>

Rows 0x4A through 0x57, covering landblocks:
- `0x284A` - `0x324A`
- `0x274B` - `0x324B`
- `0x284C` - `0x324C`
- `0x254D` - `0x324D`
- `0x254E` - `0x324E`
- `0x254F` - `0x324F`
- `0x2550` - `0x3250`
- `0x2651` - `0x3251`
- `0x2752` - `0x3252`
- `0x2753` - `0x3353`
- `0x2754` - `0x3254`
- `0x2755` - `0x3355`
- `0x2856` - `0x3256`
- `0x2857` - `0x3257`

</details>

<details>
<summary>Thaelaryn Island Landblocks</summary>

- North Tip: `0xF66C`, `0xF76C`, `0xF86C`
- Upper Body: `0xF66B`-`0xF86B`, `0xF76A`-`0xF96A`, `0xF669`-`0xF969`, `0xF668`-`0xF968`
- Middle: `0xF467`-`0xF967`, `0xF666`-`0xF966`
- Lower Body: `0xF565`-`0xF965`, `0xF564`-`0xF964`, `0xF563`-`0xF963`, `0xF462`-`0xF962`
- South Tip: `0xF361`, `0xF461`, `0xF561`, `0xF661`, `0xF761`

</details>

---

## Pass / Fail Outcomes

### Passing

- Player receives: *"You passed the focus test."*
- Logged to audit channel: `[UCM Check] Player {Name} passed UCM check at {Location}. Response time: {seconds}s.`
- No other effects

### Failing

A player fails if they:
- Answer incorrectly
- Don't respond before timeout

**Consequences:**
- Player receives: *"You failed the focus test and have been punished!"*
- Player is sent to **UCM jail** for a configured duration and is **attackable by other players**
- Attempting to leave the jail boundary rubberbands the player back to the configured teleport location
- A broadcast is sent to all players: `"{Name} failed a UCM check and was sent to jail!"`
- Logged to audit channel with failure reason: `[UCM Check] Player {Name} failed UCM check ({reason}) at {Location}. Response time: {seconds}s.`

#### UCM Jail details

- **Duration**: controlled by `ucm_jail_duration_seconds`
- **Boundary**: a 2D bounding box centered on `ucm_check_jail_center_location` (if set) with side length `ucm_jail_size` (Z is not enforced)
- **Teleport location** (on initial jail / rubberband):
  - `ucm_check_fail_teleport_location` (if parsable), else
  - `ucm_check_jail_center_location` (if parsable), else
  - the player's death location (lifestone)
- **Relog behavior**: jail state is enforced across relogs for the duration (ephemeral server-side tracking)

---

## Server Configuration

These properties can be modified via `/modifylong`, `/modifydouble`, or `/modifystring`:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ucm_jail_duration_seconds` | double | `900` | Seconds a player is jailed after failing a UCM check |
| `ucm_jail_size` | double | `30` | Jail boundary box side length (2D) before rubberbanding |
| `ucm_check_timeout_seconds` | long | `60` | Seconds to respond before auto-fail |
| `ucm_check_combat_eligibility_seconds` | long | `60` | Must have combat action within this many seconds |
| `ucm_check_cooldown_seconds` | long | `3600` | Minimum seconds between random checks per player |
| `ucm_check_spawn_chance` | double | `0.0000641782` | Probability per second (~50% per 3 hours) |
| `ucm_check_fail_teleport_location` | string | `""` | Teleport location used for UCM jail. If blank/invalid, falls back to jail center (then lifestone) |
| `ucm_check_jail_center_location` | string | `""` | Center location for jail boundary enforcement. If blank/invalid, uses `ucm_check_fail_teleport_location` |

### Spawn Chance Math

The `ucm_check_spawn_chance` is a per-second probability. The chance of at least one check occurring over a time period is:

```
P(check in T seconds) = 1 - (1 - spawn_chance)^T
```

With the default value of `0.0000641782`:
- ~50% chance over 3 hours
- ~23% chance over 1 hour
- ~0.4% chance over 1 minute

---

## Technical Details

### Code Locations

| File | Purpose |
|------|---------|
| `WorldObjects/Player_UCM.cs` | Core `UCMChecker` class with all logic |
| `WorldObjects/Player_Tick.cs` | Calls `UCMChecker.Tick()` and `TickJail()` each player tick |
| `WorldObjects/Player_Jail.cs` | Jail punishment tracking, boundary enforcement, and release |
| `Command/Handlers/AdminCommands.cs` | `/ucmcheck` command handler |
| `Entity/LandblockCollections.cs` | Eligible landblock definitions |
| `Managers/PropertyManager.cs` | Server config properties |

### Thread Safety

The `UCMChecker` class is thread-safe, using a lock to protect state during concurrent access from the tick loop and confirmation callbacks.

---

*See also: [Admin Commands](Admin-Commands), [Server Properties Reference](Server-Properties-Reference)*
