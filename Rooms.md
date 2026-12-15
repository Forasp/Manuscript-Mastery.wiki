# Rooms

Design reference for the library's rooms: how they work, then every room in index order, by act. A room's section gives its id, what it holds in the Order, what it asks of the player, and its doors. It states rules and subjects, never solutions. Most of the rooms' writing and art in the game today is placeholder.

Clue ids (`C-nn`) are never explained here; see [Spoilers](Spoilers). Puzzle tiers: **E** explicit (the room says what to do), **H** hinted (a prompt or note points the way), **S** silent (no prompt; the room reacts when the work is done). Puzzles marked "effect only" are internal triggers with no prompt of their own.

## How rooms work

### Rooms and restoration
- Each room has a theme, a mess state (books strewn flat in low piles, generated from a seed over an authored correct layout), a set of home slots (shelf positions, hooks, plinths, drawers), puzzles and a reward table.
- Roles: **storage**, **catalogue** (new books), **study** (spells and abilities), **workshop** (crafting), **story** (mystery beats). Most rooms mix roles.
- A room's **restoration %** counts correct slots only. A book in the right row but the wrong slot stands there and does not count until it is moved. Restoration drives renown and ambient change: dust settles, lamps light, music layers in.
- Restoration does **not** count a Stratum IV book found outside its Closed Stack (it cannot be shelved there), nor a book whose home room is not yet open. Most rooms reach 100% from their own contents alone: the Severed books flung through the house lie as strays in most rooms and count neither for nor against the room they lie in. A stray is put away only once its Closed Stack is open and the keeper has the spell that handles it. So no Stack's unlock can deadlock.
- Every library room holds 40-60 works and 200-1000 volumes, with far more shelf slots than authored books. The spare slots take later arrivals through the Book Drop. The Vestibule alone is smaller (150-190 volumes).

### Doors are portals
- Rooms are separate locations, placed far apart in one level. A door moves you to its twin in the other room, so a door can open onto a room that could not fit behind it. The crossing takes 900 ms.
- Every room is at least 2,000 sq ft (about 186 m2), often with several floors and rooms within rooms. Only occupied rooms simulate and render; a dormant room keeps its full state.
- A door is one pair of ends. Kinds: **portal** (two-way), **one-way** (arrivals only) and **sealed** (shut until its condition is met). Door classes: oak, hidden bookcase, iron vault, curtain and trapdoor. Only a door into a single-stratum wing (the Closed Stacks) wears its stratum's colour and plays its sting.
- A lock is a condition on flags, abilities, shelved books, clues, renown, pamor and restoration. **Renown** and **pamor** are the ledger's two currencies; **house N%** is the whole library's places put right; **a room >=N%** is that room's own restoration. Taking a door pays its cost and sets its flag.
- Doors inside a room (a stair flight, a loft ladder) are portals too: the keeper does not climb, and the ladder takes you up and down.
- Every room is reachable from the Vestibule. The Vestibule, the Long Stair, the Cellar Archive and the Chronicle Stacks are the hubs.

### How the game uses the engine
The engine's general machinery is on the [Engine-Design](Engine-Design) page. Manuscript Mastery builds its rooms and doors on it like this:
- **Each room is an engine region.** The room's root object carries a `Region` whose box surrounds the room, and every player's body is a region occupant. So only rooms with a player in them simulate and render, and an empty room is frozen exactly as it was left.
- **Doors are the game's own component, built on the engine's teleport.** Taking a door checks the door graph's lock, then moves the player to the far end, facing into that room, with whatever they are holding. The view fades up from black over 0.45 s.
- **Doors are load doors.** The physics of the room behind a door is loaded on the tick its first player arrives, under the fade. Physics residency is on, with the engine's default 3-second grace (90 ticks at 30 Hz), so stepping back through a door straight away costs nothing.
- **What crosses a door** is held, bagged or thrown books, Novel and the players themselves. Each becomes part of the room it arrives in at that tick. Novel is an engine follower of the player it is following, so it comes through every door beside them.
- In co-op at most four rooms are live, one per player.

### Gates by restoration
- The first room opens the second at about 25% of itself; later rooms open at about 50% of the room they open from; a few key gates need 75-100%.
- House-wide gates rise in this order: Dream Gallery 20%, Hearth Hall 25%, Chapel of Rites 30%, Little Theatre 35%, Catalogue Hall 40%, Cellar Archive 45%, Tablet Vault 50%, Lodestone Stack 60%, Returns 75%, Flett's shelves 80%. The Turning is at 100%.
- The Closed Stacks open on learning their spell (Douse, Levitate, Fasten, and the fourth, which is a spoiler), not on restoration.

