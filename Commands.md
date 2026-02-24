# ACECustom Server Commands

All commands are prefixed with `/` in-game (e.g., `/bank`). Commands may also be entered without `/` from the server console.

> **Access Levels** (lowest → highest): Player → Sentinel → Envoy → Advocate → Developer → Admin

---

## Player Commands

> Available to all players.

<details>
<summary>🏦 Bank System</summary>

The bank stores and transfers currencies safely. Use `/bank` or shorthand `/b`.

| Command | Description |
|---------|-------------|
| `/bank` or `/b` | Show your bank balance |
| `/bank balance` or `/b b` | Show your bank balance |
| `/bank help` or `/b h` | Show all bank subcommand help |

<details>
<summary>Deposit</summary>

| Command | Description |
|---------|-------------|
| `/bank deposit` or `/b d` | Deposit **all** currencies |
| `/bank deposit all` or `/b d a` | Same as above |
| `/bank deposit pyreals` or `/b d p` | Deposit all pyreals |
| `/bank deposit peas` or `/b d ps` | Deposit all pyreal peas |
| `/bank deposit luminance` or `/b d l` | Deposit all luminance |
| `/bank deposit legendarykeys` or `/b d k` | Deposit all legendary keys |
| `/bank deposit mythicalkeys` or `/b d mk` | Deposit all mythical keys |
| `/bank deposit enlightenedcoins` or `/b d e` | Deposit all enlightened coins |
| `/bank deposit weaklyenlightenedcoins` or `/b d we` | Deposit all weakly enlightened coins |
| `/bank deposit notes` or `/b d n` | Deposit all trade notes |

</details>

<details>
<summary>Withdraw</summary>

| Command | Description |
|---------|-------------|
| `/bank withdraw pyreals <amount>` or `/b w p <amount>` | Withdraw pyreals as coin stacks |
| `/bank withdraw luminance <amount>` or `/b w l <amount>` | Withdraw luminance |
| `/bank withdraw legendarykeys <amount>` or `/b w k <amount>` | Withdraw legendary keys |
| `/bank withdraw mythicalkeys <amount>` or `/b w mk <amount>` | Withdraw mythical keys |
| `/bank withdraw enlightenedcoins <amount>` or `/b w e <amount>` | Withdraw enlightened coins |
| `/bank withdraw weaklyenlightenedcoins <amount>` or `/b w we <amount>` | Withdraw weakly enlightened coins |
| `/bank withdraw notes <denom>` or `/b w n <denom>` | Withdraw 1 trade note of a denomination |
| `/bank withdraw notes <denom> <count>` | Withdraw multiple trade notes |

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

**Amount syntax:** `10k` = 10,000 · `1.5m` = 1,500,000 · `2b` = 2,000,000,000

</details>

<details>
<summary>Transfer (to another character)</summary>

| Command | Description |
|---------|-------------|
| `/bank transfer pyreals <amount> <char>` or `/b t p <amount> <char>` | Transfer pyreals |
| `/bank transfer luminance <amount> <char>` or `/b t l <amount> <char>` | Transfer luminance |
| `/bank transfer legendarykeys <amount> <char>` or `/b t k <amount> <char>` | Transfer legendary keys |
| `/bank transfer mythicalkeys <amount> <char>` or `/b t mk <amount> <char>` | Transfer mythical keys |
| `/bank transfer enlightenedcoins <amount> <char>` or `/b t e <amount> <char>` | Transfer enlightened coins |
| `/bank transfer weaklyenlightenedcoins <amount> <char>` or `/b t we <amount> <char>` | Transfer weakly enlightened coins |
| `/bank transfer notes <denom> <count> <char>` or `/b t n <denom> <count> <char>` | Transfer trade note value |

> **Examples:**
>
> - `/b w p 1m` — Withdraw 1M pyreals as coin stacks
> - `/b w n mmd` — Withdraw one 250k trade note
> - `/b t p 1m "Player Name"` — Transfer 1M pyreals to Player Name
> - `/b t n mmd 50 PlayerName` — Transfer 50× 250k notes (12.5M total)

