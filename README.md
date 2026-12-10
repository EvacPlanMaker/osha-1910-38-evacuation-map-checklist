# OSHA 29 CFR 1910.38 & NFPA 101 Evacuation Map Pre-Inspection Checklist

An open, vendor-neutral pre-inspection checklist and machine-readable JSON dataset for facility managers, hotel operators, short-term rental (Airbnb/VRBO) hosts, schools, and workplace safety teams preparing posted emergency evacuation maps.

> **Disclaimer**: This checklist is a preparation reference aligned with published federal and consensus standards. Final approval of posted emergency diagrams always rests with your local **Authority Having Jurisdiction (AHJ)** / Fire Marshal.

---

## Primary Regulatory & Consensus References

- **OSHA 29 CFR 1910.38 (Emergency Action Plans)**: https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.38
- **OSHA EAP Floorplan eTool**: https://www.osha.gov/etools/evacuation-plans-procedures/eap/elements/floorplan
- **NFPA 101 (Life Safety Code)**: https://www.nfpa.org/codes-and-standards/all-codes-and-standards/101
- **ISO 23601 (Safety Identification — Escape and Evacuation Plan Signs)**: https://www.iso.org/standard/80678.html

---

## Core Pre-Inspection Checklist

### 1. Viewer Orientation ("Heads-Up" Alignment)
- [ ] **"You Are Here" Pin**: Placed accurately at the exact posting location (guest room door, corridor wall, or lobby sign).
- [ ] **0° / 90° / 180° / 270° Doorway Rotation**: Floor plan is rotated so the top of the map matches the physical direction a viewer faces while reading the sign (never reuse one North-up sheet on opposite sides of a double-loaded corridor).
- [ ] **Upright Legibility**: All room labels, legend text, and safety symbols remain upright and readable after rotation.

### 2. Egress Routes & Exit Markings
- [ ] **Primary Exit Route**: Continuous, high-contrast directional path leading to the nearest safe exit or exit stairwell.
- [ ] **Secondary / Alternate Route**: Distinct secondary path (e.g., dashed or secondary color) leading to an alternate exit in case the primary route is blocked.
- [ ] **Elevator Warning**: Clear text notice stating *"In case of fire, use stairs — do not use elevators"* where elevators exist.

### 3. Standardized Safety Equipment Symbols (ISO 7010 / NFPA 170)
- [ ] Fire extinguishers accurately plotted at physical mounting locations.
- [ ] Manual fire alarm pull stations marked along egress paths.
- [ ] First aid kits, AEDs, fire hose reels, or utility shutoffs (gas/water/electric for short-term rentals) marked where applicable.
- [ ] Complete **Map Key / Legend** explaining every symbol and route line style used on the sheet.

### 4. Assembly Point & Print Readiness
- [ ] **Outdoor Assembly Point**: Clearly named outdoor muster location positioned away from building collapse zones and fire-lane access.
- [ ] **Facility & Floor Identification**: Building name, floor/wing identifier, room number (for door signs), emergency phone number, and revision date.
- [ ] **Print Legibility**: Exported at **300 DPI** (or vector PDF) on US Letter, Tabloid, A4, or A3 paper with clean contrast and unobstructed margins.

---

## Machine-Readable Dataset

See [`checklist.json`](./checklist.json) for a structured JSON version of these checks with standard references and severity levels (`mandatory` vs `recommended`).

---

## Interactive Online Tools

If you prefer an interactive browser workflow instead of manually drafting in CAD or general diagramming software:

- **Free Interactive Pre-Inspection Checker (No Login Required)**: [EvacPlanMaker Evacuation Plan Checker](https://evacplanmaker.com/evacuation-plan-checker)
- **Browser Evacuation Map Maker (0°–270° Per-Door Rotation & 18 ISO/NFPA Symbols)**: [EvacPlanMaker](https://evacplanmaker.com/)
- **Hotel & Airbnb Room Map Guides**: [Hotel Evacuation Map Maker](https://evacplanmaker.com/hotel-evacuation-map) | [Airbnb Emergency Exit Plan Maker](https://evacplanmaker.com/airbnb-evacuation-map)

---

## License

MIT License — free to fork, adapt, and embed in internal facility safety binders.
