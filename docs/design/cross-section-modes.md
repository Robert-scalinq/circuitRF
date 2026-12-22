# circuitRF — The cross-section mode solver (design draft)

**Status:** Draft — rev 0, proposal for review by the owner · **Date:** 2026-12-22 ·
**Target:** v2, beside 3D EM (`em-3d.md`). Nothing in v1 depends on it, and it changes nothing that exists.

This is a contributor's proposal. It is written to be decided on, not built from, until the owner has answered the
questions in §12. Everything marked **(spike)** is unverified and is what phase XS0 (§11) measures.

## 0. The one-paragraph version

A new document, the **cross-section** (`.cxs`), in which the user draws the cross-section of any uniform guiding
structure: rectangles, ellipses, polygons and thin sheets, each one a perfect conductor, a real metal, a lossy
dielectric or a magnetic material. Lines, coax, rectangular, circular and ridge waveguide, suspended stripline,
dielectric-filled and partially filled guides are all just drawings. circuitRF meshes the drawing with **Gmsh** and solves it with
**Palace's 2D `BoundaryMode` problem**. Palace is already discovered, installed and driven for 3D EM, and circuitRF already
runs `BoundaryMode` on 3D port faces (`PalaceRun.FaceModes`, R-em3d115-3). For each frequency the result is every mode
the solve finds: complex propagation constant (β, α), ε_eff, characteristic impedance under the PV, PI and VI
definitions, field plots, and a verdict on whether the structure is **overmoded** and from which frequency. Kernel A
stays what it is. On the planar cases both can solve, it is the oracle for the static limit of the new solve, not a
second copy of it. CLI first: `circuitrf xsect <file.cxs>`, then the GUI.

## 1. What already exists, and what is missing

| Exists | Where | What it cannot do for this feature |
|---|---|---|
| Kernel A, quasi-static cross-section (Z₀, ε_eff, RLGC, loss) | `src/Engine/Mom`, `mom-engine.md` §10.3 | Planar traces on a layered stack only, no curved or free-standing shapes, no μr, no dispersion, no higher-order modes (§10.3.5) |
| Line calculator and `impedance` | `src/Design/Layout/Em/LineCalculator.cs`, `TraceImpedanceAnalysis` | Fed by kernel A and by a layer of a technology, so the same limits |
| Palace discovery, install, WSL route, process limits | `src/Design/Em3d` (`SolverDiscovery`, `Install`, `Wsl`, `PalaceRun`) | Nothing is missing; reused as is |
| Palace `BoundaryMode` on a 3D port face | `PalaceRun.FaceModes`, `src/Design/RESOLVED.md` R-em3d115-3 | Reads only n_eff from the log. No 2D mesh of its own, no impedance, no fields |
| Gmsh `.geo` writer | `GmshGeoWriter` | 3D solids only. A 2D surface writer is new |
| Named materials (εr, tanδ, μr, σ) in the technology and `.cmat` libraries | `em-3d.md` §4.1a | No magnetic loss tangent (§3.3) |
| Field plots from Palace's ParaView output | `src/Render/Scene3D/Fields/FieldPlotResolver.cs` | A 3D scene. A 2D plane plot of one mode is a smaller case of it (§8) |
| Surface-impedance and roughness models | `ConductorRoughness`, EMerge's `EmergeLoweringRules` | Reused to compute a metal's Zs (§5.3) |

**What is missing is a document, a 2D lowering and a post-processor.** There is no new solver to integrate.

## 2. Requirements