</details>

</details>

<details>
<summary>🤝 Fellowship Tools</summary>

| Command | Description |
|---------|-------------|
| `/fship` | Show all fellowship subcommands |
| `/fship create <name>` | Create a fellowship |
| `/fship add` | Invite the currently appraised player |
| `/fship add <name>` | Invite a player by name |
| `/fship remove` | Remove the currently appraised player |
| `/fship remove <name>` | Remove a player by name |
| `/fship landblock` | Invite all eligible players on your landblock |
| `/fship leave` | Leave your fellowship |
| `/fship disband` | Disband your fellowship (leader only) |
| `/fship list` | Show fellowships on your current landblock |

</details>

<details>
<summary>🃏 Blackjack</summary>

**Solo:**

| Command | Description |
|---------|-------------|
| `/blackjack <bet>` | Start a solo blackjack game |
| `/hit` | Hit (draw a card) |
| `/stand` | Stand |
| `/double` | Double down |
| `/split` | Split your hand |

**Fellowship:**

| Command | Description |
|---------|-------------|
| `/fblackjack <bet>` | Start a fellowship blackjack game |
| `/fhit` | Hit |
| `/fstand` | Stand |
| `/fdouble` | Double down |
| `/fsplit` | Split |

</details>

<details>
<summary>📊 Character Info &amp; Utilities</summary>

| Command | Description |
|---------|-------------|
| `/aug` | Show your augmentation levels |
| `/attr <attribute> [amount]` | Raise an attribute (`str`, `end`, `coo`, `qui`, `foc`, `sel`, `vit`, `sta`, `man`) |
| `/bonus` or `/xp` | Show XP bonus info |
| `/castmeter` | Show the fast casting efficiency meter |
| `/config list` | List all configurable character settings |
| `/config <setting> <on/off>` | Toggle a character setting |
| `/debugcast` | Show magic casting debug state |
| `/fixcast` | Fix stuck magic casting |
| `/fixbusy` | Fix the hourglass / busy state |
| `/house-select` | Select which house to keep (for accounts with multiple) |
| `/instance` | Show your current instance |
| `/knownobjects` | Show objects currently known to you |
| `/location` | Show your server-side location |
| `/myquests` | Show your quest log |
| `/objsend` | Force-resend all visible objects (5 min cooldown) |
| `/passwd <old> <new>` | Change your account password |
| `/pets` | View your Pet Registry collection |
| `/pop` | Show world population |
| `/reportbug <category> <description>` | Submit a bug report |
| `/aceversion` | Show server version |
| `/acecommands [access level]` | List available commands |
| `/acehelp [command]` | Show help for a command |

</details>

<details>
<summary>📈 Progression</summary>

| Command | Description |
|---------|-------------|
| `/enlighten` or `/enl` | Open the Enlightenment menu |
| `/qb` | Show your current quest bonus |
| `/qb list` | List your current quests |
| `/top` | Show leaderboards |
| `/top level` | Top characters by level |
| `/top qb` | Top by quest bonus count |
| `/top enl` | Top by enlightenments |
| `/clap all` | Deposit Enlightened/Weakly Enlightened Coins by consuming Aetheria, Chunks, or Trinkets |
| `/dynamicabandon` | Abandon your most recent dynamic quest |

</details>

---

## Sentinel / Envoy Commands

> Requires Sentinel (GM) or Envoy access.

<details>
<summary>🛡️ Sentinel — Moderation &amp; Player Management</summary>

| Command | Description |
|---------|-------------|
| `/ban <account> <days> <hours> <minutes> [reason]` | Ban a player account |
| `/unban <account>` | Unban a player account |
| `/banlist` | List all banned accounts |
| `/boot <account\|char\|iid> <who> [reason]` | Kick a player from the server |
| `/gag <char name>` | Prevent a character from chatting |
| `/ungag <char name>` | Allow a gagged character to chat |
| `/deaf <on\|off>` | Block tells except from the player you're helping |
| `/deaf <hear\|mute> <player>` | Add or remove a player from your hear list |
| `/freeze` | Freeze the selected target |
| `/unfreeze` | Unfreeze the selected target |
| `/finger [-a char] [-m account]` | Look up character/account info |
| `/snoop` | Snoop on a player's chat |

