# Build, Play & Discover — Art Direction

**Document:** 02 — Art Direction  
**Version:** 1.0 — Production direction for the first 20 levels  
**Platform:** Browser first, mobile and desktop  
**Mode:** Single player  
**Art style:** Hybrid — Handcrafted 3D  
**Audience assumption:** Children aged **5–9 years**, with a parent or older sibling nearby. This age range is an assumption to be validated in playtesting; it drives target size, reading level, colour contrast, and animation speed throughout this document.

> **Original IP note:** The game is inspired by the *feeling* of surprise-toy unboxing and DIY assembly. It must not copy Kinder or any other brand's name, logo, egg/capsule trade dress, colour blocking, characters, packaging, or toy designs. Every toy, mascot, icon, and environment in this document is original.

---

## 1. Art Vision

### 1.1 One-sentence vision

A warm craft table comes to life: chunky cardboard, paper, wood, and matte-plastic toy pieces pop out of a surprise box, click together in satisfying 3D, and then play.

The child should feel three things in the first ten seconds: **“I made this,” “I understand what to do,”** and **“I want to see what it does.”** Beauty serves those feelings. If a visual choice makes assembly harder to read, it is wrong for this game, however pretty it looks in a screenshot.

### 1.2 Art pillars

| Pillar | What it means | Production test |
|---|---|---|
| **1. Handmade, not messy** | Visible craft materials, soft edges, gentle imperfections | Can a child name the material — cardboard, wood, paper, plastic — at a glance? |
| **2. Chunky and readable** | Big silhouettes, thick parts, few tiny details | Is every grabbable piece recognisable at 64 px on a phone? |
| **3. Joyful colour, calm screen** | Saturated toy colours on a quiet warm background | Does only one thing shout for attention at a time? |
| **4. Build, then play** | Assembly is clear; the finished toy earns motion, sound, and a small world | Does the finished toy look more alive than its pieces? |
| **5. Safe and kind** | No scary faces, no failure-red screens, no visual punishment | Would a five-year-old feel encouraged after a wrong placement? |

### 1.3 Reference direction — what to borrow, what to avoid

Borrow *principles* only: paper-cut layering, rounded toy photography, stop-motion warmth, primary-shape design. Never borrow identifiable characters, logos, packaging, or toy silhouettes. Label references “reference only — do not trace.”

---

## 2. Visual Identity and Logo Direction

### 2.1 Identity idea: “The Craft-Box World”

The identity is a friendly surprise craft box that is also a stage. The box is coral-red with a cream lid stripe and a simple white starburst seal — original geometry, not an egg and not a capsule. Pieces burst upward in an arc: a wheel, a wing, a roof, a flag. This single image explains the game without words: open, build, play.

### 2.2 Logo lockup

- **Wordmark:** “Build, Play & Discover” in a rounded, extra-bold display face, stacked in three lines for square icons and set on one line for wide banners.
- **Colour treatment:** “Build” in Coral Pop, “Play” in Lagoon Teal, “Discover” in Grape Soda, all with a soft cream outline and a very subtle bottom shadow so the logo survives busy backgrounds. Never place the three-colour wordmark directly on a saturated photo or 3D scene without the cream backing shape.
- **Symbol:** The craft box with three pieces arcing out. The symbol must work alone as favicon, app icon, loading mark, and social avatar.
- **Clear space:** Half the height of the box symbol on all sides. Minimum digital width: 96 px for the full lockup, 24 px for the symbol alone.
- **Do not:** stretch, rotate more than 3°, add gradients inside letters, add a drop shadow darker than 20% opacity, or recolour the wordmark to navy/gold or forest-green/lime schemes. This game has its own identity.

### 2.3 Key art composition

Hero key art shows the finished toy large and central, pieces orbiting in a loose arc, mascot waving from lower-left, and the world as a simple curved backdrop — never a cluttered room. One toy, one promise, one glance.

---

## 3. Colour Palette

### 3.1 Core palette

This palette is deliberately distinct: warm cream, coral, apricot, lagoon teal, sky soda, and grape. It avoids generic navy/gold and forest-green/lime combinations.