### Strata and bays
- Every ordinary room has four shelf **bays**, one per stratum, each a colour band: 0 Attested, I Legendary, II Divergent, III Projected. Stratum IV (Severed) shelves only in its Closed Stack.
- Shelving priority: Stratum IV goes to its Closed Stack; oversize forms (`f` folio, `s` scroll, `t` tablet) go to special storage; Class picks the room; Stratum picks the bay; Division, then divergence year, then Mark picks the slot.
- Call number: `Stratum . Class.Division . Mark . Form`. The ten classes: 0 Catalogues and Keys, 1 Mind and Dream, 2 Gods and Rites, 3 Peoples and Customs, 4 Tongues and Ciphers, 5 Star and Number, 6 Arts of Making, 7 Arts of Wonder, 8 Letters, 9 Chronicle and Chart.
- A room's `holds` range is the call-number span it shelves. The Tablet Vault holds none of its own: it keeps the oversize forms `s` and `t` of the Chapel of Rites and the Chronicle Stacks.
- Flett's shelves and your timeline's wing are Stratum 0 only.

### Kinds of room
- **From-start rooms** are open without any unlock: the **Vestibule** (the starting room) and the **Keeper's Bedroom**, whose door in the Vestibule is never locked.
- **Volume rooms** are the ordinary rooms that shelve a class range of the Order (most of rooms 1-23). The sources use the term only for the five Act II rooms from the Orrery to the Memory Theatre, which gate the Catalogue Hall.
- **Closed Stacks** (Ash, Lead, Loop, Lodestone) hold Stratum IV only and open on a spell.
- **Special rooms** hold no Order books: the Returns and the Keeper's Bedroom. The Tablet Vault is special storage for oversize forms.
- **Wings** are a keeper's recorded timeline: Flett's shelves and your timeline's wing.

### Door graph

| Door id | Between | Lock |
|---|---|---|
| `vestibule-reading` | Vestibule to Reading Room | `flag:reading-room-open` |
| `reading-bindery` | Reading Room to Bindery | `ability:kindle` and `flag:bindery-key` |
| `reading-scriptorium` | Reading Room to Scriptorium | `flag:scriptorium-open`: renown 2, Reading Room >=50%, 3 pamor |
| `bindery-chandlery` | Bindery to Chandlery | `flag:chandlery-sealed`: Kindle known, Bindery >=50%, 1 wax |
| `vestibule-longstair` | Vestibule to Long Stair | `flag:long-stair-open`: east lamp lit, Vestibule >=50%, 2 pamor |
| `vestibule-catalogue` | Vestibule to Catalogue Hall | `flag:catalogue-open`: renown 9, rooms 9-13 >=50%, house 40% |
| `vestibule-undercroft` | Vestibule to Cellar Archive | `flag:bag` and house 45% |
| `vestibule-returns` | Vestibule to Returns | `flag:returns-open` and house 75% |
| `vestibule-outer` | Vestibule to your timeline's wing | sealed until `flag:ending-reached` |
| `vestibule-bedroom` | Vestibule to Keeper's Bedroom | none |
| `book-drop` | Vestibule drop slot to hopper | one-way, none (arrivals only) |
| `longstair-mapgallery` | Long Stair to Map Gallery | `flag:stair-argued` |
| `longstair-chronicle` | Long Stair to Chronicle Stacks | `flag:chronicle-open`: rooms 1-7 all >=50%, 4 pamor |
| `longstair-dream` | Long Stair to Dream Gallery | `flag:dream-open`: renown 4, house 20%, 3 pamor |
| `chandlery-still` | Chandlery to Still Room | `flag:arms-set` and Kindle known |
| `scriptorium-cipher` | Scriptorium to Cipher Cabinet | `flag:cipher-card` and `flag:renown-4`: the card, renown 4, Scriptorium >=50% |
| `mapgallery-orrery` | Map Gallery to Orrery | `flag:orrery-open`: renown 3, Map Gallery >=50%, 4 pamor |
| `dream-memory` | Dream Gallery to Memory Theatre | `flag:panel-painted` |
| `chronicle-counting` | Chronicle Stacks to Counting House | `flag:counting-open`: Chronicle >=50%, 5 pamor |
| `chronicle-hearth` | Chronicle Stacks to Hearth Hall | `flag:hearth-open`: renown 5, house 25% |
| `orrery-lens` | Orrery to Lens Room | `flag:lens-open`: renown 6, the Ninth's register shelved, Orrery >=50% |
| `orrery-automaton` | Orrery to Automaton Workshop | `flag:wound-key` |
| `hearth-chapel` | Hearth Hall to Chapel of Rites | `flag:chapel-open`: renown 7, house 30% |
| `chapel-music` | Chapel of Rites to Music Room | `flag:tuning-fork` |
| `music-theatre` | Music Room to Little Theatre | `flag:theatre-open`: renown 8, house 35% |
| `catalogue-quarters` | Catalogue Hall to Keepers' Study | `flag:quarters-key` |
| `quarters-flett` | Keepers' Study to Flett's shelves | clue `C-26` and house 80% |
| `cellar-tablets` | Cellar Archive to Tablet Vault | `flag:tablets-open`: renown 10, aisle pumped, house 50% |
| `cellar-ash` | Cellar Archive to Ash Stack | `flag:ash-open`: renown 11, Douse known, aisle pumped |
| `cellar-lead` | Cellar Archive to Lead Stack | `flag:lead-open`: renown 11, Levitate known, aisle pumped |
| `cellar-loop` | Cellar Archive to Loop Stack | `flag:loop-open`: renown 12, Fasten known, aisle pumped |
| `tablets-lodestone` | Tablet Vault to Lodestone Stack | `flag:filings-door`: the Stack's spell known, house 60% |