</details>

<details>
<summary>✨ Sentinel — Self &amp; World Utilities</summary>

| Command | Description |
|---------|-------------|
| `/buff [name] [maxLevel]` | Buff yourself or a player with all beneficial spells |
| `/fellowbuff [name]` | Buff a fellowship |
| `/cloak <on\|off\|player\|creature\|hybrid>` | Set your cloaking state |
| `/neversaydie [on\|off]` | Toggle immortality |
| `/portal_bypass` | Toggle bypass of portal restrictions |
| `/run <on\|off\|toggle\|check>` | Temporarily boost run skill |
| `/repeat <num> <command>` | Repeat a command N times |
| `/god` | Set attributes/skills to god-level |
| `/ungod` | Return to mortal state |
| `/home [recall #]` | Teleport to sanctuary or a saved recall |
| `/save [recall #]` | Save current position as sanctuary or recall (1–9) |
| `/mrt` | Toggle bypass housing boundaries |
| `/adminvision <on\|off\|toggle\|check>` | See admin-only visible items |
| `/limbo` | Put yourself in limbo (move without restrictions) |

</details>

<details>
<summary>⚙️ Envoy — Tools</summary>

| Command | Description |
|---------|-------------|
| `/delete` or `/del` | Delete the selected object |
| `/heal` | Heal yourself or the selected creature |
| `/smite [all \| Player Name]` | Kill the target or all monsters in radar range |
| `/gamecast <message>` | Send a world-wide broadcast |
| `/crack [.]` | Crack the last appraised lock. Add `.` to also open it. |
| `/regen` | Send the selected generator a regeneration message |
| `/rename <current> <new>` | Rename a character |
| `/trophies` | Show trophies dropped by the target creature with drop rates |
| `/time` | Show server game time |
| `/myiid` | Display your Instance ID |
| `/unlock <target>` | Unlock the selected target |
| `/serverlist` | Show the current server list |

</details>

---

## Advocate Commands

> Requires Advocate access.

<details>
<summary>📣 Advocate Tools</summary>

| Command | Description |
|---------|-------------|
| `/attackable <on\|off>` | Set whether monsters attack you |
| `/bestow <name> <level>` | Set a character's Advocate Level |
| `/remove <character name>` | Remove a character from Advocate ranks |

</details>

<details>
<summary>📡 Server Monitoring</summary>

| Command | Description |
|---------|-------------|
| `/serverstatus` | Show server statistics and usage summary |
| `/allstats` | Show all server statistics |
| `/serverperformance` | Show server performance statistics |
| `/landblockperformance` | Show landblock performance statistics |
| `/threadstats` | Show server thread stats |
| `/queuestatus` | Show current action queue status |
| `/gcstatus` | Show GC (garbage collector) information |
| `/tickdistribution` | Show monster tick time distribution |

</details>

---

## Developer Commands

> Requires Developer access.

<details>
<summary>🌐 Teleportation</summary>

The primary command is `/tele` with natural language syntax. Older sub-commands (`/teleto`, `/teletome`, etc.) still work but are **deprecated** — they forward to `/tele` and display a reminder.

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
| `/tele dist <distance>` | Teleport N units ahead |
| `/tele return` | Return to your previous location |
| `/tele <target> to <destination>` | Teleport another player to a destination |
| `/portal <destination>` | Spawn a portal using `/tele` syntax |
| `/teleallto [Player Name]` | Teleport all players to a player (defaults to yourself) |

**Deprecated shortcuts** (still work, use `/tele` instead):

