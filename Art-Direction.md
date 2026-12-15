# Art Direction

The look of Manuscript Mastery, stated as rules. The numbers behind them live in `art/kit_spec.json` and `art/textures/materials.json`. These rules describe the target; most of the art in the game today is placeholder.

## 1. Direction: stylized painterly

The library is a character, so it looks hand-made by one hand. Every object, from a clay tablet to a book from an alternative timeline where magic and engines mixed, is painted with the same brush, palette and light logic. That unity lets many eras read as one place.

"Painterly" means brushwork, palette and simplified shapes. It does not mean baked shading.

**References (the method, not any one title):**

- Hand-painted fantasy environments: broad, confident strokes, value and colour carry the form, chunky bevels, silhouettes readable at a glance.
- Books of Hours and illuminated manuscripts: lapis, vermilion, verdigris and burnished gold on cream vellum. Gold is the one thing allowed to be bright.
- Candlelit Dutch interiors: warm pools of light, deep umber shadow that never goes black, one cool window note.
- Old college and monastic libraries: oak bays, galleries, rolling ladders on brass rails, reading desks with baize, lecterns.

**Shape language.** Simple primitives with generous bevels and turned (lathe) parts; nothing razor-thin. Proportions lean slightly "storybook": legs a touch thick, knobs a touch big. Wear comes from paint (rubbed edges, dust, stains), not from noisy geometry.

**Avoid:** photo-real scans, high-frequency normal noise, pure black or pure white albedo, saturated colour outside accents, chrome-like metal, and visible texture tiling (break it with trims, props and decals).

## 2. No baked lighting

No texture carries light, shadow or ambient occlusion. All of it comes from the engine at run time: its lights, shadows and live screen-space ambient occlusion (SSAO).

- Base colour is the surface's own colour. No occlusion, light or shadow is painted or folded into it.
- The R channel of the ORM map (occlusion) is always white (255).
- Bakes from a 3D-generation or Blender source take the colour pass only, never lighting, shadow or occlusion passes.
- Image-generation prompts ask for flat, even, unlit colour.
- Crevice darkening comes only from the engine's live SSAO.

Treat any occlusion or shading found inside a texture as a bug.

### How the game uses the renderer

The engine's renderer is described on the [Engine-Design](Engine-Design) page. Manuscript Mastery uses it like this:

- **The advanced lighting model**, so the lamps are the light: candles and lamps are point and spot lights, the nearest few of them shadowed.
- **A mood for every room.** Each room carries the engine's per-region grade. Every room's ambient floor is the same deep umber, which is what keeps shadow from ever going black; some rooms also raise their exposure.
- **The endings** use the engine's moments: an eased full-screen grade and a lamp wave that puts the house's lamps out in turn.
- **Dust in the air** is an engine particle emitter in each room, and books carry small particle effects of their own.

## 3. Palette

Albedo stays between **#1B1714** (darkest) and **#E8DFC6** (lightest) so lighting has room. All values are sRGB.

### Base materials

| Material | Base | Accent | Roughness | Use |
|---|---|---|---|---|
| walnut (`wood_dark`) | #3B2618 | #7A4A26 grain | 0.55-0.80 | furniture, panelling |
| oak (`oak_shelf`) | #8A6239 | #5A3C22 grain | 0.55-0.80 | bookcases, treads, drawers |
| leather | #5E2A22 | #8C5A3C rub | 0.45-0.75 | bindings, chair seats |
| vellum | #D9C7A0 | #C2A878 mottle | 0.70-0.90 | pages, scrolls, labels |
| plaster | #B8A98C | #9A917F | 0.85-0.97 | walls (tinted for clay tablets) |
| stone floor | #6E675C | #3A352E joints | 0.60-0.90 | floors |
| brass | #A6823F | #D4B26A; verdigris #4F7A62 | 0.25-0.55, metal 1 | rails, fittings, candle stands |
| baize cloth | #2F4A3A | #4E6B55 nap | 0.90-1.00 | desk tops, book cloth |

### Accents and light

| Role | Colour |
|---|---|
| Gilt (tooling, edges) | #CBA040, highlights #F0D27A |
| Rubric red (lettering pieces) | #7A1E18 |
| Lapis | #2A3A5A |
| Label paper | #E8DFC6 with ink #1B1714 |
| Candle light (warm key) | #FFB347 |
| Fill / window (cool, low) | #6F7FA8 |

Windows show pale "paper-light", not a view: the library has no outside.

### Stratum bands on spines

Every book carries a band on its spine that tells its stratum. Each band has a colour, a pattern and a numeral, so strata stay distinguishable for colour-blind players and in dim light.