| Name | Hex | Role |
|---|---|---|
| Craft Cream | `#FFF6E9` | Main background, cards, logo backing |
| Warm Paper | `#FFE8C7` | Secondary panels, tray interior |
| Coral Pop | `#FF6B5A` | Primary action, box, “Build” |
| Raspberry Jam | `#D64570` | Accents, ribbons, hearts, rare rewards |
| Sunny Apricot | `#FFB84D` | Highlights, stars, “warm” feedback |
| Butter Yellow | `#FFD93D` | Sparkles, lamps, small accents only |
| Lagoon Teal | `#1FA8A0` | Secondary action, “Play”, success states |
| Sky Soda | `#4FC3E8` | Sky, water, information, calm UI |
| Grape Soda | `#7B61C9` | “Discover”, magic, night accents |
| Cocoa Ink | `#3D2C29` | Text and outlines — warm near-black, never pure black |
| Soft Shadow | `#E8D5BE` | Baked shadows on cream, dividers |

### 3.2 Usage proportions

Aim for this balance on any gameplay screen:

| Proportion | Colours |
|---|---|
| ~55% | Craft Cream / Warm Paper backgrounds |
| ~20% | One world colour family (sky, garden, sea, or carnival) |
| ~15% | Toy piece colours — maximum three saturated hues per toy |
| ~7% | Coral Pop / Lagoon Teal for actions and feedback |
| ~3% | Butter Yellow / Raspberry Jam sparkle accents |

If a screen feels noisy, remove saturation from the background first, never from the piece the child must grab.

### 3.3 Colourblind-safe and contrast rules

- Never encode meaning by red-versus-green alone. Correct placement uses teal glow **plus** a check/star shape, a snap sound, and motion. Wrong placement uses a gentle wiggle and a dotted outline — not a red flash.
- Piece-matching cues combine colour with **shape, pattern, and icon**: stripes, dots, stars, or zigzags baked into the texture. A child who cannot distinguish two hues can still match the pattern.
- Body text (Cocoa Ink on Craft Cream) exceeds WCAG AA contrast. White text is allowed only on Coral Pop, Lagoon Teal, Grape Soda, or Cocoa Ink at large sizes (18 px+ bold) and must be checked with a contrast tool before ship.
- Butter Yellow and Sunny Apricot never carry text and never sit behind white icons.
- Every interactive element has a visible non-colour cue: raised edge, outline, icon, or shadow.

---

## 4. Materials — How Each Reads in 3D

Materials are the soul of “Handcrafted 3D.” Each material gets a distinct silhouette treatment, texture, roughness, and edge behaviour so children learn to read them.

| Material | Visual cues | Texture | Roughness / finish | Edge treatment |
|---|---|---|---|---|
| **Cardboard** | Kraft tan, visible fluting on cut edges, slight fibre noise | 512 px tileable fibre + edge stripe texture | Roughness 0.9, no metalness | Slightly soft bevel; fluted edge strip on thick parts |
| **Coloured paper / card** | Flat saturated colour, faint paper grain, white core on folds | Subtle grain overlay at 10–15% opacity | Roughness 0.85 | Crisp fold lines, tiny corner rounding |
| **Painted wood** | Visible grain under paint, warmer highlights | Grain texture multiplied under colour | Roughness 0.6 | Generous rounded bevel, like a wooden toy |
| **Natural wood** | Honey tone, long grain, end-grain rings on cut faces | Two textures: side grain + end grain | Roughness 0.65 | Rounded, sanded look |
| **Matte plastic** | Smooth, even colour, soft specular highlight | Almost no texture; faint mould line optional | Roughness 0.35–0.45 | Largest bevels; chunky, safe-toy feel |
| **Felt / fabric** | Fuzzy rim light, stitched seams | Noise texture + dashed stitch decals | Roughness 1.0 | Thick, puffy silhouette |
| **Metal (rare)** | Brushed, only for axles, bells, keys | Light anisotropic streaks | Metalness 0.9, roughness 0.35 | Small parts only; never sharp |

