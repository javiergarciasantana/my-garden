# My Garden — Full Design Pipeline

## Tools
| Tool | Role |
|------|------|
| FreeCAD | 3D terrain + layout modeling, technical drawing |
| EPA SWMM | Stormwater/drainage hydraulic simulation |
| IrriPro | Irrigation hydraulic design |
| pyswmm | Automation/scripting of SWMM runs |
| Raspberry Pi | Physical irrigation automation |

---

## Phase 1 — Garden Model (FreeCAD)

### What to do
- Create site boundary with accurate dimensions (meters)
- Model terrain: slopes, elevation changes, low points
- Draw hardscape: paths, walls, patios
- Mark drainage catchment zones (areas that drain to same point)
- Mark irrigation zones (lawn, shrubs, trees, beds)
- Place drainage collection points (gullies, channel inlets)
- Place irrigation mainline route

### Key measurements to record (needed by other tools)
- Area of each subcatchment (m²)
- Slope of each subcatchment (%)
- Length of drainage pipes/channels (m)
- Pipe invert levels (elevation at each junction)
- Soil type / surface type per zone (pervious/impervious %)
- Irrigation zone areas (m²)
- Distance from water source to each zone (m)

### Export
| File | Format | Goes to |
|------|--------|---------|
| Full garden layout | `.dxf` | SWMM (backdrop), IrriPro (layout) |
| Terrain sections | `.pdf` / `.svg` | Reference |
| Pipe route drawing | `.dxf` | IrriPro |

---

## Phase 2 — Drainage & Stormwater (EPA SWMM)

### What to import
- FreeCAD `.dxf` → load as backdrop: View → Backdrop → load DXF
- Use DXF as tracing reference to place nodes and conduits

### What to build in SWMM
1. **Subcatchments** — one per drainage zone from FreeCAD
   - Area (m²) from FreeCAD measurements
   - Width = area / flow length
   - Slope (%) from FreeCAD terrain model
   - Imperviousness (%) — hardscape vs soil
   - Outlet = nearest junction node

2. **Nodes**
   - Junctions: pipe intersections, gully points
   - Outfall: final discharge point (street drain, soakaway, tank)

3. **Conduits** (pipes/channels)
   - Length from FreeCAD DXF
   - Diameter: start with estimate, SWMM will show if undersized
   - Manning n: 0.013 concrete, 0.015 PVC, 0.025 earth channel
   - Invert elevations from FreeCAD terrain

4. **Rainfall**
   - Options → Rain Gauge → define design storm
   - For Canary Islands tropical storms use:
     - 10-year return: ~60-80 mm/hr peak intensity
     - 25-year return: ~90-110 mm/hr peak intensity
     - 100-year return: ~130-160 mm/hr peak intensity
   - Use Type II or double-peak distribution, 1hr or 2hr duration

### Simulations to run
| Scenario | Return Period | Purpose |
|----------|--------------|---------|
| Normal rain | 2-yr | Baseline |
| Design storm | 10-yr | Standard drainage check |
| Tropical storm | 25-yr | Main design target |
| Extreme event | 100-yr | Flood risk assessment |

### What to check in results
- Node flooding (surcharge depth > 0 = problem)
- Conduit capacity (full normal depth / full flow ratio > 0.85 = undersized)
- Peak flow at outfall
- Surface ponding duration

### Export from SWMM
| Output | Format | Goes to |
|--------|--------|---------|
| Simulation report | `.rpt` | Record keeping |
| Validated pipe sizes | Manual note | FreeCAD (update model) |
| Time series results | `.txt` via Report menu | pyswmm / matplotlib |

---

## Phase 3 — Irrigation Design (IrriPro)

### What to import
- FreeCAD `.dxf` → IrriPro: File → Import → DXF
- Use as base layer for placing irrigation elements

### What to build in IrriPro
1. **Water source**
   - Define supply pressure (bar) and flow rate (m³/h)
   - Canary Islands typical mains: 2.5–4 bar, confirm with meter