The Long Stair's flights and the loft and tier ladders of the Bindery, Still Room and Memory Theatre are in-room portals and are not listed.

## Act I: The Ruin

Rooms 1-7, plus the Keeper's Bedroom (room 32), which is open from the start.

### 1. The Vestibule (`vestibule`)
- **Order:** roles catalogue, story. Holds 0.00-0.19 (house records, primers, registers, the Book Drop ledger, catalogues of other libraries). Bays 0, I, II, III; the III bay starts empty and fills from later arrivals.
- **Opens:** the starting room.
- **The room:** a panelled hall on two floors with a circulation desk, a Register case of eleven numbered slots, the Book Drop (a slot in the west wall emptying into a hopper), a porter's alcove, a card alcove, an east lobby, an undercroft stair under a shut trapdoor, and barred outer doors. About 780 free slots take Drop arrivals.
- **Puzzles:**
  - `vestibule.primer-door` (E): the Reading Room door is locked from the shelving; the first primer opens it.
  - `vestibule.register-gap` (H): the Register case has eleven slots and the run is broken.
  - `vestibule.drop-wakes` (S): the Book Drop is asleep.
  - `vestibule.first-fresh-note` (S): the hall's full restoration is rewarded with a lit lamp and a surfacing note.
  - `vestibule.trapdoor-opens` (S, effect only): the undercroft trapdoor opens when the Cellar Archive unlocks.
