# Moss Lifesteal
> **Balance note:** The numbers in this guide match the settings currently shipped with the gamemode. Staff can rebalance configurable values, so an in-game command or announcement takes priority if it differs from this page.

## Quick start

1. You begin with **10 permanent hearts** and are sent to safe, already-generated land on your first join.
2. Choose one permanent element when the selection menu opens. If you close it, use `/mls element` later.
3. Use `/mls profile` to see your level, XP, Blood Coins, qualified kills, element, cosmetic, skills, and quests.
4. A qualified PvP kill normally takes **1 permanent heart** from the victim and gives it to the killer.
5. Natural deaths also cost **1 permanent heart**, but drop a usable Heart item at the death location.
6. Reach progression levels, spend Blood Coins on skills, complete milestones, and use rituals for temporary combat advantages.
7. If you reach **0 hearts**, you are eliminated and cannot rejoin until somebody revives you.

## The important numbers

| Mechanic | Current value |
| --- | ---: |
| Starting permanent hearts | 10 |
| Standard permanent-heart cap | 20 |
| Heart lost on a qualified PvP death | 1 |
| Heart lost on a natural death | 1 |
| Hearts after revival | 1 |
| Base XP per qualified kill | 25 |
| Base Blood Coins per qualified kill | 5 |
| Maximum progression level | 100 |
| Skill points | 1 every 2 levels |
| Revive limit | Unlimited |
| New-player grace period | Disabled |

One Minecraft heart equals two health points. In this guide, “permanent hearts” means the size of your maximum-health bar. Healing your current health does **not** add permanent hearts.

## Core Lifesteal mechanics

### PvP deaths and heart stealing

On a qualified PvP death:

- The victim loses **1 permanent heart**.
- The killer gains **1 permanent heart**, up to their personal cap.
- A direct heart gain also heals the killer's current health by one heart, without exceeding the new maximum.
- The killer receives qualified-kill progression and triggers their eligible element, Bloodlust, artifact, skill, quest, cosmetic, and world-reward effects.

The normal heart reward goes directly to the killer; it is not dropped beside the victim. If the killer cannot receive it because the gain would exceed their heart cap, a Heart item drops at the killer's location instead.

The victim still loses their heart when the killer is at the cap. Reaching the cap only changes where the reward goes.

### What is a qualified kill?

A **qualified kill** is a player-versus-player death approved by the gamemode's central eligibility checks. It must be a real PvP kill between different players, occur somewhere heart loss is allowed, and pass every active protection and anti-farming check.

Only qualified kills award or advance:

- Permanent PvP heart rewards
- Qualified-kill statistics
- Progression XP
- Blood Coins
- Milestone quests
- Element effects
- Bloodlust
- Artifact effects
- Unlocked skill effects
- Qualified-kill cosmetic bursts

Natural deaths never count as qualified kills. A death can also be rejected because of a protected region, grace/bypass protection, excluded damage type, minimum-playtime rule, repeat-victim limit, pair cooldown, or another server-side protection.

The shipped eligibility settings do not impose a minimum playtime or repeat-victim cooldown, but these checks exist and staff may tighten them. Alternate-account activity is detected separately; see the rules section.

### Natural deaths

Deaths to mobs, falling, lava, fire, drowning, the void, and other non-player causes cost **1 permanent heart**.

With the current settings, the lost heart also drops as a Heart item at the death location. Anyone who reaches the item can pick it up. Natural deaths do not award XP, Blood Coins, quests, Bloodlust, elements, artifacts, or skills.

### Elimination

If a death would reduce you to **0 hearts**, you are eliminated:

- Your elimination is announced.
- You are removed from the server.
- Future login attempts are refused while you remain eliminated.
- You can return only after another player or staff member revives you.

A qualifying killer can still receive the final heart from an elimination. A natural elimination follows the normal natural-death drop behavior.

### Heart limits

The standard cap is **20 permanent hearts**. Some ranks, roles, or special permissions may have a different personal cap. Heart items cannot push you over your effective limit.

Temporary yellow absorption hearts and ordinary healing are separate from permanent hearts. They do not protect your permanent-heart count from the consequence of dying.

## Heart items

