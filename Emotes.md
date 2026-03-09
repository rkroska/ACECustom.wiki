# NPC Emote Reference

Emotes are the scripting language used to give NPCs, objects, and creatures behavior. Each **emote set** is a list of actions that run in sequence. Sets are grouped by a **category** (the trigger that fires them).

> 💡 This page is for content creators working in WorldSmith or directly in the database. If you're looking for player social emotes (`/wave`, `/bow`, etc.) that's a different system.

---

## How It Works

```
NPC receives a trigger (e.g. a player talks to it)
  └─► Server finds the matching EmoteCategory on that NPC
        └─► Runs each emote action in the set, top to bottom
              └─► Branching emotes (Inq*) can redirect to other sets
```

Emote sets can call other sets via **`Goto`** (jumps to a `GotoSet` label) and branching **`Inq*`** emotes (on success → one set, on failure → another). This lets you build full dialog trees and quest flows.

---

## Triggers (EmoteCategory)

Each emote set is assigned one of these categories, which controls when it fires.

<details>
<summary>👤 Player Interaction Triggers</summary>

| Category | When it fires |
|----------|---------------|
| `Use` | Player clicks / uses the object |
| `Give` | Player gives an item to the NPC — filter by WCID to check what was given |
| `Refuse` | NPC "examines" an item but lets the player keep it (not a true rejection) |
| `Vendor` | Vendor interaction |
| `ReceiveTalkDirect` | Player sends a `/tell` directly to the NPC |
| `HearChat` | NPC hears nearby chat that matches a keyword |
| `PickUp` | Player picks up this object |
| `Drop` | Player drops this object |
| `Wield` | Player equips this item |
| `UnWield` | Player unequips this item |

</details>

<details>
<summary>⚙️ Object Lifecycle Triggers</summary>

| Category | When it fires |
|----------|---------------|
| `HeartBeat` | Fires periodically on a timer (useful for ambient behavior) |
| `Death` | NPC/creature dies |
| `Portal` | Player walks through a portal linked to this object |
| `Activation` | Object is activated (pressure plates, switches, generators) |
| `Generation` | Object spawns from a generator |

</details>

<details>
<summary>⚔️ Combat Triggers</summary>

| Category | When it fires |
|----------|---------------|
| `Taunt` | NPC is in combat |
| `WoundedTaunt` | NPC is at low health |
| `KillTaunt` | NPC kills a player or creature |
| `NewEnemy` | NPC acquires a new combat target |
| `Scream` | NPC is hit |
| `ReceiveCritical` | NPC receives a critical hit |
| `ResistSpell` | NPC resists a spell |
| `Homesick` | NPC wanders back toward its home position |

</details>

<details>
<summary>🔀 Branch Result Categories</summary>

These are not triggers you set directly — they are the **destinations** that branching `Inq*` emotes jump to on success or failure.

| Category | Used by |
|----------|---------|
| `QuestSuccess` | `InqQuest`, `InqMyQuest`, `InqFellowQuest` — quest exists and is on cooldown |
| `QuestFailure` | Same — quest not started or ready to solve again |
| `QuestNoFellow` | `InqFellowQuest` — player has no fellowship |
| `TestSuccess` | `Inq*Stat`, `InqOwnsItems`, `InqEvent`, etc. — condition passed |
| `TestFailure` | Same — condition failed |
| `TestNoQuality` | Stat being tested doesn't exist on the target |
| `EventSuccess` | `InqEvent` — the named event is currently running |
| `EventFailure` | `InqEvent` — the named event is not running |
| `NumFellowsSuccess` | `InqFellowNum` — fellowship size is within range |
| `NumFellowsFailure` | `InqFellowNum` — fellowship size out of range |
| `TestNoFellow` | `InqFellowNum` — player has no fellowship |
| `NumCharacterTitlesSuccess` | `InqNumCharacterTitles` |
| `NumCharacterTitlesFailure` | `InqNumCharacterTitles` |
| `ReceiveLocalSignal` | `LocalSignal` sent from another emote |
| `GotoSet` | Named label jumped to by `Goto` |

</details>

---

## Emote Actions

### 💬 Dialogue & Broadcasts

<details>
<summary>Say, Tell, and Broadcasts</summary>

| Emote | What It Does |
|-------|-------------|
| `Say` | NPC speaks aloud — visible to all players nearby |
| `Tell` | NPC whispers directly to the triggering player only |
| `TellFellow` | NPC whispers to all members of the player's fellowship |
| `TextDirect` | Sends a private system message to the triggering player (no NPC name shown) |
| `DirectBroadcast` | Sends a system chat message to the triggering player only |
| `LocalBroadcast` | Sends a system chat message visible to all players in the area |
| `WorldBroadcast` | Sends a message to every player on the server |
| `FellowBroadcast` | Sends a message to all members of the player's fellowship |
| `Act` | NPC performs a "social" action — shown as purple/action text to nearby players (e.g. *Oswald shrugs.*) |
| `PopUp` | Shows a popup dialog box to the player |
| `AdminSpam` | Sends a message to the Admin chat channel (staff only) |
| `BLog` | Writes a message to the server log file — used for debugging, not shown to players |