| Id | Requirement |
|---|---|
| R-xs-1 | Any 2D cross-section drawn from **rectangles, ellipses (and circles), polygons and thin sheets**, rotated freely. Shapes may overlap, and the overlap rule is §4.3 |
| R-xs-2 | Materials: **PEC**, **real metal** (σ, μr, roughness), **dielectric** (εr, tanδ, optionally dispersive) and **magnetic** (μr, tanδ_μ) |
| R-xs-3 | Inhomogeneous cross-sections: any number of materials, so hybrid (non-TEM) modes are solved full-wave, not quasi-statically |
| R-xs-4 | Per frequency: complex propagation constant γ = α + jβ, ε_eff, guided wavelength, attenuation in dB/m split into conductor, dielectric and magnetic parts where it can be separated (§6.3) |
| R-xs-5 | Characteristic impedance under the PV, PI and VI definitions, stated with its definition, never as one unlabelled "Z₀" for a non-TEM mode (§6.2) |
| R-xs-6 | **Higher-order modes**: as many as asked, each classified as propagating, evanescent or a box mode (§7), and a statement of whether the structure is overmoded, from which frequency, and by which mode |
| R-xs-7 | Field plots of any solved mode: \|E\|, \|H\|, a field component, arrows, and the surface current on conductors |
| R-xs-8 | A frequency sweep: dispersion (ε_eff, Z, α versus f) and each mode's cutoff in the band |
| R-xs-9 | Headless: every result in the GUI is reachable from `circuitrf xsect` and MCP, written as a `DataSet` the Data Display plots (`cli.md` §3) |
| R-xs-10 | Refusals name the shape and the reason (a sheet that crosses a conductor, a metal whose skin depth is not resolved, a box too close to the structure), never a generic failure |

## 3. The solver: Palace `BoundaryMode`

### 3.1 Why Palace

- **It is already in circuitRF.** Discovery, the install assistant, the version pin, the WSL route on Windows, process
  limits, cancellation and log parsing all exist. The feature adds a problem type, not a solver.
- **It solves the full-wave 2D problem.** `BoundaryMode` is a vector FEM eigenproblem on a cross-section. It returns the
  complex propagation constant of every mode found around a target n_eff, by shift-invert.
- **It has been measured in this repo.** On a microstrip pair it agreed with the 3D driven run's port modes to the
  log's four figures, in 2–3 s (R-em3d115-3).
- **Licence.** Apache-2.0. It runs as an external, user-installed process, the arrangement `em-3d.md` §5 and §7.1 decide.

### 3.2 Alternatives considered

| Option | Why not (now) |
|---|---|
| Extend kernel A | It is quasi-static and boundary-element on a layered Green's function. It cannot reach higher-order modes, μr or a closed guide. It stays the static oracle (§10) |
| EMerge | Already integrated, and its wave port solves port modes. But its mode solve is not exposed on its own in 2D, so a 2D question would need a 3D model built around it. It is the **cross-check** backend once the solver seam exists (XS4) |
| femwell (GPL-3, scikit-fem) | A second Python stack to install and pin. μr support not confirmed. Gains nothing over Palace here |
| Native C# 2D vector FEM | Feasible: the thermal FEM precedent, CSparse already referenced. It would remove WSL on Windows and allow complex μ. It is a new solver to validate, so it is deferred (XS5, §12 Q4) |

### 3.3 Palace against the requirements, and the gaps

| Need | Palace `BoundaryMode` | Gap and what circuitRF does |
|---|---|---|
| Dielectric with loss | `Materials` `Permittivity`, `LossTan`, dispersive terms | None |
| Magnetic material | `Permeability` (real, scalar or tensor) | **No magnetic loss.** XS1 refuses tanδ_μ ≠ 0 with a sentence naming the gap. §12 Q3 decides between contributing complex μ to Palace upstream and the native solver |
| PEC | `PEC` boundary on the conductor's outline (interior not meshed) | None |
| Real metal, thick | `Impedance` boundary (`Rs`, `Ls`, `Cs`) with the metal's Zs at this frequency (§5.3) | The `Conductivity` boundary circuitRF writes for 3D driven runs is documented as not available to `BoundaryMode` **(spike)** |
| Real metal, t ≈ δ | A meshed conducting domain (`Materials.Conductivity`) | Whether `BoundaryMode` solves inside a conductor is unstated **(spike)**. Until measured, refused when t < 3δ, naming the thickness and δ |
| Thin sheet | An embedded curve, `PEC` or `Impedance` with `"Crack": false` | None, if 0.18.1 accepts an interior 1D boundary in 2D **(spike)** |
| Open structure | `Absorbing` (first order) on the box, or `PEC`/`PMC` walls | Box modes (§7.2) |
| Symmetry | `PMC` or `PEC` on a symmetry line | Halves the mesh and selects even or odd modes |
| Modes | `Solver.BoundaryMode` `N`, `Target` (n_eff), `Tol`, `Save` | None |
| Impedance | `Postprocessing` voltage path, giving Z_PV only | PI and VI computed by circuitRF from the saved fields (§6.2) |
| Fields | ParaView output per saved mode | Read by a 2D variant of the existing reader (§8) |
| 2D mesh as input | A 2D mesh when `Attributes` is absent | circuitRF has only used `BoundaryMode` on a 3D mesh with `Attributes` **(spike)** |
| Pinned version | 0.18.1, with 0.20.0 conventions in `PalaceConventions` | Which keys above 0.18.1 accepts is part of the spike. A missing capability is a capability-probe refusal (`em-3d.md` §7.1), never a crash |