Rules: no glossy “realistic plastic,” no chrome, no dirt/grunge, no photoreal wood. Imperfections are gentle — a slightly uneven painted stripe, a paper fold — never damage, stains, or wear that reads as “broken.”

---

## 5. Shape Language

- **Rounded everything.** Minimum bevel radius on grabbable pieces: visually equivalent to 4–6 mm at toy scale. No sharp points; spikes, beaks, and antennae end in balls or soft cones.
- **Chunky proportions.** Heads and wheels are oversized by 20–40% versus realism. Limbs, axles, and connectors are thick enough to read as silhouettes. If a part would snap on a real toy, thicken it.
- **Silhouette first.** Design each toy as a black silhouette before colouring. A boat, plane, house, or animal must be identifiable from outline alone. Internal detail never rescues a weak silhouette.
- **Primary shapes.** Build from circles, rounded rectangles, capsules, and soft triangles. Reserve complex curves for hero toys.
- **Connector honesty.** Pegs, slots, tabs, and snap points are visibly shaped and consistently coloured in Sunny Apricot across all toys, so children learn one visual language: “apricot part clicks into apricot socket.”
- **Scale consistency.** All toys sit within a shared stage footprint (roughly a 3 × 3 unit base). A mouse toy and a bus toy differ in proportion, not in screen dominance.

---

## 6. Environments — First 20 Levels

Four worlds of five levels. Each world is a simple curved diorama stage — a craft-table surface, a soft backdrop arc, and 3–5 large props — so the toy remains the hero and browser performance stays high.

| World | Levels | Setting | Palette shift | Example toys (original) |
|---|---|---|---|---|
| **1. Home & Garden** | 1–5 | Craft-table cottage garden, felt fence, paper flowers, pegboard backdrop | Cream, apricot, coral | Cardboard cottage, watering-can robot, paper treehouse, bakery cart, reading nook |
| **2. Wheels & Wings** | 6–10 | Rounded play mat road, soft hills, bunting, cloud props | Coral, sky, butter accents | Wooden race car, cargo tricycle, fire truck, paper plane launcher, flying bus |
| **3. Sea & Sky** | 11–15 | Plank dock, soft waves, lighthouse silhouette, drifting clouds | Sky soda, teal, coral | Wooden sailboat, turtle submarine, lighthouse, rainbow kite, cardboard rocket |
| **4. Music, Magic & Machines** | 16–20 | Craft stage with curtains, gears, stars and celebration bunting | Grape, raspberry, butter | Music box theatre, cardboard robot, train station, telescope, celebration castle |

Environment rules: backgrounds use 30–50% lower saturation than toys; props never use apricot connector colour; no readable text in environments; each world has one gentle ambient motion (swaying bunting, drifting cloud, bobbing waves) at low amplitude so it never competes with assembly.

Expansion to 200 levels reuses this diorama system with new palette shifts, prop kits, and seasonal variants rather than new rendering technology.

---

## 7. Lighting and Shadows for Browser Performance

- **One directional light** (warm white, `#FFF1DC`) as the sun/key light, plus a hemisphere light (sky `#DFF3FF`, ground `#FFE8C7`) for soft fill. No dynamic point lights in gameplay; lamps and glows are emissive materials plus sprite halos.
- **Shadows:** One 1024 × 1024 shadow map on desktop, 512 × 512 on low-end mobile, covering only the stage. Pieces in the tray use fake blob shadows (soft radial-gradient sprite) instead of real shadow casting.
- **Baked ambience:** Bake ambient occlusion into piece textures or vertex colours in Blender. This gives the handcrafted depth without runtime cost.
- **Tone:** ACES filmic tone mapping at modest exposure, or the engine equivalent, tuned so Craft Cream stays cream and Coral Pop does not clip to red. Test on a low-brightness phone outdoors.
- **No post-processing stack** beyond optional FXAA/MSAA. Bloom, depth of field, and motion blur are banned: they cost performance and blur small hands' targets.
- **Performance budget:** Target 60 fps on a mid-range Android phone in Chrome; degrade shadow resolution and pixel ratio (cap at 2, drop to 1.5) before touching toy quality.

