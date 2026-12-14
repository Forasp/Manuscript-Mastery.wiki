# Engine Design

**Bliss** is a lightweight browser-based game engine written in C++20 and compiled to WebAssembly, with a thin JavaScript shell and a WebGPU renderer. Manuscript Mastery is built on it. This page states the engine's design rules as they stand. The engine carries no game: nothing in engine code, tools or docs names a game's nouns, and a game exists in a scene only because objects there carry its components. How Manuscript Mastery builds its rooms and doors on the engine is on the Rooms page, under [How the game uses the engine](Rooms#how-the-game-uses-the-engine).

## 1. Design philosophy

1. **Budgets before features.** Every subsystem has a memory, frame-time and bandwidth budget. A feature that cannot state its budget is not built.
2. **Only what nearly any game needs.** The engine earns a subsystem only when a concrete need demands it. The test is "would a different game want this?". Movement feel, combat, economy and menus are game code.
3. **Determinism is a load-bearing wall.** Lockstep networking means the simulation must be bit-identical on every machine. It constrains math, containers, iteration order and random numbers throughout the sim core.
4. **The game is an editor project.** Anything a designer, artist or programmer needs to repeat or modify must be possible in the editor. Content produced by a one-off generator script is a side channel.

## 2. Architecture

```
Browser tab
  JS shell (thin)                    C++ -> WASM core
   bootstrap, loader                  SIM (deterministic, fixed-point)
   input capture                       objects, components, managers,
   WebGPU / WebGL2                     physics, regions
   WebRTC / WebSocket                 PRESENTATION (not deterministic)
   audio (WebAudio)                    interpolation, fx, culling,
   file / asset fetch                  render-list build
                                      CORE: heaps, event bus, scene graph,
                                       asset registry
```

**The sim/presentation split is the deepest line in the engine.** The simulation is fixed-timestep, fixed-point and deterministic. The presentation layer (rendering, interpolation, particles, camera, UI, audio) runs at display rate, uses floats freely, and may differ between machines. Nothing in presentation may write back into simulation state.

The JS shell owns only what the browser must own (DOM, GPU context, sockets, input events, audio) and exchanges batched, binary data with the core: input commands in; draw lists, audio triggers and UI events out. No chatty per-object calls and no string traffic at run time.

**Language rules.** No exceptions, no RTTI, and no standard-library containers in the sim hot path. Engine containers (`FixedVector`, `Pool`, `HashMap`) sit on the engine's heaps. Game logic is C++ components compiled with the game; a script is a component that registers itself at static-initialisation time. Dynamic linking is rejected.

### Memory

WebAssembly memory is capped at **2 GB**, which keeps every pointer under 2^31: an optimisation as well as a limit. Allocation goes through five named heaps, each with an allocator matched to its lifetime: Persistent (bump), Sim (fixed-size pools), Asset (handle-indirected, evictable), Frame (double-buffered bump, reset each frame) and Debug (editor only). A project sets its own sizes and pool caps in `project.json`.

- Raw `malloc` is banned in engine code. The sim heap uses pools exclusively so iteration order is deterministic and allocation is O(1).
- Assets are referenced by 32-bit handles (index plus generation), never raw pointers.
- Every heap tracks a high-water mark; exceeding a budget is a loud error in development builds.
- GPU, JS and audio memory sit outside the 2 GB and are budgeted separately.
- The release plan sizes the sim heap to what residency keeps live (see Residency); the working target for the whole page is about 4 GB machines and integrated GPUs, a target rather than a hard limit.

### Scenes, objects and components

- **A scene is its root.** Every object is the same thing: a parent, an ordered child list, a transform, an active flag and a name. There are no object kinds. A camera is an object with a `Camera` component; a prop has a `MeshRenderer` and a `Collider`. Behaviour comes entirely from what is attached.
- Hierarchy is free-form; active state is hierarchical; transforms are uniform-scale only. Depth-first order is *the* iteration and serialisation order.
- **Components** are the machinery only: the engine registers its built-ins, then the UI types, then the presentation types, then the game's own, in that fixed registration order (part of the serialised contract; new types are always appended). Fields are `i32`: milli-quantised numbers, string-table indices, or entity ids. A component's leading field block is the authored, inspected and serialised data; what follows is runtime state.
- **Authored versus runtime.** The inspector edits only the authored half. A script writes the runtime copy (for example a tint) and never the authored field.
- **Managers, not engine code.** A batch system is a script component on an ordinary object; with no manager object in a scene, the system simply does not run.
- **Prefabs** are ordinary objects (usually under an inactive container) that something references and deep-copies at run time.
- **Scenes are the unit of content.** Menus and levels are individual scenes; a game changes scene by requesting a load. Scenes are additive: a base scene plus any number loaded beside it. State that must outlive a screen lives in an always-loaded manager scene.

### Formats

Human-readable for authoring, binary for run time, plus one snapshot format.

- `.bscene` (XML, format 3): diff-able scene source. `.bcol`: a reusable sub-scene.
- `.bsb`: the compiled portable runtime scene, loaded in one validated pass; unknown component types are skipped by length.
- `.bmesh`: runtime mesh compiled from glTF (optionally skeleton, clips, sockets and collision proxies; levels of detail named `<mesh>_LOD<n>`). `.bmat`: a material for the advanced lighting model.
- **Snapshot:** an exact machine copy of a running process, same build only, for debugging, tests and late join. **It is not a save.**

### The event bus and the UI

- One engine-wide pub/sub with typed channels and queued delivery (no synchronous dispatch). A **sim bus** (deterministic, part of the hash) and an **app bus** (UI, audio, editor).
- **BlissUI.** The interface is ordinary scene objects carrying UI components (`Canvas`, `RectTransform`, `UiImage`, `UiText`, `UiButton`, `UiInput`, `UiTextArea`, `UiScroll`, `UiRichText`, `UiTextStyle`). UI is presentation: no UI component is hashed. UI objects allocate from a reserved band at the top of the entity pool, so one player opening a panel never shifts the ids a later simulation spawn takes on another peer. Pointer input is offered to the UI first; the world sees only what the UI declines. Menus navigate by pad or arrow keys using spatial navigation.

## 3. Determinism and lockstep

1. **Fixed timestep.** The tick rate is a project setting (`sim_hz`, 1 to 240 Hz). Presentation interpolates between the last two sim states.
2. **Fixed-point math** (fp32.32) for every simulation quantity. Floats appear only in presentation, across one named bridge. Angles use a checked-in sine table; square roots are integer.
3. **Seeded PRNG per subsystem** (PCG32). A new random roll in one system never perturbs another.
4. **Deterministic ordering.** Objects iterate in depth-first order; component instances in attach order; types in registration order; multi-peer inputs merge in player order. No hash map, address or float decides an order.
5. **State hashing.** Every tick the sim folds its state into an FNV hash (mover and camera transforms, effective-active flags, the full state bytes of every hashed component, and the tick). Peers exchange it; a divergence is detected within seconds with a tick number to bisect. A hashed component may carry a **presentation tail** (a camera's lens, say) that is saved but not hashed, if it is something two peers may legitimately disagree about.
6. **New types cannot move an old hash:** types added after a game ships are hashed only if present.
7. **A save is the initial state plus changes; replays are the command log.** Anything a game rule needs must be quantised into a command first. A pick, light or animation, which depend on one peer's camera and float state, are never simulation.
8. **Game commands.** An engine command type carries a game opcode, an entity and four integers, opaque to the engine and serialised on the wire like movement. Sim-internal changes (AI) are not commands.

### Smooth rendering between ticks

Meshes blend by instance; sprites, lights, emitters and decals through a per-entity pose cache; anything else asked about (such as a first-person body that draws nothing) is tracked and blended too. A pose changed since the tick, or a teleport or leap over 3 m, starts its blend where it landed. The local player is **predicted**: the camera and body respond on the input frame and reconcile to the simulation. Both are presentation only.

### Lockstep sessions

- A transport interface with a loopback implementation (solo) and a WebRTC data-channel implementation (reliable, ordered); the sim sees only the interface. Signalling for LAN play is a small standard-library server.
- Input delay is a fixed project setting in ticks (default 2, range 1 to 6).
- **Drop-in.** The host's running game is the game; slot 0 is the host, up to three joiners take slots 1 to 3. Membership is a command at an agreed tick, so every peer spawns and removes bodies in the same tick. A joiner receives an exact snapshot (packed, and as a delta against the scene as built) plus the command stream after it, replays silently, and is then admitted. A star topology with the host relaying lets the host speak for a departed peer. Six seconds of silence is a departure. A resync is the same package again.
- **Session rules.** The save is the host's; joiner file writes are refused. A pause holds only alone. No host migration. Sessions run on a local network for now, through the LAN signalling server.
- A scene change ends a session; a scene change asked from inside a tick is deterministic because the engine holds each peer's next tick until its shell has performed it.

## 4. Regions: only occupied space simulates and renders

One scene can hold many separate, distant spaces. The engine lets only the occupied ones run.

- A `Region` component marks a subtree of the scene as one region, with an occupancy box in its own frame. A `RegionOccupant` (typically a player's avatar) keeps a region awake while it is inside. A region can also be held awake or dormant by game code. A scene with no regions behaves as if they did not exist.
- A dormant region is out of the world: no physics, no component ticks, and every presentation list drops it (meshes, lights before the light budget, particles, decals, audio).
- **Dormant means time stopped, not inactive.** A frozen region forgets nothing; waking resumes bit-exactly. Which regions are awake is simulation state, decided once a tick at the **region boundary** (after commands and before physics) and announced on the sim bus.
- **A dormant region costs nothing per object per tick.** The tick hash folds a sleeping region once, as a digest; transform writes mark objects so sealed subtrees are skipped; instance lists track only awake objects.

### Moving between regions

- **`world_teleport`** moves an object and its subtree to a world pose under a new parent in one step. It is a deterministic teleport, never a sweep: velocity turns with the change of orientation (or is zeroed), a held object's hold goes with it, and the drawn pose snaps rather than sliding across the scene.
- **Linked transitions.** A `Portal` component pairs an entry point with its destination (and can be disabled). Traversing it, from a tick or as a queued engine command (which brings up to six carried objects along), places the body a set distance in front of the destination, turned to the destination's facing; carried objects keep their pose relative to it. An object that belongs to one region is re-parented into the region it arrives in, so it sleeps with its new region. Regions never touch: no body or contact spans two of them.
- **Followers.** A `Follower` component brings a companion object through every transition its leader takes, placed at an offset beside the leader's arrival. How it moves between transitions is game code.

## 5. Residency

Physics and textures are resident only where they are used.

**Physics residency** (a project setting, `residency` in `project.json`). A region keeps its physics resident while an occupant is in it. When the last occupant leaves, the region goes dormant; after a grace period (`grace_ticks`, default 90) its physics state is stored out of the simulation heap; when an occupant enters, it is loaded back at the region boundary before physics runs. A return inside the grace causes neither a store nor a reload. With residency on, a scene load attaches physics only for the regions that start occupied.

- The pools are sized for the resident set: in the steady state, one region per player, plus a region inside its grace.
- Every decision is made from simulation state only (occupancy, grace counters), never memory pressure or frame time, so every peer stores and loads the same regions on the same tick.
- A store is canonical bytes (sorted entries, versioned) with a digest that is the same whether a region's physics is live or stored. An object that moves into a stored region joins its record.
- Records travel with saves, snapshots and join packages; stored regions stay stored on load.
- A load that does not fit first stores regions still in their grace; if it still does not fit, it is refused whole on every peer and retried. The caps are meant to make that unreachable.
- On the web, stored bytes live outside the wasm heap.

**Texture residency.** Textures stream per region: the regions being drawn and the regions one `Portal` away first (a game with its own transitions names the regions to prefetch), unused materials released after a delay. One bounded fetch queue (6 in flight) serves images. **Distance-based mip residency**: a material whose nearest use is far keeps only lower mip levels (the full chain within about 9 m, 512 texels to about 21 m, 256 beyond); tiers upgrade early and downgrade late so nothing pops or blurs on approach. Normal and ORM maps get their own distance tiers. There is **no per-region cap**: one total byte budget covers everything resident at once, enforced by releasing unused materials first and stepping down the farthest. Half-size normal and ORM maps and a common-size 512 class are on by default. No lossy texture compression (such as block compression) is used without a deliberate decision.

## 6. Rendering on WebGPU

- **WebGPU first, WebGL2 as fallback**, behind the same binary draw-list contract: C++ emits sorted draw lists and instance buffers; JavaScript walks them blind. A shared renderer means the editor and a built game cannot light a scene differently. WebGL2 draws only the simple lighting model.
- **Instancing everywhere**; culling per instance per pass on the CPU; screen-size culling; meshes swap levels of detail by screen coverage. Budget: at most 300 draw calls per frame, about 2 ms of JS submit time at 1080p.
- **Conventions.** The view-projection matrix is OpenGL-convention; the WebGPU shader remaps depth to 0..w. Camera clip planes are the project's. Each client renders exactly one camera, chosen per player; the lens is presentation and outside the hash. Only one view is rendered per frame.

### Lighting models

A project chooses one in `project.json` (`lighting_model`), with its shadow and streaming budgets in a `lighting` block.

- ***Simple***: one sun with Lambert and rim lighting, the mesh's own texture, tint and bloom.
- ***Advanced*** (WebGPU only): point and spot lights with clustered shading (up to 256 lights a frame after culling), three sun cascades, cube shadows for a budgeted number of the nearest shadowed lights (each redrawn only when something in its reach changes), light flicker, emissive, exponential fog, a hemisphere ambient with bounce fill, sun shafts and volumetric spot-light beams.
- **The advanced frame:** shadows, light clustering, an optional depth prepass and half-resolution ambient occlusion, the 4x MSAA scene pass into a floating-point target, shaft and beam passes at half resolution, then post (bloom, exposure, a filmic tone curve, sRGB out).
- **Shading is artist-bounded rather than physically exact:** wrapped diffuse, a modest GGX specular lobe, and a light falloff that reaches exactly zero at the light's range. Metals reflect the ambient; specular anti-aliasing widens roughness where a surface turns faster than a pixel can show.
- **Screen-space ambient occlusion** (a quality setting) darkens the ambient only, never direct light or emissive, with a floor so it never goes fully black. Skinned meshes are drawn into the depth prepass.

### Materials

- **`.bmat` materials** (advanced model) carry base colour, normal, ORM (occlusion, roughness, metal) and emissive maps, plus optional sheen and clearcoat lobes, texture addressing and per-material shadow casting.
- **Variants, atlases and material regions** let many looks share one draw: layer variants, atlases of up to 1,024 variants in one material, and up to three looks on one mesh.
- **Glass:** a material with opacity under 1 is drawn last, blended and sorted far to near; clear glass casts no shadow.
- Meshes may be scaled per axis.

### Atmosphere, effects and grading

- **The day:** `Atmosphere` and `AtmosphereKey` components drive sun, sky, ambient and fog by time of day and season.
- **Particles and decals:** a GPU-simulated `ParticleEmitter` pool and projected `Decal`s, both presentation. The editor ships a few ready-made emitter and decal presets.
- **Per-region grading:** a `RoomMood` component grades the lighting without replacing it (tint, strength, exposure, an ambient floor, optional fog), chosen by the region the camera is in, with an optional scene-wide default.
- **Auto-exposure** is metered on the GPU with a percentile window and partial adaptation, so authored grades still read.
- **Moments:** a full-screen grade eased in and out, and a lamp wave that puts lights out in a scheduled order. Neither needs a new pass, and the wave's schedule is a pure function the simulation can follow.

### Streaming, hitches and quality

- **No one-time hitches:** every pipeline compiles asynchronously at device start; until all are in, the frame draws the simple model. Texture uploads are budgeted jobs (about 3 ms a frame); shadow redraws are capped per frame.
- **Skinning** runs on the GPU from a joint palette; animation and attachment to sockets are presentation.
- Texture streaming and mip residency are described under Residency above.
- **Graphics quality.** The project declares the best look; the player's machine trims it. Four presets trade render scale, shadow lights, shadow resolution, shaft steps, particle density, frame cap, shading and SSAO. Presets keep the project's lighting model. The page picks a preset from what it can see (no WebGPU, a software adapter, a phone or 2 GB: Low; integrated GPU or 4 cores or fewer: Medium; otherwise High; Ultra is never guessed), then benchmarks once and steps down only if frames are long and the GPU is the bound. It never steps up. The lighting tier is the engine's choice, not a player option; render scale and frame cap are the player's. A frame cap skips animation frames, never ticks, so a 30 fps and a 144 fps player run the same game.

## 7. Physics

Two physics models, chosen per project (`physics_model`): *simple* (positional response) and *advanced*. The advanced solver is scene-free, fixed-point, substepped extended position-based dynamics with a sweep-and-prune broad phase, union-find islands and island sleeping.

- Nothing of the solver survives a tick: poses live in transforms, and velocity, sleep state, hold target and touching memory in serialised components, so snapshots and saves resume hash-exact even mid-settle.
- **Contacts outrank a hold:** a held object's hold is a soft, force-capped spring solved before contacts, so a carried object is stopped by a wall and never ends a substep inside one.
- A body can be frozen in place: collidable but not movable (frozen and thawed individually). No continuous collision detection: game code caps throw speed. Convex hulls are supported.
- **Queries** (raycast, sweep, overlap) are fixed-point simulation and honour layers; the float raycast is for picking only.
- The solver is sized for what is **awake**, not the scene. Past a budget the gather stops in attach order so every peer leaves out the same bodies. A settle budget caps how many bodies settle in one tick.
- Measured design point: 32 regions of about 625 small bodies each (20,000 bodies), one region awake, about 2 ms of sim a tick.

## 8. Audio engine

WebAudio with `AudioSource`, `AudioListener` and mixer buses (master, music, sfx, voice, ui, ambience). One-shots are fire-and-forget. Beds and stems loop with stored loop points and start together as a group. Reverb comes from `AudioReverb` zones (a box, or a whole region); the smallest zone holding the listener wins, and a change of zone crossfades between two convolver slots. A sound in a region is heard only while that region is awake and the listener is in it. Audio is presentation and is never hashed. Clips load through a bounded queue (6 in flight); music and long beds stream, short effects stay decoded. A one-shot in a dormant region is dropped.

## 9. Saves

Saves must survive crashes, full disks and updates. **Every new build loads saves from earlier builds.**

- **Serialisation, not snapshots.** A save keeps the session's **changes** to the world its scenes built: scene objects have stable ids (their path of names), copies remember what they copy, and marked members of components that differ from the baseline are written. Unchanged things cost nothing, so a save grows with play, not with the level. The UI is never written. Loading rebuilds the world from its scenes and lays the data over it by name, so an update's new content reaches old saves and old saves load into new builds.
- **Compatibility rules.** A field the data lacks keeps the build's value; one the build dropped is ignored; a renamed one is read through an alias; a changed meaning goes through the type's version and a migration step. Identity in saves is a stable id, never a name-table index. A fixture save from each released build is kept and loaded by a test on every gate.
- **The file.** A checksummed container with magic, version, flags, wall-clock time, game id, a label for the load screen and an LZ-packed body. A truncated, bit-flipped, newer-version or foreign file is refused with a reason, never half-read.
- **A slot** is three files (current, backup, in-flight). Writing is write, verify, then swap in one transaction: a crash at any point leaves either the old save or the new, never none. A damaged current save falls back to the backup. A full store reports a plain-language message and retries with back-off.
- **Export and import** move a save between browsers; an import is refused if damaged, from another game or from a newer version.
- A save keeps the stored physics records of dormant regions; stored regions stay stored on load.
- Autosave is a timer on the host; joiners are a no-op.

## 10. The editor

A browser app served by the local dev server that embeds the same engine WebAssembly, so the viewport is the engine in editor mode: what you see is what ships.

- **Scenes** load and save as XML; compile-and-play launches the runtime. One hierarchy shows the real object graph including UI objects (no visible root). The inspector is generated from the component registry, so the inspector, XML writer, binary compiler and agent API all read one source of truth.
- Assets drop onto the inspector; a model attaches a mesh renderer. Undo and redo operate on the XML document, never on live sim state. Play mode snapshots and restores exactly, and gives the UI the pointer first, as the player does.
- The editor flies its own camera, which is never a scene object. Edits go through one authoring protocol of ops, shared by the UI, the REST API and the agent tools.
- **Everything in a scene must be visible and modifiable in the editor.** The standard: can the user repeat the process in the editor, and modify the result there? In the editor nothing is frozen: every region shows as built.
- A project is source (`project.json` plus scenes); `.bsb` files are generated. A region's occupancy box can be fitted to its colliders by an editor op.
- Game components stop ticking while an editor is authoring.

## 11. Agent interface

The dev server exposes the engine to AI agents through REST and an MCP server wrapping the same operations: component schema, scene tree, authoring ops, compile, simulate (N ticks with a state hash), frame capture, build, headless render (one frame as an image) and test runs. There is deliberately no raw-XML write tool: scenes change through ops, and agents can never corrupt runtime binaries or a live session.

## 12. Authentication (summary)

Every route that reads or writes a project needs an account: a session cookie or an API token. Passwords are hashed with scrypt; sessions last 30 days with no idle timeout; sign-up is open, with rate limiting, an unenumerable login and first-account-is-admin. Two roles; projects are single-owner but built with sharing in mind; tokens identify automated clients, and the MCP server acts as a REST client. A fresh dev server provisions a documented default admin account, with a startup note while it is unchanged. The dev server listens on the local machine only by default and is meant for a trusted network, not the open internet.

## 13. Performance contract

At 60 fps display and 30 Hz sim on a mid-range laptop: sim tick amortised about 3 ms; presentation update 2 ms; draw-list build 1 ms; GL submit 2 ms; input, network and UI 1 ms; the rest is headroom. Zero runtime allocations in steady state outside the frame heap. Instrumentation (per-system timers, heap high-water marks, draw counts, hash status) ships in every build, behind a debug overlay.
