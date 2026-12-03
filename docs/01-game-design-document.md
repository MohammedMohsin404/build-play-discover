# Build, Play & Discover — Professional Game Design Document

## 1. Document Control

| Field | Detail |
|---|---|
| Project | Build, Play & Discover |
| Document | Game Design Document (GDD) |
| Version | 1.0 |
| Status | Production-ready draft for prototype and vertical slice |
| Date | 3 December 2026 |
| Platform | Browser first — mobile and desktop |
| Mode | Single player |
| Art direction | Hybrid — Handcrafted 3D |
| Assets | Custom 3D assets, Blender, AI assistance |
| Scope | First 20 levels, expandable to 200 |
| Stack | TypeScript, Vite, Three.js |
| Model format | glTF / GLB |

### Purpose

This document defines the game clearly enough for design, programming, 3D art, audio, and playtesting to proceed without guessing. It covers the player experience, mechanics, first 20 levels, interface, child safety, technical architecture, asset pipeline, performance budgets, roadmap, and expansion path.

### Locked decisions

1. The game is called **Build, Play & Discover**.
2. Children assemble a 3D toy from pieces, then play with the finished toy.
3. The style is **Hybrid — Handcrafted 3D**: polished 3D that looks made from cardboard, paper, wood, fabric, and friendly plastic.
4. It launches in the browser for mobile and desktop.
5. It is single player.
6. Assets are custom-made mainly in Blender, with AI used only to assist concepts, variations, textures, or production.
7. Release scope is 20 levels; systems and data must support 200.

### Assumptions to validate

- **A1 — Age:** Primary audience is **5–9 years old**. The inspiring child's exact age is unknown, so validate through playtesting.
- **A2 — Session:** A session lasts 5–15 minutes; one level takes 2–5 minutes.
- **A3 — Reading:** Some players cannot read fluently, so icons, animation, colour, sound, and optional voice must carry play.
- **A4 — Devices:** Many players may use low- or mid-range Android phones.
- **A5 — Adults:** A guardian may help with setup and settings, but the child should play independently.
- **A6 — Business model:** MVP has no ads, purchases, loot boxes, accounts, chat, or social features.

### Intellectual-property boundary

The game is inspired by the general pleasure of surprise DIY toys and by a child assembling toys herself. It must be original IP. Do not use third-party toy branding, logos, characters, packaging trade dress, capsule designs, slogans, or recognisable product shapes. Names, worlds, toys, artwork, sounds, and presentation must be original.

## 2. Vision

### One-sentence vision

**Build, Play & Discover is a gentle 3D browser game where children open a surprise maker box, assemble a handcrafted toy piece by piece, customise it, play with it, and proudly place it on their collection shelf.**

### Player fantasy and emotional arc

The player is a young maker. Each level moves through wonder (closed box), discovery (pieces revealed), agency (choosing and placing pieces), understanding (the toy makes sense), pride (final click), play (the toy comes alive), and ownership (shelf collection).

Many puzzle games end at the final piece. Here assembly is the middle: a rocket launches, a boat sails, a robot dances, a kite flies, or a music box plays. The child does not merely solve the toy; the child brings it to life.

### Design pillars

1. **“I made this.”** Assistance supports authorship; the game never silently completes the toy.
2. **No failure, only discovery.** No timers, lives, punishment, or game-over screens.
3. **Build, then play.** Every toy needs a meaningful play interaction.
4. **Handmade warmth.** Materials, light, animation, sound, and UI feel tactile, like a craft table.
5. **Clear without reading.** Shape, motion, icons, colour, and sound communicate the next action.
6. **Safe by design.** No personal data, account, chat, purchase pressure, or compulsive retention mechanics.

## 3. Target Audience

**Assumption:** Children aged 5–9 who enjoy toys, puzzles, crafts, construction, animals, vehicles, music, and imaginative play.

