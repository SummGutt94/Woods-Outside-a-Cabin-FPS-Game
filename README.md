# Woods-Outside-a-Cabin-FPS-Game

Here is some of the actual previous changelog (not all) for anyone interested:⤵️

## Milestone v6.5.3.6
Player hurt grunts replaced: woman scream (Freesound Community / Pixabay), human roar and man scream (UniversField / Pixabay).
Plays only for the local human player, so host and each client hear their own hit during LAN.
Lobby credits + version stamp.

## Milestone v6.5.3.5
Added the Magnum revolver as slot 2's second weapon, after the original pistol. It has a six-shot cylinder, independent ammo, 40.6 damage per shot (1.45x the pistol), and reloads from reserves.
Added a bobbing Magnum ammo pickup that grants 12 reserve rounds and can appear in wave pickups.
Added a low-poly steel and walnut Magnum model for first-person and teammate third-person views; slot-2 weapon variants synchronize by weapon id in network play.
Refined the low-poly Magnum model toward the supplied reference with a longer steel barrel, transverse cylinder, hammer/sights, trigger guard, and angled walnut grip; the same scene serves first- and third-person views.
Extracted an approximately 0.82-second opening shot snippet from the supplied MP3 and assigned it as the Magnum firing sound.

## Milestone v6.5.3.4.7
Reduced the Director's per-wave enemy budget to 66% after squad-size scaling, which lowers expected enemy spawns while preserving the existing wave progression and enemy mix.
Implemented room-by-room floor texture assignments:
## Area						                  Applied floor texture
Atrium and main corridors			    Original greybox for now
Chemical Division				          linoleum_checker.png
Finance and Accounting				    carpet_motel.png
Operations and Records/Storage    concrete_floor.png
Interfaith Room					          stone_slabs.png
Engineering					              diamond_plate.png
Archives and Data Archives			  carpet_motel.png
Digital Analysis / Communications	linoleum_checker.png
Kitchens / Food Area / Lunchroom	tiles_kitchen.png
Zoology / Elevator Room				    metal_grate.png
Demolition / Security / Armory		diamond_plate.png
Internal Logistics,Support/Serviceconcrete_floor.png
Psychology					              carpet_red.png
Switchback stairs, upper walkway	diamond_plate.png

Updated the lobby version label to v6.5.3.4.7.

## Milestone v6.5.3.4.6
Kept the Facility and Ritual Site walkable floor surfaces on their original greybox materials.
Replaced the Facility's upper atrium walkway, switchback stair surfaces, and upper walkway rails/posts with repeating `diamond\\\\\\\_plate.png` at a smaller tile scale; each rail/post box uses the texture on all faces.
Added `diamond\\\\\\\_plate.png` under `assets/textures/floors/` and retained its source license in `ASSET\\\\\\\_LICENSES/PSX\\\\\\\_Horror\\\\\\\_Textures\\\\\\\_Skyboxes\\\\\\\_LICENSE.txt`.
Updated the lobby version label to v6.5.3.4.6.

## Milestone v6.5.3.4.5
Bots can occasionally throw a frag when multiple enemies cluster near their target, and may use one against a single threat when critically hurt.
Grenade throws are limited by a cooldown and only proceed when the predicted toss path is clear and every living teammate is at least 7.5 m from the landing point, protecting the 5.5 m blast radius with extra room for bounce and movement.
Updated the lobby version label to v6.5.3.4.5.

## Milestone v6.5.3.4.4
Bots now switch between their carried ranged weapons based on target distance: shotguns for close threats, then the M4A1 or pistol as range increases.
Bots switch to melee when critically hurt or out of ranged ammunition, and their held weapon model and label update with each switch.
Updated the lobby version label to v6.5.3.4.4.
Milestone v6.5.3.4.3
Investigated Hollow Hound stalls: its low, long collision box could snag on corners, and navigation could continue using a stale destination after the hound stopped making progress.
Tightened the hound body/hitbox to 0.40 m wide × 0.42 m tall × 1.08 m long (before model scaling) and matched its navigation radius to half the body width.
Added hound-only stuck recovery: after one second without physical movement while pursuing, it forces a fresh path to the target's current position. No teleport or speed increase.
Follow-up from the Finance and Accounting room gameplay capture: added a checked 0.28 m step-up for the Hollow Hound when a short floor lip blocks its movement. It only steps when the raised path is clear and a walkable floor is detected below; taller obstacles and drop-offs remain blocked.
Updated the lobby version label to v6.5.3.4.3.

Milestone v6.5.3.4.2
Reduced the double-barrel shotgun's third-person size to 60% of its previous scale for both bot-held and remote teammate views.
Increased per-pellet damage from 18 to 25.2 (1.4x). Both-barrels alt fire retains its two-shell/twice-the-pellets behavior, applying the same 1.4x damage increase.
Updated the lobby version label to v6.5.3.4.2.
Milestone v6.5.3.4.1
-added way to switch between shotguns in keyboard controls, and more generally a way to switch between weapon individual types within a weapon variety, on keyboard controls (xbox was already working)

## Milestone v6.5.3.4
--plan is to add a second shotgun that appears first, and then the spas-12 ends up being the upgraded shotgun available at later waves.
--this new shotgun will be a traditional double-barrelled shotgun with 2 shot capacity and an alt fire mode of both barrels being shot simultaneously.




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