</details>

---

### 🎁 Rewards & Penalties

<details>
<summary>XP, Luminance &amp; Skill Rewards</summary>

| Emote | What It Does |
|-------|-------------|
| `AwardXP` | Gives XP to the player. Shared with fellowship if positive; if negative, spends XP. |
| `AwardNoShareXP` | Gives XP to the player only — not shared with their fellowship |
| `AwardLevelProportionalXP` | Gives XP scaled to the player's level (set a percentage and min/max bounds) |
| `AwardSkillXP` | Gives XP directly to a specific skill |
| `AwardLevelProportionalSkillXP` | Gives skill XP scaled to the player's level |
| `AwardSkillPoints` | Grants free skill points (not XP — immediately raises the skill rating) |
| `AwardTrainingCredits` | Gives the player skill training credits |
| `AwardLuminance` | Gives luminance to the player |
| `SpendLuminance` | Deducts luminance from the player |

</details>

<details>
<summary>Items, Loot &amp; Titles</summary>

| Emote | What It Does |
|-------|-------------|
| `Give` | NPC gives an item to the player (specify WCID and stack size). Coin WCIDs are scaled by `coin_reward_mult`. |
| `CreateTreasure` | Generates a random loot item of a given tier/type and gives it to the player |
| `TakeItems` | Removes items from the player's inventory (specify WCID and quantity) |
| `AddCharacterTitle` | Grants the player a character title |
| `AddContract` | Adds a contract (tracked quest) to the player's contract list |
| `RemoveContract` | Removes a contract from the player's contract list |

</details>

<details>
<summary>Vitae &amp; Penalties</summary>

| Emote | What It Does |
|-------|-------------|
| `InflictVitaePenalty` | Applies vitae penalty to the player (set amount per stack) |
| `RemoveVitaePenalty` | Removes the player's vitae penalty entirely |

</details>

<details>
<summary>Skills &amp; Attributes</summary>

| Emote | What It Does |
|-------|-------------|
| `TeachSpell` | Teaches the player a spell (adds it to their spellbook) |
| `UntrainSkill` | Untrain a skill from the player |
| `SetAltRacialSkills` | Apply alternate racial skill bonuses |
| `SetSanctuaryPosition` | Sets the player's lifestone recall position to the NPC/object's location |
| `Enlightenment` | Triggers the Enlightenment process for the player *(ACECustom custom emote)* |

</details>

---

### 📜 Quest Tracking

Quest flags are the most important tool for gating content. The standard pattern is:

```
InqQuest("my_quest_name")
  ├─► QuestSuccess → "You already completed this! Come back later." (on cooldown)
  └─► QuestFailure → StampQuest → AwardXP → Say("Reward given!")
```

<details>
<summary>Player Quest Flags (target = triggering player)</summary>

| Emote | What It Does |
|-------|-------------|
| `InqQuest` | **Check:** Does the player have this quest flag, and is it on cooldown? → `QuestSuccess` / `QuestFailure` |
| `InqQuestSolves` | **Check:** How many times has the player completed this quest? → `TestSuccess` / `TestFailure` |
| `StampQuest` | **Set:** Mark the quest as completed now (starts the cooldown timer) |
| `UpdateQuest` | **Increment:** Advance the quest counter by 1 (for multi-step quests) |
| `IncrementQuest` | **Increment:** Same as UpdateQuest — add to the quest counter |
| `DecrementQuest` | **Decrement:** Subtract from the quest counter |
| `EraseQuest` | **Clear:** Remove the quest flag entirely — as if the player never did it |
| `SetQuestCompletions` | **Set exact count:** Override the quest completion counter to a specific number |
| `SetQuestBitsOn` | Set specific bit flags on a quest (for complex multi-flag checks) |
| `SetQuestBitsOff` | Clear specific bit flags on a quest |
| `InqQuestBitsOn` | **Check:** Are the specified bits all set? → `QuestSuccess` / `QuestFailure` |
| `InqQuestBitsOff` | **Check:** Are the specified bits all clear? → `QuestSuccess` / `QuestFailure` |

</details>

<details>
<summary>NPC's Own Quest Flags (target = the NPC itself)</summary>

These work identically to the player versions, but track state on the **NPC**, not the player. Useful for one-time world events or per-NPC cooldowns.