| Command | Equivalent |
|---------|-----------|
| `/teleto <player>` | `/tele player <player>` |
| `/teletome <name>` | `/tele <name> to me` |
| `/teleloc <loc>` | `/tele loc <loc>` |
| `/teledungeon <Name\|LB>` | `/tele dungeon <Name\|LB>` |
| `/telexyz <cell> <x>...` | `/tele xyz <cell> <x>...` |
| `/teletype <id>` | `/tele type <id>` |
| `/teledist <distance>` | `/tele dist <distance>` |
| `/telereturn <name>` | `/tele <name> to return` |

</details>

<details>
<summary>📦 World Object Management</summary>

| Command | Description |
|---------|-------------|
| `/create <wcid or classname> [amount] [palette] [shade]` | Create an object in the world |
| `/createnamed <wcid or classname> <count> <name>` | Create a named object |
| `/createliveops <wcid or classname> [amount] [lifespan]` | Create a live-event object |
| `/createcreature <wcid>` | Spawn a creature in front of you |
| `/ci <wcid or classname> [amount]` | Create an object in your inventory |
| `/cisalvage <material_type> [structure] [workmanship] [num_items]` | Create a salvage bag |
| `/ciloot <tier> [count]` | Generate randomized loot in inventory |
| `/ciaetheria [color] [set] [surge] [level]` | Spawn an Aetheria |
| `/cirand <type> [count]` | Create random objects of a type |
| `/spawnshiny <wcid or classname> [count]` | Spawn a shiny creature |
| `/delete` or `/del` | Delete the selected object |
| `/morph <wcid or classname> [character name]` | Morph into a creature |
| `/movetome` | Move the last appraised object to your location |
| `/blacklist add <wcid> capture\|shiny\|both [reason]` | Add a WCID to the capture/shiny blacklist |
| `/blacklist remove\|list` | Manage the blacklist |

</details>

<details>
<summary>👤 Player Manipulation</summary>

| Command | Description |
|---------|-------------|
| `/grantxp <amount>` | Give XP to yourself or a character |
| `/grantluminance <amount>` | Give luminance |
| `/grantattr <attr> [amount]` | Grant free attribute ranks (no XP cost) |
| `/revokeattr <attr> [amount]` | Remove free attribute ranks |
| `/modifyattr <attribute> <delta>` | Adjust an attribute on target |
| `/modifyvital <Health\|Stamina\|Mana> <delta>` | Adjust max vital on target |
| `/modifyskill <skillName> <delta>` | Adjust a skill on target |
| `/setvital <vital> <value>` | Set a vital to a specific value |
| `/sethealth <value>` | Set your current health |
| `/harmself` | Set all vitals to 1 |
| `/spendallxp` | Spend all unspent XP on attributes, vitals, skills |
| `/spendxp <attribute\|skill> <amount>` | Spend XP on a specific attribute or skill |
| `/trainskill <skill> [credits]` | Train a skill |
| `/delevel <new level>` | De-level a player |
| `/remove-vitae` | Remove vitae from the last appraised player |
| `/dispel` | Remove all enchantments from player |
| `/castspell <spell id>` | Cast a spell on the last appraised object |
| `/addspell <spellid>` | Add a spell to your spellbook |
| `/removespell <spellid>` | Remove a spell from your spellbook |
| `/addallspells` | Add all known spells |
| `/additemspell <spell id>` | Add a spell to the last appraised item's spellbook |
| `/removeitemspell <spell id>` | Remove a spell from the last appraised item |
| `/addtitle [titleid]` | Add a title to yourself |
| `/addalltitles` | Add all titles |
| `/contract [list\|bestow\|erase]` | Query, stamp, or erase contracts on target |
| `/qst [fellow] [list\|bestow\|erase]` | Query, stamp, or erase quests on target |
| `/serverquestcompletions <quest_name> [top\|player <name>]` | Get total quest completions across all characters |
| `/sqc` | Shortcut for `/serverquestcompletions` |
| `/faction <none\|ch\|ew\|rb> [rank]` | Set your faction state |
| `/pk <npk\|pk\|pkl\|free>` | Set your PK state |
| `/event <start\|stop\|disable\|enable\|clear\|status> [name]` | Manage server events |
| `/forcelogoff` or `/forcelogout` | Force log off a character |

