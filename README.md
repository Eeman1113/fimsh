# Living Ocean: A High-Fidelity Reef Ecosystem Simulation

A scientifically-grounded coral reef ecosystem running entirely in a single HTML file. No frameworks, no dependencies, no build step — just open `ocean.html` in a browser.

**[Live Demo](https://eeman1113.github.io/fimsh/ocean.html)**

---

## What Is This?

A self-sustaining marine ecosystem simulated in real-time on an HTML5 Canvas. Every fish is an autonomous agent driven by species-specific AI. Energy flows through a closed-loop mass-conservation model — nutrients feed phytoplankton, phytoplankton feed zooplankton, zooplankton feed fish, and dead matter recycles back into nutrients. Nothing is scripted. Everything emerges.

The visual style uses **spine-based inverse kinematics** to animate polygon fish bodies, producing fluid, organic movement reminiscent of Dave the Diver-era pixel art — all rendered procedurally at 800x450 with `image-rendering: pixelated`.

---

## Features

### Ecosystem Model
- **Closed-loop mass conservation** — total mass in the system is constant. Nutrients (N) → Phytoplankton (P) → Zooplankton → Fish → Detritus → N. Nothing is created or destroyed.
- **Grid-based phytoplankton simulation** with photosynthesis driven by sunlight intensity, nutrient diffusion across cells, and natural die-off recycling back to nutrients.
- **Zooplankton vertical migration** — 1000 pooled zooplankton agents rise toward light and graze on phytoplankton, forming the base prey layer.
- **Detritus physics** — dead matter sinks, accumulates on the seafloor, and slowly remineralizes into dissolved nutrients.
- **Population dynamics** — reproduction occurs when an entity accumulates enough mass (splits into two), starvation when metabolism exceeds intake, and natural aging/death. Extinct species have a low-probability immigration safety net.

### 14 Species with Unique Behaviors

| Species | Role | Behavior | Diet |
|---|---|---|---|
| **Sardine** | Prey schooler | Tight boids flocking, bait ball formation under threat | Zooplankton |
| **Damselfish** | Territorial | Defends a home territory, chases intruders | Zooplankton |
| **Clownfish** | Symbiont | Lives among anemone tentacles for protection | Zooplankton |
| **Tang** | Herbivore | Grazes on algae/phytoplankton from the grid | Algae |
| **Parrotfish** | Herbivore | Grazes algae, distinctive beak rendering | Algae |
| **Wrasse** | Cleaner | Visits cleaning stations, services larger fish | Parasites |
| **Mackerel** | Pack hunter | Coordinates attacks on sardine schools with burst speed | Sardine |
| **Barracuda** | Cruiser predator | Patrols open water, strikes with burst acceleration | Small fish |
| **Grouper** | Ambush predator | Lurks near structure, explosive short-range attacks | Various fish |
| **Shark** | Apex predator | Top of the food chain, wide sensory range | Large prey |
| **Manta Ray** | Filter feeder | Sweeps through zooplankton-rich water | Zooplankton |
| **Jellyfish** | Drifter | Passive pulsing locomotion, translucent rendering | Zooplankton |
| **Sea Turtle** | Visitor | Roams the reef, grazes jellyfish and algae | Jellyfish, Algae |
| **Crab** | Detritivore | Bottom-dwelling scavenger, recycles dead matter | Detritus |

### AI Behaviors
- **Boids algorithm** — alignment, cohesion, and separation with per-species tuning weights
- **Predator evasion** — prey detect threats within sensory range and flee with configurable urgency
- **Burst mechanics** — predators have a limited-duration speed boost for striking
- **Territorial defense** — damselfish patrol a home radius and chase intruders
- **Symbiotic bonding** — clownfish find and stay near anemones
- **Cleaning stations** — wrasse orbit fixed reef points; larger fish visit for servicing
- **Ambush hunting** — groupers hold still near structure, then lunge at close prey

### Rendering Pipeline
- **Spine-based IK fish bodies** — each fish is a chain of joints with per-segment width profiles, animated via inverse kinematics for natural swimming motion
- **Species-specific details** — forked/fan/rounded/asymmetric tail types, dorsal fins, clownfish white bands, parrotfish beaks, grouper spots, barracuda markings, shark dorsal fins
- **Custom renderers** for jellyfish (translucent pulsing bell + trailing tentacles) and crabs (body + animated legs + claws)
- **Procedural scenery** — branching/brain/fan coral, swaying kelp forests, anemones with waving tentacles, layered rock formations
- **Atmospheric effects** — god rays from the surface, caustic light patterns on the seafloor, surface water shimmer, depth-based fog
- **Real-time HUD** — population counts per species, mass totals, phytoplankton/zooplankton levels, mini population history graph

---

## Technical Architecture

### Performance
- **Spatial hash grid** — O(1) neighbor lookups for collision, predation, and flocking queries
- **Object pooling** — zooplankton (1000), detritus (500), and particles (600) are pre-allocated and recycled. Zero GC pressure during runtime.
- **Grid-based ecology** — phytoplankton and nutrients are simulated on a coarse grid with diffusion, not as individual agents
- **Torus world** — horizontal wrapping with vertical bounding eliminates edge-case behavior at boundaries
- **Canvas 2D** at 800x450 with `image-rendering: pixelated` — keeps the pixel art look while scaling to any viewport

### Code Structure (single file, ~1330 lines)

```
ocean.html
├── HTML/CSS .......................... Lines 1-6
├── Vec2 class + utilities ............ Lines 20-44
├── SpatialHash ....................... Lines 47-90
├── GridEco (nutrient/phyto grid) ..... Lines 92-137
├── Species definitions (SP object) ... Lines 139-236
├── Entity class ...................... Lines 238-330
│   ├── Spine IK solver
│   ├── Metabolism & reproduction
│   └── Aging & death
├── AI system (updateAI) .............. Lines 332-570
│   ├── Boids (schooler)
│   ├── Territorial defense
│   ├── Symbiont (anemone bonding)
│   ├── Grazer (phyto grid sampling)
│   ├── Cleaner (station orbiting)
│   ├── Pack hunter / cruiser / ambush
│   ├── Apex predator
│   ├── Filter feeder
│   ├── Drifter (jellyfish)
│   ├── Visitor (turtle)
│   └── Detritivore (crab)
├── LivingOcean engine ................ Lines 574-670
│   ├── Scenery generation
│   └── Population initialization
├── Update loop ....................... Lines 669-780
│   ├── Zooplankton simulation
│   ├── Detritus physics
│   ├── Entity AI + physics
│   ├── Predation / feeding
│   └── Population tracking
├── Render pipeline ................... Lines 780-1250
│   ├── Background gradient
│   ├── Rock layers
│   ├── Coral / kelp / anemones
│   ├── Phytoplankton grid viz
│   ├── Zooplankton
│   ├── Entity rendering (sorted by depth)
│   ├── Fish renderer (spine + species details)
│   ├── Jellyfish renderer
│   ├── Crab renderer
│   ├── Particles
│   ├── God rays / caustics / surface
│   ├── Depth fog / night overlay
│   └── HUD
└── Bootstrap ......................... Lines 1328-1332
```

---

## Food Web

```
                    ┌──────────┐
                    │  SHARK   │ (apex)
                    └────┬─────┘
                         │ eats
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    ┌──────────┐  ┌───────────┐  ┌──────────┐
    │ GROUPER  │  │ BARRACUDA │  │ MACKEREL │
    │ (ambush) │  │ (cruiser) │  │  (pack)  │
    └────┬─────┘  └─────┬─────┘  └────┬─────┘
         │              │              │
         ▼              ▼              ▼
    ┌─────────────────────────────────────┐
    │  SARDINE · DAMSELFISH · TANG · etc  │
    └────────────────┬────────────────────┘
                     │ eats
          ┌──────────┼──────────┐
          ▼          ▼          ▼
    ┌──────────┐ ┌────────┐ ┌───────┐
    │ZOOPLANKTON│ │ ALGAE  │ │DETRITUS│
    └─────┬────┘ └───┬────┘ └───┬───┘
          │          │          │
          ▼          │          │
    ┌──────────┐     │          │
    │PHYTOPLANK│◄────┘          │
    └─────┬────┘                │
          │                     │
          ▼                     ▼
    ┌────────────────────────────────┐
    │       DISSOLVED NUTRIENTS      │
    │    (closed-loop recycling)     │
    └────────────────────────────────┘
```

Manta rays and jellyfish filter-feed on zooplankton. Sea turtles eat jellyfish. Crabs consume detritus on the seafloor. Wrasse clean parasites off larger fish. Clownfish shelter in anemones.

---

## Run It

```bash
# Option 1: Just open the file
open ocean.html

# Option 2: Local server (if you want)
python3 -m http.server 8000
# Then visit http://localhost:8000/ocean.html
```

No install. No build. No dependencies.

---

## Controls

- **Mouse cursor** — crosshair tracks across the reef (visual only, no interaction)
- The HUD on the left shows real-time population counts, ecosystem mass, and a population history graph

---

## How the Ecosystem Stays Alive

The simulation uses **mass conservation** as its core constraint. The total mass across all pools (nutrients, phytoplankton, zooplankton, fish, detritus) remains constant at 80,000 units.

- **Photosynthesis**: Nutrients convert to phytoplankton proportional to sunlight × nutrient concentration
- **Grazing**: Zooplankton consume phytoplankton; fish consume zooplankton or other fish
- **Metabolism**: Every entity burns mass each tick proportional to body size — large predators burn more
- **Death**: Starvation (mass < 30% of base), old age, or predation. All dead mass becomes detritus
- **Remineralization**: Detritus on the seafloor slowly converts back to dissolved nutrients
- **Reproduction**: When an entity reaches ~2x its base mass, it splits into two (mass is halved per offspring)
- **Immigration**: If a species goes locally extinct, there's a tiny random chance of a new individual "arriving" — preventing permanent ecosystem collapse

This creates emergent boom-bust cycles: sardine populations explode → mackerel populations follow → sardine crash → mackerel starve → sardine recover. The population graph in the HUD shows these dynamics in real time.

---

## License

MIT