| Age | Likely abilities | Design response |
|---|---|---|
| 5–6 | Developing motor control; limited reading | Larger/fewer pieces, generous snapping, strong hints, short levels |
| 7–8 | Better spatial reasoning; simple instructions | Rotation, connectors, customisation, 8–14 pieces |
| 9 | More patience and mastery seeking | Multi-step builds, detail, optional goals, richer play |

Do not label children by age in-game. Younger children can replay early levels; older children can progress quickly.

Parents and guardians are the secondary audience. They value calm play, no advertising or purchase pressure, creative problem-solving, natural stopping points, no installation or account, and clear sound/motion controls. Family co-play is welcome but never required.

The MVP is not for competitive play, speedrunning, rarity collecting, trading, leaderboards, user-generated content, or social sharing by children.

## 4. Core Loop

### Level loop

1. Choose an unlocked maker box.
2. Tap to open it and reveal pieces.
3. See a silhouette or soft preview hint.
4. Drag, rotate, and snap pieces into place.
5. Complete the toy and celebrate.
6. Customise colours, patterns, stickers, or accessories where supported.
7. Enter the play-test phase and interact with the toy.
8. Receive a maker badge or discovery card.
9. Place the toy on the shelf.
10. Replay, visit the shelf, or continue.

### Session and long-term loops

Home shows the shelf, next box, and favourite toys. After each level the game offers a natural stopping point instead of auto-starting the next level. Across 20 levels, children fill themed shelves, learn assembly skills, unlock customisation, and build a personal collection. Expansion packs add worlds and mechanics while preserving the trusted loop.

Rewards celebrate effort. Surprise means discovering which toy is in the box, not gambling for something valuable.

## 5. Moment-to-Moment Gameplay

### Opening the box

A closed original maker box sits on a craft table. Its design hints at the world without fully revealing the toy. Tapping lifts the lid; paper stars rise and pieces slide into a tray. The sequence lasts about two seconds and is skippable on repeat play.

### Inspecting and dragging pieces

Pieces rest in a tray or around the base model. Selecting one lifts it, outlines it, and plays a soft material sound. Early levels show a ghost outline; later levels delay guidance.

The child drags a piece across the table plane. It follows smoothly with slight tilt, preserves grab offset, casts a shadow, and stays inside the play area. Near the correct connector, the target pulses and alignment becomes magnetic. Releasing completes placement. Releasing elsewhere returns the piece safely to the tray or table. It never falls, breaks, disappears, or causes a penalty.

### Rotating and camera

Rotation uses a large rotate button first, with optional two-finger twist on touch and `R` on desktop. Rotation snaps in 45- or 90-degree steps; free rotation is avoided in the MVP.

The camera orbits within safe limits around the toy. Dragging a piece moves the piece; dragging empty background orbits. Pinch or scroll zooms. A home-view button resets framing. Level 1 teaches this distinction with animated guidance.

### Completion and play-test

The final piece triggers a small bounce, connector glow, soft paper confetti, a warm musical phrase, and a large play button. Celebration lasts about three seconds and is skippable.

The toy then enters a miniature scene for one to three simple interactions: tap, drag, hold, or press a large action button. Examples include launching a rocket, sailing a boat, dancing with a robot, flying a kite, or playing a music box. There is no fail state; afterwards the child may free-play briefly or finish.

## 6. Controls

### Touch

| Action | Input |
|---|---|
| Select piece | Tap |
| Move / place | Drag and release |
| Rotate | Rotate button; optional two-finger twist |
| Orbit / zoom | Drag background / pinch |
| Reset camera | Home-view button |
| Hint / undo | Light-bulb / undo button |
| Pause | Pause button |

Touch targets should be at least 48 × 48 CSS pixels; important controls should be 56–72 pixels with generous spacing.

### Mouse and keyboard

Mouse: click-drag pieces, drag background or right-drag to orbit, wheel to zoom, click rotate or press `R`, `Esc` cancels. Hover may highlight but must never be the only source of information.