The custom **Heart** looks like a Nether Star by default. It is a genuine custom item; an ordinary Nether Star does not work as a heart.

Right-click a Heart to consume it and add **1 permanent heart**. With the current settings:

- It has no use cooldown.
- It cannot take you above your heart cap.
- It increases maximum health but does **not** refill the newly opened part of your health bar.
- It can be traded, stored, dropped, and used as a crafting ingredient.
- Custom items cannot be placed in item frames.

Dropped Hearts are not invulnerable and use Minecraft's normal five-minute item despawn. Secure them quickly; fire, lava, explosions, cactus, or time can destroy an unattended heart.

### Heart recipe

| Gold Block | Gold Block | Gold Block |
| --- | --- | --- |
| Obsidian | Nether Star | Obsidian |
| Diamond Block | Diamond Block | Diamond Block |

Use `/mls recipe defaultheart` to see the recipe in game.

### Withdrawing hearts

`/withdrawheart` converts one of your permanent hearts into a Heart item. This is how players safely trade or store hearts.

- `/withdrawheart` withdraws 1 heart.
- `/withdrawheart <amount>` withdraws several hearts at once.
- You need enough inventory space for the complete withdrawal.
- Your maximum health drops immediately by the amount withdrawn.

The current settings allow you to withdraw your last heart, but the server asks for explicit confirmation. Use `/withdrawheart <amount> confirm` only if you understand that reaching 0 will eliminate you. Withdrawing all of your hearts gives you the corresponding Heart items before removing you from the server.

## Reviving eliminated players

Players return with **1 permanent heart** after a successful revive. The current configuration allows a player to be revived any number of times.

### Revive Beacon recipe

The custom Revive Beacon is a special beacon item. A normal beacon does not become a revive item simply because it shares the same material.

| Diamond | Beacon | Diamond |
| --- | --- | --- |
| Obsidian | Custom Heart | Obsidian |
| Diamond | Beacon | Diamond |

Use `/mls recipe revive` to see the recipe in game.

### How to use a Revive Beacon

1. Place the custom Revive Beacon.
2. Right-click it to open the eliminated-player menu.
3. Choose the player you want to revive.
4. Protect the beacon for **30 seconds**.
5. When the channel completes, the target is revived with 1 heart and the beacon is consumed.

Only an actually eliminated player can be selected. A target cannot be revived by two beacons at once.

An active beacon can currently be broken by a player. Breaking it cancels the revive, leaves the target eliminated, and drops the beacon item in Survival mode. Revive Beacons are protected from explosions and cannot be moved by pistons.

## Elements

Every player receives one free, persistent choice: **Fire, Water, Earth, or Air**. The selection menu opens for an unselected player shortly after joining.

> **Choose carefully.** Your first choice is permanent. Players do not have a respec command; only staff can reset or change an element.

Element powers trigger after each qualified heart steal:

| Element | Effect after a qualified kill |
| --- | --- |
| **Fire** | Deal 10% more outgoing damage for 8 seconds. |
| **Water** | Heal 1 current heart and gain Speed I for 6 seconds. |
| **Earth** | Gain 2 absorption hearts for 12 seconds. |
| **Air** | Gain Speed I for 10 seconds and Slow Falling for 6 seconds. |

Element effects never grant extra permanent hearts.

Useful commands:

- `/mls element` — open the choice menu if you have not chosen.
- `/mls element choose <fire|water|earth|air>` — choose directly without the menu.
- `/mls element view` — display your current element.

## Bloodlust

Each qualified kill grants one **Bloodlust** stack and refreshes the full 30-second timer.

| Stacks | Outgoing damage | Incoming damage taken |
| ---: | ---: | ---: |
| 1 | +3% | +2% |
| 2 | +6% | +4% |
| 3 | +9% | +6% |

Bloodlust is deliberately a risk-versus-reward mechanic: you become more dangerous, but you are also easier to kill. Your action bar shows your stacks, both modifiers, and the remaining time.

Stacks do not persist. They clear when the timer expires, when you die, when you leave, or when the server restarts. A rejected/unqualified kill adds nothing and does not refresh the timer.

## Artifacts

Artifacts are genuine custom items with qualified-kill effects. A vanilla item with a similar material, name, lore, or model does not count.

