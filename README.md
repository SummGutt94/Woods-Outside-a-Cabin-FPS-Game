# Woods-Outside-a-Cabin-FPS-Game
Kill monsters. Survive waves. Choose weapons. Collect health/armor/ammo. Use grenades but dont die holding one. Play LAN party mode with friends. Read the funny and haunting Director text lines. Dont run out of ammo or else you have to use melee attack.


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

## Milestone v6.5.2.9.6
- Crosshair is a drawn reticle whose arms/gap visibly widen with low Sanity (replaces tiny "+" font scale).

## Milestone v6.5.2.9.5
- Low Sanity widens crosshair and reduces accuracy; reload fumbles scale from rare (0) to severe (-50).

## Milestone v6.5.2.9.4
- Tall Man ethereal dark aura sphere; drains Sanity while players stand inside (~4/sec, radius ~4.25m).

## Milestone v6.5.2.9.3
- Cultist Leader attack anim mapped (point); Sanity -50..+50 with floor→health; bot sprint/stamina; pickup no hover; melee HP≤40; OUT OF AMMO overhead.

## Milestone v6.5.2.9.2
- Fixed EnemyDef.sanity_damage crash on hit.

# Woods Outside A Cabin: Containment Outbreak — Milestone v6.5.2.9.1

## Milestone v6.5.2.9.1 changes
- Cultist Leader uses real **cult_leader_a** GLB + textures from PSX Survivors / Cultists.

## Milestone v6.5.2.9 changes
- Lobby art credit: PSX Horror Monsters 1 **and** PSX Survivors / Cultists.
- New enemy **Cultist Leader** (SPECIAL): physical damage + **6 Sanity** per hit; bots immune to Sanity.

## Milestone v6.5.2.8.3 changes
- Fixed parser error: declared `_category_weapons`, `_category_index`, alt-fire flags, and `CATEGORY_LABELS` on Player.

## Milestone v6.5.2.8.2 changes
- Machine Gun renamed **M4A1 Carbine** on HUD.
- Weapon categories 1–9 (placeholders for Thrown/Precision/Heavy/Energy/Wildcard); HUD labels; non-shootable until implemented.
- **V** / D-Pad Down alt-fire: Pistol silencer HUD toggle; M4A1 real 4-round burst.
- Controller D-Pad: L/R category, Up variant, Down alt-fire.

## Milestone v6.5.2.8.1 changes
- Client holy-relic cooldown no longer sticks at 25s (host replicas now tick `relic_cd`; local path ticks while downed; snapshots use min remaining time).

## Milestone v6.5.2.8 changes
- Holy Relics: cooldown HUD ticks every frame; client activation is host-authoritative so Sanity reaches 50 and stays.
- Bots (androids) ignore Sanity and Holy Relics entirely.

## Milestone v6.5.2.7.6 changes
- Fixed bots never ticking `revive_immunity_left` (overrode `_physics_process` without countdown) which made them permanently invulnerable and blocked match end.

## Milestone v6.5.2.7.5 changes
- Fixed parser error: declared `_post_revive_flee` / `_flee_target` on BotPlayer.

## Milestone v6.5.2.7 changes
- Revive grants **65 HP** and **1.5s immunity** (health/armor/sanity). Bots flee to safer ground during immunity.
- Bot item AI: seek MedPack <60 HP, Armor <60, Ammo crate if MG rounds <80, Shells if <8, Cheeseburger if stamina <25; auto-collect when close.
- Holy Relics: aim + **Activate [name]? [E]** restores Sanity to 50; **25s** global relic cooldown.

## Milestone v6.5.2.6 changes
- Single-player Match Stats uses the chosen intro name (not Operator) and keeps player colour.
- Online teammate third-person held weapons visible to host/clients (slot-synced; hidden when downed).

## Milestone v6.5.2.5 changes
- Human player colours (from Choose Colour) tint: lobby name rows, Match Stats rows, and online overhead names. Bots stay default grey; downed/dead overhead stays red.

## Milestone v6.5.2.4 changes
- Janitor body scale restored to **1.0** (bots + online teammates).
- Only third-person held weapons on bots reduced (pistol/MG ~1.15, SPAS-12 ~0.42); first-person viewmodels unchanged.

## Milestone v6.5.2.3 changes
- Teammate / bot janitor models ~40% smaller (scale 0.6).
- Cower (downed) and die play **once** and freeze on the last frame (no loop).
- Name gate: **CHOOSE COLOUR** opens the colour wheel; click to sample (re-attemptable). Colour is stored with the player name and tints overhead names (synced on LAN).

