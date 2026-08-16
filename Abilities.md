# Abilities

## Vanilla-special mobs

These mobs get specific, named abilities in addition to the generic ones below:

| Mob | Ability |
|---|---|
| Creeper, Ghast, Wither, Ravager, Silverfish | Explosion/griefing (block destruction) |
| Any explosion source, including TNT | Explosion block damage (covered separately from the mob-griefing event, since vanilla TNT never fires it) |
| Zombie | Door-breaking |
| Zombie | Villager infection |
| Enderman | Block pickup/placement |

## Every other registered mob (vanilla or modded)

Any mob type not listed above — including every modded mob — automatically gets two generic
toggles that work without any per-mod setup:

- **Griefing allowed** — hooks the same generic griefing event vanilla-special mobs use.
- **Can spawn** — cancels natural spawning for that mob type entirely.

Loot table overrides and dimension/biome/light-level spawn restrictions apply to **every** mob
type equally, vanilla-special or not.

## Known limitation

Non-mob entity types (e.g. item frames, boats) also appear in the mob list since there's no
reliable way to filter "is this actually a mob" from registry metadata alone — their toggles are
simply inert since the underlying events never fire for them. Not a bug, just how the registry
scan works.
