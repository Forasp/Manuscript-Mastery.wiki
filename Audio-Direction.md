# Audio Direction

How the game sounds, and the numbers every audio file must meet. The cue list is data in `project/data/audio_cues.json`, generated from `audio/tools/events.json` and checked so it cannot name a clip that does not exist.

## 1. Sonic direction

**The library is a held breath.** It is quiet, close and wooden, and the loudest thing in a room should usually be the book in your hands. Sound follows the game's tone: literate, esoteric, melancholy, with warmth in the act of restoring.

1. **Tactile first.** The short loop (grab, look, place) must feel physical. Paper, leather, wood and brass are close and dry, with real transients. A correct placement is the most satisfying sound in the game: a soft settle with a low wooden "home" thump. A wrong placement is hollow and a little off-balance. It is never a buzzer, because curiosity is never punished.
2. **Silence is a material.** Room tones are quiet and sparse. Music is never wall-to-wall: it enters with restoration and leaves space.
3. **Restoration is heard.** A ruined room is cold air, draughts, drips and loose creaks. A restored one is a fire, lamps, a clock and warmth. Music grows from a single drone into a small chamber ensemble.
4. **Magic is glass, breath and bronze, not lasers.** Spells use airy whooshes, glass shimmer and bowed metal. Curses are reversed bowed strings and wordless breath. Boons are warm bells and harp.
5. **Music is instrumental only.** No vocals, voice, choir, humming or spoken word anywhere in music: room stems, stingers, menus, every wing. Curse "whispers" are a sound effect, not music.
6. **No voice at all.** There is no voiced narration. Books and notes are read on the page, never aloud, and the voice bus stays empty. Animal sounds (Novel the cat) are effects, not voice. **The one exception** is the Dream Gallery's whisper: breathy and voice-like, but wordless, nothing intelligible ever, living inside that room's tone.
7. **Novel sounds like a real cat.** Purr, meows, chirps and paws are a living domestic cat. Only the collar's enchantment (glass shimmer, one tiny bell, stuffing stirring) says it is a stuffed calico come to life.

### The house ensemble

Every room keeps four roles (ground, motif, warmth, light) but takes its own instruments, so each room is recognisable from its first layer.

| Role | Typical instruments |
|---|---|
| Ground | viola da gamba, cello, harmonium |
| Motif | felt piano, harp |
| Warmth | string trio, soft bowing |
| Light | solo cello melody, celesta, glass harmonica |
| Strangeness | bowed glass, bowed bronze, struck gong (magic, mystery beats, currency) |

Rooms vary these (for example the Bindery uses double bass, guzheng, marimba and erhu; the Map Gallery a hammered dulcimer and a fiddle air; the Chapel of Rites duduk over viola with no organ, bells or chant). Puzzle stingers are written in the room's own ensemble. Music has no pulse and no drums anywhere.

### Harmony: a key per wing

Each wing has its own natural minor key, and every stem in a room stays inside it, so any combination of a room's layers is consonant.

| Wing | Key |
|---|---|
| Front of House | D minor (the house key) |
| The Stacks | C minor |
| The Workshops | E minor |
| The Undercroft | A minor |
| The Keepers' Study | G minor |
| The Closed Stacks | none (no stems) |

The key changes at the portal crossing: the old room fades out before the new one wakes. House-wide stingers (puzzle solve, mystery, musing, the Turning, dawn, sleep, wake) stay in D minor and F major and play over ducked music.

### Palette per stratum

A book's stratum can colour its handling sounds. This is a planned quiet "sweetener" over the base book sounds on pickup, opening and shelving.

| Stratum | Sonic palette | Sweetener |
|---|---|---|
| 0 Attested | honest acoustic: dry paper, leather, wood | none (the base sound is stratum 0) |
| I Legendary | gilt shimmer: harp, bowed bronze, a slow chorus effect | a faint harp glint |
| II Divergent | familiar but wrong: a quarter-tone flat, tape warble, reversed attacks | the base sound about 30 cents flat with a short pre-echo |
| III Projected | magic meets machine: glass, clockwork ticks, sine tones, music box | a tiny clockwork tick-and-chime |
| IV Severed | pressure and wrongness: sub-bass, crackling heat, heavy thuds, echoes looping back | per handling curse: hot sizzle, heavy sub thud, recursive reversed swish |