| Emote | What It Does |
|-------|-------------|
| `InqMyQuest` | Check NPC's own quest flag |
| `InqMyQuestSolves` | Check how many times the NPC's quest has been completed |
| `StampMyQuest` | Set NPC's quest flag |
| `UpdateMyQuest` | Increment NPC's quest counter |
| `IncrementMyQuest` | Same as UpdateMyQuest |
| `DecrementMyQuest` | Decrement NPC's quest counter |
| `EraseMyQuest` | Clear NPC's quest flag |
| `SetMyQuestCompletions` | Set NPC quest counter exactly |
| `SetMyQuestBitsOn` | Set bits on NPC's quest |
| `SetMyQuestBitsOff` | Clear bits on NPC's quest |
| `InqMyQuestBitsOn` | Check NPC's quest bits are set |
| `InqMyQuestBitsOff` | Check NPC's quest bits are clear |

</details>

<details>
<summary>Fellowship Quest Flags</summary>

| Emote | What It Does |
|-------|-------------|
| `InqFellowQuest` | Check if the **fellowship** has a quest flag → `QuestSuccess` / `QuestFailure` / `QuestNoFellow` |
| `UpdateFellowQuest` | Increment the fellowship's quest counter |
| `StampFellowQuest` | Stamp the quest flag on the **fellowship** |

</details>

---

### 🔀 Branching & Flow Control

<details>
<summary>Conditional Checks (Inq*)</summary>

All `Inq*` emotes branch to a **TestSuccess** or **TestFailure** set (or quest equivalent) based on whether the condition passes.

| Emote | Checks |
|-------|--------|
| `InqOwnsItems` | Does the player have ≥ N of a specific item (by WCID)? |
| `InqPackSpace` | Does the player have enough free inventory slots? |
| `InqEvent` | Is the named server event currently active? → `EventSuccess` / `EventFailure` |
| `InqFellowNum` | Is the fellowship size between min and max? → `NumFellowsSuccess` / `NumFellowsFailure` / `TestNoFellow` |
| `InqContractsFull` | Is the player's contract tracker full? |
| `InqYesNo` | Shows a Yes/No dialog to the player — Yes → `TestSuccess`, No → `TestFailure` |
| `InqIntStat` | Is a player's integer property within min/max range? |
| `InqInt64Stat` | Same, for 64-bit integer properties (e.g. available luminance) |
| `InqFloatStat` | Is a player's float property within min/max range? |
| `InqBoolStat` | Is a player's boolean property true? |
| `InqStringStat` | Does a player's string property match? |
| `InqAttributeStat` | Is a player's attribute (current value) within min/max? |
| `InqRawAttributeStat` | Is a player's raw/base attribute within min/max? |
| `InqSecondaryAttributeStat` | Is a player's secondary attribute (Health/Stamina/Mana current) within range? |
| `InqRawSecondaryAttributeStat` | Same, for base (max) secondary attributes |
| `InqSkillStat` | Is a player's skill (buffed value) within min/max? |
| `InqRawSkillStat` | Is a player's skill (base value) within min/max? |
| `InqSkillTrained` | Is the player's skill at least trained? |
| `InqSkillSpecialized` | Is the player's skill specialized? |

</details>

<details>
<summary>Flow Control</summary>

| Emote | What It Does |
|-------|-------------|
| `Goto` | Jump to a named `GotoSet` label and run that set immediately |
| `LocalSignal` | Send a named signal to nearby objects — they respond via `ReceiveLocalSignal` |
| `StartEvent` | Start a named server event |
| `StopEvent` | Stop a named server event |
| `LockFellow` | Lock the player's fellowship so new members can't join |

</details>

---

### 🎭 Animation & Appearance

<details>
<summary>Motion &amp; Animation</summary>

| Emote | What It Does |
|-------|-------------|
| `Motion` | Play an animation on the NPC (e.g. wave, bow, attack swing) |
| `ForceMotion` | Force-play an animation, bypassing any normal restrictions |
| `PhysScript` | Play a physics script effect (visual particle or impact effect) |
| `Sound` | Play a sound effect from the NPC |
| `Turn` | Rotate the NPC to face a specific direction |
| `TurnToTarget` | Rotate the NPC to face the triggering player |

</details>

<details>
<summary>Appearance Customization</summary>

| Emote | What It Does |
|-------|-------------|
| `SetEyeTexture` | Change the NPC's eye texture |
| `SetEyePalette` | Change the NPC's eye color |
| `SetNoseTexture` | Change the NPC's nose texture |
| `SetNosePalette` | Change the NPC's nose palette |
| `SetMouthTexture` | Change the NPC's mouth texture |
| `SetMouthPalette` | Change the NPC's mouth palette |
| `SetHeadObject` | Change the NPC's head object |
| `SetHeadPalette` | Change the NPC's head palette |
| `StartBarber` | Open the barber shop UI for the player |