</details>

<details>
<summary>🔍 Debugging &amp; Info</summary>

| Command | Description |
|---------|-------------|
| `/getinfo` | Show basic info for the last appraised object |
| `/propertydump` | List all properties for the last examined object |
| `/generatordump` | List all properties for the last examined generator |
| `/vendordump` | List all properties for the last examined vendor |
| `/debugdamage <attack\|defense\|all\|on\|off>` | Toggle damage debug info |
| `/debugemote` | Enable emote debugging for the last appraised object |
| `/debugmove <on\|off>` | Toggle movement debugging |
| `/debugspell` | Toggle spell projectile debugging |
| `/debugspellbook` | Show the spellbook for the last appraised object |
| `/showstats` | Show a creature's attribute/skill levels |
| `/showtier` | Show the DeathTreasure tier for the last appraised monster |
| `/showvelocity` | Show the velocity of the last appraised object |
| `/show-wielded-treasure <wcid>` | Show the WieldedTreasure table for a creature |
| `/getproperty <property>` | Get a property from the last appraised object |
| `/setproperty <property> <value>` | Set a property on the last appraised object |
| `/gps` | Display your location |
| `/myloc` | Show your location (server perspective) |
| `/targetloc` | Show the location of the last appraised object |
| `/dist` | Show the distance to the last appraised object |
| `/netstats` | View network statistics |
| `/showsession` | Show IP and session ID for the last appraised character |
| `/resist-info` | Show resistance info for the last appraised creature |
| `/retaliatetargets` | Show the retaliate target list for a monster |
| `/knownobjs [guid\|target]` | Show objects known to an object |
| `/knownplayers [guid\|target]` | Show players known to an object |
| `/visibleobjs [guid\|target]` | Show objects visible to an object |
| `/visibleplayers [guid\|target]` | Show players visible to a player |
| `/visibletargets [guid\|target]` | Show targets visible to a monster |
| `/destructionqueue [guid\|target]` | Show objects queued for destruction |
| `/lbworldobjs` | Show the current landblock's world objects |
| `/fellow-info` | Show fellowship debug info |
| `/fellow-dist` | Show distance to each fellowship member |
| `/lostest` | Test direct visibility with the last appraised object |
| `/check-collision` | Check if you're colliding with other objects |
| `/tiermobs <tier>` | Show monsters for a particular tier |
| `/deathxp` | Show the XP value for killing the last appraised creature |
| `/dungeonname` | Show the dungeon name for the current landblock |
| `/auditobjectmaint` | Check for physics object leaks |
| `/give mana <amount>` | Give mana to the last appraised object |
| `/grantitemxp` | Give item XP to the last appraised item |
| `/listplayers [accesslevel]` | List all connected players |
| `/listpositions` | List all saved character position types |
| `/whoami` | Show your GUID info |
| `/save-now` | Immediately save your character to the database |
| `/playsound <sound> [volume] [guid]` | Play a sound effect |
| `/effect <effect> [scale]` | Play a visual effect |
| `/animation <MotionCommand> [guid]` | Play an animation |
| `/echo <text> [ChatMessageType]` | Echo text back to yourself |
| `/echoflags <type> <int>` | Echo parsed flag values |
| `/requirecomps <on\|off>` | Set whether spell components are required |
| `/slow` | Slow down the last appraised creature |
| `/sticky` | Toggle sticky targeting |
| `/we` | Debug weapon equipping |
| `/debugsummon` | Show augmentation breakdown for the selected CombatPet |

</details>

<details>
<summary>🗂️ Content Management</summary>

| Command | Description |
|---------|-------------|
| `/createinst <wcid or classname>` or `/cin` | Spawn a new wcid as a landblock instance |
| `/removeinst` | Remove the last appraised object from landblock instances |
| `/addenc <wcid or classname>` | Spawn a new wcid as an encounter in the current outdoor cell |
| `/removeenc` | Remove the last appraised object from encounters |
| `/nudge <dir> <amount>` | Adjust the spawn position of a landblock instance |
| `/rotate <dir\|degrees>` | Adjust the rotation of a landblock instance |
| `/clearcache` | Clear database caches (enables live DB editing) |
| `/ccc` | Alias: clear clothing cache |
| `/ccr` | Alias: clear recipe cache |
| `/refreshweenie` or `/rw` | Clear the weenie cache for one weenie |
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