Keyboard: `Tab` moves focus, arrows move a selected piece or camera by focus mode, `Enter`/`Space` activates, `R` rotates, `H` hints, `Ctrl/Cmd + Z` undoes, `Esc` cancels or pauses, `Home` resets camera. All menus require visible focus; no shortcut may be mandatory.

## 7. Assembly Mechanics

### Piece types

- **Base:** main body or foundation, often pre-placed.
- **Structural:** walls, wings, legs, masts, roofs, supports.
- **Connector:** pegs, wheels, axles, hinges, joints.
- **Detail:** eyes, windows, flags, handles, lights.
- **Customisation:** swappable accessories.

Each piece has an ID, mesh, materials, target transform, allowed rotations, snap radius, hint anchor, placement sound, and dependencies.

### Snap tolerance

Tolerance is generous and normalised to toy scale in level data.

| Band | Snap distance | Rotation tolerance | Guidance |
|---|---:|---:|---|
| Introductory | 0.45 units | 60° | Ghost outline available |
| Standard | 0.32 units | 40° | Ghost on selection |
| Advanced | 0.24 units | 25° | Ghost after delay or hint |

Correct placement gives a soft click, small bounce, and connector glow. Incorrect locations do not snap and produce no buzzer, red X, score loss, or verbal correction. Repeated attempts may gently pulse the correct connector.

### Hints, undo, dependencies

Hints are unlimited and free: passive glow, active dotted path/target highlight, then a ghost piece in correct position and orientation. Hint use never reduces rewards and is not counted visibly.

Undo returns the last placed removable piece to the tray and is unlimited. Placed detail pieces may be removable. Structural pieces with dependents wiggle and highlight dependents instead of showing an error.

Dependencies must be logical and visible, such as mast before sail. Allow multiple valid orders where possible; strict sequencing is for teaching and complex late levels.

### No-fail rules

No countdown, limited moves, lives, permanent wrong placement, broken pieces, rankings, reward loss, or forced replay. Optional goals such as “build without hints” or “find the hidden star” are positive extras, never progression requirements.

## 8. Customisation

After assembly, selected levels offer three to five colour palettes, patterns such as stars/stripes/dots/waves/leaves, a sticker or emblem, an accessory swap, and facial expression where appropriate.

Customisation is reversible, saved with the toy, and never requires currency. Earned palettes may unlock through completion, but essential creative choices are available immediately. Large swatches and visual previews mean reading is unnecessary; colour names may be displayed or spoken for learning.

## 9. Collection and Shelf

The shelf turns completed levels into a personal collection and supports pride, memory, and replay without scarcity or trading.

Selecting a toy opens a detail view to rotate/zoom it, replay its play interaction, change customisation, replay assembly, and view its name, world, and discovery card.

The first 20 levels fill four shelves: **Home & Garden**, **Wheels & Wings**, **Sea & Sky**, and **Music, Magic & Machines**. Empty spaces show silhouettes or closed boxes, not locked premium slots.

Discovery cards contain the toy name, one friendly fact or imaginative sentence, materials, play-action icon, and optional narration. They contain no external links, advertising, or personal-data requests.

## 10. Progression and Difficulty

Level 1 is available immediately; completing a level unlocks the next. Completed levels can be replayed anytime. A parent setting may unlock all 20. There are no energy systems, waiting timers, daily-login requirements, or paid skips.

Skills progress from tap/select, drag/snap, matching, rotation, camera orbit, dependencies, similar-piece discrimination, symmetry, moving parts, and multi-stage builds to a final combined celebration build.

Difficulty grows through piece count, spatial complexity, piece similarity, rotation, and dependency depth — never through smaller targets, timing, fewer hints, or punishment.

| Levels | Pieces | Main challenge | Support |
|---|---:|---|---|
| 1–4 | 3–6 | Drag, match, snap | Very high |
| 5–8 | 6–9 | Rotation and camera | High |
| 9–12 | 8–12 | Dependencies, similar pieces | Medium |
| 13–16 | 10–14 | Symmetry, moving parts | Medium |
| 17–19 | 12–16 | Multi-stage planning | Moderate |
| 20 | 16–20 | Celebration using known skills | Moderate, generous hints |