---

## 8. Camera Framing

- **Perspective camera, 35–40° field of view** — gentle depth without wide-angle distortion that makes pieces hard to judge.
- **Default framing:** Toy stage centred slightly above middle; tray occupies the bottom 22–28% of the screen in portrait, left or bottom strip in landscape. The finished-toy celebration moves the camera 10% closer, never a dramatic zoom.
- **Orbit:** Limited drag-orbit (±35° horizontal, 15–55° vertical) with soft return to the home angle after 2 seconds idle during assembly. Children must never get lost behind the toy.
- **Safe margins:** No interactive piece within 24 px of a screen edge; HUD respects phone notches and browser chrome.
- **Snap feedback framing:** When a piece is picked up, its target socket pulses gently. The camera does not move during a drag — stability beats cinema for young players.

---

## 9. Character / Mascot Direction

**Pip, the Paper-Crane Pal** — an original guide character. Pip is a small origami-style crane folded from cream paper with coral wing tips, a round body (origami softened into chunky 3D), big friendly eyes, and a tiny apricot scarf. Pip never speaks in long sentences; Pip demonstrates: pointing a wing at the tray, nodding at a correct snap, doing a happy loop at completion.

- Pip is a helper, never a judge: no frowns, no head-shaking, no “wrong” poses. Confusion pose is a curious head tilt.
- Animation set: idle bob, wing-point, nod, celebrate loop, sleep (idle timeout), wave (session start/end).
- Pip occupies a consistent corner position and never covers the tray or socket.
- No licensed-character resemblance: Pip's proportions, scarf, and colour blocking are documented in the character sheet and checked during IP review.

---

## 10. UI Art

### 10.1 Principles

Icons first, words second. A child who cannot yet read must be able to play: every button pairs a large pictogram with an optional short label. Touch targets are minimum 56 × 56 px, ideally 64 px, with 12 px gaps.

### 10.2 Components

| Component | Direction |
|---|---|
| **Primary button** | Coral Pop rounded rectangle, 16 px radius, cream icon, soft bottom edge (4 px darker coral) for a “squishy toy button” feel |
| **Secondary button** | Lagoon Teal, same geometry |
| **Icon buttons** | Cream circles with Cocoa Ink pictograms: play triangle, house, speaker, gear, star, arrow |
| **Piece tray** | Warm Paper rounded panel with stitched-edge border; pieces sit in soft circular wells with blob shadows |
| **Progress** | Row of stars that fill with Sunny Apricot and a tiny pop; never a percentage number for children |
| **Level select** | World diorama thumbnails as rounded cards; locked levels show a sleepy cloud, not a padlock or grey “denied” state |
| **HUD** | Minimal: home, sound, progress stars, Pip corner. No timers, no scores, no currency counters in the first 20 levels |

### 10.3 Icon style

Thick 4–6 px rounded strokes, filled shapes, one idea per icon, tested at 32 px. No text inside icons, no cultural idioms that need explanation, no red “X” for mistakes — use a curved “try again” arrow.

---

## 11. Typography

- **Display / headings:** A rounded extra-bold face in the family of Fredoka or Baloo 2 — friendly, chunky, highly legible. Used for logo, world names, celebration words.
- **UI / labels:** A rounded sans with clear letterforms (e.g., Nunito ExtraBold) at minimum 18 px for child-facing labels, 16 px for parent-facing text.
- **Bangla + English:** The game must support Bangla and English from the start. Pair the Latin display face with **Hind Siliguri** or **Noto Sans Bengali** (Bold) for Bangla, matched in visual weight and x-height as closely as possible. Test mixed lines (e.g., “Level ৩ / Level 3”) for baseline alignment. Numerals may be offered in Bangla or Latin per language setting.
- **Rules:** Sentence case, short words, generous line height (1.3+), never all-caps for child text, never condensed faces, never text baked into 3D textures (localisation and readability).

---

## 12. Animation Principles