| Stratum | Band | Pattern |
|---|---|---|
| 0 Attested | pewter #9C9A94 | plain |
| I Legendary | gold #C9A23A (metallic) | two gilt rules |
| II Divergent | verdigris #3F8A7E | split by a dark line |
| III Projected | cobalt #3E5FB8, glow #7FA8FF | dotted "circuit" line, emissive |
| IV Severed | oxblood #7E1A1A, ember #FF5A1F | scorched, jagged edge, emissive |

- **Tooled numeral.** The Roman stratum numeral (`0`, `I` to `IV`) is blind-tooled (pressed and darker) at the band's right end: a third channel beside colour and pattern.
- **Rubbed until identified.** Every book has a second texture set with the band rubbed to bare, lighter leather: no colour, pattern, numeral or glow. The game shows it until the stratum is identified, then swaps to the full set. Scrolls get an undyed tie; tablets get no pigment.
- **Still Projected books** dull their cobalt band to grey-blue #5F6E86 and lose the glow.
- Scrolls carry the band as the tie ribbon; tablets carry it as pigment on the aisle edge.
- On volume spines the band is **20 mm** wide, so the identify flip reads at 2-3 m and at room scale.
- **Doors** take a stratum colour only when they lead into a single-stratum wing (the Closed Stacks). Every other door stays uncoloured, and no door material may read as a stratum colour.
- **The wheel** is lore only. It is never an object, a motif or a loading mark anywhere in the game.

### Lettering

Everything shipped uses SIL OFL fonts from `art/fonts/`. System fonts are never used. Faces are chosen by stratum first, then era.

| Use | Face |
|---|---|
| Library call-number labels | Courier Prime Bold |
| Stratum III titles | Space Grotesk |
| Stratum IV titles | UnifrakturMaguntia |
| Stratum I titles | Uncial Antiqua (pre-1450 or undated), else Cinzel |
| Ancient / undated | Cinzel |
| Medieval | UnifrakturMaguntia |
| 1450-1830 | IM Fell English SC |
| 1830-1920 | Cormorant SemiBold |
| Modern | Libre Baskerville Bold |
| Body, italics, fallbacks | EB Garamond |
| Handwritten margin notes | one face per hand (for example a rounded marker script for the green notes, a pencil-style face for the pencil notes) |

Front-cover titles follow the historical rule: from about 1830 on, procedural covers carry a title on the front.

## 4. Condition, dust and decals

Book wear follows each book's `physical.condition`.

| Condition | Look |
|---|---|
| pristine | crisp edges, no dust |
| sound (default) | light edge rub, a little dust at the head |
| worn | strong corner and edge rub, paler leather, dust |
| torn | as worn |
| burned | soot blooms on boards and spine, rough and dark |
| water-damaged | a darker tide line across the boards |

Rooms have **dust levels** tied to restoration: L0 restored (clean, warm), L1 light (thin dust on horizontal tops), L2 neglected (grey film, cobwebs at cornices), L3 abandoned (heavy film, scattered debris). Assets are authored at L1; other levels come from a room-wide dust overlay or decals.

Decals are painted RGBA marks in two kinds: multiply (soot bloom, scorch crescent, tea ring, water tide line, ink spill, soot writing) and paint (dust patch, paste smear, chalk ward circle, salt line).

## 5. Scale and units

- **1 unit = 1 metre.** Blender scenes are metric at scale 1.0. Up is +Z in Blender and +Y in the exported glTF. Props face -Y in Blender.
- **Origin at the base** (bottom centre of the footprint). Bookcase bays use the bottom centre of the back face so they sit flat to walls.
- Reference sizes: eye height 1.65, door 2.20, desk 0.76, seat 0.46, bay 2.25, ladder rail 2.05, top-shelf reach about 1.9 without the ladder.
- Movement for scale: walk about 2.5 m/s; sprint about 4.5 m/s.

**Book forms** (height x width x thickness, metres):

| Form | Code | Size | Slot pitch |
|---|---|---|---|
| duodecimo | | smaller than octavo (height about 0.17) | |
| octavo | `""` | 0.230 x 0.150 x 0.040 | 0.046 (20 per bay row) |
| quarto | `q` | 0.300 x 0.235 x 0.050 | 0.056 (16) |
| folio | `f` | 0.420 x 0.290 x 0.065 | 0.072 (13) |
| scroll | `s` | 0.300 long, diameter 0.064, rods to 0.365 | cubbies, 12 per row |
| tablet | `t` | 0.200 x 0.140 x 0.030 | 0.036 (26) |

