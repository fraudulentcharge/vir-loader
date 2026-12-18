# Grimwilds

- Place: `131265944306448` (hub), `80862109700822` (run)
- Universe: `9926275858`
- Roblox: <https://www.roblox.com/games/131265944306448>

## What it does

- **Full loop (default):** Auto Play (run end `PlayAgain`, lobby Play -> continue saved run or Go alone, new run to Voting), Auto Ready at camp, Auto Omen, Auto Boon, Auto Relic, Auto Stats, Auto Event, Auto Encounter/path votes, Auto Attack, Auto Skip, Auto Redeem Codes, and Auto Daily Reward. Auto Return sends the character back to the lobby after a run ends.
- **Gather caves:** Auto Gather (on) collects cave nodes (Forage first, then Secrets, then Veins), approaches hidden nodes so their prompts reveal, times the vein ring `Hit` input from the ring's hit colour (20 ms watcher), stops at `Gather Limit` or `Leave Danger` disturbance (or lantern low), and leaves through `CaveMouth` / leave prompt / leave button. `Path Pick` (`Smart` default, `Gather first`, `Fight road`, `Boss rush`, `First`) controls the path vote; `Smart` prefers event/encounter/gather roads, then fights, strongholds and bosses last.
- **Combat:** Auto Attack (lowest-HP open foe; skips covered/ducking foes and retries another foe when the server refuses a target; `Attack Skill` can force a class attack such as `Strike` or `ChargedStrike`, falling back to Auto when it is unusable), Auto Guard, Auto Heal, Auto Buff, and Auto Potion. Guard/Heal/Buff/Potion are on by default.
- **Run:** Auto Boon and Auto Relic by rarity, Auto Stats (works while the inventory menu is closed; `Stat Pick` chooses the stat or `Class default`), Auto Station, Auto Turf, Auto Encounter/path votes, Auto Event (`Smart` scores the event's real outcomes, or `First`), Auto Omen (`Best boon` / `First`), and Auto Interact / Auto Lift / Auto Elder prompt toggles. Interaction prompts call the game's `InteractRequest` remote directly (`Interact` / `Interact ... 'Cut'` for `CutPrompt`), since the executor's `fireproximityprompt` does nothing server-side here.
- **Camp and shop:** Auto Craft (Craft Limit; only recipes whose row status is `READY` — materials, pattern and level met), Auto Trader (Gold Limit; buys wares from the camp merchant's `GridHolder` cells only while the price fits both the limit and the player's own gold), and Auto Heirlooms (Rune Limit). All on by default.
- **Per-class memory:** each class (Warrior, Wizard, Priest, ...) remembers its own `Stat Pick` and `Attack Skill`, and the attack list follows the current class.
- **Utility:** Auto Skip Cutscene, Auto Return (on by default), Auto Redeem Codes (`8KLIKES`, `5KLIKES`, `RELEASE`, `12KLIKES`, `HOTFIX1`, `SMALLFIX`), and Auto Daily Reward.
- **Status box:** live last action, HP/battle state, event/gather counts, and click counts.
- Only the `Grimwilds` and `Settings` tabs are shown on this game.