</details>

---

### 📦 Object Manipulation

<details>
<summary>Movement &amp; Positioning</summary>

| Emote | What It Does |
|-------|-------------|
| `MoveHome` | NPC returns to its home/spawn position |
| `Move` | Move the NPC to a relative offset position |
| `MoveToPos` | Move the NPC to an absolute world position |
| `ResetHomePosition` | Update the NPC's remembered home position to its current location |
| `TeleportTarget` | Teleport the triggering player to a specified location |
| `TeleportSelf` | Teleport the NPC itself to a specified location |

</details>

<details>
<summary>Object Lifecycle</summary>

| Emote | What It Does |
|-------|-------------|
| `Activate` | Activate this object's activation target (like pressing a button) |
| `OpenMe` | Open this container or door |
| `CloseMe` | Close this container or door |
| `Generate` | Trigger this object's generator to spawn its contents |
| `DeleteSelf` | Remove this object from the world permanently |
| `KillSelf` | Kill this creature (triggers its death sequence) |

</details>

---

### 🔧 Stat Manipulation

<details>
<summary>Set / Modify Properties (Advanced)</summary>

These directly read or write internal object/player properties. Use carefully — wrong values can corrupt characters.

| Emote | What It Does |
|-------|-------------|
| `SetIntStat` | Set a player's integer property to a specific value |
| `IncrementIntStat` | Add to a player's integer property |
| `DecrementIntStat` | Subtract from a player's integer property |
| `SetInt64Stat` | Set a player's 64-bit integer property |
| `SetFloatStat` | Set a player's float property |
| `SetBoolStat` | Set a player's boolean property |
| `IncrementMyIntStat` | Add to the **NPC's own** integer property |
| `DecrementMyIntStat` | Subtract from the **NPC's own** integer property |

</details>

---

## Variable Substitution

Text fields in `Say`, `Tell`, `PopUp`, etc. support these tokens:

| Token | Replaced with |
|-------|--------------|
| `%n` | The triggering player's name |
| `%vn` | The NPC's name |
| `%mn` | The monarch's name |
| `%pk` | The player's PK state |
| `%s` | The quest name (in quest-context emotes) |
| `%i` | The item's name (in Give-context emotes) |

> **Example:** `Say("Greetings, %n! Welcome to my shop.")` → *Greetings, Caleb! Welcome to my shop.*

---

## Common Patterns

<details>
<summary>📋 One-time quest reward</summary>

```
Set: Use
  InqQuest("my_unique_reward")
    → QuestSuccess: Say("You have already received your reward.")
    → QuestFailure:
        StampQuest("my_unique_reward")
        AwardXP(1000000)
        Give(wcid=12345, stackSize=1)
        Say("Here is your reward, %n!")
```

</details>

<details>
<summary>⏰ Repeatable quest (cooldown-gated)</summary>

```
Set: Use
  InqQuest("my_repeatable_quest")
    → QuestSuccess: Say("You've recently done this. Come back later!")
    → QuestFailure:
        StampQuest("my_repeatable_quest")   ← starts the cooldown timer
        AwardXP(500000)
        Say("Thank you for your help, %n!")
```

The min-delta on the quest record controls the cooldown length.

</details>

<details>
<summary>🎒 Require item to be turned in</summary>

```
Set: Give (filter on item WCID)
  InqOwnsItems(wcid=12345, count=1)
    → TestSuccess:
        TakeItems(wcid=12345, count=1)
        AwardXP(250000)
        Say("Thank you for bringing me that!")
    → TestFailure:
        Say("I don't need that.")

Set: Refuse (catch everything else)
  Say("I have no use for that.")
```

</details>

<details>
<summary>🌿 Branching dialog tree with Goto</summary>

```
Set: Use
  Say("Do you seek the sword or the shield?")
  InqYesNo("choose_sword")
    → TestSuccess: Goto("SwordPath")
    → TestFailure: Goto("ShieldPath")

Set: GotoSet (label="SwordPath")
  Say("The sword requires great strength!")
  ...

Set: GotoSet (label="ShieldPath")
  Say("The shield demands endurance!")
  ...
```

</details>

---

*For full implementation details see [`EmoteManager.cs`](https://github.com/rkroska/ACECustom/blob/master/Source/ACE.Server/WorldObjects/Managers/EmoteManager.cs) and [`EmoteType.cs`](https://github.com/rkroska/ACECustom/blob/master/Source/ACE.Entity/Enum/EmoteType.cs).*