2. **Mainline** — trace over FreeCAD DXF pipe route

3. **Zones** — one per irrigation area from FreeCAD
   - Each zone = one valve (solenoid for Pi control)
   - Assign plant type: lawn / shrub / tree / drip

4. **Emitters** per zone
   - Lawn: pop-up sprinklers (rotary or fixed)
   - Shrubs/beds: drip emitters or micro-sprinklers
   - Trees: drip rings or bubblers

5. **Pipe sizing**
   - IrriPro calculates automatically
   - Check: velocity < 2 m/s, pressure at last emitter > minimum spec
   - Adjust pipe diameters if pressure loss too high

### What to check
- Uniformity coefficient per zone (>80% = good)
- Pressure at critical emitter (furthest/lowest)
- Peak flow demand (must not exceed supply flow)
- Simultaneous zone capacity (how many zones can run together)

### Export from IrriPro
| Output | Format | Goes to |
|--------|--------|---------|
| Pipe schedule (sizes + lengths) | Report/PDF | FreeCAD (update model), purchasing |
| Zone layout | Print/PDF | Pi GPIO mapping reference |
| Emitter positions | Print | FreeCAD (update model) |
| Hydraulic report | PDF | Documentation |

---

## Phase 4 — Update FreeCAD Model

After SWMM and IrriPro validation:
- Update drainage pipe diameters to SWMM-validated sizes
- Update irrigation pipe diameters to IrriPro-validated sizes
- Add emitter positions from IrriPro
- Add solenoid valve positions (= Pi GPIO zones)
- Final 3D model = as-built reference

---

## Phase 5 — Raspberry Pi Irrigation Automation

### Hardware per zone
- 1x solenoid valve (24VAC or 12VDC)
- 1x relay module channel (per valve)
- Raspberry Pi GPIO pin (per zone)
- Optional: rain sensor (pause irrigation if raining)
- Optional: soil moisture sensor per zone

### Zone → GPIO mapping
Use IrriPro zone layout to assign:
| Zone | Crop | GPIO Pin | Relay Ch |
|------|------|----------|----------|
| Zone 1 | Lawn | GPIO 17 | CH1 |
| Zone 2 | Shrubs | GPIO 27 | CH2 |
| Zone 3 | Trees | GPIO 22 | CH3 |
| ... | ... | ... | ... |

### Basic Pi control script
```python
import RPi.GPIO as GPIO
import time

ZONES = {
    'lawn':   17,
    'shrubs': 27,
    'trees':  22,
}

GPIO.setmode(GPIO.BCM)
for pin in ZONES.values():
    GPIO.setup(pin, GPIO.OUT, initial=GPIO.HIGH)  # HIGH = valve OFF (relay NC)

def irrigate(zone, duration_minutes):
    pin = ZONES[zone]
    GPIO.output(pin, GPIO.LOW)   # open valve
    time.sleep(duration_minutes * 60)
    GPIO.output(pin, GPIO.HIGH)  # close valve

# Schedule via cron or loop
```

### Automation tools
- `cron` — simple time-based schedule
- `python-crontab` — manage cron from Python
- Home Assistant — visual dashboard + automation rules (recommended for visual display)
- Node-RED — flow-based visual programming, Pi-native

---

## File Structure
```
side-projs/mygarden/
├── pipeline.md          ← this file
├── freecad/
│   ├── garden.FCStd     ← main FreeCAD model
│   └── exports/
│       ├── garden.dxf   ← for SWMM + IrriPro
│       └── garden.pdf
├── swmm/
│   ├── garden.inp       ← SWMM input file
│   └── results/
│       ├── 10yr.rpt
│       ├── 25yr.rpt
│       └── 100yr.rpt
├── irripro/
│   └── garden_irrigation.irp
└── pi/
    ├── irrigate.py
    └── zones.json
```

---

## Import/Export Quick Reference