A book's real `physical.dimensions_cm` scales the blank. A book may be shelved only in a slot it physically fits.

**Architecture.** Rooms use a modular kit: a 1 m grid, a 3 m storey, 0.30 m walls, and standard openings (door 1.2 x 2.4, great door 2.4 x 2.8, windows, arch, book drop). Interiors are dark-wood panelled to 1.2 m (2.4 m in double-height halls) under limewashed plaster. Floors are flagstone in work rooms, black-and-white marble in halls, oak planks in studies.

**Doors** come in classes with their own mesh and sound: oak, hidden bookcase, iron vault, curtain and trapdoor.

## 6. Texture density and budgets

| Class | Target |
|---|---|
| Books handled close | about 1,100-1,400 px/m, one 512 px cover texture per book (1024 px for hero books) |
| Furniture | about 400-700 px/m, one baked atlas per prop |
| Shelving wood | 1,024 px/m tiled (target) |
| Walls, floors | 512 px/m, tiled 2 m per repeat (target) |
| Small brass | 4,096 px/m, tiled 0.25 m per repeat |

Prop bake size follows the prop's size: props about 1 m or under bake at 512 px; large hero pieces at 1024 px. Normal and ORM maps may be half the base-colour size.

**Triangle budgets (LOD0):** book at most 60; scroll 300; tablet 150; bookcase bay 1,000; ladder, chair and lectern 600; desk and candle stand 1,200; hero prop 5,000; wall, floor or ceiling module 200; stair or gallery run 700; small prop 500. Every mesh stays under 65,535 vertices.

**Per-room targets:** at most about 150k visible triangles, 300 draw calls after instancing, and an 8 MB download.

**GPU texture memory has no per-room cap.** There is one total budget for everything resident at once, enforced by the engine's distance-based mip residency (see Engine Design). Per-room texture size is reported for information only.

## 7. Naming and export

| Thing | Pattern |
|---|---|
| Visual mesh (LOD0) | `SM_<Asset>` (LODs `_LOD1`, `_LOD2`) |
| Collision proxy | `COL_<Asset>_<Part>`, with a `collider` extra: box, convex or capsule |
| Attachment point | `SOCKET_<Name>` |
| Texture source | `T_<Material>_<model>.png` |
| Material maps | `<material>_<basecolor\|normal\|orm\|emissive>.png` |
| Book covers | `<book id>_<map>.png` |

- ORM packs R = occlusion (always white), G = roughness, B = metalness. Normals are tangent-space, OpenGL convention.
- One `.glb` per asset: binary glTF, +Y up, modifiers applied, custom properties on, no cameras, lights or animation (except skinned characters). One material and one primitive per visual mesh; multi-material props bake to an atlas first. The LOD0 mesh is `meshes[0]`.
- 2D images (texture sources, cover art, concepts, interface art) and 3D models are produced with the project's generation tools and then fitted: voxel-remeshed, decimated, baked with a colour pass only, given collision boxes and an LOD.

## 8. Bookcases and books

- **Whole bookcases, own placement.** Each themed bookcase is modelled as one whole object. Each shelf carries its own book placement, authored per design as row markers and a slot layout. Chunking designs around a prefab bay is not used.
- **Variety.** Aim for bold variety, even within one room, as long as it fits the room's theme: built-in, curved, figural, themed materials.
- **Capacity.** Ornate cases hold fewer books per metre of wall. The shortfall is made up with freestanding runs of themed cases out in the open floor (aisles, islands, alcoves), which means cases in the open need presentable backs or double-sided versions.
- **Standing books.** Shelved books stand upright with the spine out, each work a matching set side by side in volume order, with numerals on the spines. Never face-out on the wide side.
- **Volumes.** A binding belongs to a work; its volumes differ only by number, thickness and stratum band. One volume mesh per format and thickness class carries the band and numeral regions merged in. Each room holds more than a thousand individual volumes; each volume shows only a paragraph or two of text.
- **The mess.** Strewn books lie horizontal, never upright, each resting on a cover (not the spine, fore-edge or end). Some sit in a handful of piles; the rest are scattered. A pile is a low, messy, slumped heap, wider than tall and under about 0.5 m high; never a tower. Mix sizes. Narrow ring-floored rooms keep a low continuous bank (0.3-0.4 m) of books against their cases instead of separate heaps. Rooms must never look barren: themed dressing fills free floor, kept clear of paths, doors and case faces.
- **Severed strays.** A cursed (Stratum IV) book lying in an ordinary room carries a subtle tell that differs in shape, not only colour: a mark on the book (charred edges and ember hairline for hot, lead caps for immovable, frost crystals for recursive, a brass compass-rose plate for possession), a fixed decal where it rests, and a quiet ambient particle. Nothing acts at rest: the book never turns, pulls or marks a home.
- **Closed Stacks:** no anterooms. Their books are scattered through the whole house.

