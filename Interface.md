# Interface

The screens and overlays around play: title, menus, HUD, reading view, journal, controls, accessibility and settings. Layouts are specified at 1920 x 1080 and scale uniformly.

## 1. Principles

- **Diegetic first.** The Commonplace Book (journal), catalogue cards, spine labels and colour bands carry information a HUD would otherwise show.
- **The bottom edge stays clear.** There is no bottom key-hint bar. Movement and other controls live in Pause, Controls; hotkeys sit under each menu button.
- **Reading is comfortable:** paginated, typeset pages at a readable size, with a quick close.
- **Never punish curiosity.** Opening anything is always allowed; consequences are friction, never loss.
- **The pointer follows the UI.** Any open menu, popup, panel or dialog releases pointer lock and takes mouse clicks and hover; closing the last one re-locks for play.
- **Hover text is name plus action only**, for example "Display case  [LMB] open". Flavour belongs to examine (F), not hover.
- **No wheel anywhere.** The wheel is lore only: no wheel, spinner or circular motif in any treatment, including loading marks.
- **UI is presentation.** It is never part of simulation state, never hashed, never sent to other players, and never saved.

## 2. Look and tokens

Display font Cinzel; body font Cormorant Garamond. Dark panels with ivory text and a brass accent.

| Token | Value |
|---|---|
| Panel (HUD) | `rgba(10,10,14,.58)` with a 6 px backdrop blur |
| Panel (menus, no blur) | `rgba(10,10,14,.84)`, 1 px border at accent 38%, radius 14 (plaques 18) |
| Tooltip panel | `rgba(10,10,14,.92)` |
| Text high / normal / mid / low | `#F3ECDA` / `#EFE8D6` / `#E6DFCC` / `#D9D1BE` |
| Ink on accent | `#15130F` |
| Accent soft (borders) | accent at 38% alpha |
| Accent hover fill | accent at 22% alpha |

**Accent per room.** Ordinary rooms use Lodestone brass `#D4B26A`. Each Closed Stack takes its own accent:

| Stack | Accent |
|---|---|
| Ash | `#EE8A4E` (ember) |
| Lead | `#CFC8B6` (pewter) |
| Loop | `#E3C48A` (candle gold) |
| Lodestone | `#D4B26A` (brass; violet is reserved for possession only) |
| Possession status | `#BE9CEB` (violet) |

Accents are visual styling only. Never let the accent alone say which wing the player is in or that a status holds: the wing's name is always shown, and a status effect carries its own non-colour mark (icon, word or border pattern; still, not pulsing, under reduced motion). Borders drawn at 0.38 alpha are low contrast, so draw them at 0.6 alpha or more.

**Icons.** 24-unit line icons (stroke 1.7, round caps, one colour) readable at 32-48 px, tinted with the room accent. Composed spells are built from parts: the matter's glyph in the middle framed by the verb's motif (draw: inward chevrons; light: rays; join: stitches; lift: rising chevron; seek: lens ring; still: bars above and below; send: arrow away; guard: shield). An upgrade shows its spell's icon with the upgrade kind as a badge at the lower right at 45% size. A held identified book is framed by a marker: a hexagon for a curse, a ring for a boon.

## 3. Title and main menu

- **Backdrop:** a real room of the game (the Reading Room), filled with its own volumes and lit by its own lamps, laid full screen under a left scrim (85% dark at the left edge fading to 0 at 58% of the width) and a corner vignette.
- **Title lockup:** "MANUSCRIPT" over "MASTERY" in brass Cinzel with a divider between, drawn at the top left.
- **Menu column** (x 120, rows 70 px apart, each 56 px tall and 560 px wide with pill radius):
  1. **Continue** (only when a save exists; its note is "Day N - Season")
  2. **New Game** (opens the difficulty card)
  3. **New Game Plus** (locked until any ending has been tried; note: "after an ending is tried")
  4. **Join co-op**
  5. **Settings**
  6. **Credits**
  7. **Quit** (desktop builds only)
- **Row states:** idle (no fill); hover or focus (accent 22% fill and full accent border); active (solid accent, dark ink); locked (text at 43% alpha plus its note).
- **Difficulty card** (560 x 330): header "DIFFICULTY", three options with the wording **Easy** "A hint whenever you are stuck on a puzzle", **Normal** "A hint on a puzzle once you have read the book that holds it", **Hard** "No hints at all." The middle mode is called Normal, not Medium.
- **Bottom edge:** clear except a small build stamp at the bottom right.
- **Input:** Up and Down move the hover; Enter or A opens. The difficulty card takes focus when it opens; Esc or B closes it.