A Forbidden room (Stratum IV) gets no warm layers even at 100%, only stillness.

## 2. Buses and mix

| Bus | Carries |
|---|---|
| music | room stems, stingers (default gain 0.55) |
| sfx | every diegetic one-shot and loop: handling, footsteps, spells, curses, boons, doors |
| ambience | room-tone beds, the Dream Gallery whisper, and room "scatter" (distant detail) |
| ui | menu clicks, journal, non-diegetic feedback |
| voice | reserved, unused |

- Players have a separate **Ambience** slider beside Master, Music and Effects. Turning ambience to 0 silences every room tone and leaves music playing.
- **Ducking** is a gain that multiplies the player's mix and is never saved. Stingers duck music to 0.3-0.6 for their length. Curse stings duck ambience to 0.6. Possession ducks ambience (0.5) and music (0.4) while it lasts. A pencil musing found ducks music to 0.5 for 4 s. The Turning ducks music to 0.3 for 8 s.
- **Audio is presentation.** It is never part of the simulation state hash and never on the lockstep wire. Variant choice uses a local, unseeded presentation RNG and avoids repeating the last variant. Peers may hear different variants.

## 3. Loudness targets

Integrated loudness (LUFS, EBU R128) measured on the file, with a true-peak ceiling of -1 dBTP. Every file is normalised to its category, so in-engine volumes stay at 1.0 and the mix balances by default.

| Category | Target (LUFS) |
|---|---|
| Music, each room stem | -26 (four stems sum to about -20) |
| Stingers | -20 |
| Ambience beds | -30 (the floor of the mix: felt, not noticed) |
| SFX hero (boon, curse sting, spell cast, lock, door) | -18 |
| SFX handling (pickup, rustle, page, open/close, shelf, candle, ladder, place-wrong, teja) | -22 |
| Shelving, right slot | -24 (a leather book slid along oak, settling softly) |
| Shelving, right shelf but wrong slot | -27 (gentle, never a buzzer) |
| A lamp lit again | -24 |
| Curse scattering books / darkening the room | -22 / -24 |
| SFX loops (curse loop, levitate loop, furniture drag) | -26 |
| Footsteps (every surface) | -38 (the most repeated sound sits under the room) |
| Novel's paws | -41 |
| Distant footsteps (room scatter) | -30 |
| UI | -24 |

Transients are capped, not crushed: a thump or click limits by at most 6 dB and otherwise stays quieter. Loops are never limited.

## 4. Formats and budgets

| Property | Rule |
|---|---|
| Source and dev codec | Ogg Vorbis, 44.1 kHz |
| Web shipping codec | Ogg Opus, same file names (stems 56 kbps, tones and one-shots 56, stingers 64; impulse responses copied unchanged). Each file is measured against its master and steps up its bitrate until within tolerance |
| Channels | mono for positional SFX and UI; stereo for music, stingers and ambience beds |
| Loops | seamless by construction: SFX loops and beds crossfade tail into head. Music stems play their intro once, then loop from a stored `loop_start` |
| One-shots | leading silence under 5 ms, short fade in and out |