| Artifact | How to activate it | Effect | Cooldown |
| --- | --- | --- | ---: |
| **Vampiric Blade** | Hold the real Blade in your main hand for a qualified kill. | Restore up to 2 current hearts. | 45 seconds |
| **Blood Amulet** | Carry the real Amulet anywhere in your inventory for a qualified kill. | Gain 2 absorption hearts for 20 seconds. | 60 seconds |

The Vampiric Blade does not consume its cooldown while you are already at full health. The Blood Amulet does not consume its cooldown if it would not improve your existing absorption. Each artifact has an independent cooldown.

Artifact cooldowns survive disconnecting and reconnecting during the same server session, but reset on a full server restart. Artifacts change current health or temporary absorption only; they never add permanent hearts.

Artifact acquisition is controlled by the server's custom-content setup. There is no player crafting recipe for either artifact in this gamemode.

## Progression, XP, and skill points

Every qualified kill awards **25 base XP**, modified by the world conditions described later in this guide.

You start at progression level 0. The XP needed for the next level grows with your current level:

```text
XP needed = 100 × (current level + 1)
```

Examples:

| Current level | XP needed for next level |
| ---: | ---: |
| 0 | 100 |
| 1 | 200 |
| 2 | 300 |
| 5 | 600 |

Surplus XP carries over when you level up. The current maximum is level 100; XP stops accumulating at the cap.

You earn **1 skill point every 2 levels**. Unlocking one skill consumes one available point. Skill unlocks are permanent and there is no player reset command.

Use `/mls profile` for the profile GUI and `/mls skills` for your available points and skill status.

## Blood Coins

Blood Coins are the gamemode's progression currency. They are separate from any ordinary server economy.

You earn them from:

- Qualified kills: 5 base coins before world modifiers
- Milestone quests
- The Blood Banker skill's bonus

You spend them on:

- Skill unlocks
- Rituals

Your balance persists through reconnects and server restarts. Use `/mls profile` to view it.

## Skills

All skill effects trigger from qualified kills and never award extra permanent hearts.

| Skill | Requirement | Cost | Effect |
| --- | ---: | ---: | --- |
| **Sanguine Mending** | Level 2 + 1 skill point | 50 coins | Heal 1 current heart after a qualified kill. |
| **Blood Banker** | Level 4 + 1 skill point | 100 coins | Gain 1 additional Blood Coin after every qualified kill. |
| **Tempered Soul** | Level 6 + 1 skill point | 150 coins | Gain 2 absorption hearts for 6 seconds after a qualified kill. |

The level, point, and coin requirements are all checked before a purchase. A rejected or duplicate purchase spends nothing.

Commands:

- `/mls skills` or `/mls skills list` — list skills, requirements, prices, and status.
- `/mls skills unlock sanguine_mending`
- `/mls skills unlock blood_banker`
- `/mls skills unlock tempered_soul`

## Milestone quests

Milestone quests count lifetime qualified kills. Each reward can be claimed only once and is awarded automatically when you cross its threshold.

| Quest | Qualified kills required | Reward |
| --- | ---: | ---: |
| **First Blood** | 1 | 10 Blood Coins |
| **Hunter** | 10 | 40 Blood Coins |
| **Reaper** | 50 | 150 Blood Coins |

Quest rewards are added on top of the ordinary coins earned for the qualifying kill. They are not multiplied by time, biome, or region modifiers.

Use `/mls quests` to see every milestone, its reward, and your current progress.

## World reward modifiers

Where and when you fight can change the **base XP and base Blood Coins** from a qualified kill.

The server multiplies the active time, biome, and optional region factors, then limits the final result to the safe range **0.75×–1.25×**. Final XP and coin awards are rounded to whole numbers.

### Time modifier

| Time | Multiplier |
| --- | ---: |
| Day | 1.00× |
| Night | 1.10× |

Night is Minecraft world time 13000 through 22999.

### Biome modifier

| Biome | Multiplier |
| --- | ---: |
| Deep Dark | 1.15× |
| Soul Sand Valley | 1.10× |
| The Void | 0.80× |
| Any unlisted biome | 1.00× |