## Milestone v6.5.2.2 changes
- Bots and online teammate avatars use **PSX Survivors janitor** models (`janitor_a` / `janitor_b`) instead of black/blue capsules.
- Janitor animations driven by state: idle / walk / run / cower (downed) / die. Pack clips also include talk, chant, crawl, point, sit, carry_lantern, possessed_twitch for later use.
- Models live under `models/survivors/janitor_a|b/`. Capsule fallback remains if the GLB fails to load.

## Milestone v6.5.2.1 changes
- Fixed bot overhead labels not updating: hero name is set before the bot enters the tree, and `set_display_name` now refreshes the pill Label3D. Overhead shows `Rex Hardcastle (SPAS-12)` as intended.

## Milestone v6.5.2.0 changes
- Floor vents under **~70%** of non-elevator enemy spawn points (was 20%).
- Bot overhead labels: `[Action Hero] ([weapon])` e.g. `Rex Hardcastle (SPAS-12)` — Melee / Pistol / Machine Gun / SPAS-12. Bot # still appears in revive/downed HUD and Match Stats only.

## Milestone v6.5.1.10 changes
- Fixed floor vents not appearing: spawn points were not in the `spawn_points` group yet when decals were built. Vents now build deferred, join the group immediately, and are slightly larger/unshaded for visibility.

## Milestone v6.5.1.9 changes
- Tasty Cheeseburger pickup is 50% smaller visually.
- Metal floor-vent texture under ~20% of non-elevator spawn points on both Facility and Ritual Site maps.

## Milestone v6.5.1.8 changes
- Bots get fake action-hero codenames at match start, e.g. `Rex Hardcastle (Bot 1)` — shown on pill labels, revive prompts, downed HUD lines, and Match Stats (seeded so host/clients match).
- Bot AI last-ditch: when out of ranged ammo or critically low HP, bots switch to slot-1 melee (Pistol Whip) and close to fight.

## Milestone v6.5.1.7 changes
- Ritual Site: same four holy relics evenly spaced on the south wall opposite the elevators (Torah, Cross, Rosary, Gita at x = −6 / −2 / 2 / 6), facing into the arena.
- Rosary no longer uses the reference image plate (3D beads + crucifix only).
- HUD shows **SANITY** again next to STAMINA.

## Milestone v6.5.1.6 changes
- Torah pedestal moved right (−4.5 → −3.6) so it no longer clips the left Interfaith wall.

## Milestone v6.5.1.5 changes
- Fourth Interfaith relic: **Rosary** (bead loop + crucifix, reference texture) on the back wall.
- All four relics evenly spaced and centered: Torah −4.5, Cross −2.5, Rosary −0.5, Gita 1.5 (≈1 m clearance from side walls, no clipping).
- Rosary is in `interfaith_relics` with `sanity_restore = 50` like the others.

## Milestone v6.5.1.4 changes
- Shifted all three Interfaith relics right so the Torah pedestal no longer clips into the left wall (Torah −3.2, Cross −0.6, Gita 2.0).

## Milestone v6.5.1.3 changes
- Interfaith cross is now pure 3D wood beams only (no photo plate), ~35% smaller.
- Fixed mirrored INTERFAITH ROOM sign so text reads correctly from inside the room.

## Milestone v6.5.1.2 changes
- Interfaith Room props along the back wall (evenly spaced, navigation clear):
  - Wooden **cross** mounted at eye level (textured from reference art)
  - Stone pedestal with open **Torah** scroll
  - Stone pedestal with **Bhagavad Gita** volume
- Tagged `interfaith_relics` with `sanity_restore = 50` metadata for a future Interact → +50 Sanity feature. Heights kept within crosshair reach.

## Milestone v6.5.1.1 changes
- Fixed client Tasty Cheeseburger pickup: host replicas of clients never drain stamina, so they stayed at 100 and rejected every burger. Host now grants +50 stamina to the owning client via RPC; local/host pickups still apply directly.

## Milestone v6.5.1.0 changes
- Player **stamina** (0–100): drains while sprinting (~15/s), regenerates at 2/s when not sprinting. At 0 you cannot sprint and walk at 80% speed until stamina recovers to 5. HUD shows STAMINA next to health/armor.
- New pickup **Tasty Cheeseburger** (`assets/pickups/tasty_cheeseburger.png`): restores 50 stamina on pickup (Duke/DOOM-style). Spawns occasionally from the wave pickup pool (~10% of successful rolls).