Include easier breather levels after complex builds.

## 11. First 20 Levels

Four worlds of five levels. Every toy is original, clearly buildable, and playable after assembly.

| # | Level | World | Toy | Pieces | New skill | Play interaction |
|---:|---|---|---|---:|---|---|
| 1 | Hello, Little House | Home & Garden | Cardboard cottage | 4 | Tap, drag, snap | Open door, ring bell, light windows |
| 2 | Garden Friend | Home & Garden | Watering-can robot | 5 | Colour/shape matching | Water flowers; watch them bloom |
| 3 | Sunny Treehouse | Home & Garden | Paper treehouse | 6 | Different heights | Raise bucket on rope |
| 4 | Bakery Cart | Home & Garden | Mini bakery cart | 6 | Wheels, symmetry | Roll cart, open hatch |
| 5 | Cozy Reading Nook | Home & Garden | Chair and lamp set | 7 | Customisation | Change lamp colour, open pop-up book |
| 6 | Rainbow Racer | Wheels & Wings | Wooden race car | 7 | Rotate wheels/spoiler | Drive short track |
| 7 | Delivery Trike | Wheels & Wings | Cargo tricycle | 8 | Connector matching | Load parcels, ring bell |
| 8 | Friendly Fire Truck | Wheels & Wings | Toy fire truck | 9 | Camera orbit | Extend ladder, spray pretend water |
| 9 | Paper Plane Launcher | Wheels & Wings | Plane and launcher | 8 | Angle/direction | Launch through soft rings |
| 10 | Sky Bus | Wheels & Wings | Flying bus | 10 | Multi-part symmetry | Fly between clouds, collect passengers |
| 11 | Little Sailboat | Sea & Sky | Wooden sailboat | 8 | Mast-before-sail dependency | Sail pond, catch wind |
| 12 | Turtle Submarine | Sea & Sky | Turtle submarine | 10 | Similar curved pieces | Dive, surface, light portholes |
| 13 | Lighthouse Keeper | Sea & Sky | Lighthouse | 11 | Vertical stacking | Rotate beam to guide boats |
| 14 | Rainbow Kite | Sea & Sky | Kite and spool | 9 | String path, patterns | Fly loops, change ribbons |
| 15 | Cloud Rocket | Sea & Sky | Cardboard rocket | 12 | Multi-stage assembly | Launch, parachute landing |
| 16 | Music Box Theatre | Music, Magic & Machines | Music box stage | 11 | Crank, moving parts | Animate dancers and melody |
| 17 | Helper Robot | Music, Magic & Machines | Cardboard robot | 13 | Limbs, expression customisation | Dance, wave, copy movements |
| 18 | Tiny Train Station | Music, Magic & Machines | Train and station | 14 | Track order, dependencies | Drive, stop, open doors |
| 19 | Starlight Telescope | Music, Magic & Machines | Telescope and dome | 13 | Rotation with generous snap | Find constellations, light stars |
| 20 | Maker's Celebration Castle | Music, Magic & Machines | Castle with moving bridge | 18 | Combines all skills | Lower bridge, raise flags, paper fireworks |

Level rules: silhouette recognisable by halfway; no fake placeable decoration; similar pieces differ by colour, icon, connector, or material; at least one delightful detail; play interaction understandable within five seconds; finishable without adult reading help.

## 12. Rewards and Motivation

Rewards are the shelf toy, world maker badge, discovery card, new palette/pattern, short animation/music, and optional hidden star.

Never use loot boxes, randomised paid rewards, limited-time child offers, countdowns, streak loss, energy refills, guilt messages, child push notifications, public rankings, inactivity penalties, or dark patterns.

After a level, show shelf, replay, and next-box choices clearly. Do not auto-start the next level. A parent setting may enable a gentle session reminder.

