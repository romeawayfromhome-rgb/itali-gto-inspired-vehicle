# Itali GTO-inspired vehicle — CONCEPT

**Concept/design doc only — not a working mod.** Vehicle registration is blocked (no public way to register a new vehicle); clean-room original spec inside.
**Author / vision:** Legendary Godking · **Conductor / executor:** Clifford

Original code/docs only. No Rockstar assets, no extracted game scripts or files, no binaries. GPL-3.0.

---

# Itali GTO-inspired original vehicle — research + spec draft

Date: 2026-12-07. Separate mod from the weapon-wheel / interior-run plugin
(`../weapon-wheel-interior-run/`). Keep the two mods in their own folders.

## Hard boundary

No extraction, conversion, or redistribution of the GTA 5 Itali GTO model,
textures, audio, handling files, or any other Rockstar asset. Rockstar's
September 2026 Mod Guidelines ban moving content between its games, and the
user's modding roadmap bans asset extraction/distribution. The lawful path is
a clean-room original vehicle inspired by the Itali GTO, with an original
model, original textures, and original handling data — the same parody-vehicle
approach used in the city renderer (original vehicles inspired by real-world
archetypes, no copied designs, no licensed badges).

## 1. Headline finding: the Itali GTO is already in GTA 6

A literal port from GTA 5 is not only out of scope — it is unnecessary.
Five independent sources list the Grotti Itali GTO as a returning vehicle in
GTA 6's Sports class:

- libertycity.net GTA 6 vehicle list — Sports class includes
  "Grotti Itali GTO (Ferrari 812 Superfast)"; the in-game Progress Database
  lists 557 vehicles (277 base models + 280 special Standout Vehicles).
- GTA Wiki, "Vehicles in Grand Theft Auto VI" — returning Sports list
  includes Itali GTO.
- thebuffalofanatics.com GTA 6 cars list — "Grotti Itali GTO | Sports |
  Trailer footage".
- gtadb.io, "Itali GTO: GTA V vs GTA VI" — describes the GTA VI version as
  the same front-engined grand tourer carried over from GTA Online's Arena
  War update.
- leonidacrews.com vehicle list — "Itali GTO — Grotti · Sports · based on
  the Ferrari 812 Superfast".

So the work splits into two paths:

- **Path A — drive the existing GTA 6 Itali GTO now.** No mod build needed;
  spawn it in-game (see section 4). This is the fastest way for Legendary
  to drive his favorite car in GTA 6.
- **Path B — build the clean-room original grand tourer.** A distinct new
  vehicle inspired by the same archetype. This is the real mod, and it is
  currently blocked on vehicle registration (see section 6).

## 2. Pipeline for adding an original vehicle (as far as it is known)

GTA 6 runs on RAGE 9. The pipeline below is assembled from the GTA V
add-on pattern (proven for over a decade) plus what is confirmed for GTA 6.
Anything marked UNPROVEN has no public demonstration as of 2026-12-07.

### Stage 1 — Author the original model and textures
- Original 3D model in Blender (or equivalent): body, interior, wheels,
  doors/hood/trunk as separate movable parts, LOD levels, and a collision
  mesh (the invisible shell that decides contact in driving and crashes).
- Original textures (paint, interior, details) authored in Photoshop /
  GIMP / Substance Painter, exported as DDS.
- Status: authoring tools exist. **UNPROVEN:** no public RAGE 9 vehicle
  exporter. ZModeler 3 covers GTA V's .yft format; no confirmed equivalent
  exports a GTA 6 vehicle model yet. Converters read GTA 6 models out
  (6to5m exports drawables/fragments to OBJ/GLB), but the write path for
  GTA 6 vehicle models has not been demonstrated.

### Stage 2 — Handling and vehicle metadata
- GTA V pattern: `vehicles.meta` (the car itself), `handling.meta` (mass,
  engine power, top speed, gears, braking, traction, suspension),
  `carvariations.meta` (colours, modkit, lights), `carcols.meta`
  (modkit/tuning parts), all keyed by matching model/handling names.
