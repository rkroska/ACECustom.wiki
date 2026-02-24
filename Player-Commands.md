# Player Commands

All commands are prefixed with `/` in-game (e.g. `/bank`).

---

<details>
<summary>🏦 Bank System</summary>

Store and transfer currencies safely. Use `/bank` or shorthand `/b`.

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
| `/bank withdraw notes <denom>` or `/b w n <denom>` | Withdraw 1 trade note |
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
> - `/b w p 1m` — Withdraw 1M pyreals
> - `/b w n mmd` — Withdraw one 250k note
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
| `/hit` | Draw a card |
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
| `/clap all` | Convert Aetheria, Chunks, and Trinkets into Enlightened/Weakly Enlightened Coins |
| `/dynamicabandon` | Abandon your most recent dynamic quest |

</details>
