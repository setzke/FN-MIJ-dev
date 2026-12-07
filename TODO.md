# FN-MIJ-dev TODO

## Immediate / Parity & Bug Fixes
- [ ] Get Dev back in parity with whatever changes were made to Main
- [ ] Test corpse + accessories behavior (going into inventory instead of accessory slots)
- [ ] Fix keybinds: `H`, `B`, and other conflicts
- [ ] Fix Create keybinds
- [ ] Fix Ultimine keybind

## Mod Additions & Testing
- [ ] Try Fabric **OPAC Fixes** (`https://curseforge.com`) — check stability and whether it helps with Supplementaries
- [ ] Look into **Simply Swords** (`https://modrinth.com`) and its recommended companion mods
- [ ] Test **Better Combat** — verify it doesn't break anything
- [ ] Ask Stampede about **Continuity** — if added, auto-set the required config setting so Hex Casting works properly
- [ ] Look into **Eating Animation** (evaluate stable forks without headaches)
- [ ] Add 3rd-person perspective mod as an optional mod on first launch
- [ ] Check whether current mods allow modded clothes to show on the player's arm

## Visuals, Resource Packs & Config Polish
- [ ] Test various player/weapon animations
- [ ] Check Punchy's recommended resource pack for modded weapons
- [ ] Look into **Resource Pack Overrides** config
- [ ] Configure **Traveler's Titles** — replace `"???"` for `mindscape` (and future biomes) in purple (`#800080` / custom hex)
  - Reference format:
    `"travelerstitles.minecraft.the_nether": "The Nether",`
    `"travelerstitles.minecraft.the_nether.color": "ff0000",`
  - In-game test commands: `/biometitle <biome>` and `/dimensiontitle <dimension>`
- [ ] Customize **Distant Friends** names and skins (consider horror-themed, holiday, or emissive skins)
- [ ] Work on `unsup.ini` splash screen colors

## Server vs. Client Cleanup
- [ ] Clean up server vs. client files (exclude `options.txt`, `servers.dat`, shaders, and resource packs from server side)

## Backburner & Ideas
- [ ] Look into the analytics mod in the pack
- [ ] Investigate **Simple RPC** — check if January can set status to `STREAMING` with a Twitch link on Discord
- [ ] Investigate **JEI** settings
- [ ] Look into **Fallen Traits & Relics**
- [ ] Evaluate garbage collection flags for Distant Horizons:
  - Client (Java 17): test Shenandoah GC if needed
  - Server (Java 17 vs. Java 25): check compatibility across server Java versions
- [ ] **KubeJS + Botany Pots** crystal-growing progression:
  - Grow Amethyst and other crystals using custom soil tiers (e.g., Edified Wood -> small bud, dust, shards; higher tiers -> medium/large buds with higher yields)
  - Balance with very slow growth times to account for Botany Pot tiers