- **UNPROVEN for GTA 6:** the RAGE 9 equivalent of these meta files is not
  publicly documented. Read-side tools exist (6to5m extracts "vehicles and
  handling data" from GTA 6), but no public guide shows authoring a new
  GTA 6 vehicle entry, and no public add-on vehicle has been built and
  loaded.

### Stage 3 — Package into the game archives
- `vicerpf` v0.2.1 (Ethan Aldrich) is the OpenIV-style tool for GTA 6
  RPF9 archives: extract, mount, repack, convert. Usage:
  `vicerpf extract data.rpf -o out -r`. Every archive opens and verifies
  (as of 2026-12-02). It reads decryption keys at runtime from your own
  copy of the executable; it ships no key.
- **UNPROVEN:** repacking a *modified* archive containing a new vehicle
  and having the game accept it under VIctory. No public demonstration.
  Whether GTA 6 / the layer verifies archive signatures on load is
  unknown — this is the step most likely to fail first.

### Stage 4 — Spawn and drive it
- Solved for models the game already knows (see section 4). A new model
  still needs its 64-bit model key registered with the game before
  `spawnVehicle` can use it — that registration step is the blocker
  (section 6).

### Stage 5 — Distribute
- `gta6mods.sh` hosts GTA VI mods that run on ViceHook, each checked
  against the game build. Uploads are invite-only. Distribution is
  original files only: model, textures, metadata, plugin — never Rockstar
  assets.

## 3. Spawning — what works today

### ViceHook (0x000NULL/vicehook, v0.3.2, 2026-12-05)
- Script hook + .asi plugin loader + trainer (ViceMenu) for GTA VI story
  mode under VIctory. Xbox Series build v1.0.2.1
  (`game_scarlett_master.exe`, PE timestamp 1794606036). Offline story
  mode only. Install: copy `ViceHook.dll` + `.asi` plugins into
  `%LOCALAPPDATA%\victory\mods`; press F4 in game.
- GTA VI creates entities through async natives: `VI_CREATE_PED_ASYNC`,
  `VI_CREATE_VEHICLE_ASYNC`, `VI_CREATE_OBJECT_ASYNC`. Each returns a
  task object, not an entity; the entity appears when the task completes a
  frame or two later. Task type hashes (same in every program): vehicles
  `0xB160382E3F59FF92`, objects `0x5A67CA801EB43EC7`, peds
  `0x50C400F33D4A0D55`.
- SDK (v0.3.0+) exposes `spawnObject`, `spawnVehicle`, `spawnPed`, taking
  **64-bit model keys**. Each waits a few frames, so call it from a script
  fiber. No `REQUEST_MODEL` step is needed. Console command:
  `spawn vehicle KEY` puts one 3 m in front of the player;
  `GET_ENTITY_MODEL veh` returns the model key of a vehicle to try.
- Natives are bound by 64-bit handler id (6,820 of 6,829 found on
  1.0.2.1); about 4,700 natives still have no name. Entities are 16-byte
  references, not GTA V's int handles. Headings are radians. Full
  research log: `docs/SPAWNING.md` in the vicehook repo.

### VIper (viper-community/viper)
- Rust modding framework for GTA VI: one `viper.exe`, includes AnyXboxX's
  build of VIctory. Mods are small Rust crates built as DLLs in a `/mods`
  folder. Hotkeys: F4 trainer menu, F5 spawn vehicle. API includes
  `find_vehicle_models("Banshee")` and `spawn_vehicle(...)` — spawn by
  the name the game shows. Settings in `viper.toml`. A coding-agent skill
  documents the API at `.agents/skills/viper-modding/SKILL.md`.
- Note: VIper patches the game's .exe to enable mods. That is a different
  mechanism from ViceHook's loader; flag it when choosing a host.

### ScriptHook VI (modpapi/scripthook-vi)
- C ABI, typed NativeDB, mod-menu toolkit. Pre-alpha (status 2026-12-02).
  Same target: Xbox exe 1.0.2.1 under a VIctory-based layer. Alternative
  host if ViceHook does not fit.

## 4. Path A — drive the existing GTA 6 Itali GTO now

1. In game, find an Itali GTO in traffic or a dealership, then use the
   ViceHook console: `GET_ENTITY_MODEL veh` to get its 64-bit model key.
   (Key not published in any source read for this research — it has to be
   read live from the game.)
2. After that, `spawn vehicle <KEY>` spawns one 3 m in front of the
   player, or a plugin can call SDK `spawnVehicle(key)` from a fiber.
3. VIper alternative: F5 spawn vehicle, search by name "Itali GTO"
   (`find_vehicle_models`).

## 5. Vehicle spec draft — clean-room original (Path B)

Working name (proposed, Legendary picks the final): **Veleno GT**.
Do not reuse Rockstar's "Itali GTO" name, badges, or design. Manufacturer
in-fiction: Grotti (the GTA fictional brand), as a distinct new model.

### Identity
- Class: Sports (GTA 6 class system; GTA 6 shows 0–10 ratings in the
  WAiNK app rather than GTA V's 0–100 bars — mapping between the scales
  is unconfirmed).
- Body: 2-door front-engined grand-tourer coupe. Archetype: Ferrari 812
  Superfast — long bonnet, cab-rearward stance, fastback rear. Original
  surfacing only; no copied panels, no Ferrari badges, no copied Grotti
  badges from GTA 5.
- Seats: 2. Drivetrain: AWD. Gears: 6. Target mass: ~1,520 kg.

### Performance targets (referenced against verified GTA 5 Itali GTO data)
All GTA 5 figures below are verified from multiple public sources
(GTABase, GTA BOOM, GTA Boss, Broughy1322 tests). They are targets for
the new car's feel, not measurements of a GTA 6 car.

| Item | GTA 5 Itali GTO (reference) | Target for Veleno GT |
|---|---|---|
| Tested top speed | 128 mph / 206 km/h (Broughy1322, fully upgraded) | ~128 mph / ~206 km/h |
| Lap time (test track) | 0:59.359 (Broughy1322) | comparable, front of Sports class |
| Rockstar bars (0–100) | Speed 86.49, Acceleration 100.00, Braking 36.67, Handling 79.39 | Acceleration maxed, grip very high, braking strong |
| Handling file values | Top-speed coeff 161.2, drive force 0.4, traction 2.62, brake 1.1, drag 10.427, mass 1,520 kg | Same ballpark, tuned from scratch for RAGE 9 |
| Rank | #5 of 107 in Sports, #28 of 768 overall (tested) | Aim for the same neighborhood |

- Character: maximum acceleration, very high cornering grip and
  stability, strong braking. A front-engined GT that launches hard and
  holds the road — not a drifty car, not a top-speed-only car.
- Dimensions: exact length/width/height/wheelbase are TBD during
  modeling from the 812 Superfast archetype proportions. Do not invent
  numbers here; measure from reference during authoring.

### Assets to author (original work only)
1. 3D model + LODs + bone hierarchy (doors, hood, trunk, wheels,
   steering) + collision mesh.
2. Texture dictionary: paint, interior, trim, lights, wheels.
3. Handling config (RAGE 9 equivalent of `handling.meta` — format TBD,
   see blocker 2).
4. Vehicle metadata entry (RAGE 9 equivalent of `vehicles.meta` +
   `carvariations.meta` — format TBD).
5. Audio: placeholder TBD. Cannot reuse Rockstar audio. Options to
   investigate: reference an existing GTA 6 engine sound through metadata
   (if the format allows it), or ship with a placeholder and add original
   audio later. Do not ship the GTA 5 Itali GTO sound.
6. Spawn name: short, distinct, 11 characters max per the GTA V
   convention (unconfirmed whether GTA 6 keeps that limit).

## 6. Blockers

1. **No public way to register a new vehicle model + definition in
   GTA 6.** Spawning works, but only for models the game already knows.
   No "register new model" native has been found in ViceHook's NativeDB,
   and no public add-on vehicle has been demonstrated. This is the main
   blocker. Unblocks if: a vehicle-registration native surfaces in the
   NativeDB, or a repacked RPF9 with a new vehicle entry is shown loading
   in-game.
2. **GTA 6 vehicle metadata format is undocumented.** The RAGE 9
   equivalent of `vehicles.meta` / `handling.meta` has no public spec.
   Read-side extraction exists (6to5m pulls vehicles and handling data
   out of GTA 6); the write/authoring side does not.
3. **No public RAGE 9 vehicle model exporter.** ZModeler 3 covers GTA V
   .yft; nothing confirmed exports a GTA 6 vehicle model with bones,
   LODs, and collision.
4. **Repacked-archive acceptance is unproven.** vicerpf can repack RPF9,
   but whether the game under VIctory loads a modified archive is
   unknown.
5. **Itali GTO model key is unpublished.** Needed for Path A spawning;
   read it live in-game with `GET_ENTITY_MODEL veh`.

## 7. Recommended order

1. Path A first: spawn and drive the existing GTA 6 Itali GTO via
   ViceHook console or VIper. Zero build work, confirms the spawn path.
2. Meanwhile, watch for blocker 1: a vehicle-registration native or a
   demonstrated add-on vehicle in the ViceHook / VIper / vicerpf
   communities.
3. Author the original model and textures in parallel (Stage 1) — that
   work is useful regardless of blockers and is fully in the clean-room
   lane.
4. Do not start archive repacking or metadata authoring until blocker 1
   or 2 clears; otherwise the work has nowhere to load.

## Sources (verbatim URLs from research)

- https://projects.ethanaldrich.net/vicehook/README.html
- https://projects.ethanaldrich.net/vicehook/NATIVES.txt
- https://github.com/0x000NULL/vicehook
- https://github.com/viper-community/viper
- https://github.com/modpapi/scripthook-vi
- https://projects.ethanaldrich.net/ (vicerpf v0.2.1 listing)
- https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering
- https://www.gtabase.com/grand-theft-auto-v/vehicles/itali-gto
- https://www.gtaboom.com/vehicles/itali-gto-fbba
- https://gtadb.io/tools/compare/vehicles?items=gta-5/online/itali-gto,gta-6/itali-gto
- https://www.gta5rides.com/land-vehicles/itali-gto.cfm
- https://www.gtaboss.gg/gta-5-online/vehicles/grotti-itali-gto
- https://libertycity.net/guides/gta-6/9981-gta-6-cars-list-all-confirmed-vehicles.html
- https://gta.fandom.com/wiki/Vehicles_in_GTA_VI?file=GauntletInterceptor-GTAVI-Trailer1.png
- https://thebuffalofanatics.com/gta-6-cars/
- https://leonidacrews.com/vehicles
- https://gt6mods.com/guide/gta-6-car-mods/
- https://skillget.dev/listings/designwithtommy-6to5m