```
FreeCAD ──[.dxf]──► SWMM (backdrop + node placement)
FreeCAD ──[.dxf]──► IrriPro (layout base)
SWMM ──[manual]──► FreeCAD (validated pipe sizes)
IrriPro ──[manual]──► FreeCAD (validated pipe sizes + emitters)
IrriPro ──[zone map]──► Pi GPIO assignment
```

---

## Canary Islands Rainfall Notes
- Rainfall regime: semi-arid with occasional intense convective events
- Design standard: use MAXIN method or regional IDF curves from AEMET
- AEMET publishes intensity-duration-frequency (IDF) data per station
- Nearest station data: request from aemet.es or use published regional studies
- For tropical/DANA events: 100-yr return period, 1hr duration is conservative baseline

---

## Appendix A — How to Get Every Measurement

### Tools you need for physical measurement
| Tool | Cost | Used for |
|------|------|----------|
| Laser distance meter (Leica D2 or similar) | ~€80 | Lengths, widths |
| Measuring tape 30m | ~€15 | Backup, pipe routes |
| Smartphone + Clinometer app (free) | Free | Slopes |
| Spirit level 1m + measuring tape | ~€20 | Slope alternative |
| Notepad + pencil | — | Sketch as you go |
| Optional: GPS app (e.g. SW Maps, free) | Free | Reference points |

---

### 1. Area of Each Subcatchment (m²)

**From government sources (do this first — free):**
- **Catastro** (sede.catastro.gob.es)
  - Enter your parcel reference (referencia catastral) — on your escritura/IBI receipt
  - Downloads available: DXF/DWG of your plot boundary with dimensions
  - Shows total parcel area — use this as outer boundary
  - File → download "Cartografía" → DXF → import into FreeCAD directly
- **IDECAN** (idecan.grafcan.es) — Canary Islands spatial data portal
  - Orthophotos at 25cm resolution — overlay on FreeCAD to trace zones

**From your purchased terrain files:**
- If you bought a topographic survey (levantamiento topográfico):
  - Open DWG/DXF in FreeCAD
  - Look for closed polylines = plot/zone boundaries
  - FreeCAD: select closed shape → Part → Section → area shown in properties panel
  - Contour lines (curvas de nivel) labeled with elevation = slopes available too

**Physical measurement (if files incomplete):**
1. Sketch patio on paper first — rough shape
2. Divide irregular areas into rectangles and triangles
3. For each rectangle: measure length × width = area
4. For each triangle: measure base × height / 2 = area
5. Add all sub-areas together
6. For L-shapes / complex: split into 2-3 rectangles, measure each, sum
7. Mark each zone with string/chalk before measuring — keeps boundaries clear

**Accuracy needed for SWMM:** ±5% acceptable for garden scale. Pacing works for a first model, laser meter for final.

---

### 2. Slope of Each Subcatchment (%)

**From government sources:**
- **IGN Centro de Descargas** (centrodedescargas.cnig.es)
  - Free LiDAR data → MDT05 (5m grid) or MDT02 (2m grid) covers Canary Islands
  - Download: Búsqueda por municipio → select your municipality → MDT05
  - Format: ASCII Grid (.asc) or GeoTIFF
  - Import into FreeCAD via external tool or QGIS to extract slope per zone
  - QGIS (free): Raster → Analysis → Slope → generates slope map in degrees/percent
  - Accuracy: ±0.5% for gentle slopes, good enough for garden drainage

**From your purchased terrain files:**
- Topographic survey has contour lines (curvas de nivel) at fixed intervals (usually 0.25m or 0.5m)
- Slope % = (contour interval / horizontal distance between contours) × 100
- Example: contours 0.5m apart, spaced 5m horizontally → slope = 0.5/5 × 100 = 10%
- Spot elevations (cotas) = labeled points with exact elevation — use two nearby points:
  - Slope % = (elevation difference / horizontal distance) × 100