## 13. UI / UX Flow and Screens

Screens: loading, home, world/level select, level intro, assembly, customisation, play-test, completion, shelf, toy detail, pause overlay, and parent area.

Flow: **Home → Level Select → Maker Box → Assembly → Customisation → Play-Test → Completion → Shelf / Replay / Next Level.**

The child should be within two taps of resuming play. Back navigation is predictable and never erases progress without confirmation.

Assembly HUD stays minimal: pause top-left; hint and undo within easy reach; rotate appears for a selected rotatable piece; camera reset appears after camera movement; progress uses filled dots or a toy silhouette, not a percentage score. Buttons combine tested icons with short labels.

Feedback is encouraging and specific: “You found where the wheel goes,” “Try turning this piece,” “Your rocket is ready to fly.” Avoid comparative language and implying the child was wrong.

## 14. Accessibility

- **Motor:** Large targets, generous snapping, no timed actions, button alternatives for pinch/twist, optional tap-piece/tap-target placement, adjustable sensitivity where feasible.
- **Visual:** High-contrast selection outlines; never colour alone — also use shape, icon, pattern, and position; large legible rounded font; responsive scaling; reduced-motion option; no rapid flashing.
- **Hearing:** Visual equivalents for audio cues, captions/labels for speech where practical, separate music/effects/voice controls.
- **Cognitive:** One goal at a time, consistent controls, unlimited hints/undo, short levels, penalty-free replay, simple language, optional narration.

Test keyboard-only, touch-only, sound-off, reduced-motion, small/large viewports, and colour-vision simulation. Include children with varied needs in supervised testing with guardian consent where possible.

## 15. Audio Direction

Music is warm and unobtrusive: ukulele, marimba, soft piano, wooden percussion, gentle strings. Worlds may vary the theme while keeping it recognisable. Loops must not feel repetitive; music ducks under voice.

Effects reinforce materials: cardboard tap/rustle, wooden knock, rounded plastic click, fabric swish, gentle chime. Placement pitch varies slightly. Incorrect placement has only a soft return sound.

Optional narration is friendly, clear, and sparing. The game remains fully playable with voice off. Music, effects, and voice have separate persistent controls, moderate starting volume, and no sudden loud sounds.

## 16. Child Safety and Privacy

The MVP is safe by absence:

- No account/login, chat, comments, messaging, friends, or user-generated content.
- No ads, purchases, loot boxes, location, camera, microphone, behavioural advertising, cross-site tracking, or child push notifications.

Progress saves locally only: completion, customisation, settings, and shelf state. It must not contain name, photo, voice, precise location, or contact details. Default position is no third-party analytics. Any future analytics must be aggregate, privacy-safe, reviewed, explained to adults, and must not profile children.

External links, privacy information, data reset, and advanced settings sit behind a parental gate requiring an adult-oriented action. The gate is not a purchase funnel.

Design should reflect child-privacy expectations such as COPPA and GDPR-K / age-appropriate design principles. This is design guidance, not legal advice. Public launch, distribution, monetisation, analytics, or data changes require qualified legal/privacy review for intended markets.

Content stays age-appropriate and non-violent. Pretend water and paper fireworks remain clearly playful. No weapons, gambling imagery, horror, humiliation, or unsafe imitation prompts.

## 17. Technical Design

| Layer | Choice | Reason |
|---|---|---|
| Language | TypeScript | Safer codebase, clear models |
| Build | Vite | Fast development/builds |
| 3D | Three.js | Mature WebGL browser library |
| Models | glTF / GLB | Efficient, Blender-compatible |
| UI | HTML/CSS over canvas | Accessible, responsive controls |
| Save | `localStorage`; IndexedDB if needed | No account required |
| Hosting | Static hosting | Simple browser delivery |

No backend is required for MVP.

