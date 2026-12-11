# Windblown

Unity 6 IL2CPP (metadata v39) on Photon Quantum: gameplay state lives in Quantum frames,
not in plain IL2CPP objects. Use named paths, never raw addresses: they survived the
2026-12-11 game update unchanged although field offsets moved. Load the saved list
"default" for everything below. Its Player group (health, Shells, flasks, kill
streaks) resolves only during a run: outside one there is no player entity, and the
entries read `?`.

## Health (during a run) [proton]
`QuantumRunner::_activeRunners[0].Game.Frames.Verified.Hittable[PlayerInfo].currentHealth`
(Fixed, 8 Bytes). `maxHealth` and `baseMaxHealth` sit beside it. Writes need "Every copy"
(the verified frame and one other), or the game puts the old value back.

## Shells (during a run) [proton]
`...Verified.PlayerInfo[PlayerInfo].runCurrency` (4 Bytes). No catcher needed any more.

## Ark currencies [proton]
`...Verified._playersMeta[0].currencies[<Kind>]` (4 Bytes), one entry per material, e.g.
`currencies[Cog]`. Resolves in the Ark and during runs.

## Gifts and weapons in a run [proton]
- Gifts: `...Verified.BoonUser[PlayerInfo].boons`, a Quantum list of `BoonInfo`
  (capacity 8; it cannot grow past that).
- Weapons: `...Verified.WeaponUser[PlayerInfo].weapons` (2 slots, asset references:
  Change in the Unity browser picks another weapon).

## Randomness [proton]
Gameplay rolls (gift offers, combat chances) come from Quantum's
`Photon.Deterministic.RNGSession`, mostly `Next()`; `UnityEngine.Random` and
`System.Random` barely matter. Gift offers drew `Next()` 11 times from each of two call
sites per selection. Do not unrandomize `Next()` during a fight: it serves every caller,
so at 0 every chance check succeeds for enemies too (a death on 2026-12-11).
Whether a fixed `Next()` steers gift offers was inconclusive.

## Speedhack [proton]
Works: 2x and 0.5x verified by Quantum's frame rate (62 ticks/s at 1x). After a speedup
the hooks stay in at 1x until the game exits (removing them would turn the clock back).



## Pickup presets (during a run) [proton]
Two presets in "default" change a gift lying on the ground before you pick it up; Apply
asks for their inputs.
- `pickup`: the pickup's entity. Open `…Frames.Verified.AssetPickup` in the Unity browser:
  each row is `[entity]` with what it holds; the number in brackets is the input.
- "convert pickup": `item` is the gift's asset id (the asset picker is offered, or copy
  it from the Unity assets card), `rarity` and `level` are numbers as a gift's `rarity`
  and `gearPower` fields show them in the browser. It clears the affixes.
- "pickup affixes": `a1` to `a4`, the affixes as gift asset ids (an affix is a gift
  asset, `AssetRefBoonData`), 0 for none.
Run with "Every copy" on (the default), or the next frame puts the old pickup back.