</details>

<details>
<summary>🎁 Loot &amp; Economy Testing</summary>

| Command | Description |
|---------|-------------|
| `/testlootgen <count> <tier> [type]` | Generate test loot (use `-info` for examples) |
| `/testlootgencorpse <DID> <count> [type]` | Generate test corpses |
| `/lootgen <wcid or classname> <tier>` | Generate loot from the factory |
| `/reload-loot-tables [profile folder]` | Reload loot table data |

</details>

<details>
<summary>🔧 Mod Management</summary>

| Command | Description |
|---------|-------------|
| `/mod list` or `/mod l` | List all loaded mods and their status |
| `/mod enable <name>` or `/mod e <name>` | Enable a mod |
| `/mod disable <name>` or `/mod d <name>` | Disable a mod |
| `/mod toggle <name>` or `/mod t <name>` | Toggle a mod on/off |
| `/mod restart <name>` or `/mod r <name>` | Restart a mod |
| `/mod find` or `/mod f` | Re-scan for mods |
| `/mod method <Type> <MethodName>` or `/mod m` | Print parameter info for a method |
| `/mod settings <name>` or `/mod s <name>` | Open a mod's settings file in Explorer |

</details>

---

## Admin Commands

> Requires Admin access. Many are also available via the server console.

<details>
<summary>🖥️ Server Management</summary>

| Command | Description |
|---------|-------------|
| `/shutdown [message]` | Begin the server shutdown process |
| `/cancel-shutdown` | Stop an active shutdown |
| `/set-shutdown-interval <seconds>` | Change the shutdown delay (0–99999 seconds) |
| `/stop-now` | Immediately shut down the server |
| `/world <open\|close> [boot]` | Open or close the world. `boot` forces immediate logoff. |
| `/version` | Show server version |

</details>

<details>
<summary>👤 Account &amp; Character Management</summary>

| Command | Description |
|---------|-------------|
| `/accountcreate <username> <password> [accesslevel]` | Create a new account |
| `/accountget <username>` | Get account info |
| `/set-accountaccess <accountname> [accesslevel]` | Change an account's access level |
| `/set-accountpassword <accountname> <newpassword>` | Set an account's password |
| `/set-characteraccess <charactername> [accesslevel]` | Set a character's access level |
| `/deletecharacter [character name]` | Delete a character permanently |
| `/bornagain <deletedCharID> [newCharName] [accountName]` | Restore a deleted character |
| `/copychar <existing name> <new name> [account]` | Copy a character |
| `/rename <current> <new>` | Rename a character |
| `/unstuck <accountname>` | Kick all online players for an account |
| `/watchmen [accesslevel]` | List accounts at the specified access level |

</details>

<details>
<summary>⚙️ Server Properties</summary>

Use these to view and modify live server configuration without a restart. See the [Server Properties Reference](./Server-Properties) for the full list of property names.

| Command | Description |
|---------|-------------|
| `/showprops` | List all configurable property names |
| `/modifybool <property> <true\|false>` | Set a boolean property |
| `/fetchbool <property>` or `/showbool <property>` | Get the current boolean value |
| `/modifylong <property> <value>` | Set a long integer property |
| `/fetchlong <property>` or `/showlong <property>` | Get the current long value |
| `/modifydouble <property> <value>` | Set a double/float property |
| `/modifystring <property> <value>` | Set a string property |
| `/setglobalenviron [name\|id\|list]` | Set or clear the global environment option |
| `/setlbenviron [name\|id\|list]` | Set or clear the current landblock environment |

</details>

<details>
<summary>👑 Allegiance Management</summary>

