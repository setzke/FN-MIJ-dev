This repository is my actively building a pack to practice/learn Github and packwiz.

Original modpack base is from here:  
https://www.curseforge.com/minecraft/modpacks/fear-nightfall/files/9389072

***The CurseForge zip will contain no mods unless you edit the profile and add the following java argument:***  
`-javaagent:unsup.jar`

***Additionally, if you run the CurseForge profile one time before adding the above argument, default keybinds and some other pre-set configurations will be missing. Recommended to delete the profile and start again.***

### Zips:  
https://github.com/setzke/FN-MIJ-dev/releases/download/zip/FN-MIJ-dev.CurseForge.zip  
https://github.com/setzke/FN-MIJ-dev/releases/download/zip/FN-MIJ-dev.Prism.zip  
https://github.com/setzke/FN-MIJ-dev/releases/download/zip/FN-MIJ-dev.Server.zip  
  
  
<details>
<summary>My personal area:</summary>  

# TODO:  

- Get Dev back in parity with whatever inane changes were made to main.
- TEST USING PACKWIZ INSTALLER for server. Heck, for Prism too!
- Fix Keybinds. H, B, many others.
- Test corpse + accessories going into inventory instead of accessory slots
- List files needing manual change after move to stable
- Update unsup.ini in zips (Prism has Garbage Collection for DH)
- Try Fabric "OPAC FIXES", see if stable https://www.curseforge.com/minecraft/mc-mods/opac-fixes
  - does it even do anything for me? Like help with Supplementaries?
- Look into simply swords, and the mods it mentioned. https://modrinth.com/mod/simply-swords
  
  
After new mods:
- Better Combat... does this break anything?
- skipped Continuity. Ask Stampede later. If add.... auto-set that one setting for hex casting to work.
- CREATE keybinds T-T
- Did not add eating animation. Look into it later. Seemed like there's headaches and many forks aboot
- Ultamine keybind
- SET UP ASHEN RIBBITS
- SET UP ASHEN MACAWS BRIDGES
- Test various animations
- Where is the zeromod:Cursed Heart from? I can't put it on my head like it wants

  
- Punchy recommends a resource pack for modded weapons
- do these mods allow for modded clothes that show on arm?

-oh yeah add my 3rd person perspective mod as an optional on first launc


## *low priority:*  
- distant friends names  
  - Could do fun skins like santa, jack skelington... patrick / spongebob, whatever can be found. Maybe more horror themed ones tho. Even better if can find ones that have emissives.
- Look into resource-pack-overrides config  
- Investigate config for traveler's titles. Add title for mindscape that isn't "???". Other biomes too if added later. PURPLE OFC.  
  - example from the mod page:  
    "travelerstitles.minecraft.the_nether": "The Nether",  
    "travelerstitles.minecraft.the_nether.color": "ff0000",  
    singleplayer or OP test:  
    /biometitle <biome>  
    /dimensiontitle <dimension>  
- Work on unsup colors.  

- clean up more server vs client files (options and servers.dat aren't needed in server, as well as shaders and resource packs)


## *Backburner:*  
- Look into analytics mod in pack

- Figure out how simple rpc works. Can January set it to STREAMING and have a link to his twitch on Discord? Not needed, but a cool feature.  

- garbage collection for DH for client if needed  
(server exists, but that was for java 25. Would other servers have java 17? Should it adapt to version? Can java handle just throwing each one at it? Look into garbage collection.)
  - Client is java 17 and needs shenandoah, if any

- jei setting (investigate)  

Kubejs Botany Pots
- GROW AMETHYST!
  - if you do, grow the other crystals somehow
  - experiment with having soil types cause different drops
    - e.g. edified wood could grow the small bud, drops dust and some shards
	- next level up more shards or higher chance, medium bud
	- etc. etc. Could have 4 levels. last one rare.
	- probably make it stupidly slow since botany pot tiers exist and also this may be too easy. Think of difficult yet logical mediums

- Fallen Traits & Relics looks interesting

----
Mods from the custom back I was getting additional mods list from, that I chose not to add:

**SCP stuff** (we don't know present experience yet)

Blood Spruce
Builder Bear
Butlers Hand Bell
Coffee Machine
ColaBottles
Dontcry
Keteru Yamiko
Panacea
Peripheral Jumper
ShadowPerson
The Cuckoo Clock
The Living Room
The Shy Guy
The Startling Statue
ThePlagueDoctor
TheTickleMonster
Walter the Omnivorous Rabbit
What Is Love

**Regular stuff:**

Continuity
Dynamic Trees
Eating Animation
JourneyMap Integration
Journeymap
Just Zoom


------
Deleted mods after big mod-add batch:
- Relics & Regalia (v0.2.3 incompatible with up to date Curios)
- Hex: Amancy (server crashes before even loading)
- Dream Relics (server crash, just need server to load up once...)
- Better Paragliders (punching = crash, uses energy system for all actions)


----
### Failed fabric Homestead hexxy:  
cardinal components api\
hexcassettes\
hexical\
hextended

</details>