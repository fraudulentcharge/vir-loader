# BlightFall

- **Root:** `95988488665364`
- **Sub-place:** `105789557646762`
- **Universe:** `10195718121`
- [Open BlightFall on Roblox](https://www.roblox.com/games/95988488665364)

## What it does

- **Auto Dodge:** watches the turn-based defence prompts and presses when the bars overlap, for single hits and multi-hit salvos. Timing adapts to FPS and ping, and retries if the prompt is seen late. **Always Perfect** ignores the timing sliders and hides them; **Dodge Delay** and **Dodge Random** add reaction time and randomness (both default to 0 ms).
- **Auto Attack:** takes your turn and picks Attack, an ability card and (when needed) a target row. **Attack Move** picks a fixed move or `Auto`, which scores every usable move by damage, healing, shields, energy, statuses and control, and skips repeating the same move when a close alternative is available. **Attack Priority** orders targets: Default, Lowest Health, Highest Health, Lowest Health %, Boss First, Closest. **Auto Escape** flees when HP is at or below **Escape HP**.
- **Combat items:** **Auto Use Heals** below **Heal HP**, **Auto Use Buffs** (one buff per fight), **Auto Revive** downed allies and **Instant Revive** for the revive QTE.
- **Auto Farm:** teleports to the nearest matching enemy to start a fight. **Farm Enemy** lists Nearest plus every living enemy type in the world, with bosses tagged; it skips enemies already in a fight or standing in water, waits out post-fight immunity and does not teleport while you are in a fight.
- **Pickpocket:** **Auto Farm Pickpocket** steals from ready NPCs and tracks the cooldown. **Pickpocket Mode** is `Instant` or `Legit`; the **Legit Speed** slider only shows in Legit mode.
- **Loot:** **Auto Loot** collects nearby pickups (speed set by **Loot Speed**), **Auto Loot Chests** opens chests and buys the right key when needed, plus **Auto Lockpick** and **Auto Cook**.
- **Elite Bounty:** **Auto Bounty** takes a bounty and hunts the elite (pick with **Bounty**); **Take Bounty** and **Go To Bounty** run a single step by hand.
- **Gear and stats:** **Auto Equip** upgrades weapons, relics, accessories, armour and clothing from your inventory. **Auto Stat Points** spends points at a campfire with the multi-select **Stat Pick** (empty = all six), retries other campfires when one refuses, and **Go Back to Last Pos** returns you where you were.
- **Auto Temper:** handles the level-up card ceremony. **Temper Pick** chooses by rarity or first card; **Reroll Below** rerolls the lowest card (up to 3 times) until the best card meets the threshold. An armed Burn/Freeze mode is switched off first.
- **NPC Teleport:** search box, NPC dropdown and **Teleport to NPC**.
- **Visuals:** **No Camera Shake** and **VFX Cull**.
- **ESP:** enemies (level, `[Elite]` / `[Boss]` tags, health), bosses, players, NPCs, world pickups and chests.
- **Status:** `Status:`, `HP | Moves` and `Dodges | Attacks`.
- **Universal tabs:** Main, Players, ESP, and Settings.

Loads with its own `BlightFall` tab. Every toggle starts **off** for a fresh install.