**Physical measurement — spirit level method:**
1. Place 1m spirit level on ground surface, level it
2. Measure gap between low end of level and ground (e.g. 3cm)
3. Slope = gap / level length × 100 = 3cm / 100cm × 100 = 3%
4. Measure in direction of water flow, not across slope
5. Do 3-4 readings per zone, average them

**Physical measurement — app method:**
1. Download "Clinometer" (iOS/Android, free)
2. Place phone flat on ground surface (or on a straight board)
3. Read slope % directly from app
4. More accurate than spirit level for steeper slopes (>5%)
5. Do 3-4 readings per zone, average them

**SWMM entry:** enter as decimal percent (e.g. 3% = 0.03 in some SWMM versions, or 3.0 — check field label)

---

### 3. Length of Drainage Pipes/Channels (m)

**From terrain files:**
- If survey includes existing drainage: pipes shown as dashed lines with labeled lengths
- Otherwise: you define the route — measure the planned path

**Physical measurement:**
1. Walk planned pipe route with laser meter or tape
2. Measure each straight segment separately
3. Add segments for total length
4. For buried pipes following a wall: measure wall length = pipe length (pipes run parallel to walls)
5. For diagonal runs: use Pythagoras — measure X and Y legs → length = √(X²+Y²)
6. Include: horizontal run + any vertical drops at junctions
7. SWMM uses horizontal length only — vertical handled by invert levels

**Tip:** Mark pipe route with string/stakes before measuring. Easier to trace and re-measure.

---

### 4. Pipe Invert Levels (Elevation at Each Junction)

This is the elevation of the inside bottom of the pipe at each node. Critical for gravity drainage.

**From terrain files:**
- Spot elevations (cotas) on survey = ground surface elevation at that point
- Invert level = ground elevation − pipe cover depth − pipe diameter
- Minimum cover in garden: 0.3m (30cm) to avoid damage
- Example: ground at junction = 15.50m, cover = 0.30m, pipe diameter = 0.15m → invert = 15.50 − 0.30 − 0.15 = 15.05m

**From IGN LiDAR (MDT):**
- Extract ground elevation at each planned junction point
- Apply same formula above

**Physical measurement — string line method (most practical for DIY):**
1. Set a reference datum: a fixed point with known relative height (e.g. top of a step, a mark on a wall)
2. Stretch a string level between two points (check with spirit level or line level)
3. Measure from string down to ground = difference in elevation
4. Build a relative elevation map across patio
5. Calculate invert levels relative to your datum
6. You don't need absolute elevation (sea level) — SWMM works with relative levels

**Minimum slope for drainage pipes:**
- PVC drainage: minimum 1% slope (1cm drop per 1m run) — ideally 1.5-2%
- Channels: minimum 0.5% for concrete, 1% for earth
- Calculate required invert levels: invert_end = invert_start − (length × slope/100)

---

### 5. Soil Type / Surface Type per Zone (pervious/impervious %)

**From government sources:**
- **SIGPAC** (sigpac.mapa.gob.es) — shows land use but coarse resolution
- **CSIC Soil Map** — Spanish national soil survey, available via MITERD portal
- **IDECAN** — Canary Islands geology/soil layers in GIS format
- These give general soil class (sandy, clay, loam) — useful starting point

**Impervious surface — measure physically:**
1. For each subcatchment zone, identify:
   - Impervious: concrete, tiles, paving, gravel with liner, roof areas draining to zone
   - Pervious: bare soil, lawn, planted beds, gravel without liner
2. Measure impervious areas with laser meter (same method as area measurement)
3. Imperviousness % = impervious area / total zone area × 100
4. Example: zone = 20m², paved path = 6m² → imperviousness = 6/20 × 100 = 30%

**Typical values for SWMM:**
| Surface | Imperviousness % |
|---------|-----------------|
| Concrete / tiles | 95% |
| Compacted gravel | 60-80% |
| Loose gravel (no liner) | 30-50% |
| Lawn (good condition) | 0-5% |
| Bare soil | 0% |
| Mixed patio | measure and calculate |