## 4. The document — `.cxs`

### 4.1 Where it lives

A **cell view**, like `.c3d`: `xsect/<name>.cxs` in a cell folder. A cell may hold several (a line and its coupled
variant), and they resolve through the same walk-ups and validators as every other view (`CellViewFileValidator`).
Coordinates are integer DBU, as in `.clay`, so a drawing round-trips exactly and snaps to the same grid.

### 4.2 Contents

```json
{
  "Format": "cxs/1",
  "Technology": "../../tech/board.ctech",
  "Materials": [ { "Name": "Laminate-3p66", "From": "tech" },
                 { "Name": "Ferrite-x", "Epsr": 13.0, "TanD": 0.0005, "Mur": 40.0, "TanDMu": 0.0, "SigmaSm": 0 } ],
  "Shapes": [
    { "Id": "sub",    "Kind": "Rect",    "Material": "Laminate-3p66", "X": 0, "Y": 0, "W": 4000, "H": 508 },
    { "Id": "gnd",    "Kind": "Rect",    "Material": "Copper", "X": 0, "Y": -35, "W": 4000, "H": 35, "Role": "Reference" },
    { "Id": "strip",  "Kind": "Rect",    "Material": "Copper", "X": 1700, "Y": 508, "W": 600, "H": 35, "Role": "Signal",
      "Roughness": { "Model": "Huray", "RmsUm": 0.6 } },
    { "Id": "rod",    "Kind": "Ellipse", "Material": "PTFE", "Cx": 3000, "Cy": 900, "Rx": 200, "Ry": 120, "RotDeg": 30 },
    { "Id": "shield", "Kind": "Sheet",   "Material": "PEC", "Points": [[0, 2000], [4000, 2000]] }
  ],
  "Box": { "Kind": "Rect", "Margin": "Auto", "Walls": { "Top": "Absorbing", "Bottom": "PEC", "Left": "Absorbing", "Right": "Absorbing" } },
  "Symmetry": null,
  "Background": "Air",
  "Analysis": { "Freq": { "Kind": "Linear", "StartHz": 1e9, "StopHz": 40e9, "Points": 40 },
                "Modes": 6, "ImpedanceDefinitions": ["PV", "PI", "VI"], "SaveFields": "AtMarkers" }
}
```

- **Kinds.** `Rect`, `Ellipse` (a circle is an ellipse with Rx = Ry), `Polygon`, `Sheet` (an open or closed polyline of
  zero thickness, with an optional `ThicknessUm` used only for its sheet impedance). Every closed kind takes `RotDeg`.
  An arc-polygon (polygon with bulges) is §12 Q5.
- **Materials** come from the technology's named materials (`em-3d.md` §4.1a) or are stated locally. A local entry
  shadowing a technology name is a `check` warning. **`TanDMu` is new** and is proposed as an addition to the technology
  material record too, so the 3D solvers read it when they gain it.