**Difficulty is fixed at New Game.** It is chosen once on this card and cannot change for that save: no difficulty row in Settings and no difficulty key. A New Game Plus run makes a new choice on its own card. Difficulty changes hints and cues only; physics, curses, the economy and puzzles are identical at every difficulty.

## 4. Loading and room cards

- **Loading screen:** a pre-blurred still of the room being loaded, dimmed 80%; the room plaque centred; three ink dots below it filling in turn (22 px pitch, never a spinner); a line of the house's own text below in italic with its source underneath (a look-text, a plate, a book's first line).
- **Room-transition card:** as the keeper steps through a door a plaque fades in over the top third of the room: 0.4 s in, 2.5 s held, 0.6 s out. Layout: divider at 62% width; room name in Cinzel 46 px upper case; the stratum line in italic accent ("Stratum 0 - Attested"); an optional third line "N of M restored"; a small divider. Doors are load doors: a journey fades from black over 0.45 s.

## 5. The HUD

Six medallion buttons in a pill panel at the **top left**, each 56 px, 14 px apart, with its hotkey beneath in small Cinzel:

| Menu | Key | Tooltip |
|---|---|---|
| Pause | Esc | Settings, save and quit |
| Bag of Holding | B | Everything you are carrying |
| Run Info | L | This run's progress and records |
| Journal | J | Notes, lore and open leads |
| Upgrades | U | Improve your tools and the library |
| Crafting | Y | Refine and compose materials |

Compose stays on 7 (verb), 8 (matter) and 6 (set them together). Button states: idle (dark fill, soft accent border); hover or focus (accent 22% fill, full border); open (solid accent, dark icon). A tooltip shows the name and description 92 px below. An optional badge pip counts new journal entries or affordable upgrades.

- **Room plaque** under the buttons: room name (Cinzel 24 px), a 220 x 4 px progress bar in the accent with "6% restored - 12 / 189", and uppercase tag chips.
- **Top right**, stacked and right-aligned: the **almanac** (an 84 px day dial with noon at the top and midnight at the bottom, a marker filled by day and hollow at night; a period label; the time; "Day N - Season"), the **run line** (a PAUSED chip while paused, the run timer, a difficulty chip) and the **resource counters** (teja, pamor, candle, lamp oil, renown).
- Period names by hour: 0-4 Small Hours, 5-7 Dawn Bell, 8-11 Morning, 12-13 Noon Bell, 14-16 Afternoon, 17-19 Vespers, 20-22 Lamplighting, 23 Midnight Watch.
- **Centre:** a context prompt at 40% height (italic, empty means hidden) and a ring-and-dot reticle.
- **Run panel icons:** line icons (hourglass, book stack, door, closed book, pencil, flag) with a done or open ring per record and thin gold progress bars under All Books and All Rooms.
- **Held stack:** the stack in the hands is shown by the hands themselves (see Art Direction).
- **Bag and journal panels** open over the world; the HUD hides whenever the reading view is open.

### Pause

Esc opens a centred card, "PAUSED" in accent Cinzel 44 px, over a dimmed backdrop. Buttons: **Resume**, **Settings**, **Controls**, **Save and quit**. The game clock and run timer stop. **With other players present, nobody's pause pauses the game**: the card overlays a running house and only a player alone gets a real pause (a joiner arriving ends it). Settings lives only inside Pause. Co-op hosting is on the pause card (key M; pad Y); joiners use Title, Join co-op.

## 6. Placement feedback and cues

- While a book is held, **its home slot glows warmly inside the home compartment**, visible at any distance. There is no line outline.
- Left click puts the held book in any slot of its row; a shelved book under the crosshair is a grab target only when no free slot is near the crosshair. Slot targeting must be steady (no flicker while sweeping), and the held book's home slot must always be easy to hit.
- A book can be offered only a slot it physically fits.
- A correct slot plays the settle; the right shelf but wrong slot plays a gentle sound; restoration counts only correct slots, so sorting may happen later.
- **Edge cue** (finding a shelf): on Easy and Normal, the screen edge nearest the held book's shelf glows. It is a glow, not an arrow. None on Hard.
- **Mark shelf.** After shelving 10 books correctly the keeper learns a Mark Shelf ability: mark the shelf you are looking at (free, no cooldown, one at a time); books belonging to it that are unshelved or in the wrong spot glow when the keeper is within 3 ft, upgradeable to 5 ft, 10 ft, then room-wide, and a very costly last upgrade widens the mark from one shelf to the whole bookcase. Reach is straight-line from the keeper. Correctly shelved books stay dark. Every keeper learns it, including late joiners.