Some staff-defined WorldGuard regions may add another multiplier. Multipliers combine rather than replace one another. For example, Night in the Deep Dark would produce 1.265×, which is capped to 1.25×.

These modifiers affect only the base kill XP and base kill coins. They do **not** change:

- The number of permanent hearts transferred
- Whether a kill qualifies
- Milestone rewards
- Blood Banker's +1 coin
- Element, Bloodlust, artifact, or skill strength

## Rituals

Rituals exchange Blood Coins for strong temporary effects. Starting one reserves its full cost and begins a **5-second channel**.

During the channel, do not move more than 0.2 blocks and do not take damage. Movement, damage, disconnecting, or a server shutdown cancels the ritual and refunds the reserved coins. Only one ritual can be channeled at a time. A cooldown begins only after successful completion.

| Ritual | Cost | Successful effect | Cooldown |
| --- | ---: | --- | ---: |
| **Blood Pact** | 75 coins | Strength I for 45 seconds, but take 10% more incoming damage. | 15 minutes |
| **Crimson Ward** | 50 coins | Gain 4 absorption hearts for 45 seconds. | 10 minutes |

Ritual cooldowns persist through reconnects and server restarts. Dying ends Blood Pact's authoritative damage drawback.

Commands:

- `/mls ritual` or `/mls ritual list` — show rituals, costs, cooldowns, and effects.
- `/mls ritual start blood_pact`
- `/mls ritual start crimson_ward`

## Cosmetics

The first cosmetic set is free and purely visual. A cosmetic never changes damage, health, rewards, targeting, or qualification.

Available cosmetics:

- **Blood Aura** (`blood_aura`)
- **Dark Aura** (`dark_aura`)
- **Ghost Spirits** (`ghost_spirits`)

Your selection persists through reconnects and restarts. Equipped cosmetics create a small continuous aura and a larger visual burst after a qualified kill. They are hidden by default while their owner is invisible or in Spectator mode so that particles do not reveal hidden players.

Commands:

- `/mls cosmetic list`
- `/mls cosmetic select <blood_aura|dark_aura|ghost_spirits>`
- `/mls cosmetic clear`

## Profiles and leaderboards

`/mls profile` opens a read-only GUI showing:

- Progression level and XP toward the next level
- Blood Coin balance
- Qualified-kill count
- Number of unlocked skills
- Number of completed milestone quests
- Chosen element
- Selected cosmetic

Leaderboards show the top 10 players by default:

- `/mls leaderboard level`
- `/mls leaderboard coins`
- `/mls leaderboard kills`

`/mls leaderboard` without a metric defaults to the level board. Results may be cached for about 10 seconds, so a new reward might not appear instantly.

## First join and grace protection

Brand-new players are sent to safe surface land in the main world, normally between **500 and 6000 blocks** from the world center. The search uses already-generated terrain and avoids water biomes and obviously dangerous landing blocks. Returning players rejoin at their saved location and are not randomly teleported again.

The gamemode also supports a per-player first-join grace period, but it is **currently disabled** in the shipped settings. If staff enables the default grace rules, a protected player cannot take or deal PvP damage, use or withdraw Heart items, lose permanent hearts, or gain heart rewards until protection ends.

Protected regions can independently disable the entire heart transaction. A death in one of those areas may behave like a normal Minecraft death without any Lifesteal loss or progression reward.

### Vanilla combat items

Under the current gamemode settings, Moss Lifesteal itself does not disable Totems of Undying, end-crystal PvP, explosive respawn-anchor use, or explosive bed use in dimensions where those blocks normally explode. A protected region or another server plugin may still restrict them.

## Player commands

The main command is `/mosslifesteal`. You can shorten it to `/mls` or `/lifesteal` everywhere below.