- **Role** applies only to conductors: `Signal`, `Reference` or `Floating`. Roles decide the voltage path and current
  contour (§6.2) and the expected count of quasi-TEM modes (§7.3). A drawing with no `Reference` uses the box (if PEC)
  as the reference, and says so.
- **Box.** `Margin: "Auto"` places walls at max(5 × the structure's largest extent, λ/4 at the lowest frequency) from the
  structure. The sizing is a measured default from XS0, not a guess left in. Each wall is `PEC`, `PMC` or `Absorbing`.
  A closed guide (a waveguide or coax drawn as a conductor ring) needs no box. The outer conductor is the boundary, and
  `Box` is `null`.
- **Symmetry** is a line through the box (`{ "Axis": "X", "At": 2000, "Kind": "PMC" }`). Only the half on one side is
  meshed, and a mode found is reported as even (PMC) or odd (PEC).

### 4.3 Overlap

**Conductor wins over dielectric, and the later shape wins among dielectrics**, the rule the 3D view already holds
(`em-3d.md` §6.3a). Two conductors that overlap are merged into one conductor if their materials match, and refused
if not (an interface between two metals is not modelled). A sheet that crosses a conductor's interior is refused,
naming both. A sheet that touches a conductor joins it electrically.

## 5. Lowering — `.cxs` to Gmsh and Palace

### 5.1 Geometry

A new `GmshGeoWriter.CrossSection` writes a 2D `.geo` with the OpenCASCADE kernel. Rectangles become `Rectangle`,
ellipses `Disk` with two radii, so the curve is exact and the mesher follows it, not a polyline. Polygons become curve
loops. One `BooleanFragments` resolves the overlaps (§4.3). Conductor interiors are removed and their outlines become
physical curves. Sheets are `Curve{} In Surface{}` so the mesh conforms to them. Each region and each outline is a
physical group, named the way `em-3d.md` §6.4 names 3D groups, so the attribute numbers map back to shapes.

### 5.2 Mesh sizing

- Away from metal: h ≤ λ_min / (10 · √(εr μr)) at the top frequency, element order 2.
- At metal corners and sheet edges: graded refinement (Gmsh `Distance`/`Threshold` fields) down to a size set from the
  smallest feature. Field singularities at edges dominate Z and α, so the default grading is measured in XS0 against
  the coax and stripline oracles (§10).
- Interior of a meshed conductor (if §3.3's spike allows it): at least 3 elements across δ near the surface.
- Adaptive refinement: Palace's `Model.Refinement` is not used for `BoundaryMode` in 0.18.1 **(spike)**. A mesh
  convergence check (one solve at h/√2 at the top frequency, |Δn_eff| and |ΔZ| reported) is the substitute, run
  by the solve's **Verify mesh** option, which is on by default for a first solve.

### 5.3 A real metal's surface impedance

For a metal of conductivity σ and permeability μ at angular frequency ω, with δ = √(2 / (ωμσ)):

- **Thick (t ≥ 3δ): Leontovich.** Zs = (1 + j) / (σδ), multiplied by the roughness factor `ConductorRoughness`
  already computes (Hammerstad or Huray).
- **Thin sheet: a film between two regions.** Zs = (k/σ) · coth(k t) with k = (1 + j)/δ for a one-sided film, and
  the symmetric two-sided form for a sheet carrying current on both faces (EMerge's `EmergeLoweringRules` holds the
  same distinction). As t → 0 it tends to 1/(σt), the DC sheet resistance.

The problem is solved one frequency at a time, so a frequency-dependent Zs is simply recomputed per point. Palace's
`Impedance` boundary takes Rs, Ls and Cs. **Whether those combine in series or in parallel decides the conversion**:
in parallel, Zs = R + jX (X > 0) is written as Rs = (R² + X²)/R and Ls = (R² + X²)/(ωX). The convention is checked in
XS0 against a coax with lossy walls, where α_c is known in closed form (§10). It is never inferred from the key names.

## 6. Post-processing

### 6.1 Propagation

From Palace's `mode-kn.csv` (full precision; the log's seven figures are the fallback on the WSL route, as in
R-em3d115-3): γ = α + jβ with β = Re kₙ and α = −Im kₙ under Palace's sign convention (checked in XS0). From those come
ε_eff = (β/k₀)², λ_g = 2π/β, and α in dB/m = 8.686 α. A mode whose |α| > β is reported as evanescent, not as a lossy
propagating mode.

### 6.2 Characteristic impedance, three definitions

| Definition | Formula | Source |
|---|---|---|
| PV | Z = \|V\|² / (2 P\*) | Palace's own Z_PV, with circuitRF writing the voltage path |
| PI | Z = 2P / \|I\|² | circuitRF, from the saved fields: I = ∮ H·dl on a contour around the signal conductor, P = ½ ∫ (E × H\*)·ẑ dA |
| VI | Z = V / I | circuitRF, from the same V and I |

- **The voltage path** is generated, not drawn: the shortest straight segment from the reference to the signal
  conductor that crosses no other conductor. Where none exists, the shortest polyline found on the mesh's edge graph.
  The user may override it in the document. The path is drawn on the field plot so it is visible.
- **The current contour** is the signal conductor's outline offset by half an element into the surrounding region.
- **For a TEM mode the three agree.** Their spread is reported as a quality figure (it measures mesh error). For a
  quasi-TEM mode they differ slightly, and PI is the default shown (the definition planar-line models use). For a
  non-TEM mode (any hollow-guide mode, or a hybrid mode with no conductor pair) only PV with the user's path is
  meaningful. The others are shown as "not defined for this mode", never as a number.
- **Multiconductor lines** (N signal conductors) report the N × N modal V and I matrices and the characteristic
  impedance matrix Z_c = V I⁻¹, the form kernel A's coupled-line output already uses (`ModalDecomposition`), so the
  same `"tline"` data group can carry both.

RLGC per unit length for a quasi-TEM mode follows from γ and Z: R + jωL = γZ and G + jωC = γ/Z, written in the same
fields kernel A writes (`Rpul`, `Lpul`, `Gpul`, `Cpul`).

### 6.3 Splitting the attenuation

α is the solve's total. It is split by **perturbation from the solved fields**: α_c = P_c / (2P) with
P_c = ½ ∮ Rs |H_t|² dl on metal outlines (and the volume integral for a meshed conductor), α_d from ½ ω ε″ |E|², α_μ
from ½ ω μ″ |H|². The parts are reported beside the total, and their sum against the total is a self-check. A
difference above 5 % is reported as "the perturbation estimate does not apply here" (a strongly lossy case), not hidden.

## 7. Higher-order modes and the overmoding verdict

### 7.1 What is asked of Palace

At each frequency, `N` = the user's mode count + 4 extra modes, targeted at n_eff = √(max εr μr) in the drawing, the
largest a guided mode can have, so shift-invert finds the fastest-decaying field first and works down. The extra modes
let §7.2 discard box modes and still report N modes.

### 7.2 Classifying each mode

1. **Box mode.** A mode whose time-averaged energy lies more than 50 % within one wavelength of the box walls, or
   whose n_eff moves by more than 1 % when the box margin grows by 25 % (a second solve, run only when the first test is
   inconclusive), belongs to the box, not to the structure. It is listed separately and never counts towards overmoding.
   Absorbing walls lower but do not remove these.
2. **Evanescent.** |α| > β, or Re n_eff < 0.01 at this frequency.
3. **Propagating.** Everything else, ordered by decreasing β.

### 7.3 The verdict

- **Expected modes.** A structure with N signal conductors and one reference carries N quasi-TEM modes at every
  frequency (coupled lines: even and odd). A closed hollow guide carries none below its first cutoff.
  These modes are reported as **expected modes**, not as overmoding.
- **Overmoded** means a propagating mode beyond the expected ones. The report names the first such mode, its
  field type (TE-like, TM-like or hybrid, from its Ez/Hz energy ratio), and **its cutoff frequency**, found by
  bisection on its β between the last frequency where it is evanescent and the first where it propagates (each step is
  one ~2 s solve, so a cutoff to 0.1 % costs about ten solves).
- **The sweep states its own coverage.** A mode that becomes propagating above the top of the band is not found, so the
  report states "single-mode to at least f_stop". When asked, a cutoff search above the band runs only the highest point
  with more modes.
- In the GUI, the dispersion plot shades the overmoded band, and the mode table marks each mode's state per frequency.

## 8. User interface

- **The cross-section editor** is a SkiaSharp canvas in the existing editor shell (the layout view's tools and grid, not a
  new framework): draw rectangle, ellipse, polygon, sheet; move, rotate, align, array; dimensions as parameters with
  expressions (`expressions.md`), so a `.cxs` can be swept. Material and role in the property panel, with materials
  coloured from the technology. Box, walls and symmetry line are drawn and dragged.
- **Templates** as starting points: microstrip, stripline, CPW/CPWG, coax, coupled lines, rectangular and circular
  waveguide. Each is an ordinary drawing once placed.
- **Analysis card** in the existing cards UI (`analysis-cards-ui.md`): frequencies, modes, impedance definitions, save
  fields, Verify mesh, solver (Palace now; EMerge and native later).
- **Results:**
  - a mode table per frequency: state, n_eff, β, α (total and split), Z (PV/PI/VI), field type, cutoff;
  - dispersion plots in the Data Display;
  - a 2D field plot per mode, with \|E\|, \|H\|, components, arrows, surface current, voltage path and contour drawn.
    The plot reuses `FieldPlotResolver`'s ParaView reading on a plane, without the 3D scene.
- **Into a circuit.** A solved quasi-TEM mode can be placed as a TLIN in physical form (Z, ε_eff, α_c, α_d per frequency),
  or as a frequency-table line, so a schematic uses what the cross-section solved (`linear-engine.md`).

## 9. Headless — `circuitrf xsect`

Follows `cli.md` §3, the anatomy of a run verb:

```
circuitrf xsect line.cxs                         # solve the document's own analysis
circuitrf xsect line.cxs --freq 10GHz --modes 8  # override the directive, not the engine (cli.md §5)
circuitrf xsect line.cxs -o modes.npy --json     # DataSet out, report on stdout as JSON
circuitrf xsect line.cxs --dry-run               # mesh only: element count, memory, box margin, refusals
```

- stdout carries the mode table and the verdict; stderr carries progress and notes (`cli.md` §3.1).
- `check` validates a `.cxs` with the same validators the editor uses. `explain --analysis` reports the resolved box,
  mesh sizing and the generated voltage path. `render line.cxs -o x.svg` draws the drawing or, with `--mode k`, a field
  plot.
- MCP exposes the verb through the tool catalogue like every other verb.
- Gate: the CLI's `DataSet` byte for byte against the GUI's run, except the provenance timestamp, as `em` is gated.

## 10. Validation oracles

| Case | Known answer | Checks |
|---|---|---|
| Rectangular waveguide WR-90, air, PEC | Analytic TE/TM cutoffs, β(f) | Higher-order mode order and cutoffs to 0.1 % |
| Circular waveguide, air, PEC | Bessel-zero cutoffs, TE11 first | Curved boundary on `Disk` |
| Rectangular waveguide, copper walls | Closed-form α_c of TE10 | The Rs/Ls convention (§5.3), α_c to 2 % |
| Coax 50 Ω, PTFE with tanδ, copper | Z₀ = 60/√εr · ln(b/a), α_c, α_d closed form | PV = PI = VI, the attenuation split |
| Partially filled waveguide (slab) | LSE/LSM transcendental roots | Inhomogeneous fill, hybrid modes |
| Ferrite-filled coax (μr real) | Z₀ ∝ √(μr/εr) | Magnetic material |
| Microstrip, stripline, CPWG | Kernel A's static Z and ε_eff as f → 0; R-em3d115-3's Palace results at 2–6 GHz | Agreement with the existing solvers, dispersion |
| Coupled microstrip | Kernel A's even/odd static values; R-em3d115-8's full-wave values | Two quasi-TEM modes reported as expected, not overmoded |
| Microstrip on thick substrate | Onset of the first higher-order (TE₁) mode, f ≈ c / (4h√(εr − 1)) | The overmoding verdict and its cutoff |
| Open microstrip, box grown 1×–3× | n_eff stable to 0.1 % | Box-mode classification (§7.2) |

Every comparison follows CLAUDE.md's rule for comparing two results. **Impedances are compared as the VSWR between
them** (`RfHelpers.VswrFromZ`), with the relative difference beside it. n_eff, α and cutoffs are compared as relative
differences in their own units. Each case is committed as a `testdata/` regression with externally generated
reference values (closed forms, or Palace runs written by hand outside circuitRF in XS0), never values circuitRF
produced and then checked against itself.

## 11. Phases

| Phase | Content |
|---|---|
| **XS0** | Spike, no product code. Hand-written 2D `.geo` and Palace configs for WR-90, coax and microstrip on the pinned 0.18.1 and on 0.20.0. Answers every **(spike)** in this doc: a 2D mesh without `Attributes`, `Impedance` on a 2D outline (series or parallel), an interior 1D boundary, a meshed conductor in `BoundaryMode`, `Postprocessing` voltage path and `mode-Z.csv`, `Save` and the ParaView output of a 2D mode, solve time and memory. Findings in `docs/design/cross-section-modes-xs0-findings.md` |
| **XS1** | CLI first: `.cxs` reader and validator, the 2D `.geo` writer, the Palace config, `mode-kn.csv` and `mode-Z.csv` read, PEC and dielectric only, one frequency. `xsect`, `check`, `explain`, `--dry-run`. Oracles: WR-90, circular guide, coax (PEC) |
| **XS2** | Real metals and sheets (§5.3), PI/VI and the attenuation split from saved fields, symmetry, sweep, box-mode classification and the overmoding verdict with cutoff bisection. Oracles: lossy coax, lossy WR-90, microstrip family, slab-loaded guide |
| **XS3** | The GUI: editor, templates, analysis card, mode table, field plot, dispersion plot, place-as-TLIN |
| **XS4** | EMerge as the second backend through the solver seam, with `em-3d.md` §4.4's Compare |
| **XS5** | Magnetic loss: either the upstream Palace contribution or the native C# 2D solver (§12 Q3, Q4) |

## 12. Questions for the owner

1. **Is a cell view the right home**, or should a cross-section be a standalone document like a `.cnl`? A cell view
   gets versioning, walk-ups and PCell parameters for free. A standalone document is quicker to open for a one-off
   question.
2. **Should a layout's existing cut-line** (`layout-view.md` §10.3.3) be able to open its extracted cross-section as a `.cxs`,
   so a drawn line is solved full-wave? This proposal makes it possible but does not include it.
3. **Magnetic loss.** Contribute complex permeability to Palace upstream (helps every Palace user, timeline not ours),
   or wait for XS5's native solver?
4. **A native 2D solver** (XS5) would serve Windows without WSL. Is that worth a second solver to validate, given the
   thermal FEM precedent?
5. **Arc segments in polygons** (DXF-style bulges): include in `cxs/1`, or keep the kinds to the four above?
6. **`TanDMu` in the technology's material record**: acceptable as an addition the 3D solvers ignore until they read it?

## 13. Security

- **Nothing leaves the machine.** Palace and Gmsh run as local processes under the existing process limits, with no
  network access asked for or needed. A remote host (`em-3d.md` §7.5) is only what the user has already set up.
- **Input is validated before anything is written.** Every number is finite and in range, every name is checked by
  `NameValidator`, and every path a `.cxs` names resolves inside the workspace or is refused (the `explain --ref`
  rule). A solver config is written by `Utf8JsonWriter`, never by string concatenation, so a material name cannot
  inject a key.
- **Solver output is parsed defensively.** CSV and ParaView readers bound their sizes, reject non-finite values with a
  note, and never evaluate content.
- **Scratch files** go where every EM run's go (`ScratchFolder`), with the same cleanup.
