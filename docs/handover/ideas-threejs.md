# Ideas: what Three.js could still add to al-Marṣad

Saved on 3 Dec 2026, while al-Marṣad is paused. These are ideas only: nothing here is built, claimed or scheduled. Read this when the project restarts and someone asks "should we do more with Three.js?"

## Short answer

Three.js is still useful for three things: a quick sketch of a time tower, narrator chains in floors, and small 3D models on the Expeditions ground. Anything built with Three.js needs an offline copy of it first. Most other 3D is either built already with our own WebGL code or ruled out by the design rules.

Sizes used below: **small** = about an hour; **medium** = 2 to 3 sessions; **large** = many sessions plus maintainer or scholar time.

## What is already in 3D (Dec 2026)

| Piece | What it shows | Drawn with | Without internet |
|---|---|---|---|
| Expeditions (`expeditions/`) | Five journeys on real ground under the computed night sky: Abyssinia, al-ʿAqaba, the Hijrah (Thawr to Qubāʾ), Badr, Uḥud | Our own WebGL (`expeditions/app/world.js`) | Works |
| Sky Atlas (`atlas/`) | The whole joined graph as one guided sky: 8,373 marks | Our own WebGL (`atlas/static/gl.js`) | Works |
| Three lab pages: `lab/hijrah-night`, `lab/hijrah-night-v2`, `lab/badr-world` | Prototypes: the Hijrah night and the Badr world | Three.js 0.149.0, loaded from the jsDelivr CDN | Fails ("THREE is not defined") |
| Blender (`blender/`) | Still pictures of Badr: the eve sky and a relief texture | Blender, at build time only | Works (they are pictures) |

Planned, not built: the Hijrah World beta (`lab/phase-a-plan/slice-briefs/hijrah-world-beta-brief.md`, epic WLD-1 in `lab/phase-a-plan/PLAN.md`). It turns the Hijrah Night prototype into `site/world/hijrah/`, with a text tier, a 2.5D tier and a 3D terrain tier, and it assumes a hired 3D/web engineer.

Think of a theatre. Our own WebGL code is the stage; Three.js is a box of ready-made props. `docs/04-visualization-architecture.md` says the same: Three.js "only for discrete 3D assets in the scene", never the graph, because its scene graph "collapses around 10⁴ nodes".

## The gate every 3D idea must pass

`docs/04-visualization-architecture.md` allows 3D only when the third axis carries information that 2D cannot show. It names three cases: transmission depth (the isnād), time as extrusion (a person is a strand, a relationship a surface), and a network over terrain. Its roadmap puts them in Stage 4, with the gate "a demonstrated question that 2D cannot answer" (see also `docs/11-self-critique.md`).

Expeditions already does a version of the third case. Ideas 2 and 4 below are the other two.

## The ideas, cheapest first

### 1. An offline copy of Three.js

- **Picture:** a spare key kept at home, instead of borrowing the neighbour's every time.
- **What:** keep `three.min.js` 0.149.0 in the repository and point the three lab pages at it (each page's `template.html`, then rerun its `build.py`).
- **Cost:** small. One download, about 0.6 MB, needs the maintainer's OK.
- **Value:** low on its own, but anything else built with Three.js needs it. It also fixes the exhibition audit's finding that the lab is dead without internet (`docs/handover/exhibition-audit-experience.md`). The work board already lists it ("vendoring three.js: put to the maintainer").

### 2. The time tower (the biggest win)

- **Picture:** a pile of see-through maps, one per year. The map lies flat and height is time, so every life becomes a thread. Staying in one place goes straight up; a journey leans across; a bond between two people is a ribbon between their threads.
- **Example:** a Companion who made the Hijrah and was at Badr.

```
  time
   ↑
   │                │   Madīna years: straight up
   │             ●──┤   Badr, 624: out and back
   │                │
   │               ╱    the Hijrah, 622: leans across
   │             ╱
   │           ╱
   │          │         Makkah years: straight up
   │          │
   └──────────┴─────────→  the map, lying flat
           Makkah Madīna
```

- **Question 2D cannot answer:** who was in the same place at the same time, and who travelled together. Lifelines (`site/lifelines/`) already draws each life as a line over time, but without the map; the tower adds the place.
- **Cost:** a lab sketch is medium, using places and dates the graph already has. The full version is large and, by doc 04, belongs in our own WebGL code rather than Three.js.
- **Value:** the highest. It is the "4D" in the project's name, and nothing builds it yet.
- **Open design question:** how the Prophet ﷺ appears. The grammar makes him the light, never a node or a figure, so he cannot simply be one thread among the others.

### 3. Small 3D models on the Expeditions ground

- **Picture:** the little model buildings on a museum sand-table, such as the wells of Badr or the plan of the first mosque in Madīna.
- **Cost:** medium for each model. Blender can make them. Showing them is the fiddly part: Three.js and our own WebGL code would have to share one camera, or our own code would need a small model loader instead.
- **Value:** medium. Good for exhibitions, but every model is a claim that a scholar must check first.

### 4. Narrator chains in floors (the isnād)

- **Picture:** a family tree turned on its side, one floor per generation of narrators.
- **Cost:** the drawing is medium; the data is large. The repository has no chain data yet: `ingest/claims/ibn-hisham-passages.jsonl` records only who each of its 106 Ibn Hishām passages is credited to.
- **Value:** high for scholars. The README calls one chain an evidentiary chain, a social network, a geographic path and a time order at once.

## Not worth it, or not allowed

- **Rebuilding the Atlas or Expeditions in Three.js:** they work, offline, and Three.js slows down near 10,000 objects; the Atlas already has 8,373.
- **"Be there" VR or first-person walks:** `lab/design-grammar/GRAMMAR.md` forbids first-person embodiment ("no 'see through their eyes', no hands in view").
- **Animated battles:** battles are events, never spectacle.
- **Any figure** of the Prophet ﷺ, his family, the Companions, the other prophets or the angels.
- **3D only to impress** (depth of field, parallax, "immersiveness"): doc 04 rejects it.

## Rules every idea keeps

From `lab/design-grammar/GRAMMAR.md`:

- A slow camera: each move takes at least 1.2 seconds, eases in and out, and turns no faster than 30° a second.
- No flashing faster than once a second; no automatic camera move longer than 20 seconds without a pause control.
- Every mark has a text version, a keyboard path and a reduced-motion version.
- Weather only where a source describes it.
- The central light colour is for the Prophet ﷺ alone.

And, as the Expeditions checks and the Hijrah World brief already require: it works without internet and makes no outside requests.

## Suggested order when al-Marṣad restarts

1. The offline copy (small; needs the download OK).
2. A lab sketch of the time tower, to show the next scholar or funder.
3. Then choose between models (idea 3) and narrator chains (idea 4). The chains need the data work first.