| Command | What it does |
| --- | --- |
| `/hearts` | Show your permanent-heart count. |
| `/hearts <player>` | Show another player's permanent-heart count. |
| `/withdrawheart` | Withdraw 1 permanent heart as an item. |
| `/withdrawheart <amount>` | Withdraw several hearts. |
| `/withdrawheart <amount> confirm` | Confirm a withdrawal that will eliminate you. |
| `/mls element` | Open the element menu if you are unselected. |
| `/mls element choose <element>` | Make your permanent choice: `fire`, `water`, `earth`, or `air`. |
| `/mls element view` | View your chosen element. |
| `/mls profile` | Open your Lifesteal profile. |
| `/mls skills` | List skills, points, requirements, and prices. |
| `/mls skills unlock <skill>` | Permanently purchase an eligible skill. |
| `/mls quests` | Show milestone progress and rewards. |
| `/mls leaderboard <metric>` | View the `level`, `coins`, or `kills` leaderboard. |
| `/mls ritual` | List rituals and their details. |
| `/mls ritual start <ritual>` | Start `blood_pact` or `crimson_ward`. |
| `/mls cosmetic list` | List available cosmetics. |
| `/mls cosmetic select <cosmetic>` | Equip a cosmetic. |
| `/mls cosmetic clear` | Remove your equipped cosmetic. |
| `/mls recipe defaultheart` | Open the Heart crafting recipe. |
| `/mls recipe revive` | Open the Revive Beacon crafting recipe. |
| `/mls help` | Show the basic in-game help page. |

Commands that eliminate, directly revive, edit hearts, change another player's element, give items, change grace periods, reload data, or generate debug reports are staff commands and are intentionally not part of the player command list.

## Lifesteal-specific rules

These rules cover the gamemode systems documented in this repository. Any wider network rules for chat, building, griefing, teams, client modifications, or player conduct still apply separately.

1. **Do not farm rewards with alternate accounts.** Same-address kill attempts can be detected and logged. Staff may reject rewards or take action even when an automated check does not stop the death.
2. **Do not arrange or repeat fake kills to farm hearts, XP, coins, quests, or effects.** The qualified-kill system can apply repeat-victim limits and cooldowns, and deliberately bypassing those checks is not legitimate play.
3. **Do not duplicate, forge, or exploit custom items.** Hearts, Revive Beacons, and artifacts use protected custom identities. Item-frame use is disabled as a duplication safeguard.
4. **Do not exploit protection boundaries.** Grace periods and protected regions are intended to stop the complete heart-and-reward transaction. Trying to force rewards through a protected state is abuse.
5. **Report bugs instead of profiting from them.** If a death, revive, ritual refund, item, or reward behaves unexpectedly, preserve any evidence and tell staff.

Breaking an active Revive Beacon is mechanically supported by the current configuration. Whether doing so is allowed in a particular situation depends on the server's wider griefing and event rules.

## Frequently asked questions

### Why did I lose a heart without being killed by a player?

Natural deaths cost one permanent heart. With the current settings, that heart drops at your death location.

### Why did my kill give no heart, XP, coins, or effects?

The death did not become a completed qualified transaction. Common reasons include a protected region, grace or bypass protection, an anti-farming rule, an excluded damage cause, or another plugin cancelling the transaction.

### What happens when I kill someone while already at 20 hearts?

The victim still loses a heart, and a Heart item drops at your location instead of pushing you over your cap. If the kill otherwise qualifies, progression and qualified-kill effects still trigger.

### Why did using a Heart not heal me?

Heart items increase maximum health. The current setting does not also heal current health, so eat food, use a potion, or heal normally afterward.

### Can I change my element?

Not by yourself. The first choice is permanent unless staff performs a reset or future server content introduces an explicit respec system.

### Do cosmetics provide an advantage?

No. They are visual only.

### Why did my artifact not activate?

Check that the kill qualified, the item is the genuine custom artifact, it is in the correct place, its cooldown is ready, and its effect would be useful. The Blade must be in your main hand and does nothing at full health; the Amulet must be in your inventory and will not replace equal or better absorption.

### Will I lose coins if a ritual is interrupted?

No. Normal channel cancellations refund the exact reserved cost. Coins are permanently spent only when the ritual completes.

### Why were my XP or coins different from another kill?

Time, biome, and optional region modifiers affect the base rewards. Night and certain biomes can raise or lower them, within the 0.75×–1.25× final limit.

### Can an eliminated player come back on their own?

No. Their login remains locked until another player successfully uses a Revive Beacon or staff revives them.

---

Fight smart. A kill can grow your heart bar, but every death puts part of your future back into somebody else's hands.