## Milestone v6.5.0.8 changes
- Match stats screen is now a dedicated post-match panel that stays open until the host continues:
  - Host sees **CONTINUE (ENTER)**; clients see a disabled **WAITING FOR HOST…** button.
  - Enter no longer dumps everyone straight back to the lobby while stats are open (that was skipping the panel).
  - Online: only the host builds/broadcasts stats; clients wait for the RPC then show the same table. Host CONTINUE broadcasts return-to-lobby to all peers.
  - Offline/solo still shows the same panel with a local CONTINUE.

## Milestone v6.5.0.7 changes
- Lobby names for multi-client LAN: the host now broadcasts a full `peer_id -> name` roster (`roster_names`) to every client whenever someone joins, leaves, or announces a name. Clients fill Online Teammate slots from that roster so each machine can see every other client's chosen name, not only the host's.
- Match stats foundation: each Player tracks kills, revives performed, accuracy (shots hit/fired), and friendly-fire damage dealt. Kills credit the last player attacker on enemy death; revives credit the reviver; FF accrues when a Player damages another Player.
- Post-match stats screen: on squad wipe the host collects authoritative stats, broadcasts them, and the end panel lists every human and bot before RETURN TO LOBBY. Clients receive the same table via RPC. (High scores / persistent leaderboards deferred to a later milestone.)

## Milestone v6.5.0.6 changes
- Fixed host/client blue capsule lie-down: pose was only updated from client snapshot `apply_network_state`. Host applies downed/death on remote replicas via `apply_damage` / `_die` / `revive`, which never called the pose helper. Those paths now update the capsule, and the remote avatar also listens to `downed` / `revived` / `died` signals (same pattern as bots). Capsule rests on its side near the floor when downed or dead.

## Milestone v6.5.0.5 changes
- Item scarcity: kept the expanded pickup point set from v6.5.0.4, but cut `pickup_base_chance` from 0.95 to 0.33 (~65% fewer rolls succeeding).
- Player name labels: ~60% smaller (font 17 / pixel 0.0048), depth-tested like bot labels so walls and floors occlude them.
- Downed / revive copy uses real player names (`REVIVING Alice`, `Alice down.`) instead of always saying Bot. Multiple downed humans each get a line; any number of downed bots collapses to a single `Bot Down` line.
- Host and client remote blue capsules now lie horizontally when downed/dead, matching bot pose.
- Client enemy attack animation: host snapshots now carry an `attacking` flag; replicas play the attack clip (and attack SFX) instead of only walk/idle.

## Milestone v6.5.0.4 changes
- LAN player names: the name entered at startup is shown as a billboard Label3D above each remote player's blue capsule avatar. Names are resolved from the host/client name exchange and also carried in world snapshots so every machine sees the same labels.
- Client damage flash: clients now get the same red edge vignette when health or armor drops via host snapshots (enemy damage and friendly fire). Previously only the host machine flashed because `apply_damage` ran only on the host authority copy.
- More item pickup spawn points on both maps, spread into the ends of Facility departmental hallways/rooms on Floor 1 and Floor 2, plus extra atrium and Ritual Site points, to improve high-wave survivability.
- Shotgun shell pickups can appear from wave 1 (no longer gated to wave 4+).

## Milestone v6.5.0.3 changes
- A name is entered once before the lobby. It is kept for the rest of the session, including after returning from a match. Restart the game to change it.
- The local name starts on slot 1 as `HOST: name`. Pressing JOIN moves that name onto the first Online Teammate slot (creating one from an empty slot if needed).
- After the client connects, the host's name is shown in the host slot on the client's lobby, and the client's name is shown in the host's first online-teammate slot.
- Returning to the lobby keeps the join IP, both player names, the bot slots, the map, and the starting wave.

## Milestone v6.5.0.2 changes
- Xbox controller support on the standard XInput / SDL gamecontroller layout (same button order DuckStation and PCSX2 use): left stick move, right stick look, RT or RB fire, LT or left-stick click sprint, A jump, B reload, X interact, D-pad weapon slots, Menu/Start pauses.
- Mouse and keyboard stay bound and are the default. Either device can play.
- Lobby shows a line when a controller is connected, and when it is not.
- If the pad disconnects during a match, the Esc pause menu opens and control falls back to mouse and keyboard.

## Milestone v6.5.0.1 changes
- Restored `RosterConfig.online_mode`. It was dropped when map selection was added, which made the lobby fail to load (`Invalid assignment of property 'online_mode'`).