## 9. No baked-in books

No model or texture carries baked-in books, scrolls, tablets, ledgers or loose pages. Anything meant to hold books (trolleys, racks, cabinets, crates, lecterns, desks, pigeonholes, a toppled case) is modelled empty and filled at run time with real, pick-up-able book items. A piece that is only books (a frozen cascade, a ledger pile) is dropped. Carved relief (a book carved in stone) and charred paper debris are allowed.

## 10. The held book in the reading view

Reading is not a full-screen page. The book, scroll or tablet is **held up in front of the camera** with the live world behind it. There is no desk, lectern or seat.

- One piece of page art per book form (duodecimo, octavo, quarto, folio, ledger, scroll, tablet): a transparent cut-out of the held object with no background or furniture.
- Each cut-out has a sidecar listing its text rectangles (fractions of the image) and its form; the engine lays text into them.
- The world behind is dimmed and softly blurred; the book breathes slowly (a gentle bob and sway) and is still under reduced motion.
- When the body text of a two-page book fits one page, the title, subtitle and extra lines (author, call number, "as set down by") go on the left page and the body on the right. When the body runs past one page, the heading and text flow left to right.
- The book in the world and the book in the hands must match: a held stack is held **spine toward the player**, so titles are readable, and each held book looks like the actual book that was picked up (its own look and size).

## 11. The hands

Every player's own first-person view uses one skinned model of the keeper's hands and forearms: bare hands and forearms in a bottle-green knitted cardigan with oxblood ribbed cuffs and linen shirt cuffs. About 28,800 triangles, one material, 51 joints (per side: upper arm, forearm, hand, five digits of three phalanges each, a palm bone per digit and two forearm twist bones), and 39 clips at 24 fps.

- **Frame.** The model is parented to the camera at the origin, authored in the camera's frame (forward -Z, up +Y). It is framed for a 50 degree vertical lens at 16:9. At rest the right hand peeks in at the lower right.
- **Wall clipping.** The hands reach up to 0.56 m ahead. If they cut into walls, scale the root uniformly about the camera (for example x0.6; it looks identical in perspective) or draw them in a layer after a depth clear. The hands also draw in the depth prepass so ambient occlusion treats them correctly.
- **Sockets.** `SOCKET_Stack` and `SOCKET_Stack_L` (on the left hand: the held stack, narrow and wide grips), `SOCKET_Letter` (right hand: a letter held up to the eye), `SOCKET_Book` (right hand: an open book, tipped 35 degrees toward the eye), `SOCKET_Grip_R` (right hand: a book shelved, taken, bagged or thrown), `SOCKET_Flame` (a fingertip flame), `SOCKET_Cast_R/L` (spell particles at the palms). Each socket's frame is the object lying in place, so attach with zero rotation.
- **Clips.** Idle; hold a stack of 1 to 4 (small grip for duodecimo and octavo, wide grip for any quarto or folio); hold a letter; shelve; pick up from floor, heap, shelf or satchel; put into the satchel; throw; walk and sprint (empty or carrying); read hold and page turn in four widths (narrow, octavo, wide, folio); cast (seven elements, played in pairs for a composed spell); light a lamp; and recoils for curses (hot, heavy, repel, possess, loop, flee). Loops are holds, reads and idle; casts and lamp lighting start from the idle pose; recoils start and end on the one-book hold pose. Crossfade about 0.15 s between clips.
- **A taller stack** is held lower and further out so four books stay in view within 0.6 m of the eye.
- **Grip rule.** Hands must visibly grip whatever they carry (scroll, book, stack): touching it, with natural finger curl, never floating or levitating.
- **Not modelled:** a left-handed variant, wet or burnt hand states, and a per-form grip for scrolls and tablets beyond the shared stack grips.

### The keeper's body (what other players see)

Every player is a literal clone of the keeper: an archivist in a bottle-green knitted cardigan with oxblood cuffs, a mustard waistcoat, linen shirt, brown corduroys and brogues. The head is a smooth, solid, featureless black shape, so it gives no identity. About 1.84 m tall, origin at the feet, facing -Z, 18 joints, with an LOD1. Clips: idle, walk, sprint, carry, shelve, read, cast and recoil. It is hidden for the local player, who sees their own hands instead. There is no colouring, tint, numeral or other art that tells one player's body from another's.