## 7. Objectives

An objective system guides progression and teaches the basics. General objectives are simple ("Enter the Reading Room.", "Unlock the door."), about 30 room entries after the tutorial. The tutorial runs: "Pick up your first book", "Shelve the book where it belongs", "Properly shelve 10 books", then "Mark a shelf."

## 8. The reading view

Reading feels like reading a page of a book, not a HUD or popup. The book, scroll or tablet is **held in front of the camera** with the live world behind it, a little dimmed (18%) and blurred. It is never full screen and there is no desk.

- **One piece of art per form** (duodecimo, octavo, quarto, folio, ledger, scroll, tablet): a transparent cut-out with a sidecar of text rectangles. Placement is sized per form: the cut-out is drawn at 0.8 x a form scale of the screen height (duodecimo 0.75, octavo 0.88, quarto 0.95, folio 1.08, ledger 1.04, scroll 1.15, tablet 0.85), never wider than 96% of the screen, centred slightly low (as a book is held). The text rects move with it.
- **Text:** rich text in a period serif, with ink that multiplies the paper so the grain shows through. A book is a two-page spread (the left page index is the bookmark); a single page turns by one; a scroll is one tall window scrolled by wheel, Up/Down or a turn; a ruled ledger sets each line on a rule. The type size follows the image height, so a small book holds fewer words, not smaller ones.
- **Two-page layout.** When a work's body fits one page, title, subtitle and extra lines (author, call number, "as set down by") sit on the **left** page and the body on the **right**. When the body runs past a page, heading then text flows left to right.
- **Controls.** Left and Right (or the shoulder buttons, or X and Z) turn pages; a click on the left or right half turns; F closes; P pins a passage into the journal. Opening and closing a book is instant. Each turn, open and close has its own sound; a heavy leaf and a scroll have their own.
- **Re-layout.** The view re-places its pages after any re-layout, and fetches the book's art ahead so it is ready.
- **Hands.** The keeper's own hands pose to the book's two grips. Because the held book is drawn as interface over the 3D frame, any thumbs lying over the pages need a layer above it.
- **Breathing.** The book bobs slowly and drifts sideways; reduced motion stills it.
- **Presentation only.** Each player reads on their own screen; nothing about it is simulation.
- While reading, the HUD is hidden and returns as it was.

## 9. Journal (the Commonplace Book, J)

- **One section per room.** Each section has a **free-text notes field** the player types into, at every difficulty.
- **Automatic part (Easy and Normal).** Each room's section fills itself: the room's details on first entering, and each fact's plain "what you learned" line once a book teaching it is read. Reading a book (opening it and turning to the relevant page) adds its facts. Each line names its source book.
- **Hard.** Only the notes field plus passages the player pins while reading. Nothing records itself and nothing points at a target.
- Every hintable piece of information is a **fact** with an id; every book declares the facts it teaches, and every fact a puzzle needs is taught by a book reachable before that puzzle.
- **There are no HUD hints on any difficulty**: no hint line under the crosshair. No puzzle or device gives hints.

### Hints (Easy and Normal)

Hints concern a puzzle in progress, in two forms:

| Form | What it does | Easy | Normal | Hard |
|---|---|---|---|---|
| (a) Next step, asked for with Enter | an explicit plain instruction written into the room's journal section, given only once the knowledge the step needs has been read or its book shelved | free | 5, 10, 20 teja for each further step on the same puzzle | none |
| (b) Highlight (H) | the book holding the step's knowledge is highlighted where it lies | free | 3 teja | none |

Silent puzzles have no prompt; their steps are given only once the puzzle has been found. Green notes in the margins are lore, never a hint system.

## 10. Controls