| Kind | Size budget |
|---|---|
| One-shot SFX | 40 KB |
| SFX loop | 120 KB |
| Ambience bed (about 30 s) | 450 KB |
| Music stem (about 60 s) | 1.1 MB |
| Stinger | 150 KB |
| Boot set (shared one-shots, footsteps, stingers) | 2 MB |
| Shared group (portal doors, room scatter, reverb impulses) | 1 MB |
| One room at a time (4 stems plus the current season's 2 beds) | 4 MB, loaded with the room, never at boot |

**Streaming.** Music stems and long ambience beds stream; short effects stay decoded. Every bed, every stem and anything over 30 s is marked as streaming in the cue data.

**Naming.** Flat directory, lowercase snake_case, clip name = file name without extension: `sfx_<subject>[_<detail>][_loop][_NN]`, `sfx_step_<surface>_NN`, `amb_<room>_<state>_<season>`, `mus_<room>_l<N>_<role>`, `stg_<event>_NN`, `ui_<thing>_NN`. Variants number from `_01`.

## 5. Ambience by room state and season

Every room has two ambience beds per season, **ruined** and **restored**. Both beds of the current season play from entering the room, and restoration `r` (0-100) mixes them with an equal-power crossfade, ramped over 2 s on each change:

- ruined bed gain = cos(r x pi / 200)
- restored bed gain = sin(r x pi / 200)

At 0% only the ruined room is heard; at 50% both sit at -3 dB; at 100% only the restored room.

**Seasons.** The game opens in late autumn and seasons cycle freely. On a season change a short season sting plays once and the room's beds crossfade to the new season's pair over 20 s. Seasonal colour lives in the beds: autumn draughts and paper skittering like leaves, winter wind, frost and a strong fire, spring thaw and rain, summer's drowsy stillness.

**Season-neutral rooms** have one ruined and one restored bed for the whole year; a season change plays only its sting there and leaves the beds alone. The Closed Stacks, the bedroom and several later rooms are neutral. Every restored Closed Stack shares one "stillness" bed, since Stratum IV keeps no warm layer at 100%.

**Borrowed tones.** Rooms without their own tones borrow another room's, listed as data per room. A room with no stems plays no music. The Returns plays almost nothing: that is the point.

### Scale: big rooms heard from the middle

Rooms are large (186 m2 and up, several storeys) and separate places joined by portal doors. Scale comes from **distance, not loudness**.

- Room tones are recorded as if from the middle of a vast room: airy, wide, every sound far off.
- **Scatter:** single distant sounds (a shelf settling across the hall, a few steps on an upper gallery, a drip in a vault, timbers ticking high up) are placed at random points 10-25 m away and up to 12 m high, every 20-160 s. Sparse enough that the room breathes, never a soundtrack. Footsteps with nobody there are kept, everywhere.
- **Only occupied rooms make sound.** A dormant room plays nothing. Cull by room, not by distance: a positioned event in a room the listener is not in is not played at all. In co-op every room with a body in it is awake, but each peer hears only the room its own listener is in.

### Reverb

Reverb belongs to the room the listener is in. Four presets: small study, gallery, tall hall, stone vault, each with a synthesised impulse response. Rooms within rooms (an alcove, vault or gallery) switch preset as a zone, always by crossfade. Sound effects feed the reverb in full, ambience at 0.35 (the beds already carry space), music and UI never. Footstep surface (stone, wood, carpet, iron, brick) also follows the room's floor or a zone's floor.

## 6. Music layers

Each room has **four music layers**, started by restoration:

| Layer | Enters at | Character |
|---|---|---|
| L0 ground | 0% (on entering) | a drone, barely music |
| L1 motif | 33% | sparse single notes, long gaps |
| L2 warmth | 66% | slow chords |
| L3 light | 100% | the melody |

- **Layers only add.** If a "darkens" curse is active, the top layer fades out while it lasts and returns when lifted.
- **Fade in over 4 s** when a threshold is crossed. Never a hard start.
- **Leaving a room** fades all its layers out over 3 s. Entering starts the unlocked layers together as a start group with a 3 s fade.
- Layers are free-time and key-locked, so they need no beat alignment. Each stem plays its opening once, then loops. Stems of slightly different length drift against each other, so the texture never repeats exactly.
- **No rest:** a room's unlocked layers play continuously while the keeper is in it, a fully restored room included.
- The Closed Stacks and the bedroom have no stems.

## 7. Cues

Rules for how cues play:

- **Positioned versus local.** A sound tied to a body's action (pickup, footstep, spell) plays on every peer, from that body. UI sounds and the local player's own handling play only for the local player and unpositioned.
- **Distance presets.** `near` (full volume inside 1 m, silent beyond 30 m): books landing, a shelf slide, a candle. `body` (1.5 m, 25 m): another player's footsteps and handling. `room` (3 m, 60 m): doors, locks, ladders, furniture, big props.
- Beds, stems and stingers are never positioned.

Core cues:

| Event | Sound |
|---|---|
| Pick up a book | pickup scuff, three variants |
| Carry, while the hand moves | a rustle at most once per 1.2 s |
| Shelve into the right slot | the "home" settle; the first correct shelving also plays the teja gain |
| Right shelf, wrong slot | a gentle slide and light touch |
| Wrong shelf | the hollow wrong-placement sound |
| A book lands (dropped, thrown, knocked off) | the wrong-placement sound quieter, pitch varying per hit |
| Open, close, turn a page | book open and close; page turns never repeat a variant; a heavy leaf (folio, ledger) has its own takes; scrolls have their own open, close and creak (the creak rate-limited to once per 450 ms) |
| Pin a passage | a paper note going into the journal |
| Drawer, shelf slide, ladder roll, furniture drag (loop) | positioned on the object |
| Light, snuff and re-light a lamp | first lighting uses a match; later re-lighting is the flame alone, quieter |
| Discover a new working | a discover cue, then the spell's own cast; music ducks to 0.6 for 2 s |
| Casting any spell | its own cast cue at the listener; each composed spell has one |
| Curse triggers / is active | a sting (ambience ducks to 0.6) / a loop on the book |
| Possession takes, holds, releases | sting, loop on the keeper, release (ducks lifted over 2 s) |
| Boon granted | a warm chime |
| Lock opens, door opens | positioned at the lock or door |
| Teja gained, other currency | a coin-like chime |
| A previous keeper's pencil note found | the pickup, then a "musing found" stinger 300 ms later; never skipped |
| Puzzle solved | a solve stinger (skipped if a stinger played in the last 3 s) |
| Mystery beat | a mystery stinger, which wins over a puzzle stinger on the same tick |
| The Turning / the wheel | the Turning stinger, the game's leitmotif, reserved for the wheel |
| Sleep in the bed or cot | lie-down sound, the room's music fades over 3 s, a sleep stinger, a wake stinger |
| Season changes | a season sting, then the bed crossfade |
| UI click and menu open and close, pause and resume | UI-bus sounds, local only; open panels may hold a duck |
| A dial turns a notch | a click with slight pitch variation |
| Writing at a desk | a quill |

**Closed Stacks cues.** Each stack has its own handling sounds: Ash (too-hot grab, a heat loop on the book, tongs, cooling), Lead (strain when lifting without Levitate, drag, set down, the floor un-bowing), Loop (the book returning, a ribbon tied, a page torn), Lodestone (a hum on the unchained book, lean, walk and seize episodes, the chain wrapped). Gentle possession plays the same cues; they mark the episode but never move the camera.

**Novel the cat.** Cat sounds only, positioned on the cat: wake (collar enchant), purr (with a fur stroke), meow, chirp, asking meows, paw steps per floor surface, a book thump when fetching, pounce and land. Each has a rate limit.

**Portal doors.** Each door class (oak, hidden bookcase, iron vault, curtain, trapdoor) has its own open and close. The 900 ms crossing: the class's open at the near door; at 300 ms the old room's sources fade out over 400 ms; at 350 ms the "through" breath (or "fold" for an impossible door, space turning over like a sheet of paper, wondrous and never frightening), with the destination stratum's colour layered in; at 650 ms the teleport and the destination wakes (beds fade in over 600 ms, layers start together with 1.5 s fades); at 900 ms the class's close behind the keeper. Only doors into a single-stratum wing carry a stratum colour.

**Puzzles.** Rooms share a solve stinger; several rooms have their own in the room's ensemble. Silent puzzles end on a mystery stinger. Prop events (a stuck drawer, a lamp, bells, a pump, a lens turn) are room events in the data. The Music Room's bells are one tuned bell played at four pitches (C, E-flat, G, high C: the Stacks' minor triad).