- **Also here:** a Stratum IV teaser book that can be read but not shelved; it returns to the hopper lid wherever it is set down, and teaches that some books must wait. One curse: a book that flees until shelved. At 50% the floor's pattern shows; at 100% the desk lamp lights itself.
- **Doors:** Reading Room (north wall), Long Stair (east lobby), Catalogue Hall (gallery north door), Cellar Archive (undercroft stair), Returns (drop-wall door), your timeline's wing (outer doors, sealed), Keeper's Bedroom (porter's alcove), the Book Drop (one-way).

### 2. The Reading Room (`reading-room`)
- **Order:** roles study, catalogue. Holds 8.00-8.99 (Letters). Bays 0-III.
- **Opens:** `flag:reading-room-open` (the primer shelved, Vestibule >=25%).
- **Puzzles:**
  - `reading-room.lectern-case` (E): a glass case on three word-wheels, with a plate addressed to a reader who knows something.
  - `reading-room.gallery-reach` (H): a portrait looks up at an unreachable gallery.
  - `reading-room.passage` (E): a dark passage with cold lamps leads to a locked door.
  - `reading-room.lamp-writing` (S): the room reacts when every lamp is lit.
  - `reading-room.dusk-line` (S, effect only): window light at dusk, with the desk facing the window, shows part of the wall.
  - `reading-room.hearth` (S, effect only): the grate lights at full restoration.
- **Doors:** Vestibule (south arch), Bindery (passage end), Scriptorium (gallery back stair).

### 3. The Bindery (`bindery`)
- **Order:** roles workshop, catalogue, story. Holds 6.70-6.79 (book arts). Bays 0-III.
- **Opens:** Kindle known and `flag:bindery-key`.
- **Puzzles:**
  - `bindery.press` (E): a standing press and a board of instructions for mending a torn book.
  - `bindery.satchel` (E): a split satchel on a peg; mending it grants the bag of holding.
  - `bindery.hidden-niche` (H): the press stands off the wall as if hiding something.
  - `bindery.five-threads` (S): a locked drawer in the thread cabinet.
  - `bindery.skylight` (S, effect only): the skylight clears at full restoration.
- **Doors:** Reading Room (west door), Chandlery (back door), and a loft ladder.

### 4. The Long Stair (`long-stair`)
- **Order:** roles storage, story. Holds 1.00-1.39 (philosophy, metaphysics, ethics, logic).
- **Opens:** `flag:long-stair-open` (east lobby lamp Kindled, Vestibule >=50%, 2 pamor).
- **Puzzles:**
  - `long-stair.toppled-case` (E): a bookcase lies across the stair with a card nailed to it.
  - `long-stair.seventh-step` (H): spectacles on a stair step that rocks underfoot.
  - `long-stair.stair-of-argument` (S): the stair's top door waits on the stair itself being set right.
- **Also here:** the collar for the Keeper's Bedroom's cat, on the first landing.
- **Doors:** Vestibule (foot), Map Gallery (top door), Chronicle Stacks (landing 3), Dream Gallery (landing 4).

### 5. The Map Gallery (`map-gallery`)
- **Order:** roles catalogue, furniture. Holds 9.50-9.99 (geography, maps, voyages, sea charts, lost places).
- **Opens:** `flag:stair-argued`.
- **Puzzles:**
  - `map-gallery.globe-date` (E): a great globe with date wheels and a plate.
  - `map-gallery.drawer-four` (H): a plan-chest drawer that will not close, with a note.
  - `map-gallery.one-coast` (S): sheets of a coast hang apart.
- **Also here:** at 100% the skylights clear.
- **Doors:** Long Stair (east door), Orrery (globe-end door).

### 6. The Chandlery (`chandlery`)
- **Order:** role workshop. Holds 6.80-6.99 (candles, lamps and light-making; fire and metalwork; thread and dye). Bays 0-III.
- **Opens:** `flag:chandlery-sealed`. A draught at the Bindery's back door keeps every flame out until its cracks are sealed with wax and the passage is Kindled.
- **Puzzles:**
  - `chandlery.dipping-rack` (E): vats and wicks that make candles craftable.
  - `chandlery.good-spares` (H): a mould labelled in green, stuck in old wax.
  - `chandlery.four-flames` (S): four stratum-coloured flames.
  - `chandlery.hearth` (S, effect only): the hearth lights at full restoration.
- **Doors:** Bindery (draught door), Still Room (flue door).

### 7. The Scriptorium (`scriptorium`)
- **Order:** roles workshop, study. Holds 4.00-4.49 (language, grammars, dictionaries, scripts, handwriting, copying). Bays 0-III.
- **Opens:** `flag:scriptorium-open`.
- **Puzzles:**
  - `scriptorium.damaged-key` (E): a press with a keyhole drawn on its door.
  - `scriptorium.fourth-seat` (H): four seats at the long desk, three pushed back.
  - `scriptorium.four-inks` (S): an ink rack with four inks.
- **Doors:** Reading Room (stair head), Cipher Cabinet (press door).

### 32. The Keeper's Bedroom (`keepers-bedroom`)
- **Order:** none. Roles story, rest. No bays. The room and its door are defined in the game data, not in the room index or door graph.
- **Opens:** from the start, never locked.
- **The room:** the keeper's own bedroom, where sleeping passes eight hours, lightly customisable, home to a stuffed calico cat that a collar wakes as Novel.
- **Puzzles:**
  - `keepers-bedroom.made` (E): the bed wants both pillows back and the cat on the pillow.
  - `keepers-bedroom.wake-novel` (H): the cat has a pale band round its neck where a collar goes.
- **Doors:** Vestibule (at the porter's alcove).

## Act II: The Keeper

Rooms 8-15.

### 8. The Chronicle Stacks (`chronicle-stacks`)
- **Order:** roles catalogue, story. Holds 9.00-9.49 (history, chronicles, lives, diaries, correspondence). Tablets and rolls go to the Tablet Vault. Bays 0-III.
- **Opens:** `flag:chronicle-open` (rooms 1-7 all >=50%, 4 pamor). It opens Act II.
- **Puzzles:**
  - `chronicle-stacks.the-cage` (E): a locked cage with four lock wheels and a plate about a call number.
  - `chronicle-stacks.the-bundle` (H): a bundle of letters tied in green thread, set down on a chair.
  - `chronicle-stacks.letters-in-order` (S): the cage lamp over the chair.
  - `chronicle-stacks.lamps` (S, effect only): the room's lamps.
- **Doors:** Long Stair (south door), Counting House (east door), Hearth Hall (north door).

### 9. The Orrery (`orrery`)
- **Order:** roles study, furniture. Holds 5.00-5.99 (mathematics, astronomy, almanacs, natural philosophy, light, weather, stones, natural history). Bays 0-III.
- **Opens:** `flag:orrery-open` (renown 3, Map Gallery >=50%, 4 pamor).
- **Puzzles:**
  - `orrery.under-the-sky` (H): the orrery is shoved aside; a worn circle marks its place under the skylight.
  - `orrery.set-the-arms` (E): five dial arms and an ephemeris desk.
  - `orrery.turning` (S): the orrery at dusk; once solved it shows the house's season.
- **Also here:** at 100% the skylight's stars sharpen. Seasons are only the house calendar; they never bring the Turning.
- **Doors:** Map Gallery (west door), Lens Room (dome stair), Automaton Workshop (clock door).

### 10. The Still Room (`still-room`)
- **Order:** role workshop. Holds 6.00-6.39 (making in general, medicine, herbals, alchemy and the still). Bays 0-III.
- **Opens:** the flue door behind the Chandlery hearth (`flag:arms-set`, Kindle known).
- **Puzzles:**
  - `still-room.lens-spirit` (E): three copper alembics, the middle one cracked.
  - `still-room.keepers-drawers` (H): herb drawers labelled in four hands, the herbs mixed on the floor.
  - `still-room.three-alembics` (S): heat from the range.
- **Doors:** Chandlery (range door), and a loft ladder.

### 11. The Cipher Cabinet (`cipher-cabinet`)
- **Order:** role study. Holds 4.50-4.99 (codes and ciphers, chronograms, invented alphabets, the speech of beasts and birds, tongues that never were). Bays 0-III.
- **Opens:** a cipher card found in the Scriptorium (`flag:cipher-card`), renown 4 (`flag:renown-4`) and the Scriptorium >=50%.
- **Puzzles:**
  - `cipher-cabinet.jaladri-lock` (E): a four-tile word dial with a plate.
  - `cipher-cabinet.seventh-note` (H): an enciphered sheet and a chair drawn up that nobody sits in.
  - `cipher-cabinet.twenty-six` (S): a drawer in the cabinet.
- **Doors:** Scriptorium (panel door).

### 12. The Dream Gallery (`dream-gallery`)
- **Order:** roles catalogue, story. Holds 1.50-1.99 (dreams, sleep, visions, melancholy, death and what follows). Bays 0-III. Curtain doors suit it.
- **Opens:** `flag:dream-open` (renown 4, house 20%, 3 pamor).
- **Puzzles:**
  - `dream-gallery.sleeping-lock` (E): a locked glass case with one book.
  - `dream-gallery.blank-panel` (H): twelve ceiling panels, one blank.
  - `dream-gallery.the-woken` (S): a whisper in the room.
- **Doors:** Long Stair (stair door), Memory Theatre (twelfth-panel door).

### 13. The Memory Theatre (`memory-theatre`)
- **Order:** role study. Holds 1.40-1.49 (the arts of memory, the passions and the mind). Bays 0-III. Curtain doors suit it.
- **Opens:** `flag:panel-painted`.
- **Puzzles:**
  - `memory-theatre.lost-speech` (E): seven tiers of loci, each door painted with a picture.
  - `memory-theatre.pencil-card` (H): a card names a place in the theatre.
  - `memory-theatre.theatre-complete` (S): the theatre when every locus is right; grants the verb part `seek`.
- **Doors:** Dream Gallery (stage door), and tier ladders.

### 14. The Counting House (`counting-house`)
- **Order:** role catalogue. Holds 3.00-3.49 (society, law, government, trade, ledgers, surveys). Bays 0-III.
- **Opens:** `flag:counting-open` (Chronicle Stacks >=50%, 5 pamor).
- **Puzzles:**
  - `counting-house.balance` (E): a great beam scale with ducat-marked weights.
  - `counting-house.green-tallies` (H): a four-figure coffer and an open ledger.
  - `counting-house.earliest-survey` (S): an empty slot for the earliest survey.
- **Also here:** the matter **weight** is learned here, for the Lead Stack's spell.
- **Doors:** Chronicle Stacks (ledger door).

### 15. The Hearth Hall (`hearth-hall`)
- **Order:** roles story, catalogue. Holds 3.50-3.99 (folklore, festivals, hearth and household, guilds, manners). Bays 0-III.
- **Opens:** `flag:hearth-open` (renown 5, house 25%).
- **Puzzles:**
  - `hearth-hall.lay-the-hearth` (E): a cold hearth with ash scattered across the flags.
  - `hearth-hall.bannocks` (H): a recipe card on the buttery hook.
  - `hearth-hall.festival-table` (S): a festival table with corner lamps.
- **Doors:** Chronicle Stacks (kitchen door), Chapel of Rites (hearth alcove door).

## Act III: The Turning

Rooms 16-22, plus Flett's shelves (room 30), which the index files under Act III.

### 16. The Lens Room (`lens-room`)
- **Order:** roles workshop, study. Holds 6.50-6.59 (lenses and optics). Bays 0-III.
- **Opens:** `flag:lens-open` (renown 6, the Ninth's register shelved, Orrery >=50%).
- **Puzzles:**
  - `lens-room.grind` (E): a grinding bench, laps and a prescription; makes the stratum lens.
  - `lens-room.quists-shelf` (H): a ribboned shelf of grey-blue books with a note.
  - `lens-room.projection` (S): a projection through lenses lined up along the bench.
- **Doors:** Orrery (bench door).

### 17. The Automaton Workshop (`automaton-workshop`)
- **Order:** role workshop. Holds 6.40-6.49 and 6.60-6.69 (artifice, automata, clocks; architecture, machines). Bays 0-III.
- **Opens:** `flag:wound-key`, a reward of the Orrery's silent puzzle.
- **Puzzles:**
  - `automaton-workshop.returns-model` (H): a cutaway model of a door under a glass bell.
  - `automaton-workshop.impossible-hour` (S): the workshop's clocks.
- **Also here:** the pump for the Cellar Archive's flooded aisle comes from this room.
- **Doors:** Orrery (gear door).

### 18. The Chapel of Rites (`chapel-of-rites`)
- **Order:** roles catalogue, story. Holds 2.00-2.99 (Gods and Rites). Tablets and rolls go to the Tablet Vault.
- **Opens:** `flag:chapel-open` (renown 7, house 30%).
- **Puzzles:**
  - `chapel-of-rites.shrine` (E): a shrine in the west porch, its offerings scattered and plaque fallen; yields the tuning fork.
  - `chapel-of-rites.rite-for-the-missing` (H): an empty plinth in the south chapel.
  - `chapel-of-rites.candles` (S): an unlit row of candles.
- **Doors:** Hearth Hall (west porch), Music Room (bell door; `flag:tuning-fork`).

### 19. The Music Room (`music-room`)
- **Order:** role catalogue. Holds 7.00-7.49 (beauty, music theory, songs and scores, instruments, bells). Bays 0-III. Music is instrumental: songbooks are described or give tunes and their uses, never lyrics as sung.
- **Opens:** `flag:tuning-fork`.
- **Puzzles:**
  - `music-room.drowned-peal` (E): four bells in a frame with names in a drowned tongue.
  - `music-room.quiet-tune` (H): a wind-up gramophone and records in each other's sleeves.
  - `music-room.key-rack` (S): seven scores and a rack of seven clips.
- **Doors:** Chapel of Rites (south door), Little Theatre (green-room door).

### 20. The Little Theatre (`little-theatre`)
- **Order:** role story. Holds 7.50-7.99 (painting, portraits, theatre and stagecraft, illusion, dance). Bays 0-III.
- **Opens:** `flag:theatre-open` (renown 8, house 35%).
- **Puzzles:**
  - `little-theatre.stage-the-wake` (E): a property list and tipped-out prop baskets.
  - `little-theatre.portraits` (H): portraits stacked face to the wall and eleven bare hooks.
  - `little-theatre.footlights` (S): unlit floats along the stage front.
- **Doors:** Music Room (wings).

### 21. The Catalogue Hall (`catalogue-hall`)
- **Order:** roles study, story. Holds 0.30-0.79 (bibliographies, indexes, encyclopaedias, catalogues, keys and locks) and 0.90-0.99 (the Complete Catalogue). Bays 0-III.
- **Opens:** `flag:catalogue-open` (renown 9, rooms 9-13 each >=50%, house 40%).
- **Puzzles:**
  - `catalogue-hall.reassemble` (E): a lectern wanting the Catalogue mended in its volumes; torn volumes lie on three floors.
  - `catalogue-hall.circle` (H): rolling cases ringed round the lectern.
  - `catalogue-hall.both-names` (S): the Catalogue's title page.
- **Doors:** Vestibule (west door), Keepers' Study (small door; `flag:quarters-key`).

### 22. The Keepers' Study (`keepers-quarters`)
- **Order:** role story. Holds 0.20-0.29 (keepers' personal papers). Bay 0 only.
- **Opens:** `flag:quarters-key`, from the lectern in the Catalogue Hall.
- **Puzzles:**
  - `keepers-quarters.sea-chest` (E): a brass-bound sea-chest with a six-letter dial lock.
  - `keepers-quarters.oilskin` (H): an empty peg by the front door.
  - `keepers-quarters.desk` (S, effect only): the desk.
  - `keepers-quarters.kettle` (S): a kettle.
- **Doors:** Catalogue Hall (front door), Flett's shelves (study door).

### 30. Flett's shelves (`flett-shelves`)
- **Order:** role story. Holds Stratum 0 only: house-made fair copies of what Flett's world still keeps, 1901-1937. They are house works, not lost books, and shelve by year rather than by the Order: a spiral from 1901 at the floor to 1937 at the top. About 43 are invented local works; four are real public-domain Orkney works.
- **Opens:** study door in the Keepers' Study, with clue `C-26` known and house 80%.
- **Puzzles:**
  - `flett-shelves.by-year` (E): a logbook lectern and ten copies on the treads.
  - `flett-shelves.the-lamp` (S): the great lens at the spiral's top.
- **Doors:** Keepers' Study (entrance).

## Act IV: The Last Page

Rooms 23-29.

### 23. The Cellar Archive (`cellar-archive`)
- **Order:** roles storage, story. Holds 0.80-0.89 (inventories and registers of other institutions). Bays 0-III. The stair foot and first bays are overflow storage once open.
- **Opens:** the Vestibule's undercroft stair, once the bag of holding is found and house 45% restored; the trapdoor opens with it. Everything past the flooded aisle waits for the pump.
- **Puzzles:**
  - `cellar-archive.flooded-aisle` (E): black water in the aisle and an empty pump-housing with a card above it.
  - `cellar-archive.can-filled` (S, effect only): the pump's priming step.
  - `cellar-archive.chest-117` (H): two hundred and six tea chests, one nailed shut.
  - `cellar-archive.high-window` (S): a window out of reach.
- **Also here:** `the-iron-door-plates`, read before any Closed Stack opens, teaches the spell pairings and names the Lodestone door.
- **Doors:** Vestibule (stair foot), Tablet Vault (vault arch), Ash Stack (iron door 1), Lead Stack (iron door 2), Loop Stack (iron door 3).

### 24. The Tablet Vault (`tablet-vault`)
- **Order:** roles storage, story. Special storage for forms `s` and `t` of the Chapel of Rites and the Chronicle Stacks. Books here take Class 2 or Class 9 call numbers; documents take home slots. Bays 0-III, by tray rows.
- **Opens:** `flag:tablets-open` (renown 10, aisle pumped, house 50%).
- **Puzzles:**
  - `tablet-vault.trays` (E): crooked hanging trays with a weight-plate on each and a rule on a board.
  - `tablet-vault.cords` (H): cords tangled in the end tray.
  - `tablet-vault.lamp` (S): a vault lamp.
- **Also here:** a bare wall where iron filings have drawn a door (the Lodestone Stack's), with the book that teaches its spell lying at its foot.
- **Doors:** Cellar Archive (arch), Lodestone Stack (filings door).

### 25. The Ash Stack (`ash-stack`)
- **Order:** role Forbidden. Stratum IV only. Holds the Pyre. Every book is hot: dropped at once when picked up, until its work is Doused.
- **Opens:** `flag:ash-open` (renown 11, Douse known, aisle pumped).
- **Puzzles:**
  - `ash-stack.salt-south`, `ash-stack.salt-north` (S, effect only): the two salt lines.
  - `ash-stack.bank` (E): trench lips glowing red and a salt bin overturned by the door.
  - `ash-stack.the-cool-letter` (H): a clean patch of unscorched floor the shape of a folded sheet.
  - `ash-stack.cooling` (S): the room's heat.
- **Doors:** Cellar Archive (iron door).

### 26. The Lead Stack (`lead-stack`)
- **Order:** roles Forbidden, study. Stratum IV only. Holds the Unending Survey. Every book is immovable: it cannot be picked up until Levitate is known.
- **Opens:** `flag:lead-open` (renown 11, Levitate known, aisle pumped).
- **Puzzles:**
  - `lead-stack.release` (E): a charter on the clerk's desk with three lines to sign. It gates nothing.
  - `lead-stack.margin-folio` (H): the last volume of the Survey and an open index.
  - `lead-stack.level` (S): the bowed floor.
- **Doors:** Cellar Archive (iron door).

### 27. The Loop Stack (`loop-stack`)
- **Order:** roles Forbidden, story. Stratum IV only. Holds the Returning Year. Every book is recursive: it snaps back to where it was lifted until its work is Fastened.
- **Opens:** `flag:loop-open` (renown 12, Fasten known, aisle pumped).
- **Puzzles:**
  - `loop-stack.new-year` (E): a diary on a reading desk that keeps falling open at one page.
  - `loop-stack.snowless-sill` (H): snow on every inside sill but one.
  - `loop-stack.year-turns` (S): the room's year.
- **Doors:** Cellar Archive (iron door).

### 28. The Returns (`returns`)
- **Order:** none. Documents only; nothing is shelved here and nothing goes through the slot (its flap is shut fast from the far side). Role story, the finale.
- **Opens:** with the Ash, Lead and Loop Stacks restored (`flag:three-stacks`) and clue `C-29` found, your register comes in at the Drop; the door takes it with the Vestibule's register case complete (`flag:returns-open`), then opens at house 75%.
- **Puzzles:**
  - `returns.register-lock` (E): a door in the drop wall with a register-sized slot in its face.
  - `returns.write-back` (E): a ledger of returns on a stand; tries the ending Write back.
  - `returns.hold-the-wheel` (H): a chair facing the slot with a card; tries the ending Hold the wheel.
  - `returns.turn-together` (S, hidden): offered only when every musing is found and every room is at 100%; tries the ending Turn together.
  - `returns.offer-turn-together`, `returns.last-beat`, `returns.together-beat` (S, effect only): the offer and the closing beats of the endings.
- **Also here:** the door's brass drum is visible but is a drum, not the Wheel.
- **Doors:** Vestibule (the only door).

### 29. The Lodestone Stack (`lodestone-stack`)
- **Order:** roles Forbidden, secret. Stratum IV only. Holds the Directed Age. Every book possesses its carrier while held, until its work's counter-spell is cast. **Always required**: the library cannot be complete without it.
- **Opens:** `flag:filings-door` (the Stack's spell known, house 60%), at the Tablet Vault's filings wall.
- **Puzzles:**
  - `lodestone-stack.filings-door` (H): iron filings drawn into the outline of a door on a bare wall.
  - `lodestone-stack.the-hum` (S): the room's low hum.
- **Doors:** Tablet Vault (filings door).

## Act V: The Epilogue

### 31. Your timeline's wing (`own-timeline-wing`)
- **Order:** post-game catalogue. Stratum 0 only, shelved by the Order in ten bays by class: the newest Stratum 0 shelves, about 60 works and 208 volumes of real public-domain works. No curses; pure cataloguing.
- **Opens:** `flag:ending-reached`, set once any ending is tried. The endings are not exclusive, so it locks nothing out.
- **Puzzles:** none. Shelving its last book completes the library.
- **Doors:** Vestibule (entrance, from the Vestibule's outer doors).
- See [Spoilers](Spoilers) for the wing's role in the endings.
