# Play

How Manuscript Mastery plays: the core loop and every system. Section numbers (§) are the design bible's own and are kept as anchors, because the game's code and data refer to them (for example "GDD §4.12"). Other pages link here by those numbers. The story's solution and endings are not described here; see [Spoilers](Spoilers).

**Contents.** [§3 Core loop](#3-core-loop) · [§4.1 Rooms](#41-rooms) · [§4.2 Books](#42-books) · [§4.3 Curses and boons](#43-curses-and-boons) · [§4.4 Spells, abilities, carrying](#44-spells-abilities-carrying) · [§4.5 Resources](#45-resources-economy) · [§4.6 Crafting](#46-crafting) · [§4.7 Furniture](#47-furniture) · [§4.8 Puzzles](#48-puzzles) · [§4.9 Multiplayer](#49-multiplayer-the-simulacra) · [§4.10 Forbidden rooms](#410-forbidden-rooms) · [§4.11 The Keeper's Order](#411-shelving-the-keepers-order) · [§4.12 Hints](#412-hints-the-journal-and-difficulty) · [§4.13 New Game Plus](#413-new-game-plus-and-speedruns) · [§4.14 Time](#414-days-and-seasons) · [§4.15 Bedroom and Novel](#415-the-keepers-bedroom-and-novel) · [Saves](#saves) · [§5 Interface](#5-interface-principles) · [§5.1 Audio](#51-audio) · [§6 Setting](#6-setting-tone-and-platform) · [§6.1 The ending](#61-the-ending)

---

## §3 Core loop

```
enter a room -> survey the mess -> pick up / identify -> read (optional)
     ^                                                        |
     |                                                        v
unlock next room <- spend currency/renown <- place correctly -> currency, renown,
     |                                                           materials, clues
     +---- learn spells / craft tools that make the next room faster
```

| Loop | Scale | What happens |
|---|---|---|
| Short | Seconds | Grab, look, place. Feedback is tactile: the held book's row is outlined, a slide says the right slot, a gentle sound says the right row but not yet the slot ([§4.2](#42-books)) |
| Mid | A room, 1 to 2 hours | Restore the room to 100%, solve its puzzles, break or embrace its curses |
| Long | The game, 25 to 40 hours | Open the library's wings, assemble the mystery, finish the library. Then New Game Plus ([§4.13](#413-new-game-plus-and-speedruns)) |

## §4 Systems

### §4.1 Rooms

- Each room has a theme, a **mess state** (a seeded scatter over an authored "correct" layout), a set of **home slots** (shelf positions, hooks, plinths, drawers), one or more puzzles and a reward table.
- **The mess lies flat, in low piles.** Strewn books are never standing. Only a shelved book stands.
- **Roles:** storage, catalogue (new books), study (spells and abilities), workshop (crafting) and story (mystery beats). Most rooms mix roles.
- **Restoration %** counts correct slots only. It drives renown and ambient change: dust clears, light returns, music layers in.
- **Scale of the shelves.** A library room holds **40 to 60 works** cut into **hundreds of volumes**. A *work* is treated as a series; a *volume* is the thing you pick up, read and shelve: one or two paragraphs of an authored book, in order. Rooms reach their counts by adding works, and a work that is neither a puzzle nor the room's own lore may be a *retelling* of one from elsewhere (the same story from another side, or with another outcome). Puzzle books and room lore stay unique. Every volume is readable; nothing is padding. A set shelves in volume order; each spine carries its numeral.
- **Big rooms.** Each room is 2,000 sq ft or more, often with several floors and rooms within rooms (alcoves, carrels, vaults).
- **Separate locations and portals.** Rooms are placed far apart in one level. **Doors are portals**: going through one moves you to the matching door in the other room. The crossing takes 900 ms. Door classes: **oak**, **hidden bookcase**, **iron vault**, **curtain** and **trapdoor**. Only a door into a single-stratum wing (the Closed Stacks) wears its stratum's colour and plays its sting.
- **One scene, many rooms.** The whole library is one scene with rooms as regions of it. Menus are the only scene changes, so co-op never drops at a doorway.
- **Dormant rooms.** Only occupied rooms simulate and render. A room with no body in it has no physics, rendering, lights, particles or audio, but keeps its full state, so saves and joins carry every room. In co-op, every room holding a body is awake.
- **Gates.** Doors open on currency, renown, keys found, puzzle solutions and restoration, never pure grind:
  - the first room opens the second at about **25%**; later rooms open at about **50%** of the room they open from; a few key gates need 75 to 100%;
  - house-wide gates (the whole library's places put right) rise in this order:

| Room | Dream Gallery | Hearth Hall | Chapel | Little Theatre | Catalogue Hall | Cellar Archive | Tablet Vault | Lodestone Stack | The Returns | Last keeper's shelves |
|---|---|---|---|---|---|---|---|---|---|---|
| House restored | 20% | 25% | 30% | 35% | 40% | 45% | 50% | 60% | 75% | 80% |

  - the Closed Stacks open on their spells ([§4.10](#410-forbidden-rooms)); the very last stretch of the library asks for the whole house at 100%;
  - the Vestibule's floor opening is a shut trapdoor until the Undercroft opens.

The roster, layouts and each door's full condition are on [Rooms](Rooms).

### §4.2 Books

- **Data per book:** title, author, era, call number, physical form, text, currency yield, curse or boon, mystery links, and the **facts it teaches** ([§4.12](#412-hints-the-journal-and-difficulty)).
- **Cataloguing** is reading (optional, yields more, unlocks knowledge) plus shelving in the correct place. Some books are untranslated until you learn a language or craft a lens.
- **Reading** opens a paginated, typeset page at a readable size, with a quick-close. Turning to the relevant page adds the book's facts to the Commonplace Book. Opening anything is always allowed; consequences are friction, never loss. Marginal notes appear in named hands (a keeper's brown ink, green ink, pencil, and so on), each with its own typeface.
- **Shelving:**
  - **Holding a book outlines its shelf row.** On Easy and Normal, when the row is out of view, a faint **edge cue** at the side of the screen points toward it. Hard has none.
  - **LMB puts it into any slot of the row.** A **gentle sound** means the right row but the wrong slot; **a slide** means the right slot.
  - Shelved books stand **spine out**, and sets stand **in volume order**, lowest first.
  - A book in the right row but the wrong slot stands there and does not count until it is moved.
- **Shelving physics.** A book set into a slot **snaps** into place and is **collidable but not movable** until picked up again (or unshelved by a curse). Full rigid-body physics applies only to books outside shelves: carried, dropped, thrown, stacked on desks and floors. Shelved rows never wake, which keeps dense rooms cheap. Throw speed is capped in game code.
- **Things with their own place.** Documents, keys and other items have a home that is not a shelf row; it is shown pale while the item is held.

### §4.3 Curses and boons

**The curse is the book's, never yours.** No keeper, fair copy or body holds, carries or takes on a curse. A cursed book's curse only stops you handling *that book* properly, sometimes comically (it makes you toss a random book or wander off), until you uncurse it with its remedy or a spell. Let go and you are yourself at once.

- **Curses act only while the book is held.** Nothing acts from the floor or the shelf. A book the hand cannot take is either too heavy to lift or dropped at once (too hot); everything else works its curse in the hand, and letting go ends it.
- **The bag counts as held.** A cursed book in the bag keeps working on whoever carries the bag; taken out and set down, it ends. Only the book in your hand goes in. **A fleeing book never goes into the bag until it is dispelled**, and a recursive book will not go in until Fasten holds it.
- **The curses:**

| Curse | Effect while held |
|---|---|
| flees | The book twists out of the hand |
| heavy | It weighs far more than a book should |
| scatters | Opening it flings other loose things away |
| darkens | The room's lamps gutter out |
| attracts / repels | Loose books are drawn toward it or slide away |
| whispers | What is read near it will not hold still, and teaches nothing |
| hot, immovable, recursive, possesses | The Closed Stacks' handling curses ([§4.10](#410-forbidden-rooms)). Recursive: it snaps back to where it was lifted as it is let go |

- **Boons** are only two: **grants** (a book that teaches a spell part or ability when read through) and **auto-sort** (shelved, it sets its neighbours in order).
- **Remedies:** correct placement, a crafted ward, or a counter-spell. Some curses are better kept: a book that repels others can solve a puzzle.

### §4.4 Spells, abilities, carrying

**Movement.** Walk at about 2.5 m/s; hold Shift to sprint at about 4.5 m/s; C crouches.

**Carrying.**
- The hands hold a **fixed stack of 4** books. It never grows.
- The **bag** is Wen's satchel, mended at the Bindery's press and earned early (by the third room). It starts with **4 slots** and grows to **12**, all from upgrades: eight satchel upgrades in the Upgrades panel (U), one slot each, each after the last. No room gives a slot.

| Satchel upgrade | Cost |
|---|---|
| A margin let out | 4 teja |
| Wax-proofed seams | 6 teja |
| A board in the base | 7 teja |
| The lining inked wider | 9 teja |
| Vellum corners | 10 teja |
| A gusset | 12 teja |
| A clasp for the flap | 15 teja |
| A second strap | 2 pamor |

- The bag holds books and small items, never furniture. Books go in only from the hand.
- The hands are modelled first-person arms: the held stack rides between the palms, the right hand shelves, throws and reaches into the bag, and each spell and curse has its own gesture.

**Acquisition: discovered combinations.** Spells are not bought from a list. A **working = verb + matter**, composed from parts learned in books and study rooms. Valid pairs become spells, and finding one is itself a discovery.

| Verbs (what the attention does) | Matters (what it takes hold of) |
|---|---|
| draw (bring toward), light (wake, kindle), join (bind, repair), lift (raise), seek (show what is hidden), still (calm, stop, cool), send (dispatch), guard (hold off) | book, flame, thread, dust, weight, name, ink |

- Parts are learned by reading a book that grants them, or by solving a study room's puzzle, and are kept on the **Workings** page of the Commonplace Book.
- On the Workings page the keeper sets one verb against one matter and tries it (keys 7, 8 and 6; Q casts, N picks the next spell). A valid pair is discovered: the spell is named, pays a small teja reward and becomes a fact. An invalid pair costs nothing: *the house does not answer.*
- About a third of the valid pairs are suggested by no book; they are pure discovery. A spell the game needs is always taught.
- **Draw + name** is a deliberate dud. In the house a thing's name is its call number, which is its home, and you cannot call a place to you; you go to it.
- **Upgrades:** each spell has three minor upgrades bought with teja (reach, ease, breadth: 4, 6 and 8 teja) and one major bought with pamor, each after the last.

| Spell | Pair | What it does | Cost |
|---|---|---|---|
| Kindle | light + flame | Light or snuff a lamp or candle in reach | 1 teja |
| Beckon | draw + book | Pull a distant loose object to the hand | 1 teja |
| Mend | join + thread | Repair a torn book or broken item | 2 teja + thread |
| Fasten | join + book | Pin a book where it lies; the Loop Stack's counter | 1 teja + thread |
| Gleam | light + book | Make a book glow so it can be found again (found, not taught) | 1 teja |
| Sift | seek + dust | Show every out-of-place item in the room | 3 teja + chalk |
| Gather | draw + dust | Pull small loose items into a heap at your feet | 3 teja |
| Levitate | lift + weight | Carry heavy furniture; the Lead Stack's counter | 4 teja |
| Hoist | lift + book | Carry several books floating at the shoulder | 2 teja |
| Settle | still + dust | Calm every restless book nearby for a minute | 3 teja + salt |
| Douse | still + flame | Put out a fire; the Ash Stack's counter | 2 teja |
| Recall | send + name | Send an identified item to its home slot | 4 teja |
| Unveil | seek + ink | Show hidden or faded writing | 2 teja + lamp oil |
| Ward | guard + thread | Suppress a curse on one book for a time | 3 teja + salt |
| Changeling | join + name | Turns Novel into another kind of animal (found, not taught) | 3 teja |

Majors include: Kindle every lamp in the room; Beckon a book by its title even unseen; Mend restores a lost page; Sift shows each item's home bay by colour; Levitate carries two pieces of furniture; Recall sends every identified item in a radius; Ward protects a whole shelf; Settle lasts until you leave.

Novel's tricks and the satchel are entries in the same upgrade panel but are never composed or cast.

### §4.5 Resources (economy)

- **Teja** is the lore currency: a lingering, fading radiance the Margin gives up as it is understood. It is earned by reading and cataloguing. A wrong guess when shelving yields less.
- **Pamor** is teja refined. It buys room openings and major spell upgrades.
- **Refining** happens **at the circulation desk only**, in the Vestibule, at **10 teja to 1 pamor**. Nowhere else refines, and the Crafting panel (Y) does not refine away from the desk.
- **Consumables:** candles, lamp oil, ink, binding thread, wax, salt, chalk, paste, leather offcuts, wicks, key cards and pressed flowers. Used by spells, lights, mending and wards; restocked from rooms and crafting. A new game starts with one candle and one lamp oil.
- **Lamps:** a lamp's first lighting takes oil or a candle; after that it relights free, by hand or by Kindle.
- **Library renown** is a long-term meter from restoration. It draws letters, visitors and patrons who bring commissions, rare items and story.
- Amounts are whole numbers, never negative, and a spend is all-or-nothing.

### §4.6 Crafting

Stations in workshop rooms: **bindery**, **scriptorium**, **chandlery**, **alembic**, **lens bench**. Recipes combine consumables, salvaged items and currency into tools (lenses, wards, inks, keys, book-straps), done physically: place the ingredients on the station.

### §4.7 Furniture

Furniture is movable rigid bodies: heavy and slow to push (Levitate helps). Some placements are puzzles: a reading desk must face the window, an orrery sits under the skylight.

### §4.8 Puzzles

Three visibility tiers:

1. **Explicit:** a locked door, a cipher, a mechanism with a clue.
2. **Hinted:** a note, an odd gap on a shelf, a portrait looking at something.
3. **Silent:** it resolves just because things are where they belong. No prompt.

Puzzles are data-driven condition graphs over slots, items, lights and room state. Every puzzle declares the **facts** that hint it ([§4.12](#412-hints-the-journal-and-difficulty)). **No puzzle or device gives hints.** Puzzle dials (cipher wheels, date and word wheels, house dials) are ordinary puzzles.

### §4.9 Multiplayer: the simulacra

- The **host is the librarian**; up to **3 joiners** are summoned **simulacra** who share the host's spells and progression. Drop-in and drop-out at any time.
- **Lore:** the host is the **exemplar**, joiners are **fair copies**, and leaving is **collation** back into the exemplar.
- **A simulacrum is a literal clone of the keeper**: the same body and the same first-person hands, with no tint or numeral. Others see the keeper's body; you see your own hands.
- **Lockstep.** Every peer runs the same deterministic simulation. LAN-only at launch; internet play (signalling and a relay on the game's own site) comes after launch.
- **Nothing is shared.** Each body has its own knowledge (its own Commonplace Book), its own hands and its own bag. When a fair copy leaves, what it learned and its bag's contents collate into the exemplar; what does not fit is set down at the exemplar's feet. Difficulty is the host's.
- **Curses stay the books'.** No body holds a curse, so nothing passes between bodies. A cursed book acts on whoever is handling it, and only while they do.
- **The save is host-owned.** Joiners never write saves.
- **Co-op survives room changes** because rooms live in one scene.

More on [Co-op](Co-op).

### §4.10 Forbidden rooms

A few late rooms hold knowledge from **dark or twisted timelines** (Stratum IV, *Severed*).

- **The Closed Stacks** are four rooms, one per handling mechanic, each holding one Severed world. The first three stand behind iron doors off the Cellar Archive. The fourth is hidden and is required like any other room (see [Spoilers](Spoilers) for its location and cues).
- **Handling acts only while held**, the bag included. A Lead book cannot be lifted; an Ash book is dropped at once; Loop and Lodestone books can be picked up and read and work their curse while held. On a floor or shelf a Severed book does nothing.
- **No anterooms: the books are scattered.** About half the Severed books lie in ordinary rooms and never count for or against the room they lie in. A Severed book is put away once its Stack is found and open and its spell is learned.
- **Each Stack opens on its spell,** which is also its handling key:

| Stack | Mechanic | Spell | Behaviour |
|---|---|---|---|
| Ash | Too hot | **Douse** (still + flame) | Cast once per work: one cast on any volume of a hot work dispels the curse on every volume, strays included |
| Lead | Immovable | **Levitate** (lift + weight) | Once the Stack is found and Levitate is known, every Lead volume carries normally |
| Loop | Recursive | **Fasten** (join + book) | Cast once per work: every volume then stays where it is put |
| Lodestone | Possession | *(see [Spoilers](Spoilers#the-closed-stacks))* | Found in play |

- **Possession:** a held possessed book, until its counter-spell is cast, periodically takes control of the keeper: a few steps, then a walk, then grabbing or dropping books, unshelving placed ones, even throwing things. It is paced: a grace period, an episode every 25 to 40 seconds lasting a few seconds, never more than about 15% of the time. Holding Drop for a second releases the book. A Gentle-possession setting softens it.
- The pairings for Douse, Levitate and Fasten are taught by a plate at the head of the iron-door corridor, before any Stack opens.

### §4.11 Shelving: the Keeper's Order

The Keeper's Order is the game's own classification. It reads like a real call number and adds an axis no real library has: which timeline a book came from. Its fiction is on [The-World](The-World).

**Call number:** `Stratum · Class.Division · Mark · Form`, for example `II · 6.42 · ALX · f`.

| Stratum | Name | Band |
|---|---|---|
| 0 | Attested | Pewter, plain |
| I | Legendary | Gold, two gilt rules |
| II | Divergent | Verdigris, split by a dark line |
| III | Projected | Cobalt, dotted line, faint glow |
| IV | Severed | Oxblood, scorched edge, ember glow |

| Class | Name | Class | Name |
|---|---|---|---|
| 0 | Catalogues & Keys | 5 | Star & Number |
| 1 | Mind & Dream | 6 | Arts of Making |
| 2 | Gods & Rites | 7 | Arts of Wonder |
| 3 | Peoples & Customs | 8 | Letters |
| 4 | Tongues & Ciphers | 9 | Chronicle & Chart |

**Mark:** three letters from the author or principal name. **Form:** none (octavo), `q` quarto, `f` folio, `s` scroll, `t` tablet, `c` codex case.

**Shelving priority:**
1. Stratum IV goes to its Closed Stack.
2. Oversize forms `f`, `s`, `t` go to special storage.
3. Class and division pick the **room**.
4. Stratum picks the **bay** (colour band, 0 to III from the door inward).
5. Division, then divergence year (strata II and III, earliest first), then mark, then volume order picks the **slot**.

**Discovering a call number is the cataloguing puzzle.** Class comes from the title or from reading. Form is obvious. Stratum comes from the tells, a lens or a spell; until then the band is rubbed blank. Division comes from reading, or from the catalogue card once the book is read. Mark is on the spine label, when there is one. Wrong guesses are allowed but yield less and may provoke a curse.

Slot rules are data: a slot may accept a bay of a room, a call-number pattern with wildcards, an exact item, an item kind, or anything. A correct book that breaks its run's order counts as misordered.

### §4.12 Hints, the journal and difficulty

**Difficulty changes hints and cues only.** Physics, curses, the economy and puzzles are identical at every difficulty. Difficulty is chosen **once, on the New Game card, and cannot be changed for that save**. There is no difficulty row in Settings and no difficulty key. The save's difficulty decides achievements and speedrun categories.

| Mode | Automatic journal part | (a) Next step | (b) Highlight (H) | Shelf edge cue |
|---|---|---|---|---|
| **Easy** | Yes | Free | Free | Yes |
| **Normal** | Yes | **5, then 10, then 20 teja** for each further step on the same puzzle | **3 teja** | Yes |
| **Hard** | None: notes and pinned passages only | None | None | None |

**There are no HUD hints**: no hint line under the crosshair.

**The Commonplace Book (J)** is the keeper's in-world journal. It has **one section per room**, each with a free-text notes field the player types into, at every difficulty. It also holds the **Workings** page for spell parts.
- **Easy and Normal fill it automatically:** the room's details on first entering, and the **knowledge as read**: each fact's `read` line, with its source, once a book teaching it has been read.
- **Hard** records nothing by itself. While reading, the player can **pin passages** into it (P). It never points at a target.

**Hints come in two forms, both for a puzzle in progress:**
- **(a) The next step**, written into the room's section: an explicit, plain instruction, asked for with **Enter**. It is given only once the knowledge that step needs has been read, or the book that teaches it has been shelved.
- **(b) Highlight (H):** the book that holds the step's knowledge is outlined where it lies, so the player can go and read it.
- **Silent puzzles** have no prompt; their steps are given only once the puzzle has been found.
- Nothing hints a placement or a curse beyond the outlined row and the edge cue.
- Green margin notes are old notes in the margins, practical and often useful, but they link to nothing and are never drawn as hints.

**Facts.** Every hintable piece of information is a **fact** with an id: where a book shelves, a stratum's tell, a puzzle step, a curse's remedy, a recipe. Every book declares the facts its text teaches, and the fact must be stated or clearly implied in that text. Knowledge ("known") and the journal are kept apart: reading records facts at every difficulty, and what is known carries into NG+.

**Coverage rule.** Every fact that a puzzle or placement depends on is taught by at least one book reachable before that puzzle. A build-time check enforces it.

### §4.13 New Game Plus and speedruns

**NG+ unlocks once any ending has been tried**, and is separate from difficulty: any difficulty can be played as NG+, chosen afresh on its own card. When the whole library is complete the run also carries straight into NG+ (see [Spoilers](Spoilers)).

| Carries over | Does not carry |
|---|---|
| Knowledge (the Commonplace Book and every fact read; on Hard, the pinned notes) | Currency |
| All learned spells and abilities | Renown |
| The bag, at the size it reached | |
| Novel, awake, with its kind and tricks | |

Rooms still have to be bought open, so routing matters even with every spell in hand. The calendar restarts in late autumn.

**At launch: timer, splits, seeds.** All local, no server.
- An in-game timer that excludes load times, with automatic **splits** per room restored and a splits overlay.
- **Seeded runs:** a run's mess is generated from a seed. *Set-seed* categories give every runner the identical library; *random-seed* tests routing knowledge.
- **Speed affordances:** skip or fast-forward non-interactive text, instant book open and close, remembered call numbers for books catalogued in a previous playthrough.
- **Categories:** Any%, All Books (100% catalogued), All Rooms, and one per ending, each split by difficulty and by set or random seed. Solo only.

**After launch:** replay files, online leaderboards and co-op categories. A run is fully described by its seed plus its input log, so nothing in a run may depend on wall-clock time or unseeded randomness.

### §4.14 Days and seasons

- Days and seasons advance on **sim ticks of real play time**: the day flows while you play, idling included. It is never wall-clock, so seeded runs stay reproducible.
- **Lengths:** a day is about 36 minutes of play; a season is 6 days; a house-year is 4 seasons, 24 days (about 15 hours). The main game runs roughly two to three house-years. The game opens on the fourth day of autumn.
- A day has four phases: dawn, day, dusk, night. Light through the windows follows the time of day.
- **The keeper's bed sleeps 8 hours** and is the game's only time skip.
- **Seasons cycle freely, like day and night**, and trigger nothing in the story.
- **Seasonal content** appears only in certain seasons (books, visitors, letters, optional puzzles), and some silent puzzles depend on the hour (a beam that falls only at dusk). Examples: more arrivals at the Book Drop in winter; the Bindery's paste will not set in the cold until the brazier is lit, and sets fast in spring and summer.
- **Seasonal content never gates the main path.** Missing an event only delays it to the next year. Hour-dependent silent puzzles recur daily. There is no fail state and no deadline.
- Once the orrery turns by itself, its outer ring shows the house's season.
- The calendar is per save and follows the host; fair copies live in the exemplar's day. Data conditions use `season:` and `hour:` tests.

### §4.15 The keeper's bedroom and Novel

**The bedroom.** The keeper has their own bedroom, open from the start, reached through a door in the Vestibule's north-west wall past the porter's alcove (a portal like the rest, no lock). It is every keeper's room. It is 16 by 12 m, a smaller mess than the library's (ten home places: pillows, pegs, slippers, jug and basin, candlestick, hearth brush), and **somewhat customizable**:
- three choices click through art's variants: the bedspread (2), the curtains (3) and the rug (bare boards, rag, or Turkey);
- a **keepsake shelf** of four places takes any keepsake and does not count toward restoration;
- at 100% the bed is made (a silent puzzle).

**Sleep.** The bed sleeps 8 hours on the clock. A dawn slept through rings as a dawn. There is no daybed nap.

**Novel** is a stuffed calico cat that wakes when you fit **the collar**, found on the first landing of the Long Stair (early in the first act). The collar is used up, the cat wakes, and Novel's tree opens in the Upgrades panel for every body.

- **Novel is a cat, not a tool.** It wanders, follows, sleeps, sits and washes, seemingly at random. **Nothing summons it** and no trick is cast. It can be petted by anyone, and purrs.
- Its tricks are **upgrades**, done on their own at a random moment once the cooldown has run. They are flair, not core gameplay:

| Upgrade | Cost | What it does |
|---|---|---|
| Teach Novel to fetch | 6 teja | **Fetch:** now and then Novel brings a loose book to whoever it follows, preferring the next volume of the set in their hands within 30 m. Never a shelved book, never a Severed one. Cooldown 90 s, then 60 s (Quick paws, 4 teja), then 40 s (Quicker paws, 6 teja). **Long errands** (1 pamor): the next volume from any room |
| A nose for secrets | 8 teja | **Nose:** near an unfound musing page or a thing marked secret, it sits and stares at it. Range 8 m, then 14 m (Keen nose, 4 teja); cooldown 120 s, then 60 s (Patient nose, 6 teja). **Whiskers** (1 pamor): with nothing near, it turns toward a room that holds one |

- **Changeling** (join + name, a found working once *name* is learned) turns Novel into the next of its kinds: calico cat, hare, Boston terrier, red fox. The collar stays the same.
- **How it follows (deterministic).** The cat is simulation state with no collider or physics. What it does next is chosen by the sim's seeded randomness, so every peer agrees. When it follows, it follows one body along that body's own trail (so it never cuts through a bookcase) and comes through portal doors after them, keeping 1.3 m back and trotting at 2.4 m/s. It is never frozen with a dormant room.
- **In co-op** it follows the host or any simulacrum, picked at random, and picks again if that body is collated. Its tricks are those bought in the exemplar's tree, and the cooldowns are the cat's, so there is one fetch for the whole party.
- Novel carries into NG+.

### Saves

- A save is host-owned: only the host writes it, and the engine refuses joiner writes.
- The simulation is deterministic, so a save reloads byte-exact and replays to the same state.
- State is saved by stable keys (book and slot keys, puzzle and fact name hashes), so data can gain, lose or reorder content without breaking a save.
- **Saves are backwards compatible.** Every older save loads and is migrated forward. Only a save from a *newer* build is refused, with a plain sentence.
- A quick save can be **exported** as a single file and imported on another browser or machine.
- Difficulty is fixed per save. The save also keeps a run record for speedrun categories.

## §5 Interface principles

- **Diegetic first:** the Commonplace Book, catalogue cards, spine labels and colour bands carry information a HUD would otherwise show.
- **Reading is comfortable:** paginated, typeset pages at a readable size, with a quick-close. The book is held before the camera with the world behind it.
- **Never punish curiosity.**
- **The HUD:** six medallions at top left, each with its key under it: **Esc** pause, **B** bag, **L** run info, **J** journal, **U** upgrades, **Y** crafting. Then the room plaque (name, restoration, tags), and top right the almanac, the run line and the resources. **There is no bottom key-hint bar.** Settings live only inside Pause. Accent colour is brass in ordinary rooms, and each Closed Stack has its own (the Lodestone keeps brass; violet is for possession only).
- **The hover** shows a thing's name and action only ("[LMB] take  [F] read"); flavour is in examine (F).
- **Keys:**

| Key | Action |
|---|---|
| W A S D, mouse | Walk, look |
| Shift (hold) | Sprint |
| C | Crouch |
| LMB (or E) | Take, place, kindle |
| G | Set down |
| R / T | Turn what you hold |
| F | Read, examine, close |
| X / Z | Turn the page |
| P | Pin a passage |
| Q / N | Cast / next spell |
| 7 / 8 / 6 | Compose: verb / matter / set together |
| H | Highlight the book that knows the next step |
| Enter | Skip the message on screen; ask for a next step in the journal |
| Esc, B, L, J, U, Y | Pause, bag, run info, journal, upgrades, crafting |

The full list is in Pause > Controls. See [Interface](Interface).

### §5.1 Audio

- **Sound effects** for every core verb: pick up, carry, the slide for the right slot, the gentle sound for the right row, wrong placement, page turn, book open and close, shelf slide, furniture drag, footsteps by surface, candles, spell casts, curse stings and loops, boon chimes, crafting stations, doors and locks.
- **Room tones:** quiet ambient beds that change as the room is restored.
- **Instrumental only:** no vocals, voice, choir or spoken word in any music, and no voiced speech anywhere.
- **Adaptive music:** layers enter as a room's restoration rises, with short stingers for puzzle solves and mystery beats. The key is per wing; a restored room plays its music continuously with no rests.
- **Audio is presentation only,** never part of the simulation hash, so lockstep is safe.

See [Audio-Direction](Audio-Direction).

## §6 Setting, tone and platform

- **Setting:** the library, **the Margin**, sits somewhat outside time and space. See [The-World](The-World).
- **Tone:** literate, esoteric, melancholy, with warmth in the act of restoring.
- **Art:** stylized painterly. No texture carries baked light, shadow or ambient occlusion; all of it comes from the engine at run time. See [Art-Direction](Art-Direction).
- **Platform:** web, on the game's own site, on the Bliss engine (WebGPU).

### §6.1 The ending

The game has a mystery arc and a closing sequence with several endings that can be tried in turn on one save, after which the library is complete and a new game begins. Everything about it is on [Spoilers](Spoilers). Two design rules matter to the systems here:

- Every ending keeps the cycle going, and none is exclusive.
- Seasons and dates never trigger the ending; the library being complete does.
