# Co-op

Manuscript Mastery plays solo or with up to three other players. The first player is the **keeper**; those who join are **simulacra**.

## 1. Solo and co-op

- Solo is a normal session with one player. Only a player **alone** gets a real pause: the game clock and run timer stop.
- Co-op is a drop-in session over the host's running game. Players may join and leave at any time. Up to **3 joiners** (4 players total).
- **Co-op is LAN-only for now.** Players must share a local network. Internet play needs a hosted signalling service and a relay, which come later.
- Players start a session from the pause card (hosting) or the title (Join co-op) by a room code.

## 2. The simulacra

The host is the keeper (in the house's vocabulary, the **exemplar**). Joiners are **simulacra**, or **fair copies**: copies of the keeper that share the keeper's learning at the moment they join. Joining is "taking a copy"; leaving is **collation**, when the copy is folded back into the keeper.

**Every player is a literal clone of the keeper.** All players use the same body model and the same first-person hands, with no tint, numeral or other art of their own. Every player sees the others.

**Lore.** A keeper is written into the house through their name, and anything written can be copied. A copy has its own hands and eyes but not its own reader: the house lends it to a reader from elsewhere, who looks up from a page and finds themselves in the Margin. When they go, the copy goes. The explanation is deliberately gentle and vague.

## 3. What is shared and what is not

Each body is its own text, so each has its own knowledge, hands and bag.

| | Shared? |
|---|---|
| Spells and progression at the moment of joining | A joiner starts with the host's spells and progression; after that nothing is shared |
| Knowledge and journal | Each simulacrum has its own Commonplace Book. What it reads afterwards is its own |
| Hands and bag | Each body carries its own things in its own hands and has its own bag |
| The world | **Shared.** Everyone sees the same house, rooms and books, and the same restoration |
| Time, seasons, the clock | Shared |
| The save | The host's alone |
| Difficulty | The host's, fixed at New Game |
| Novel the cat | Shared: it follows the host or any simulacrum when it is not wandering, sleeping or doing an ability |
| Settings, captions, accessibility, audio mix, graphics | Each player's own; they never affect other players |

### Curses

**A curse belongs to the book, never to a body.** A cursed book acts on whoever is handling it, host or simulacrum, and only while they hold it (or carry it in the bag). A simulacrum that joins takes no curse (the keeper holds none). A simulacrum that is collated brings none back: any cursed book it carried arrives as a book that has changed hands and works on the keeper only as any book does, while it is handled. A fair copy can take a book from another body that is mid-possession fit.

### Collation (a simulacrum leaves)

- Everything the copy learned (knowledge, journal entries, spells, parts, upgrades) folds into the keeper's.
- The books it carried land in the keeper's satchel, or at the keeper's feet if the satchel is full.
- What a leaving joiner held is set down where they stood.

## 4. Sessions

- **The host's running game is the game.** The host opens the world it is already playing: no reload, no tick reset. Joiners receive the host's world as a snapshot and then replay silently up to the live tick before being admitted; until then a joiner is a spectator. Joining a house of tens of thousands of objects takes a few seconds.
- **Rooms are additive scenes inside one session.** A session lasts across room changes ("one scene, many rooms"). A scene change (a menu, New Game) ends the session.
- **Saves.** Only the host saves. A joiner's file writes are refused, because its world is the host's; its work is in the host's world and the host's save has it. Preferences are never refused.
- **Pause.** With anyone else in the session, nobody's pause pauses the house. The menu overlays a running world. A pause made alone ends when a joiner arrives.
- **Leaving.** A leaving joiner drops what they hold. If the host leaves, joiners are sent to the title: there is no host migration. A peer silent for six seconds is treated as having left.
- **Hints** follow the host's difficulty. On Normal, hint costs are paid from the shared currency. H buys the highlight.
- **New Game Plus** carries into co-op as it does solo; the host copies its knowledge, journal, abilities and bag.

## 5. Determinism: why it holds

Every player runs the same simulation. The game is a deterministic lockstep: players exchange only their inputs (a few tens of bytes a tick), and every machine computes the same world. Each tick, every machine hashes its state and compares; a mismatch is a detected divergence and triggers a resync from the host.

- **Presentation is local.** Rendering, interpolation, camera, particles, audio, captions and UI are each player's own and never feed back into the simulation.
- **Sound.** A sound tied to a body's action plays on every machine from that body; interface sounds play only for the local player. Players may hear different variants.
- **The local player is predicted.** The camera and body respond on the input frame and are reconciled to the simulation, so the view feels instant while staying in lockstep. The simulation runs at 30 Hz; objects and the camera blend smoothly on the frames between ticks.
- **Rooms.** Only occupied rooms simulate and render. In co-op every room with a player in it is awake; each machine draws only the room its own player is in. A room unloads physics only after the last player leaves it (see Engine Design).

## 6. Late join

- A joiner arrives with the host's UI objects and recomputes its HUD from game state.
- A joiner's package is a delta against the scene as built (about a megabyte for a mid-game house), sent through the host, which relays every packet. Catch-up runs at the joiner's own pace.
- A joiner gets its own body spawned inside the simulation tick, at the same tick on every machine.
- If a hash ever disagrees, the host sends the member a fresh package and play resumes.
- A joiner that joins mid-game still gets the Mark Shelf ability the host has.
