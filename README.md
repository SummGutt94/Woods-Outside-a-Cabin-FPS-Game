# Woods-Outside-a-Cabin-FPS-Game

**Containment Breach** has occured from the zoology chambers, and the **Janitorial Special Tactics Team** has been called in to clean up both **Facility** and **Ritual Site**. Except this mess has no end and **The Elder Beings** & **The Director** have many creatures/monsters for you to fight with **Special Weaponry**. Watch your **Sanity Meter** and ammo reserves. Fall damage is in effect and falling into the Lava on **Facility Level** is lethal. 

Kill monsters. Survive waves. Choose weapons. Collect health/armor/ammo. Use grenades but dont die holding one. Play LAN party mode with friends. Read the funny and haunting Director text lines. Dont run out of ammo or else you have to use melee attack.

PS1 style characters and animations by G@mingAssets PSX on itch.io.

Some sound FX files grabbed from Pixabay from users SingularitysMarauder, PhatPhrogStudio, and Flutie8211. 

Made with Claude, Grok, Codex, ChatGPT, Qwen, and Ideogram.

Credit to those above. 

[![Featured on CheckMyVibeCode](https://checkmyvibecode.com/badge/woods-outside-a-cabin-fps-game.svg?theme=dark)](https://checkmyvibecode.com/project/woods-outside-a-cabin-fps-game?ref=badge)

https://lostmediawiki.com/Left_4_Dead_2_%22The_Cabin_in_the_Woods%22_(lost_build_of_cancelled_movie_tie-in_DLC_campaign_for_first-person_horror_shooter_sequel;_2009-2010)

https://www.youtube.com/watch?v=6O1ftu3k_iE

made for Windows Desktop, needs mouse and keyboard or Xbox Windows Controller with XInput compatibility or equivalent.

Look under my github Releases and Tags then scroll to bottom to find the zip to download.

Here is some of the actual previous changelog (not all) for anyone interested:⤵️
## Milestone v6.5.3.3
- Replaced the ammo, armor, health, shotgun-shell, burger/stamina, lobby color-wheel, and spawn-vent art with the supplied Ideogram images.
- Pickup amounts and the lobby's sampled text-color selection are unchanged; the vent image appears under non-elevator spawn points on both Facility floors and the Ritual Site.

## Milestone v6.5.3.2.4
- Bog Corpse: slow upright form, locational damage, ruptures into a small light-green poison cloud, then crawls (slower, low sliced hitbox: head/body/legs) until a larger dark-green cloud.
- Thermal heat 0.40. Model and collision scaled about 1.1x.

## Milestone v6.5.3.2.3.01
- Hotfix: fallback mesh no longer references scoped capsule variable.

## Milestone v6.5.3.2.3
- Hollow Hound hitbox is a low horizontal box (not a standing capsule).
- Hollow Hound damage is uniform (no locational multipliers).

## Milestone v6.5.3.2.2.1
- Fix: declare enemies_root member (parser error in 2.2).

## Milestone v6.5.3.2.2
- Client fix: Enemies root created before nav await; snapshot apply guarded; no null add_child on slow clients.

## Milestone v6.5.3.2.1
- Cannot switch weapons while a frag pin is pulled; must throw or cook off in hand.

## Milestone v6.5.3.2.0
- Hollow Hound idle/attack: isolated large-dog bark (Flutie8211 / Pixabay); hurt stays high-pitched.
- Lobby credits + version stamp.

## Milestone v6.5.3.1.9
- Tall Man idle: March of a Demon (SingularitysMarauder / Pixabay).
- Zombie idle: Demon Voice Growling (PhatPhrogStudio / Pixabay).
- Lobby credits + version stamp updated.

## Milestone v6.5.3.1.8
- Grenade blast damage now requires line of sight; walls and floors block blast damage to players and enemies. Grenade damage values, radius, and friendly fire are unchanged.

## Milestone v6.5.3.1.8
- Thermal polish: body==weapon heat for bots/teammates; FP weapons fixed shade; re-apply on swap.

## Milestone v6.5.3.1.6
- Hollow Hound fast fodder (Backwoods). Walk→run after damage; scream on big hits.
- Thermal vision heat ranks: lava > humans > bots > enemies by type.

## Milestone v6.5.3.1.5
- Silenced pistol uses isolated single-shot SFX (shot2).

## Milestone v6.5.3.1.4
- Single silenced pistol SFX; frag grenade blast damage x1.4 (133).

## Milestone v6.5.3.1.2
- Grenade ExplosionFX plays cinematic explosion SFX.

## Milestone v6.5.3.1.1
- Grenade arc from right hand; FP/TP/pickup 3D grenade model; +4 frag pickup.

## Milestone v6.5.3.1.0
- Frag grenades (slot 5): cook 3.5s, throw arc, lob alt-fire, bounce/roll, shared ExplosionFX.

## Milestone v6.5.3.0.6
- Locational damage (head/torso/limb) for all enemies except Mannequin.

## Milestone v6.5.3.0.5
- Silencer seated longer into pistol; client alt-fire/laser/flashlight sync fixed; Lobby View Controls popup.

## Milestone v6.5.3.0.4
- Pistol silencer mesh + alternating silenced shots; F/L3 flashlight (networked); SPAS laser alt-fire.

## Milestone v6.5.3.0.3
- Hallucinations by depth: Cultist -40..-50, Old Man -43..-50, Raincoat Kid -47..-50.

## Milestone v6.5.3.0.0
- Controller: Back/View cycles vision modes.
- Pause: Host End Match / Client Request End Match.
- ASAP Match Stats when no standing reviver remains.

## Milestone v6.5.2.9.9
- PSX Look Horror PostFX: T cycles Normal/Thermal/NV/VHS when Sanity >= 0.
- Sanity < 0 forces oscillating low_sanity / dream / clean presets by band.

## Milestone v6.5.2.9.8
- Progressive Sanity crosshair: gap opens in clear steps (1.0→3.75×) as Sanity falls to -50.
- SPAS-12 accuracy becomes severely unwieldy at very low Sanity (extra pellet chaos + fumbles).
- Pistol/M4 keep tight baseline; still get Sanity gap/spread on top.

## Milestone v6.5.2.9.7
- SPAS-12: wider gap-based crosshair + higher spread_deg (12.5); pistol/M4A1 baseline unchanged.