Recommended modules: `GameApp`, `SceneManager`, `LevelLoader`, `AssemblySystem`, `CameraController`, `PlayInteractionSystem`, `CustomisationSystem`, `ShelfSystem`, `AudioManager`, `SaveManager`, `AccessibilitySettings`, and `ParentalGate`. Use typed events or a small state store; keep level behaviour data-driven.

### Data-driven level JSON

Designers should add levels through models, transforms, metadata, and a play-interaction type without rewriting core code.

```json
{
  "id": "level-01-cardboard-cottage",
  "version": 1,
  "name": "Hello, Little House",
  "world": "home-and-garden",
  "toyName": "Cardboard Cottage",
  "difficulty": "introductory",
  "environment": "craft-table-garden",
  "camera": {
    "position": [4.2, 3.4, 6.0],
    "target": [0, 0.8, 0],
    "minDistance": 4,
    "maxDistance": 9
  },
  "pieces": [
    {
      "id": "roof",
      "model": "models/level-01/roof.glb",
      "trayPosition": [-1.8, 0.25, 1.4],
      "targetPosition": [0, 1.65, 0],
      "targetRotation": [0, 0, 0],
      "allowedRotations": [0, 90, 180, 270],
      "snapRadius": 0.45,
      "rotationTolerance": 60,
      "dependencies": ["walls"],
      "hintAnchor": [0, 1.9, 0],
      "placementSound": "cardboard-soft-click",
      "customisableSlots": ["roofColour"]
    }
  ],
  "customisation": {
    "palettes": ["sunny", "berry", "mint"],
    "patterns": ["stars", "dots", "plain"],
    "accessories": ["flower-box", "tiny-flag"]
  },
  "playInteraction": {
    "type": "tap-actions",
    "actions": ["open-door", "ring-bell", "light-windows"]
  },
  "discoveryCard": {
    "title": "Cardboard Cottage",
    "text": "A cozy little house made for stories and tea.",
    "materials": ["cardboard", "paper", "wood"]
  }
}
```

### Save format

Versioned local JSON:

```json
{
  "saveVersion": 1,
  "completedLevels": ["level-01-cardboard-cottage"],
  "unlockedLevels": ["level-01-cardboard-cottage", "level-02-garden-friend"],
  "customisations": {
    "level-01-cardboard-cottage": {
      "palette": "sunny",
      "pattern": "stars",
      "accessory": "flower-box"
    }
  },
  "settings": {
    "musicVolume": 0.7,
    "effectsVolume": 0.8,
    "voiceEnabled": true,
    "reducedMotion": false,
    "tapToPlace": false
  },
  "lastPlayedLevel": "level-01-cardboard-cottage"
}
```

Migrations preserve progress. Corrupt saves fall back safely. Reset is parent-gated.

### Rendering and input

Use one WebGL canvas; reuse geometry/materials/textures; prefer baked/simple lighting, one directional light with soft shadows plus hemisphere light, limited shadow casters, texture atlases, compressed textures, and disposal on level exit.

Pointer Events unify mouse/touch/pen. Raycasting selects pieces; dragging uses a plane with smoothed interpolation. Handle pointer cancellation, resize, orientation, and visibility changes without losing progress.

Load home quickly and level assets on demand. Optional service-worker caching must not trap users on old versions. Asset failure shows retry and safe return to level select.

## 18. Asset Pipeline Summary

1. Write a toy brief: silhouette, pieces, materials, play action.
2. Sketch or AI-assist concept variations.
3. Redraw/select an original reference.
4. Block out in Blender at final scale.
5. Split into assembly pieces; model connectors and clearances.
6. UV unwrap; create handcrafted materials.
7. Set pivots/rigs for moving parts; animate play behaviour.
8. Export GLB with consistent naming.
9. Test scale, pivots, snap points, and performance in-game.
10. Polish materials, sound, hints, and customisation.

Naming uses lowercase kebab-case: `lvl01-cottage-roof.glb`, `shared-cardboard-texture.webp`, `sfx-wood-click-01.ogg`.