**Soil type — simple jar test (10 min, free):**
1. Fill glass jar 1/3 with soil from your garden (dig 15cm deep)
2. Fill rest with water, add pinch of salt, shake hard for 1 minute
3. Let settle 24 hours
4. Bottom layer = sand (settles fast), middle = silt, top = clay, floating = organic
5. Read proportions → classify:
   - Mostly sand = sandy soil (high infiltration, fast drain)
   - Mostly clay = clay soil (low infiltration, slow drain, waterlogging risk)
   - Mixed = loam (good balance)

**SWMM infiltration parameters by soil type:**
| Soil | Max infiltration (mm/hr) | Min infiltration (mm/hr) | Decay constant |
|------|--------------------------|--------------------------|----------------|
| Sandy | 76 | 6 | 2 |
| Loam | 25 | 3 | 4 |
| Clay loam | 13 | 1.5 | 6 |
| Clay | 8 | 1 | 8 |

---

### 6. Irrigation Zone Areas (m²)

Same physical method as subcatchment areas (Measurement 1 above).

**Zone boundaries = plant type boundaries:**
- Lawn areas → one zone
- Shrub beds → one zone (or split if far apart)
- Trees → one zone (drip, different emitter type)
- Vegetable garden → one zone
- Pots/containers → one zone (separate pressure circuit)

**From Catastro DXF:** use as base, trace zone boundaries in FreeCAD on top of it.

**Record per zone:**
- Area (m²)
- Plant type
- Sun exposure (full sun / partial / shade) — affects water demand
- Soil type (from jar test)

---

### 7. Distance from Water Source to Each Zone (m)

**Water source** = your mains connection point (where garden tap is, or irrigation backflow preventer location).

**Physical measurement:**
1. Identify water source location on your sketch
2. Plan mainline pipe route: follow walls/edges, avoid crossing paths where possible
3. Measure mainline route with laser meter or tape (segment by segment)
4. From mainline, measure branch to each zone valve box
5. Total distance = mainline to branch point + branch to zone entry

**What IrriPro needs:**
- Distance from source to each zone valve (for pressure loss calculation)
- Elevation change from source to zone (uphill = pressure loss, downhill = pressure gain)
- Measure elevation change: same string-line method as Measurement 4

**Canary Islands note:** if your supply is from a community tank (aljibe comunitario) rather than mains, pressure varies with tank level. Ask your comunidad de propietarios for pressure specs, or measure with a pressure gauge at the tap (€15 at hardware store).

---

### Summary: What Comes From Where

| Measurement | Catastro | IGN LiDAR | Terrain files | Physical |
|-------------|----------|-----------|---------------|----------|
| Area (m²) | Parcel total ✓ | — | Zone boundaries ✓ | Sub-zones |
| Slope (%) | — | ✓ MDT05 | ✓ if contours present | Spirit level / app |
| Pipe lengths (m) | — | — | Existing pipes only | ✓ planned routes |
| Invert levels | — | ✓ ground elevation | ✓ spot elevations | ✓ string method |
| Soil type | — | — | Sometimes ✓ | Jar test |
| Imperviousness % | — | — | — | ✓ measure + classify |
| Irrigation areas (m²) | Parcel total ✓ | — | Zone boundaries ✓ | Sub-zones |
| Distance source→zone | — | — | — | ✓ tape/laser |

**Recommended order:**
1. Download Catastro DXF → import FreeCAD → get plot boundary + area
2. Download IGN MDT05 LiDAR → QGIS → get slope map
3. Open terrain files (if purchased survey) → extract spot elevations + contours
4. Go to patio with laser meter + phone → measure what's still missing
5. Do jar test while measuring

**Minimum viable dataset to start SWMM:**
- Total area + rough subcatchment split (Catastro + eyeball)
- Approximate slope (IGN LiDAR or phone app)
- Imperviousness % (count tiles vs soil)
- Pipe route lengths (tape measure)
- Relative invert levels (string method)