## Milestone v6.5.0 changes
- Two maps, chosen in the lobby with an overhead preview above each button:
  - **The Facility** — the current two-floor containment building (6.4.9.2 layout).
  - **The Ritual Site** — a large boxed arena with a standing-stone circle and an elevator bank on the north wall. The earlier square-arena source was no longer in the project, so this map is a rebuilt version of that layout using the same elevator doors, spawn points, and navmesh bake.
- Local network play starts only when every connected machine has the **same map** and the **same roster** (one Host, the same bot slots, the same online-teammate slots). The host's starting wave is the one used. A mismatch blocks START ONLINE MATCH and explains why.
- Carries forward lobby UI tones and join-IP restore from v6.4.9.2.

## Milestone v6.4.9.2 changes
- Lobby UI now plays short electronic / spy-device button tones (MGS-style) on slot cycles, Host/Join, and Enter Facility / Start Online Match. All roster text and options are unchanged.
- After a local online match that had a remote client, returning to the lobby restores the last join IP into the Host IP address field so you do not retype it every test. Bot-only local matches do not enable this restore.
- New SFX: `audio/sfx/ui_confirm.wav`, `ui_tick.wav`, `ui_network.wav`, `ui_start.wav`, `ui_hover.wav`.
- Carries forward v6.4.9.1 control-room / Demolition clearance and elevator work.

## Milestone v6.4.9.1 changes
- The Demolition / Security / Armory wing (was at 28°) had room and corridor walls cutting through the control / observation room, blocking normal access to the purge button. That wing is moved to **42°**; Internal Logistics to **58°** and Psychology to **72°** so spacing stays clean. Control room is no longer walled off by Demolition geometry.
- Runtime navmesh bake picks up the new layout automatically (same collider-source path as before).
- Carries forward all v6.4.9 elevator / glass / doorframe fixes.

## Milestone v6.4.9 changes
- Removed the leftmost elevator bay (former x=-5.2) that clipped into the west wall and trapped spawners. Four elevators remain: x = -2.6, 0.0, 2.6, 5.2, each with an interior spawn point.
- Control / observation room fixes:
  - Proper **doorframe** (lintel + jambs) on the shared east wall for normal entry/exit
  - Connecting floor strip through the doorway so the navmesh bridges elevator hall and control room
  - **Glass window now has collision** (no longer jump-throughable); breakable glass can replace it later
  - Removed the internal dividing wall / sill barrier that blocked the path to the purge button — room interior is open from doorway to button
  - Purge button slightly repositioned for a clear walk path and glass visibility
- Navigation is still baked at runtime from all static colliders (cabin floors, room floors, doorway strip, glass). Pathfinding reaches into the four remaining elevators and through the control-room doorway.
- Carries forward v6.4.8 elevator door timing (chime → delay → doors open) and the full PSX enemy set.

## Milestone v6.4.8 changes
- Rebuilt the Floor 2 Zoology / Elevator room with proper floor-level elevator bays (no more ceiling-high decorative boxes).
- Five elevator cabins along the north wall, each with sliding half-doors, door frames, cabin floor, and interior walls.
- Wave spawn points (type 3) now sit **inside** the elevator cabins. Enemies appear behind the doors and walk out into the room.
- Elevator doors open on a timed sequence with the wave chime: chime plays → short delay (`door_open_delay` ≈ 0.9 s) → doors open → first enemy spawns at `chime_lead_time` (1.5 s). Doors can close and reopen multiple times during a wave for atmosphere, and close again on intermission.
- New `FacilityElevator` script (`scripts/core/elevator.gd`) drives door tweens; Director opens/closes all elevators in the `facility_elevators` group.
- Added the purge / observation side-room on the east side of the elevator room (the glass-windowed room Marty and Dana hide in). Includes:
  - Large alpha glass window looking into the elevator hall
  - Display-only red **PURGE** button on a pedestal (non-interactive; the purge is already active)
  - Clipboards and post-it notes on the walls (facility staff workspace)
  - Simple desk/console and “CONTROL / OBSERVATION” signage
- Cabin floors are navigation-mesh sources so pathfinding reaches into the elevators; doors are visual only (no collision) so agents can exit once the doors have opened.
- Player elevator travel (up to cabin/forest, down to zoology cubes) is reserved for a later milestone.
- Carries forward the full PSX Horror Monsters enemy set and v6.4.7 combat/multiplayer behaviour.