Animation is the reward. It must feel springy and kind, never frantic.

| Action | Timing | Motion |
|---|---|---|
| Piece pickup | 120 ms | Scale to 1.06, lift shadow grows, slight tilt toward camera |
| Piece drag | Continuous | Piece lags 40 ms behind finger with soft easing; socket pulses at 1 Hz |
| Correct snap | 180 ms | Piece settles with overshoot easing; squash to 0.94 then stretch to 1.03, back to 1.0 |
| Wrong placement | 300 ms | Gentle 6° wiggle twice; piece floats back to tray over 350 ms |
| Toy complete | 600 ms | Toy hops once (squash 0.90 → stretch 1.08), Pip loops, confetti burst |
| Toy play action | 1.5–3 s loop | Toy's special motion: wheels roll, wings flap, sail fills, bell rings |
| Button press | 100 ms | Scale 0.95, bottom edge compresses, release overshoot |

- **Squash and stretch limits:** Never below 0.88 or above 1.12 on any axis; volume roughly preserved. Faces never distort.
- **Easing:** Ease-out for arrivals, ease-in-out for travel, one gentle overshoot for celebrations. No linear motion except slow ambient loops.
- **Reduced motion:** Respect `prefers-reduced-motion` and an in-game parent setting: confetti becomes falling stars at low speed, hops become fades, camera stays fixed.

---

## 13. VFX

Restrained, warm, and readable:

- **Confetti:** Paper rectangles and circles in palette colours, 40–60 particles, gravity-soft fall, 1.2 s life. Paper, not metallic foil.
- **Sparkles:** Four-point stars in Butter Yellow, maximum 12 at once, only on snap and completion.
- **Snap ring:** Expanding soft ring in Lagoon Teal at the socket, 300 ms.
- **No** screen shake, flash frames, particle explosions, or full-screen overlays. VFX never cover the piece being placed.
- All VFX use pooled sprites/instancing; zero per-frame allocation in the render loop.

---

## 14. Sound and Music Direction (Summary)

Sound is half the “click.” A soft wooden *tok* for snap, paper rustle for pickup, gentle marimba/xylophone arpeggio for completion, and a calm ukulele-and-music-box loop per world at low volume. No buzzers, no failure sounds, no sudden loud peaks; master loudness normalised for small speakers and headphones. Every sound has a visual equivalent (Section 3.3), and a single large speaker icon mutes everything instantly. Voice, if added later, is short encouragement in Bangla and English, recorded warmly — never synthetic-sounding text-to-speech for children.

---

## 15. Asset Technical Specifications

### 15.1 Polygon and texture budgets

| Asset | Triangle budget | Texture budget |
|---|---|---|
| Single piece | 300–1,500 tris | Shares toy atlas |
| Assembled toy | ≤ 15,000 tris (hero ≤ 25,000) | One 1024 × 1024 atlas (512 on low-end) |
| Mascot (Pip) | ≤ 8,000 tris | 512 × 512 |
| Environment diorama | ≤ 30,000 tris | Two 1024 × 1024 atlases max |
| Full scene on screen | ≤ 120,000 tris mobile, ≤ 180,000 desktop | ≤ 8 MB textures loaded per level |

### 15.2 Blender → glTF/GLB export

- Model in metres; toy stage footprint ≈ 3 × 3 units; apply all transforms before export.
- Export **GLB** (binary glTF) with +Y up, applied modifiers, tangents exported, vertex colours preserved, animations baked at 30 fps with named actions.
- Materials: Principled BSDF only, mapped to glTF metallic-roughness; no procedural nodes in final assets — bake to textures.
- UVs: single non-overlapping UV set per atlas; 4 px minimum padding at 1024 to prevent bleeding; mirrored UVs allowed only on symmetric non-text parts.
- Compression: Draco or Meshopt geometry compression and KTX2/Basis texture compression for delivery, with uncompressed fallback tested in target browsers.
- LOD: One LOD1 at ~50% triangles for environment props; toys rely on budget discipline rather than LOD switching during assembly.

### 15.3 Naming conventions

