# ACECustom Server Commands

All commands are prefixed with `/` in-game (e.g., `/bank`). Commands may also be entered without the `/` from the server console.

> **Access Levels** (lowest to highest): Player → Sentinel → Envoy → Advocate → Developer → Admin

---

## Table of Contents

- [Player Commands](#player-commands)
  - [Bank System](#bank-system)
  - [Fellowship Tools](#fellowship-tools)
  - [Blackjack](#blackjack)
  - [Character Info & Utilities](#character-info--utilities)
  - [Progression](#progression)
- [Sentinel / Envoy Commands](#sentinel--envoy-commands)
- [Advocate Commands](#advocate-commands)
- [Developer Commands](#developer-commands)
  - [Teleportation](#teleportation)
  - [World Object Management](#world-object-management)
  - [Player Manipulation](#player-manipulation)
  - [Debugging & Info](#debugging--info)
  - [Content Management](#content-management)
  - [Loot & Economy Testing](#loot--economy-testing)
  - [Mod Management](#mod-management)
- [Admin Commands](#admin-commands)
  - [Server Management](#server-management)
  - [Account & Character Management](#account--character-management)
  - [Server Properties](#server-properties)
  - [Allegiance Management](#allegiance-management)
  - [Database / Fix Commands](#database--fix-commands)
  - [Bank Audit System](#bank-audit-system)

---

## Player Commands

> Available to all players.

### Bank System

The bank allows you to store and transfer currencies safely. Use `/bank` or the shorthand `/b`.

| Command | Description |
|---------|-------------|
| `/bank` or `/b` | Show your bank balance |
| `/bank balance` or `/b b` | Show your bank balance |
| `/bank help` or `/b h` | Show all bank command help |

#### Deposit

| Command | Description |
|---------|-------------|
| `/bank deposit` or `/b d` | Deposit **all** currencies (pyreals, peas, luminance, keys, coins, notes) |
| `/bank deposit all` or `/b d a` | Same as above |
| `/bank deposit pyreals` or `/b d p` | Deposit all pyreals |
| `/bank deposit peas` or `/b d ps` | Deposit all pyreal peas |
| `/bank deposit luminance` or `/b d l` | Deposit all luminance |
| `/bank deposit legendarykeys` or `/b d k` | Deposit all legendary keys |
| `/bank deposit mythicalkeys` or `/b d mk` | Deposit all mythical keys |
| `/bank deposit enlightenedcoins` or `/b d e` | Deposit all enlightened coins |
| `/bank deposit weaklyenlightenedcoins` or `/b d we` | Deposit all weakly enlightened coins |
| `/bank deposit notes` or `/b d n` | Deposit all trade notes |

#### Withdraw

| Command | Description |
|---------|-------------|
| `/bank withdraw pyreals <amount>` or `/b w p <amount>` | Withdraw pyreals as coin stacks |
| `/bank withdraw luminance <amount>` or `/b w l <amount>` | Withdraw luminance |
| `/bank withdraw legendarykeys <amount>` or `/b w k <amount>` | Withdraw legendary keys |
| `/bank withdraw mythicalkeys <amount>` or `/b w mk <amount>` | Withdraw mythical keys |
| `/bank withdraw enlightenedcoins <amount>` or `/b w e <amount>` | Withdraw enlightened coins |
| `/bank withdraw weaklyenlightenedcoins <amount>` or `/b w we <amount>` | Withdraw weakly enlightened coins |
| `/bank withdraw notes <denom>` or `/b w n <denom>` | Withdraw 1 trade note of the given denomination |
| `/bank withdraw notes <denom> <count>` or `/b w n <denom> <count>` | Withdraw multiple trade notes |

**Trade Note Denominations:**

| Code | Value |
|------|-------|
| `i` | 100 |
| `v` | 500 |
| `x` | 1,000 |
| `l` | 5,000 |
| `c` | 10,000 |
| `d` | 50,000 |
| `m` | 100,000 |
| `md` | 150,000 |
| `mm` | 200,000 |
| `mmd` | 250,000 |

**Amount syntax:** Numbers support suffixes — `10k` = 10,000, `1.5m` = 1,500,000, `2b` = 2,000,000,000

#### Transfer (Bank to Another Character)

| Command | Description |
|---------|-------------|
| `/bank transfer pyreals <amount> <character>` or `/b t p <amount> <char>` | Transfer pyreals |
| `/bank transfer luminance <amount> <character>` or `/b t l <amount> <char>` | Transfer luminance |
| `/bank transfer legendarykeys <amount> <character>` or `/b t k <amount> <char>` | Transfer legendary keys |
| `/bank transfer mythicalkeys <amount> <character>` or `/b t mk <amount> <char>` | Transfer mythical keys |
| `/bank transfer enlightenedcoins <amount> <character>` or `/b t e <amount> <char>` | Transfer enlightened coins |
| `/bank transfer weaklyenlightenedcoins <amount> <character>` or `/b t we <amount> <char>` | Transfer weakly enlightened coins |
| `/bank transfer notes <denom> <count> <character>` or `/b t n <denom> <count> <char>` | Transfer trade note value |

> **Examples:**
>
> - `/b w p 1m` — Withdraw 1M pyreals as coin stacks
> - `/b w n mmd` — Withdraw one 250k trade note
> - `/b w n c 5` — Withdraw 5 trade notes of 10k each
> - `/b t p 1m "Player Name"` — Transfer 1M pyreals to Player Name
> - `/b t n mmd 50 PlayerName` — Transfer 50× 250k notes worth (12.5M pyreals)

---

### Fellowship Tools

| Command | Description |
|---------|-------------|
| `/fship` | Show all fellowship subcommands |
| `/fship create <name>` | Create a new fellowship with the given name |
| `/fship add` | Invite your currently appraised (targeted) player |
| `/fship add <name>` | Invite a player by name |
| `/fship remove` | Remove your currently appraised player |
| `/fship remove <name>` | Remove a player by name |
| `/fship landblock` | Invite all eligible players on your current landblock |
| `/fship leave` | Leave your fellowship |
| `/fship disband` | Disband your fellowship (leader only) |
| `/fship list` | Show fellowships active on your current landblock |

---

### Blackjack

**Solo Blackjack:**

| Command | Description |
|---------|-------------|
| `/blackjack <bet>` | Start a solo blackjack game |
| `/hit` | Hit (draw a card) |
| `/stand` | Stand (end your turn) |
| `/double` | Double down |
| `/split` | Split your hand |

**Fellowship Blackjack:**

| Command | Description |
|---------|-------------|
| `/fblackjack <bet>` | Start a fellowship blackjack game |
| `/fhit` | Hit in fellowship blackjack |
| `/fstand` | Stand in fellowship blackjack |
| `/fdouble` | Double down in fellowship blackjack |
| `/fsplit` | Split in fellowship blackjack |

---

### Character Info & Utilities

| Command | Description |
|---------|-------------|
| `/aug` | Show your augmentation levels (Luminance augs breakdown) |
| `/attr <attribute> [amount]` | Raise an attribute. Use the 3-letter abbreviation: `str`, `end`, `coo`, `qui`, `foc`, `sel`, `vit`, `sta`, `man` |
| `/bonus` or `/xp` | Show XP bonus information. Leave blank for level cost, pass 3-letter attribute for specific cost |
| `/castmeter` | Show the fast casting efficiency meter |
| `/config list` | List all configurable character settings |
| `/config <setting> <on/off>` | Toggle a character setting |
| `/debugcast` | Show debug info about the current magic casting state |
| `/fixcast` | Fix magic casting if it gets stuck |
| `/fixbusy` | Attempt to fix the hourglass / busy state |
| `/house-select` | For accounts that own multiple houses, select which to keep |
| `/instance` | Show your current instance |
| `/knownobjects` | Show objects currently known to you (client knowledge) |
| `/location` | Show your current server-side location |
| `/myquests` | Show your quest log |
| `/objsend` | Force-resend all visible objects. Fixes invisible object bugs. (5 min cooldown) |
| `/passwd <oldpassword> <newpassword>` | Change your account password |
| `/pets` | View your Pet Registry collection |
| `/pop` | Show the current world population |
| `/reportbug <category> <description>` | Submit a bug report |
| `/aceversion` | Show the server version |
| `/acecommands [access level]` | List all available commands |
| `/acehelp [command]` | Show help for a command |

---

### Progression

| Command | Description |
|---------|-------------|
| `/enlighten` or `/enl` | Open the Enlightenment menu |
| `/qb` | Show your current quest bonus |
| `/qb list` | List your current quests (for quest bonus) |
| `/top` | Show leaderboards |
| `/top level` | Top characters by level |
| `/top qb` | Top characters by quest bonus count |
| `/top enl` | Top characters by enlightenments |
| `/clap all` | Deposit Enlightened + Weakly Enlightened Coins by consuming: Red/Blue Coalesced Aetheria, Chunks, or Trinkets |
| `/dynamicabandon` | Abandon your most recent dynamic quest |

---

## Sentinel / Envoy Commands

> Requires Sentinel (GM level) or Envoy access.

| Command | Access | Description |
|---------|--------|-------------|
| `/ban <account> <days> <hours> <minutes> [reason]` | Sentinel | Ban a player account |
| `/unban <account>` | Sentinel | Unban a player account |
| `/banlist` | Sentinel | List all banned accounts |
| `/boot <account\|char\|iid> <who> [reason]` | Sentinel | Kick a player from the server |
| `/buff [name] [maxLevel]` | Sentinel | Buff yourself or a player with all beneficial spells |
| `/fellowbuff [name]` | Sentinel | Buff a fellowship with all beneficial spells |
| `/cloak <on\|off\|player\|creature\|hybrid>` | Sentinel | Set your cloaking state |
| `/neversaydie [on\|off]` | Sentinel | Toggle immortality (defaults to on) |
| `/portal_bypass` | Sentinel | Toggle the ability to bypass portal restrictions |
| `/run <on\|off\|toggle\|check>` | Sentinel | Temporarily boost run skill |
| `/deaf <on\|off>` | Sentinel | Block tells except from the player you are helping |
| `/deaf <hear\|mute> <player>` | Sentinel | Add or remove a player from your hear list |
| `/gag <char name>` | Sentinel | Prevent a character from chatting |
| `/ungag <char name>` | Sentinel | Allow a gagged character to chat again |
| `/repeat <num> <command>` | Sentinel | Repeat a command N times (e.g. `/repeat 5 /say Hi`) |
| `/freeze` | Sentinel | Freeze the selected target |
| `/unfreeze` | Sentinel | Unfreeze the selected target |
| `/god` | Sentinel | Set attributes/skills to god-level |
| `/ungod` | Sentinel | Return to mortal state |
| `/finger [-a char] [-m account]` | Sentinel | Lookup character/account info |
| `/home [recall #]` | Sentinel | Teleport to your sanctuary or a named recall point |
| `/save [recall #]` | Sentinel | Save your current position as sanctuary or a numbered recall (1–9) |
| `/mrt` | Sentinel | Toggle bypass housing boundaries |
| `/adminvision <on\|off\|toggle\|check>` | Sentinel | See admin-only visible items |
| `/limbo` | Sentinel | Put yourself in limbo (move without restrictions) |
| `/delete` or `/del` | Envoy | Delete the selected object |
| `/heal` | Envoy | Heal yourself or the selected creature |
| `/smite [all \| Player Name]` | Envoy | Kill the target or all monsters in radar range |
| `/gamecast <message>` | Envoy | Send a world-wide broadcast |
| `/crack [.]` | Envoy | Crack the most recently appraised locked target. Add `.` to also open it. |
| `/regen` | Envoy | Send the selected generator a regeneration message |
| `/rename <current name> <new name>` | Envoy | Rename a character |
| `/trophies` | Envoy | Show trophies dropped by the target creature with drop rates |
| `/time` | Envoy | Show the server's current game time |
| `/myiid` | Envoy | Display your Instance ID |
| `/unlock <target>` | Envoy | Unlock the selected target |
| `/snoop` | Envoy | Snoop on a player's chat |
| `/serverlist` | Envoy | Show the current server list |

---

## Advocate Commands

> Requires Advocate access.

| Command | Description |
|---------|-------------|
| `/attackable <on\|off>` | Set whether monsters will attack you |
| `/bestow <name> <level>` | Set a character's Advocate Level |
| `/remove <character name>` | Remove a character from the Advocate ranks |
| `/serverstatus` | Show server statistics and usage summary |
| `/allstats` | Show all server statistics |
| `/serverperformance` | Show server performance statistics |
| `/landblockperformance` | Show landblock performance statistics |
| `/threadstats` | Show server thread stats |
| `/queuestatus` | Show current action queue status |
| `/gcstatus` | Show server GC (garbage collector) information |
| `/tickdistribution` | Show monster tick time distribution |

---

## Developer Commands

> Requires Developer access.

### Teleportation

The primary teleport command is `/tele`, which accepts natural language syntax. The older sub-commands (`/teleto`, `/teletome`, etc.) still work but are **deprecated** — they now just forward to `/tele` and display a reminder.

| Command | Description |
|---------|-------------|
| `/tele help` | Show all teleport syntax and examples |
| `/tele <10.5N, 40.2E>` | Teleport to lat/long coordinates |
| `/tele <player name>` | Teleport to a player |
| `/tele <poi name>` | Teleport to a Point of Interest |
| `/tele dungeon <name or hex>` | Teleport to a dungeon by name or landblock ID |
| `/tele <loc string>` | Teleport to a raw location string |
| `/tele xyz <cell> <x> <y> <z> <qx> <qy> <qz> <qw>` | Teleport to manual coordinates |
| `/tele variant <id\|null>` | Set your current cell to a variation |
| `/tele dist <distance>` | Teleport N units ahead of yourself |
| `/tele return` | Return to your previous location |
| `/tele <target> to <destination>` | Teleport another target to a destination (e.g. `/tele Bob to poi Holtburg`) |
| `/portal <destination>` | Spawn a portal using the same syntax as `/tele` |
| `/teleallto [Player Name]` | Teleport all players to a player (defaults to yourself) |

**Deprecated Shortcuts** (still work, but use `/tele` instead):

| Command | Equivalent |
|---------|-----------|
| `/teleto <player>` | `/tele player <player>` |
| `/teletome <Player Name>` | `/tele <Player Name> to me` |
| `/teleloc <loc string>` | `/tele loc <loc string>` |
| `/teledungeon <Name\|LB>` | `/tele dungeon <Name\|LB>` |
| `/telexyz <cell> <x>...` | `/tele xyz <cell> <x>...` |
| `/teletype <id>` | `/tele type <id>` |
| `/teledist <distance>` | `/tele dist <distance>` |
| `/telereturn <Player Name>` | `/tele <Player Name> to return` |

---

### World Object Management

| Command | Description |
|---------|-------------|
| `/create <wcid or classname> [amount] [palette] [shade]` | Create an object in the world |
| `/createnamed <wcid or classname> <count> <name>` | Create a named object in the world |
| `/createliveops <wcid or classname> [amount] [lifespan]` | Create a live-event object with a lifespan |
| `/createcreature <wcid>` | Spawn a creature in front of the player |
| `/ci <wcid or classname> [amount]` | Create an object in your inventory |
| `/cisalvage <material_type> [structure] [workmanship] [num_items]` | Create a salvage bag |
| `/ciloot <tier> [count]` | Generate randomized loot in your inventory |
| `/ciaetheria [color] [set] [surge] [level]` | Spawn an Aetheria in your inventory |
| `/cirand <type> [count]` | Create random objects of a type in inventory |
| `/spawnshiny <wcid or classname> [count]` | Spawn a shiny version of a creature |
| `/delete` / `/del` | Delete the selected object |
| `/morph <wcid or classname> [character name]` | Morph into the specified creature |
| `/movetome` | Move the last appraised object to your location |
| `/blacklist add <wcid> capture\|shiny\|both [reason]` | Add a WCID to the capture/shiny blacklist |
| `/blacklist remove\|list` | Manage the blacklist |

---

### Player Manipulation

| Command | Description |
|---------|-------------|
| `/grantxp <amount>` | Give XP to yourself or a specified character |
| `/grantluminance <amount>` | Give luminance to yourself or a specified character |
| `/grantattr <attr> [amount]` | Grant free attribute ranks without XP cost |
| `/revokeattr <attr> [amount]` | Remove free attribute ranks |
| `/modifyattr <attribute> <delta>` | Adjust an attribute for a targeted creature/player |
| `/modifyvital <Health\|Stamina\|Mana> <delta>` | Adjust max vital for a targeted creature/player |
| `/modifyskill <skillName> <delta>` | Adjust a skill for a targeted creature/player |
| `/setvital <vital> <value>` | Set a vital to a specific value |
| `/sethealth <value>` | Set your current health |
| `/harmself` | Set all your vitals to 1 |
| `/spendallxp` | Spend all unspent XP on attributes, vitals, and skills |
| `/spendxp <attribute\|skill> <amount>` | Spend XP on a specific attribute or skill |
| `/trainskill <skill> [credits]` | Train a skill, optionally specifying credit cost |
| `/delevel <new level>` | De-level the current player (requires enough unassigned XP) |
| `/remove-vitae` | Remove vitae from the last appraised player |
| `/dispel` | Remove all enchantments from the player |
| `/castspell <spell id>` | Cast a spell on the last appraised object |
| `/addspell <spellid>` | Add a spell to your spellbook |
| `/removespell <spellid>` | Remove a spell from your spellbook |
| `/addallspells` | Add all known spells to your spellbook |
| `/additemspell <spell id>` | Add a spell to the last appraised item's spellbook |
| `/removeitemspell <spell id>` | Remove a spell from the last appraised item's spellbook |
| `/addtitle [titleid]` | Add a title to yourself |
| `/addalltitles` | Add all titles to yourself |
| `/contract [list\|bestow\|erase]` | Query, stamp, or erase contracts on the targeted player |
| `/qst [fellow] [list\|bestow\|erase]` | Query, stamp, or erase quests on the targeted player |
| `/serverquestcompletions <quest_name> [top\|player <name>]` | Get total quest completions across all characters |
| `/sqc` | Shortcut for `/serverquestcompletions` |
| `/faction <none\|ch\|ew\|rb> [rank]` | Set your faction state |
| `/pk <npk\|pk\|pkl\|free>` | Set your PK state |
| `/event <start\|stop\|disable\|enable\|clear\|status> [name]` | Manage server events |
| `/forcelogoff` / `/forcelogout` | Force log off a specified character or last appraised character |

---

### Debugging & Info

| Command | Description |
|---------|-------------|
| `/getinfo` | Show basic info for the last appraised object |
| `/propertydump` | List all properties for the last examined world object |
| `/generatordump` | List all properties for the last examined generator |
| `/vendordump` | List all properties for the last examined vendor |
| `/debugdamage <attack\|defense\|all\|on\|off>` | Toggle damage debug info |
| `/debugemote` | Enable emote debugging for the last appraised object |
| `/debugmove <on\|off>` | Toggle movement debugging for the last appraised monster |
| `/debugspell` | Toggle spell projectile debugging |
| `/debugspellbook` | Show the spellbook for the last appraised object |
| `/showstats` | Show a creature's current attribute/skill levels |
| `/showtier` | Show the DeathTreasure tier for the last appraised monster |
| `/showvelocity` | Show the velocity of the last appraised object |
| `/show-wielded-treasure <wcid>` | Show the WieldedTreasure table for a creature |
| `/getproperty <property>` | Get a property for the last appraised object |
| `/setproperty <property> <value>` | Set a property for the last appraised object |
| `/gps` | Display your location |
| `/myloc` | Show your current location (server perspective) |
| `/targetloc` | Show the location of the last appraised object |
| `/dist` | Show the distance to the last appraised object |
| `/netstats` | View network statistics |
| `/showsession` | Show IP and session ID for the last appraised character |
| `/resist-info` | Show resistance info for the last appraised creature |
| `/retaliatetargets` | Show the retaliate target list for a monster |
| `/knownobjs [guid\|target]` | Show objects currently known to an object |
| `/knownplayers [guid\|target]` | Show players known to an object |
| `/visibleobjs [guid\|target]` | Show objects visible to an object |
| `/visibleplayers [guid\|target]` | Show players visible to a player |
| `/visibletargets [guid\|target]` | Show targets visible to a monster |
| `/destructionqueue [guid\|target]` | Show objects queued for destruction |
| `/lbworldobjs` | Show the current landblock's world objects |
| `/fellow-info` | Show debug info for fellowships |
| `/fellow-dist` | Show distance to each fellowship member |
| `/lostest` | Test direct visibility with the last appraised object |
| `/check-collision` | Check if the player is colliding with other objects |
| `/tiermobs <tier>` | Show a list of monsters for a particular tier |
| `/deathxp` | Show the XP value for killing the last appraised creature |
| `/dungeonname` | Show the dungeon name for the current landblock |
| `/auditobjectmaint` | Check for physics object leaks |
| `/give mana <amount>` | Give mana to the last appraised object |
| `/grantitemxp` | Give item XP to the last appraised item |
| `/listplayers [accesslevel]` | List all currently connected players |
| `/listpositions` | List all saved character position types |
| `/whoami` | Show your GUID info |
| `/save-now` | Immediately save your character to the database |
| `/playsound <sound> [volume] [guid]` | Play a sound effect |
| `/effect <effect> [scale]` | Play a visual effect |
| `/animation <MotionCommand> [guid]` | Play an animation on yourself or a target |
| `/echo <text> [ChatMessageType]` | Echo text back to yourself |
| `/echoflags <type> <int>` | Echo parsed flag values (for testing enum parsing) |
| `/requirecomps <on\|off>` | Set whether spell components are required |
| `/slow` | Slow down the last appraised creature |
| `/sticky` | Toggle sticky targeting |
| `/we` / `WeaponEquip` | Debug weapon equipping |
| `/debugsummon` | Show augmentation breakdown for the selected CombatPet |

---

### Content Management

| Command | Description |
|---------|-------------|
| `/createinst <wcid or classname>` or `/cin` | Spawn a new wcid as a landblock instance |
| `/removeinst` | Remove the last appraised object from landblock instances |
| `/addenc <wcid or classname>` | Spawn a new wcid as an encounter in the current outdoor cell |
| `/removeenc` | Remove the last appraised object from the encounters table |
| `/nudge <dir> <amount>` | Adjust the spawn position of a landblock instance |
| `/rotate <dir\|degrees>` | Adjust the rotation of a landblock instance |
| `/clearcache` | Clear various database caches (enables live database editing) |
| `/ccc` | Alias: clear clothing cache |
| `/ccr` | Alias: clear recipe cache |
| `/refreshweenie` or `/rw` | Clear the weenie cache for one specific weenie |
| `/reload-landblock` | Reload the current landblock |
| `/export-sql <wcid> [type]` or `/ed` | Export content to SQL file |
| `/export-json <wcid>` | Export content to JSON file |
| `/import-sql <wcid>` or `/id` | Import SQL content from Content folder |
| `/import-json <wcid>` | Import JSON content from Content folder |
| `/export-discord <wcid>` | Export to SQL and send to Discord |
| `/export-discord-clothing` or `/edc` | Export ClothingBase entry to JSON for Discord |
| `/import-discord <wcid>` | Import SQL content from Discord |
| `/import-discord-clothing <filename>` or `/idc` | Import JSON clothing from Discord |
| `/vloc2loc` | Convert a vloc to a loc string |

---

### Loot & Economy Testing

| Command | Description |
|---------|-------------|
| `/testlootgen <count> <tier> [type]` | Generate test loot (use `-info` for examples) |
| `/testlootgencorpse <DID> <count> [type]` | Generate test corpses |
| `/lootgen <wcid or classname> <tier>` | Generate a piece of loot from the factory |
| `/reload-loot-tables [profile folder]` | Reload loot table data |

---

### Mod Management

| Command | Description |
|---------|-------------|
| `/mod list` or `/mod l` | List all loaded mods and their status |
| `/mod enable <name>` or `/mod e <name>` | Enable a mod |
| `/mod disable <name>` or `/mod d <name>` | Disable a mod |
| `/mod toggle <name>` or `/mod t <name>` | Toggle a mod on/off |
| `/mod restart <name>` or `/mod r <name>` | Restart a mod |
| `/mod find` or `/mod f` | Re-scan for mods and list them |
| `/mod method <Type> <MethodName>` or `/mod m` | Print parameter info for a method |
| `/mod settings <name>` or `/mod s <name>` | Open a mod's settings file in Explorer |

---

## Admin Commands

> Requires Admin access. Many of these are also accessible via the server console.

### Server Management

| Command | Description |
|---------|-------------|
| `/shutdown [message]` | Begin the server shutdown process |
| `/cancel-shutdown` | Stop an active server shutdown |
| `/set-shutdown-interval <seconds>` | Change the shutdown delay (0–99999 seconds) |
| `/stop-now` | Immediately shut down the server |
| `/world <open\|close> [boot]` | Open or close the world to players. `boot` forces immediate logoff. |
| `/version` | Show server version information |

---

### Account & Character Management

| Command | Description |
|---------|-------------|
| `/accountcreate <username> <password> [accesslevel]` | Create a new account |
| `/accountget <username>` | Get account info |
| `/set-accountaccess <accountname> [accesslevel]` | Change an account's access level |
| `/set-accountpassword <accountname> <newpassword>` | Set an account's password |
| `/set-characteraccess <charactername> [accesslevel]` | Set a character's access level |
| `/deletecharacter [character name]` | Delete a character and remove from restore list |
| `/bornagain <deletedCharID> [newCharName] [accountName]` | Restore a deleted character |
| `/copychar <existing name> <new name> [account]` | Copy an existing character into a character list |
| `/rename <current> <new>` | Rename a character |
| `/unstuck <accountname>` | Kick all online players for an account |
| `/watchmen [accesslevel]` | List accounts at the specified admin access level |

---

### Server Properties

Use these commands to view and modify the live server configuration without a restart.

| Command | Description |
|---------|-------------|
| `/showprops` | List all property names configurable via the modify commands |
| `/modifybool <property> <true\|false>` | Set a boolean server property |
| `/fetchbool <property>` or `/showbool <property>` | Get the current value of a boolean property |
| `/modifylong <property> <value>` | Set a long integer server property |
| `/fetchlong <property>` or `/showlong <property>` | Get the current value of a long property |
| `/modifydouble <property> <value>` | Set a double (float) server property |
| `/modifystring <property> <value>` | Set a string server property |
| `/setglobalenviron [name\|id\|list]` | Set or clear the global environment option |
| `/setlbenviron [name\|id\|list]` | Set or clear the current landblock environment option |

> **Tip:** Use `/showprops` to get a full list of all valid property names, then use the corresponding `fetch` command to view the current value before changing it.

---

### Allegiance Management

| Command | Description |
|---------|-------------|
| `/show-allegiances` | Show all allegiance chains on the server |
| `/iterate-allegiances` | Iterate all allegiances and output to console |
| `/fix-allegiances` | Fix monarch data for allegiances |

---

### Database / Fix Commands

| Command | Description |
|---------|-------------|
| `/fix-biota-emote-delay` | Fix biota emotes with incorrect default delays |
| `/fix-shortcut-bars <execute>` | Fix players with duplicate items on shortcut bars |
| `/fix-spell-bars <execute>` | Fix player spell bars |
| `/verify-player-data` | Run all verify commands on player data |
| `/verify-attributes` | Verify and fix player attribute data |
| `/verify-skills` | Verify and fix player skill data |
| `/verify-vitals` | Verify and fix player vitals data |
| `/verify-xp` | Verify and fix player XP data |
| `/verify-max-augs` | Verify and fix player augmentation counts |
| `/verify-heritage-augs` | Verify all players have their heritage augs |
| `/verify-skill-credits` | Verify and fix player skill credits |
| `/verify-armor-levels` | Verify and fix armor levels above the AL cap |
| `/verify-shield-rating` | Verify and fix incorrectly assigned CD/CDR on shields |
| `/verify-legendary-wield-level` | Verify legendary cantrip items have correct wield level |
| `/verify-clothing-wield-level` | Verify t7/t8 clothing wield level requirements |
| `/resyncproperties` | Resync the properties database |
| `/adminhouse` | House management tools |

---

### Bank Audit System

The bank audit system allows developers to monitor player-to-player transfers for suspicious activity.

**Base Command:** `/bankaudit` (alias: `/ba`)

#### Audit / Reporting

| Command | Description |
|---------|-------------|
| `/bankaudit log <player> [days]` | Show transfer history for a player (default: 7 days) |
| `/bankaudit patterns <player> [days]` | Show repeated transfer patterns for a player |
| `/bankaudit suspicious [days]` | Show flagged suspicious transfers |
| `/bankaudit summaries <player> [days]` | Show transfer summaries for a player (default: 30 days) |
| `/bankaudit alerts` | Show recent transfer alerts |
| `/bankaudit monitor` | Show real-time monitoring stats |
| `/bankaudit top [days]` | Show most active transfer participants |
| `/bankaudit status` | Show current configuration and blacklists |
| `/bankaudit ip <player> [days]` | Show IP address patterns for transfers |

#### Configuration

| Command | Description |
|---------|-------------|
| `/bankaudit config threshold <number>` | Set the suspicious transfer threshold |
| `/bankaudit config timewindow <hours>` | Set the monitoring time window in hours |
| `/bankaudit config patternthreshold <number>` | Set the pattern detection threshold |
| `/bankaudit config trackall <on\|off>` | Track all items or only listed items |
| `/bankaudit config enabled <on\|off>` | Enable or disable item tracking |
| `/bankaudit config transferlogging <on\|off>` | Enable or disable transfer logging |
| `/bankaudit config adminnotifications <on\|off>` | Enable or disable admin notifications |

#### Item Tracking

| Command | Description |
|---------|-------------|
| `/bankaudit items add <itemname>` | Add an item to the tracking list |
| `/bankaudit items remove <itemname>` | Remove an item from the tracking list |
| `/bankaudit items list` | Show tracked items |
| `/bankaudit migrate` | Create/update all transfer monitoring tables |
| `/bankaudit fixsummaries` | Fix duplicate transfer summaries |
| `/bankaudit cleanup [days]` | Clean up old transfer data |

#### Blacklist (Transfer Monitoring)

| Command | Description |
|---------|-------------|
| `/bankaudit blacklist add player <name>` | Add a player to the transfer monitoring blacklist |
| `/bankaudit blacklist add account <name>` | Add an account to the transfer monitoring blacklist |
| `/bankaudit blacklist remove player <name>` | Remove a player from the blacklist |
| `/bankaudit blacklist remove account <name>` | Remove an account from the blacklist |
| `/bankaudit blacklist list player` | Show all blacklisted players |
| `/bankaudit blacklist list account` | Show all blacklisted accounts |

#### Bank Command Blacklist (Restrict `/bank` Usage)

| Command | Description |
|---------|-------------|
| `/bankaudit bankban add player <name> <reason> [days]` | Ban a player from using `/bank` commands |
| `/bankaudit bankban add account <name> <reason> [days]` | Ban an account from using `/bank` commands |
| `/bankaudit bankban remove player <name>` | Remove a player from the bank command ban |
| `/bankaudit bankban remove account <name>` | Remove an account from the bank command ban |
| `/bankaudit bankban list` | Show all bank-banned players and accounts |

---

*This wiki is generated from the ACECustom codebase. For full source, see [CommandHandlers](https://github.com/rkroska/ACECustom/tree/master/Source/ACE.Server/Command/Handlers).*
