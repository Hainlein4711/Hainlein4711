# Hi, I'm Hainlein 👋

I build open-source **Rust + WebAssembly plugins, importers, and parametric 3D-printing models** for [**SolidCraft**](https://solidcraft.io/) — clean-room, offline-first, and dual-licensed under **MIT OR Apache-2.0**.

> **1-Click Install:** Open any plugin on **[SolidCraft Workshop](https://workshop.solidcraft.io/u/hainlein)** and click **Open in SolidCraft**, or paste `Hainlein4711/<repo-name>` under **Preferences › Plugins › Install from URL…** in SolidCraft `0.68.0+`.

---

## SolidCraft Plugin Suite

### Importers & Electronics
| Plugin | What it does | Install / Links |
|---|---|---|
| **KiCad PCB Importer** | Open `.kicad_pcb` files directly: `Edge.Cuts` outlines (lines, arcs, circles), drill holes, and 3D component keep-outs | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/kicad-import) · [GitHub](https://github.com/Hainlein4711/solidcraft-kicad-import) |
| **KLE Keyboard Plate Importer** | Import Keyboard Layout Editor (`.kle`/`.json`) layouts as Cherry MX or Kailh Choc switch plates with stabilizers | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/kle-import) · [GitHub](https://github.com/Hainlein4711/solidcraft-kle-import) |
| **OpenSCAD Subset Importer** | Clean-room `.scad` importer: `cube`, `cylinder`/`cone`, `sphere`, `linear_extrude`, transforms, loops, modules, and CSG booleans | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/openscad-import) · [GitHub](https://github.com/Hainlein4711/solidcraft-openscad-import) |
| **OLED Mockup** | Interactive 128×64 live OLED display mockup (`screen@0.1` + `shaders@0.2`) for 3D model faces and renders | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/oled-mockup) · [GitHub](https://github.com/Hainlein4711/solidcraft-oled-mockup) |
| **TFT Color Mockup** | Interactive 320×240 full-color TFT live display mockup (`screen@0.1` + `shaders@0.2`) with RGB subpixel WGSL shader, 4 dashboards, and BMP/JSON loading | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/tft-mockup) · [GitHub](https://github.com/Hainlein4711/solidcraft-tft-mockup) |
| **Enclosures** | Screw, snap-fit, sliding, hinged and DIN-rail electronics boxes with cutouts, cable glands, gasket groove, battery compartment and PCB standoffs | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/enclosures) · [GitHub](https://github.com/Hainlein4711/solidcraft-enclosures) |
| **Reference Parts** | True-size Pi, Arduino, ESP32, fan, 18650 battery, display, and NEMA stepper placeholders with holes and keep-outs | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/reference-parts) · [GitHub](https://github.com/Hainlein4711/solidcraft-reference-parts) |
| **Rack Maker** | 10-inch and 19-inch 1U–12U homelab panels, Keystone/SBC trays, printable A4/Letter BOM, and live **Rack BOM** panel | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/rack-maker) · [GitHub](https://github.com/Hainlein4711/solidcraft-rack-maker) |
| **Keyboard Plates** | Custom mechanical keyboard switch plates (MX & Choc), stabilizer cutouts, macro pads, and switch testers | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/keyboard-plates) · [GitHub](https://github.com/Hainlein4711/solidcraft-keyboard-plates) |
| **Smart Home Mounts** | Wall tablet frames, tilted mmWave/PIR sensor mounts, EU 60/55 mm flush adapters, and DIN-rail relay carriers | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/smarthome-mounts) · [GitHub](https://github.com/Hainlein4711/solidcraft-smarthome-mounts) |
| **Fan & Airflow** | Guards, filter frames, cutouts, louvre hoods, slot nozzles and duct adapters for 40 to 140 mm fans | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/fan-airflow) · [GitHub](https://github.com/Hainlein4711/solidcraft-fan-airflow) |
| **Battery Holders** | AA/AAA/18650/21700 snap holders, slide-lid boxes with switch cutouts, coin cell holders, pack spacers, and TP4056 charger bays | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/battery-holders) · [GitHub](https://github.com/Hainlein4711/solidcraft-battery-holders) |
| **PCB Enclosure Wizard** | One-click 3D-printable enclosures & trays from any PCB body: auto-detected mounting standoffs, cutouts, vents & snap/screw lids | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/pcb-enclosure) · [GitHub](https://github.com/Hainlein4711/solidcraft-pcb-enclosure) |
| **SVG Vector Importer** | Clean-room `.svg` vector importer with file-aware dimension preview: Bezier curves, arcs, transforms, and nested holes | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/svg-import) · [GitHub](https://github.com/Hainlein4711/solidcraft-svg-import) |
| **Laser SVG & Cutlist Exporter** | Export kerf-compensated `.svg` laser cut sheets (`#ff0000` cut / `#0000ff` engrave) and material-weighted `.csv` shop cutlists | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/laser-svg-export) · [GitHub](https://github.com/Hainlein4711/solidcraft-laser-svg-export) |

### Workshop, Mounting & Organizers
| Plugin | What it does | Install / Links |
|---|---|---|
| **Wall Mounts** | Unified hooks, clips, and shelves for SKÅDIS, openGrid, Multiconnect, HSW/GOEWS, French cleats, and pegboards | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/wall-mounts) · [GitHub](https://github.com/Hainlein4711/solidcraft-wall-mounts) |
| **Tool Inserts** | Shadow-board tool holders, grid/drawer insert blocks, DXF/sketch pockets, finger notches, and label recesses | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/tool-inserts) · [GitHub](https://github.com/Hainlein4711/solidcraft-tool-inserts) |
| **Workshop Jigs** | Drilling templates from a part's own holes, router radius templates, drill guides, System 32 and MFT grids, bench dogs and clamping squares | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/workshop-jigs) · [GitHub](https://github.com/Hainlein4711/solidcraft-workshop-jigs) |
| **Brackets** | L- and hinged brackets, corner braces, T-plates, shelf brackets, single and double pipe clamps, desk clamps and DIN-rail clips | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/brackets) · [GitHub](https://github.com/Hainlein4711/solidcraft-brackets) |
| **Extrusion Kit** | `2020`/`3030`/`4040` + `1010`/`1515` extrusion frames with printable A4/US Letter cut-list sheets, live **Extrusion BOM** panel, end caps, T-nuts, and clips | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/extrusion-kit) · [GitHub](https://github.com/Hainlein4711/solidcraft-extrusion-kit) |
| **Cable Chain** | Printable open-top & closed drag chains, 2020/4040 end mounts, snap crossbars, cable combs, and strain reliefs | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/cable-chain) · [GitHub](https://github.com/Hainlein4711/solidcraft-cable-chain) |
| **Vac Adapter** | Parametric shop-vac hose couplers, reducers, 45°/90° elbows, and Y-splitters (35–100 mm presets) | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/vac-adapter) · [GitHub](https://github.com/Hainlein4711/solidcraft-vac-adapter) |
| **Drawer & Storage Organizer Planner** | Parametric drawer bin matrices, interlocking divider grids, labeled trays, stackable lids, and live **Drawer Cutlist** panel | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/drawer-planner) · [GitHub](https://github.com/Hainlein4711/solidcraft-drawer-planner) |
| **Stock Nest & Sheet Layout** | Flat sheet nesting, raw stock envelopes, part schedule plaques, and clearance fit gauges | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/stock-nest) · [GitHub](https://github.com/Hainlein4711/solidcraft-stock-nest) |

### FDM, Woodworking & Mechanical
| Plugin | What it does | Install / Links |
|---|---|---|
| **FDM Toolkit** | Printability preflight & live **Preflight** panel, heat-set insert bosses, captive nut pockets, bridge/overhang helpers, and knurling | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/fdm-toolkit) · [GitHub](https://github.com/Hainlein4711/solidcraft-fdm-toolkit) |
| **FDM Mounts & Hardware** | Keyhole slots, magnet pockets, zip-tie anchors, and 21+ panel cutouts (USB-C, RJ45, XLR, D-Sub, switches) | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/fdm-mounts) · [GitHub](https://github.com/Hainlein4711/solidcraft-fdm-mounts) |
| **Joinery** | Box joints, through dovetails, dowel joints, and half-laps between boards, plus live **Cut List** panel, printable sheet & CSV export | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/joinery) · [GitHub](https://github.com/Hainlein4711/solidcraft-joinery) |
| **Wood Grain Wrap** | Raised procedural wood-grain textures on flat or curved faces, mug handles, and wood-grain vases | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/wood-grain) · [GitHub](https://github.com/Hainlein4711/solidcraft-wood-grain) |
| **Latches & Joints** | Over-center toggle latches, 5-knuckle leaf hinges, fluted metric & US (`#6-32`–`1/4-20`) thumb knobs, ball-and-socket joints, and cam locks | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/latches-joints) · [GitHub](https://github.com/Hainlein4711/solidcraft-latches-joints) |
| **Gears & Pulleys** | Involute spur gears, GT2/HTD timing pulleys, mating gear racks, split-clamp shaft couplers (metric & US fasteners), and live **Gears & Pulleys** panel | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/gears-pulleys) · [GitHub](https://github.com/Hainlein4711/solidcraft-gears-pulleys) |
| **Project Bundle Exporter** | Export multi-part designs as a bundle (`stl/*.stl`, `obj/*.obj`, grouped `BOM.csv`, `PRINT-NOTES.md`, `manifest.json`) | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/project-bundle-export) · [GitHub](https://github.com/Hainlein4711/solidcraft-project-bundle-export) |
| **Print Plate Layout** | Multi-plate 3D-print bed nesting for Bambu Lab (`X1/P1/A1/H2S/H2D`), Prusa, Voron, Ender, or custom beds + live **Plate Layout** panel & A4/US Letter sheets | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/plate-layout) · [GitHub](https://github.com/Hainlein4711/solidcraft-plate-layout) |
| **Cabinet Doors & Millwork** | Shaker doors, fluted fronts, J-pull slab doors, 35 mm cup hinge pockets, and 32 mm shelf-pin grids | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/cabinet-doors) · [GitHub](https://github.com/Hainlein4711/solidcraft-cabinet-doors) |
| **Timber Frames & Carcasses** | Cabinet carcasses, timber portal frames with knee braces, slatted furniture benches, and dado/rabbet panels | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/timber-frames) · [GitHub](https://github.com/Hainlein4711/solidcraft-timber-frames) |
| **Sheet Metal & Laser Tools** | Bend relief notches, tab-and-slot plates, louvered vent panels, and corner gusset plates | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/sheetmetal-tools) · [GitHub](https://github.com/Hainlein4711/solidcraft-sheetmetal-tools) |
| **Snap-Fits & Print Hinges** | Compliant cantilever snap hooks, surface-aware body attachment, bayonet locks, print-in-place hinges, and split snap pins | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/snap-fits) · [GitHub](https://github.com/Hainlein4711/solidcraft-snap-fits) |
| **Shaft Couplings & Hubs** | Jaw and spider couplings, 3-part Oldham couplings, split clamping hubs, and shaft collars with live radial-wall feedback | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/couplings) · [GitHub](https://github.com/Hainlein4711/solidcraft-couplings) |
| **Gaskets, O-Rings & Seals** | Bolted O-ring face-seal flanges, flat gaskets, cable grommets, PG gland cutouts, and surface-aware face O-ring grooves | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/gaskets-seals) · [GitHub](https://github.com/Hainlein4711/solidcraft-gaskets-seals) |
| **Structural Beam & Stability Calc** | Beam stress/deflection/SF sizer, CG tip-stability analyzer, ribbed brackets, and live **Structural & CG Inspector** panel | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/beam-calc) · [GitHub](https://github.com/Hainlein4711/solidcraft-beam-calc) |
| **Tolerance Stack & ISO Fit Lab** | ISO 286 hole/shaft fit gauges, 1D worst-case & 3-sigma RSS tolerance stack-up checks, and 5-slot clearance gauges | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/tolerance-fit) · [GitHub](https://github.com/Hainlein4711/solidcraft-tolerance-fit) |

### Hobby, Maker Niches & Outdoor
| Plugin | What it does | Install / Links |
|---|---|---|
| **Board Game Inserts** | Parametric card trays by sleeve size, scooped token trays with slide-in lids, box-splitting planner, and live **Box Layout** panel | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/boardgame-inserts) · [GitHub](https://github.com/Hainlein4711/solidcraft-boardgame-inserts) |
| **Model Rocketry** | BT-tube Von Kármán & ogive nose cones, fin cans, centering rings, and couplers for 3D printing | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/rocketry) · [GitHub](https://github.com/Hainlein4711/solidcraft-rocketry) |
| **Sim Rig** | VESA 75/100 brackets, wheelbase dash mounts, button-box faceplates, HOTAS/shifter plates, and steering wheel hangers | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/sim-rig) · [GitHub](https://github.com/Hainlein4711/solidcraft-sim-rig) |
| **FPV Parts** | TPU/PETG 30.5/25.5/20 mm stack adapters, action-cam standoff mounts, antenna/GPS pods, camera cages, and arm bumpers | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/fpv-parts) · [GitHub](https://github.com/Hainlein4711/solidcraft-fpv-parts) |
| **Camera Rig** | 38 mm Arca-Swiss plates, 15 mm LWS rod clamps, ISO 518 cold shoes, 21 mm NATO rails, and lens filter cases | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/camera-rig) · [GitHub](https://github.com/Hainlein4711/solidcraft-camera-rig) |
| **Astro Mounts** | Parametric Bahtinov focus masks, Vixen/Losmandy dovetail bars, OTA tube ring clamps, finder cradles, and focuser brackets | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/astro-mounts) · [GitHub](https://github.com/Hainlein4711/solidcraft-astro-mounts) |
| **Bike & Vanlife** | Handlebar out-front mounts, 64 mm bottle cage adapters, Airline/L-track fittings, MOLLE mounts, and tube/cup clamps | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/bike-vanlife) · [GitHub](https://github.com/Hainlein4711/solidcraft-bike-vanlife) |
| **Hydro & Aqua** | Glass-rim probe & dosing holders, coral frag plug racks, tapered net cups, NFT/tower pipe collars, and hose rim clips | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/hydro-aqua) · [GitHub](https://github.com/Hainlein4711/solidcraft-hydro-aqua) |
| **Propellers & Impellers** | Twisted multi-blade propellers, ducted EDF impellers with bellmouth shrouds, centrifugal blower wheels, and nose spinners | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/propellers) · [GitHub](https://github.com/Hainlein4711/solidcraft-propellers) |
| **Cutters & Stencils** | Cookie cutters, embossing stamps, and bridge-supported stencils from sketches or shapes | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/cutters) · [GitHub](https://github.com/Hainlein4711/solidcraft-cutters) |
| **Lightbox Maker** | Backlit LED lightboxes with live LED/power estimation, snap-fit faceplates, raised lettering, and LED clip rails | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/lightbox-maker) · [GitHub](https://github.com/Hainlein4711/solidcraft-lightbox-maker) |
| **Dials & Scales** | Rotary dial scales, fluted control knobs, linear ruler scales, and meter bezels with live angular/linear pitch feedback | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/dials-scales) · [GitHub](https://github.com/Hainlein4711/solidcraft-dials-scales) |

### Non-Planar 3D Printing (ArcWeave)
| Plugin | What it does | Install / Links |
|---|---|---|
| **ArcWeave** | Non-planar top layers, free-strand lattice walls, and 3D curved domes with live **ArcWeave Diagnostics** panel & 3D viewport preview | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/arcweave) · [GitHub](https://github.com/Hainlein4711/arcweave-solidcraft) |
| **ArcWeave Exporter** | Export non-planar toolpaths as `.gcode`, `.gcode.3mf`, `.awstl`, or volumetric-flow `.awglb` | [Workshop](https://workshop.solidcraft.io/plugin/hainlein/arcweave-export) · [GitHub](https://github.com/Hainlein4711/arcweave-export-solidcraft) |
| **ArcWeave Core** | Full Rust engine, CLI, Browser Studio, and documentation | [GitHub](https://github.com/Hainlein4711/ArcWeave) |

---

## Free Parametric Showcase Models (`.sc`)

Ready-to-print SolidCraft `.sc` designs generated with these plugins — open and customize every dimension directly in SolidCraft:

- **[10-Inch Homelab Raspberry Pi & Keystone Rack Kit](https://workshop.solidcraft.io/model/hainlein/10-inch-homelab-raspberry-pi-keystone-rack-kit)** *(Rack Maker + Reference Parts)*
- **[ESP32 DevKit Vented Split Enclosure + Reference Board](https://workshop.solidcraft.io/model/hainlein/esp32-devkit-vented-split-enclosure-reference-board)** *(Enclosures + Reference Parts)*
- **[SKADIS Shelf, Double Hook & 2x1 Tool Insert Block](https://workshop.solidcraft.io/model/hainlein/skadis-shelf-double-hook-2x1-tool-insert-block)** *(Wall Mounts + Tool Inserts)*
- **[BT-50 Model Rocket Parts Set (Von Karman + Fin Can)](https://workshop.solidcraft.io/model/hainlein/bt-50-model-rocket-parts-set-von-karman-fin-can)** *(Model Rocketry)*
- **[35 mm to 50 mm Vacuum Adapter, 45° Elbow & Pipe Clamp](https://workshop.solidcraft.io/model/hainlein/35-mm-to-50-mm-vacuum-adapter-45-elbow-pipe-clamp)** *(Vac Adapter + Brackets)*
- **[18650 Slide-Lid Battery Box, AA Holder & TP4056 Charger Bay Kit](https://workshop.solidcraft.io/model/hainlein/18650-slide-lid-battery-box-aa-holder-tp4056-charger-bay-kit)** *(Battery Holders)*
- **[64 mm Ducted EDF Impeller, 3-Blade Propeller & Nose Spinner Kit](https://workshop.solidcraft.io/model/hainlein/64-mm-ducted-edf-impeller-3-blade-propeller-nose-spinner-kit)** *(Propellers & Impellers)*
- **[Over-Center Toggle Latch, 5-Knuckle Hinge, M5 Knob & Ball Joint Set](https://workshop.solidcraft.io/model/hainlein/over-center-toggle-latch-5-knuckle-hinge-m5-knob-ball-joint-set)** *(Latches & Joints)*
- **[Raspberry Pi Zero 2 W Vented Enclosure & Carrier Tray Kit](https://workshop.solidcraft.io/model/hainlein/raspberry-pi-zero-2-w-vented-enclosure-carrier-tray-kit)** *(PCB Enclosure Wizard + Reference Parts)*
- **[Multi-Plate 3D Print Bed Layout & Hardware Nesting Kit](https://workshop.solidcraft.io/model/hainlein/multi-plate-3d-print-bed-layout-hardware-nesting-kit)** *(Print Plate Layout + Brackets)*
- **[2020 Extrusion Corner Frame, Gusset Brackets, End Caps & T-Nut Kit](https://workshop.solidcraft.io/model/hainlein/2020-extrusion-corner-frame-gusset-brackets-end-caps-t-nut-kit)** *(Extrusion Kit)*
- **[Finger-Joint Storage Box & Through-Dovetail Corner Kit](https://workshop.solidcraft.io/model/hainlein/finger-joint-storage-box-through-dovetail-corner-kit)** *(Joinery)*

---

## Support

[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B.svg?logo=ko-fi&logoColor=white)](https://ko-fi.com/hainlein) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00.svg?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/spookyger0)

All plugins are free and open-source (`MIT OR Apache-2.0`). If they save you time or help with your prints, you can optionally support development on [Ko-fi](https://ko-fi.com/hainlein) or [Buy Me a Coffee](https://www.buymeacoffee.com/spookyger0).