`BPD_[World]_[Toy]_[Part]_[Variant]_v###` — for example `BPD_W01_DuckCart_WheelL_A_v003`, `BPD_UI_IconPlay_v002`, `BPD_ENV_Garden_HillLarge_v001`. Lowercase file names on disk, no spaces, no “final_final.” Version increments on every art change that reaches the game.

### 15.4 Pivot and snap-point rules

- Each piece's origin sits at its **snap point** — the exact location that must coincide with the socket — not at its geometric centre.
- Socket empties are named `SOCKET_[PartName]` and oriented so +Z faces outward from the toy, +Y is up in assembled pose.
- Assembled pose is the zero pose: piece local position (0,0,0) at socket equals correct placement. Tray pose is stored as data, never baked into the mesh.
- Connector pegs/slots are modelled as real geometry (not normal-map fakes) so silhouettes teach assembly.

---

## 16. AI-Assisted Asset Workflow

AI assistance speeds exploration; humans own the final asset and the IP risk.

1. **Concept:** AI image tools may generate mood, palette, and silhouette studies from text prompts describing original toys. Prompts must not name or evoke existing brands, characters, or copyrighted toys.
2. **Selection:** Art lead picks directions against Sections 1–5; rejected AI images are archived as reference, never shipped.
3. **Modelling:** Final meshes are built or substantially rebuilt in Blender by a human. AI-generated 3D meshes, if used as a base, require full retopology, UV, pivot, and material cleanup to meet Section 15.
4. **Texture:** AI textures are repainted/baked into the atlas style; no raw AI texture ships with visible artefacts, fake text, or watermark-like patterns.
5. **IP check:** Every toy passes a similarity review — silhouette, colour blocking, name, and packaging — against known surprise-toy products. Any doubt means redesign.
6. **Provenance log:** Each asset records tool, prompt summary, human author, and cleanup steps, so the studio can answer ownership questions later.

---

## 17. Do / Don't Examples (in Words)

| Do | Don't |
|---|---|
| A coral cardboard boat with apricot pegs, teal sail, dotted pattern on the hull | A glossy red-and-white capsule-shaped boat that echoes existing surprise-toy packaging |
| Chunky wooden wheels with visible grain and rounded edges | Thin realistic tyres with tread detail a child cannot read |
| Cream background, one saturated toy, calm sky arc | Saturated rainbow background competing with a rainbow toy |
| Pip tilts head curiously when a piece returns to the tray | Pip frowns, shakes head, or a red X appears |
| Star progress fills with a pop and a soft *tok* | Timer counts down, score deducts, buzzer sounds |
| Bangla and English labels in matched rounded type | English-only text baked into a 3D sign |
| Paper confetti, 50 pieces, gentle fall | Full-screen flash, screen shake, particle explosion |

---

## 18. Art QA Checklist

Before any level is called done, verify:

- [ ] Toy identifiable from silhouette alone at 64 px
- [ ] Every piece recognisable in the tray without colour (greyscale test)
- [ ] Apricot connectors consistent; sockets pulse and read at arm's length
- [ ] Palette proportions within Section 3.2; no navy/gold or forest-green/lime drift
- [ ] Text contrast checked; Bangla and English both rendered and proofread
- [ ] Touch targets ≥ 56 px; no interactive element within 24 px of screen edge
- [ ] Triangle/texture budgets met; GLB loads compressed and uncompressed
- [ ] Pivots at snap points; assembled pose is zero pose; naming convention followed
- [ ] Animation timings within Section 12; reduced-motion mode tested
- [ ] 60 fps on target mid-range Android; shadow and pixel-ratio fallbacks verified
- [ ] IP similarity review signed off; AI provenance log complete
- [ ] Playtested with at least one child in the assumed 5–9 range; confusion points logged as art bugs, not child errors

---

## 19. Closing Direction

If the team remembers one line, let it be this: **the toy is the hero, the child's hands are the story, and everything else is a warm, quiet stage.** Build the first 20 levels to that standard, and the road to 200 is a matter of new toys and new worlds — not new rules.