**Keyboard and mouse.** W A S D walk (about 2.5 m/s); hold Shift to sprint (about 4.5 m/s); C crouch; Space jump; left click (or E) take, place and kindle; G set down; R and T turn what you hold; the wheel reorders the held stack; F read, examine and close; X and Z turn the page; P pin a passage; Q cast, N next spell; 1, 2 and 3 for abilities; Enter skips on-screen text; H highlights the book that knows the next step; L is the run-info panel. The full list is in Pause, Controls.

**Gamepad.** Left stick walks; left-stick click runs; A is the high jump; X is action or pick up; right-stick click zooms; B drops the book; D-pad Up and Down reorders the held stack; the D-pad expands or closes the book list; Ability 1 on the D-pad, Ability 2 on LB, Ability 3 on RB. Menus use spatial navigation by D-pad or stick. Upgrades and Compose are reached on a pad through the bag's LB and RB tabs; RB currently serves as the hint button.

## 11. Settings

- **Audio:** Master, Music, Effects and Ambience sliders (the engine's mixer buses; the player's levels are kept in the browser, never in a save).
- **Display:** render scale and a frame cap. There are **no lighting settings**: shadows, SSAO, shafts, the lighting model and presets are not player options. The engine picks lighting quality from the device and a short first-run benchmark.
- **Text speed:** Auto, Normal or Quick, per player. Auto is Quick in New Game Plus. Quick holds a message 2 s + 12 ms a character (Normal 6 s + 35 ms) and runs the door fade in 0.15 s.
- **Gentle possession** (accessibility, per body): a possession episode still comes and its act still happens (with the glow), but the camera, the walk and the player's own commands are never taken. An episode also waits on safe ground (never while a page, menu or journal is open, while falling, or beside a drop).
- **Accessibility** (below): captions, reduced motion, minimum text size, text contrast, UI scale.
- Difficulty is not a setting (see Title).

## 12. Accessibility

All of these are the **player's** and presentation only: kept in the browser, never simulation state, never hashed or sent, so two players with different settings stay in lockstep.

- **Captions.** Three modes: off, **key sounds** (the default), every sound. Key events show by default; detail events (ambience, footsteps, far sounds) only when asked. At most three lines show, oldest first; a caption already showing is refreshed. They fade in over 150 ms and out over their last 400 ms, run 3.5 s by default, and carry a direction mark ("<" left beyond 35 degrees, ">" right, "(behind)" past 135 degrees). They sit in a centred band on dark plates with cream text, with the lower edge at 72% of the screen height so the bottom stays clear, and are drawn over every other UI.
- **Reduced motion.** Defaults to the OS setting until the player chooses. The engine calms its own motion: light flicker swings a quarter as deep and under half as fast; particles move at half speed with 40% turbulence; a burst spreads over a third of a second. The game leaves out head bob, camera shake, screen-edge pulses, flashing and lurches, and stills the reading book.
- **Readable text.** A minimum text size (a floor on every label, button and field in CSS px, grown by the UI scale) and a **text contrast** mode: authored, 4.5:1 (WCAG AA) or 7:1 (AAA), with labels given their own plate where needed.
- **UI scale.** Multiplies every canvas (offsets, sizes, text, borders, hit-testing), 0.5 to 3.
- **Colour.** Information is never carried by colour alone: stratum bands also use a pattern and a tooled numeral, and wings are named in the HUD. A high-contrast option and non-colour cues are extras. A colour-vision check tool tests palettes under protan, deutan and tritan vision.
- **Hover and prompts** use plain words; hints are plain instructions.

## 13. Endings and special screens

- **The endings** are tried in the Returns and are not exclusive: they can be tried in turn on one save before the Turning. The Turning comes only when the last shelf of the player's own wing is filled; the last tried ending's beat lands then, and New Game Plus begins.
- **Write back:** the player's last page lies in the ledger of returns, in the player's own ordinary handwriting, never in the green notes' face or line. **Hold the wheel:** colour drains to about 35% except the green and the pencil, motes freeze, the room's light doubles into a second faint set of shadows; a pencil note writes itself in real time. **Turn together** (hidden): the house's light holds while books lift; green and pencil stand side by side in every margin afterwards. **The Turning:** every book slides off its shelf, the lamps go out room by room over about 6 s, ink lifts as dark motes (all but the green), fade to black over 2 s. **After the Turning:** the Vestibule, desk bare, the house's own card in the letter rack.
- The green hand is the player by inference only: nothing states it and nothing engineers it.
- **New Game Plus** unlocks after any ending. Ending boards show only lines written for the story.
