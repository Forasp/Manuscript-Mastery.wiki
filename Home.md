# Manuscript Mastery

A first-person, physics-driven tidying game set in a ruined occult library. You are the new keeper. Rooms have been trashed, and every book, instrument and piece of furniture has a proper place. Putting things right restores the library, and reading what you shelve slowly reveals what happened here and to the keeper before you.

Manuscript Mastery runs in the browser on its own engine, **Bliss** (WebGPU). It is an original work: no names, characters, text or art come from any other game.

## §1 Pitch

The mood is literate, esoteric and melancholy: a library that is itself a character, with warmth in the act of restoring it. The play is hands-on and physical: grab, look, place, with magic that makes the tidying faster. Nothing is timed, nothing can be lost, and there is no fail state.

| | |
|---|---|
| Camera | First person, 3D |
| Length | 25 to 40 hours, more than 30 rooms |
| Pressure | None. Curses add friction, never a game over |
| Look | Stylized painterly |
| Platform | Web, on the game's own site |
| Players | Solo, or LAN co-op for up to four |

### Design pillars

1. **Every object has a place, and the place means something.** Correct placement is the core verb, and puzzles grow out of it.
2. **Every book is worth opening.** Each has real text tied to its subject, its curse or boon, and the library's mystery.
3. **The library grows.** Room by room you unlock storage, books, abilities and materials.
4. **Cozy friction.** Curses complicate; they never end a run.
5. **Knowledge is power, literally.** What you have read is what you know, and the Commonplace Book keeps it, a page for each room. A hint is the next step written into that page, once you have read what it needs, or a book lit where it lies. It is never a line on the HUD, and there is none on Hard.

## The two engine modes: Simple and Advanced

Bliss offers two models each for physics and lighting, chosen per project.

| | Simple | Advanced |
|---|---|---|
| Physics | Simple kinematic movement; shelved items are fixed | Fixed-point rigid bodies: stacking, sliding furniture, thrown books, convex hulls |
| Lighting | Basic lighting; the dynamic lights and shadows are not drawn | Many dynamic lights, shadows, flicker, emissive surfaces |

Manuscript Mastery ships on **Advanced** for both. The simulation runs at 30 Hz and is deterministic, so the same inputs give the same world on every machine. That one property carries saves, co-op lockstep and speedrun seeds. The Simple models remain as the engine's fallback (WebGL2 falls back to Simple lighting). Details: [Engine-Design](Engine-Design).

## Solo and co-op

- **Solo** is the whole game. Every system on [Play](Play) works alone.
- **Co-op** is LAN-only at launch. The host is the librarian (the *exemplar*); up to three joiners are summoned *simulacra* (*fair copies*) who look like the keeper and share the host's abilities. Nothing is shared: each body has its own hands, bag and Commonplace Book, and what a copy learns is *collated* back into the host when it leaves. The host owns the save. See [Play §4.9](Play#49-multiplayer-the-simulacra) and [Co-op](Co-op).

## Contents

| Page | What it holds |
|---|---|
| [Home](Home) | This page |
| [The-World](The-World) | The Margin, the strata of books, the Keeper's Order, the keepers |
| [Play](Play) | The core loop and every system, with the design bible's section numbers |
| [Rooms](Rooms) | The roster, each room's role, layout and door graph |
| [Art-Direction](Art-Direction) | Visual style, palettes, book bindings |
| [Audio-Direction](Audio-Direction) | Sound effects, room tones, adaptive music |
| [Interface](Interface) | The HUD, panels, keys |
| [Co-op](Co-op) | Simulacra in detail |
| [Spoilers](Spoilers) | The mystery, its endings and what comes after. Read last |
| [Engine-Design](Engine-Design) | The Bliss engine, Simple and Advanced models, determinism |

The pages above Spoilers are written to be safe to read before playing.