AI may assist brainstorming, mood references, texture variation, naming, and checklists. Humans must review, clean, and originalise final assets. Never reproduce copyrighted characters, branded toys, logos, or trade dress. Record provenance for commercial assets.

Quality checks: recognisable silhouette, clear piece separation, correct pivot/scale, no wasteful hidden geometry, small-screen material readability, colour-blind-safe distinctions, no animation clipping, file-size budget, low-end device load.

## 19. Performance Budgets

Targets are for low-end mobile browsers.

| Metric | Target |
|---|---:|
| Interactive home on typical 4G | Under 3 seconds |
| Level download | Prefer under 3 MB; review above 5 MB |
| First-session download | Prefer under 10 MB |
| Frame rate | Stable 30 FPS minimum; 60 where possible |
| Assembly draw calls | Prefer under 80 |
| Visible triangles | Prefer under 150,000 |
| Texture memory per level | Prefer under 64 MB |
| Input | Immediate piece response |
| Memory | No growth across repeated level entry/exit |

Load only current-level unique assets, reuse shared materials/environments, use simplified shelf thumbnails, avoid full-screen post-processing on low-end devices, scale shadows/quality automatically, and never sacrifice input responsiveness for effects.

Test low-end/mid-range Android Chrome, recent iPhone Safari, tablet, Windows Chrome/Edge, macOS Safari/Chrome, small portrait, and landscape/desktop viewports.

## 20. Production Roadmap

### Prototype

One grey-box five-piece toy proving drag, rotate, snap, camera, hint, completion, play interaction, and shelf placeholder. Exit when a child can finish without written instructions and key usability problems are known.

### Vertical slice

Level 1 at final quality: art, UI, music, material sounds, customisation, local save, accessibility foundation, low-end performance test. Exit when it represents final quality and technical approach.

### Five-level alpha

Levels 1–5, level select, shelf, discovery cards, final hint/undo, parent area/settings, structured playtesting. Exit when children progress, understand mechanics, and replay voluntarily.

### Twenty-level beta

All levels/worlds/shelves, full audio, accessibility, performance, browser/device compatibility, privacy/safety review. Exit with no blocking bugs, stable performance, and target-age completion.

### Launch

Production hosting, adult privacy information, parent support route, release notes, backup/rollback, bug triage.

### Path to 200

Release themed packs of 10–20 levels. Each adds a world/sub-theme, at most two or three mechanics, customisation, shelf space, and reusable piece families. JSON, naming, save, and shelf systems support 200 from the start so content production is the main scaling cost. Possible worlds: Ocean Workshop, Dinosaur Garden, Space Station, Bakery Street, Mountain Village, Underwater Library, Farm Friends, Winter Market, Jungle Explorers, Rainbow Circus.

## 21. Playtesting Plan

Observe behaviour rather than asking children to critique like adults. Sessions need guardian permission, a familiar adult nearby, short duration, and freedom to stop. Do not record, photograph, or identify a child without explicit guardian consent and a clear reason.

First test with the niece and family if her guardian agrees and she wants to participate. Observe: Does she drag pieces? Which first? When does she recognise the toy? Does she use rotate/hint/undo unprompted? Does she prefer building or play? Does she replay or visit the shelf? Where do adults intervene?

| Stage | Testers | Focus |
|---|---|---|
| Prototype | Team/family | Drag feel, snap, comprehension |
| Vertical slice | 3–5 children | Level 1 clarity and delight |
| Alpha | 5–10 children | Progression, variety, replay |
| Beta | 10–20 children/devices | Completion, accessibility, performance |
| Pre-launch | Parents/children | Safety, settings, stopping points |

With consent and no identifiers, note time to first placement, adult interventions, hint/undo use, repeated wrong locations, stopping point, favourite toy, replay choice, frustration/boredom/delight.

If two or more children misunderstand the same action, treat it as a design problem first. Change affordance, animation, icon, tolerance, or tutorial before adding text.

## 22. Success Metrics

Use privacy-safe, non-individual indicators:

- Children complete level 1 without adult reading help.
- Most understand dragging within one minute.
- Children voluntarily use play phase and revisit shelf toys.
- Parents call the game calm, safe, and easy to stop.
- Performance is acceptable on low-end mobile browsers.
- Families request more levels without retention pressure.
- New levels are added mainly through assets and JSON.
- No save-loss or child-safety regressions.
- Asset production time becomes predictable after five levels.

Do not optimise for daily active users, maximum session length, streaks, purchase conversion, or compulsive return. Healthy completion and family trust matter more.

## 23. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Imprecise dragging on small phones | Large pieces, generous snap, tap-to-place, early device tests |
| Slow 3D asset production | Reusable families, simple silhouettes, strict budgets |
| Poor browser performance | Compression, quality scaling, low-end test device |
| Rotation confusion | Button, ghost preview, tolerance, gradual teaching |
| Play phase feels like a cutscene | Require interactive behaviour before toy approval |
| Scope expands before loop works | Prototype → vertical slice → five levels before 20 |
| AI assets resemble existing IP | Human review, originality checklist, provenance |
| Save loss | Versioning, migration tests, safe fallback |
| Parent distrust | No accounts/ads/chat/purchases/tracking; clear parent info |
| Repetition toward 200 levels | New worlds, slow mechanic introduction, fresh combinations |
| Late accessibility | Requirements from prototype stage |
| Annoying audio | Soft varied sounds, controls, no harsh errors |

## 24. Out of Scope for MVP

Multiplayer; accounts/cloud saves; chat/comments/social features; user-generated levels/uploads; ads; purchases; loot boxes; leaderboards; trading/gifting; native apps; AR; voice recording/camera; complex physics; free-form modelling; procedural levels; child-facing external links; push notifications.

Reconsider only after safety, privacy, legal, and design review. Multiplayer, chat, user-generated content, and monetisation fundamentally change the risk profile.

## 25. Open Questions and Decisions Log

### Open questions

1. What is the niece's exact age, and does 5–9 fit?
2. Narration in English, Bengali, both, or parent-selectable?
3. Which family devices will be used most?
4. Free public release, family-only release, or portfolio release?
5. Who models assets, and what Blender experience is available?
6. Live 3D shelf models or thumbnails for performance?
7. Which play interactions are reusable across toys?
8. Hosting domain and name availability?
9. Can parents unlock all levels immediately?
10. What session-reminder options do parents want?

### Decisions log

| Date | Decision | Reason | Status |
|---|---|---|---|
| 3 Dec 2026 | Name: Build, Play & Discover | Communicates full loop | Locked v1.0 |
| 3 Dec 2026 | Hybrid — Handcrafted 3D | Warm, distinctive, tactile | Locked |
| 3 Dec 2026 | Browser first | No installation barrier | Locked |
| 3 Dec 2026 | Single player | Safety and focus | Locked |
| 3 Dec 2026 | Blender + AI assistance | Originality and control | Locked |
| 3 Dec 2026 | 20 levels, design for 200 | Manageable scope, expansion path | Locked |
| 3 Dec 2026 | No ads/purchases/accounts/chat/loot boxes | Child safety and trust | Locked |
| 3 Dec 2026 | Assume ages 5–9 | Exact age unknown | Validate |

### Definition of done

All 20 levels playable to shelf; every toy has assembly and play; specified customisation works; local save survives restart; target browsers/devices pass; performance budgets met or exceptions documented; accessibility and parental gate work; no child-facing ads/purchases/chat/accounts/tracking; playtesting shows comprehension and enjoyment; no blocking bugs.

## 26. Closing Design Statement

Build, Play & Discover should feel like opening a small box of possibility on a craft table. The child is not tested, rushed, sold to, or compared with anyone else. The child builds something, brings it to life, and keeps it with pride. Protecting that feeling makes the first 20 levels complete and trustworthy — and the path to 200 an expansion of joy, not merely content.