| Command | Description |
|---------|-------------|
| `/show-allegiances` | Show all allegiance chains on the server |
| `/iterate-allegiances` | Iterate all allegiances and output to console |
| `/fix-allegiances` | Fix monarch data for allegiances |

</details>

<details>
<summary>🗄️ Database &amp; Fix Commands</summary>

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
| `/verify-armor-levels` | Verify and fix armor levels above AL cap |
| `/verify-shield-rating` | Verify and fix CD/CDR on shields |
| `/verify-legendary-wield-level` | Verify legendary cantrip wield levels |
| `/verify-clothing-wield-level` | Verify t7/t8 clothing wield requirements |
| `/resyncproperties` | Resync the properties database |
| `/adminhouse` | House management tools |

</details>

<details>
<summary>🏦 Bank Audit System</summary>

Monitors player-to-player transfers for suspicious activity. Base command: `/bankaudit` (alias: `/ba`)

<details>
<summary>Audit / Reporting</summary>

| Command | Description |
|---------|-------------|
| `/bankaudit log <player> [days]` | Show transfer history (default: 7 days) |
| `/bankaudit patterns <player> [days]` | Show repeated transfer patterns |
| `/bankaudit suspicious [days]` | Show flagged suspicious transfers |
| `/bankaudit summaries <player> [days]` | Show transfer summaries (default: 30 days) |
| `/bankaudit alerts` | Show recent transfer alerts |
| `/bankaudit monitor` | Show real-time monitoring stats |
| `/bankaudit top [days]` | Show most active transfer participants |
| `/bankaudit status` | Show current config and blacklists |
| `/bankaudit ip <player> [days]` | Show IP address patterns for transfers |

</details>

<details>
<summary>Configuration</summary>

| Command | Description |
|---------|-------------|
| `/bankaudit config threshold <number>` | Set the suspicious transfer threshold |
| `/bankaudit config timewindow <hours>` | Set the monitoring time window |
| `/bankaudit config patternthreshold <number>` | Set the pattern detection threshold |
| `/bankaudit config trackall <on\|off>` | Track all items or only listed items |
| `/bankaudit config enabled <on\|off>` | Enable or disable item tracking |
| `/bankaudit config transferlogging <on\|off>` | Enable or disable transfer logging |
| `/bankaudit config adminnotifications <on\|off>` | Enable or disable admin notifications |

</details>

<details>
<summary>Item Tracking</summary>

| Command | Description |
|---------|-------------|
| `/bankaudit items add <itemname>` | Add an item to the tracking list |
| `/bankaudit items remove <itemname>` | Remove an item from the tracking list |
| `/bankaudit items list` | Show tracked items |
| `/bankaudit migrate` | Create/update transfer monitoring tables |
| `/bankaudit fixsummaries` | Fix duplicate transfer summaries |
| `/bankaudit cleanup [days]` | Clean up old transfer data |

</details>

<details>
<summary>Blacklists</summary>

| Command | Description |
|---------|-------------|
| `/bankaudit blacklist add player <name>` | Add a player to the transfer monitoring blacklist |
| `/bankaudit blacklist add account <name>` | Add an account to the blacklist |
| `/bankaudit blacklist remove player <name>` | Remove a player from the blacklist |
| `/bankaudit blacklist remove account <name>` | Remove an account from the blacklist |
| `/bankaudit blacklist list player` | Show all blacklisted players |
| `/bankaudit blacklist list account` | Show all blacklisted accounts |
| `/bankaudit bankban add player <name> <reason> [days]` | Ban a player from using `/bank` commands |
| `/bankaudit bankban add account <name> <reason> [days]` | Ban an account from `/bank` commands |
| `/bankaudit bankban remove player <name>` | Remove a player from the bank ban |
| `/bankaudit bankban remove account <name>` | Remove an account from the bank ban |
| `/bankaudit bankban list` | Show all bank-banned players and accounts |

</details>

</details>

---

*Source: [CommandHandlers](https://github.com/rkroska/ACECustom/tree/master/Source/ACE.Server/Command/Handlers)*
