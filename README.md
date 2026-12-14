# Deep Lantern — Procedural Asset Pipeline & Luau HUD Architecture

Engineering repository for **Deep Lantern**, an underwater exploration and research-station adventure for **Roblox**. Combines a **Python procedural 3D mesh & texture-atlas build pipeline**, automated **GitHub Actions asset QA**, and a **typed modular Luau HUD framework**.

---

## Engineering Highlights

- **Procedural 3D Mesh Factory (`Assets/ModelFactory/`):** Parametric Python mesh generation toolkit (`Tools/dlmesh.py`) driving 20+ reproducible hard-surface & underwater prop generators (`Models/DL-001` through `DL-020`), complete with scale, pivot, collision, and GDD compliance audits.
- **Automated Texture & Sprite-Atlas Pipeline (`Assets/Textures/TEXTURES/_generators/`):** Deterministic Python generators for UI chrome (`gen_ui.py`), materials (`gen_materials.py`), icons (`gen_icons.py`), VFX (`gen_vfx.py`), branding (`gen_branding.py`), sprite-sheet packing (`build_atlases.py`), and manifest generation (`build_manifest.py` + `validate.py`).
- **Continuous Integration Asset QA (`.github/workflows/texture-qa.yml`):** Automated GitHub Actions workflow verifying archive integrity, generated atlas manifests, and texture validation checks on push.
- **Typed Luau UI Component System (`Assets/Textures/TEXTURES/luau/`):** Token-driven client UI modules (`DesignTokens.luau`, `AtlasData.luau`, `AssetIds.luau`, `Textures.luau`) powering underwater HUD telemetry (`UI/DiveHUD.luau`, `UI/HullBar.luau`, `UI/Button.luau`) optimized for mobile and low-end desktop frame budgets.

---

## Pipeline Architecture

```mermaid
flowchart LR
    M["Python Mesh Factory<br/>(Tools/dlmesh.py + DL-001..020)"] --> QA["Automated Validation & Audits<br/>(validate.py + texture-qa.yml CI)"]
    T["Python Texture Generators<br/>(gen_ui / materials / vfx / build_atlases.py)"] --> MAN["manifest.json + AtlasData.luau<br/>Deterministic Asset Registry"]
    MAN --> QA
    MAN --> HUD["Modular Luau HUD Layer<br/>(DesignTokens · DiveHUD · HullBar)"]
```

---

## Repository Structure

```text
.
├── Assets/
│   ├── ModelFactory/
│   │   ├── Tools/dlmesh.py              # Parametric procedural mesh builder
│   │   ├── Models/DL-001..DL-020/       # Python procedural asset generators & exports
│   │   └── GDD_COMPLIANCE_AUDIT.md      # Geometry, pivot & collision verification log
│   └── Textures/TEXTURES/
│       ├── _generators/                 # Python texture, icon, VFX & atlas packers + validate.py
│       ├── luau/                        # Generated AtlasData.luau, DesignTokens.luau & DiveHUD UI
│       ├── manifest.json                # Verified texture & sprite-sheet manifest
│       └── README.md                    # Texture pipeline documentation (EN / AR)
├── Roblox/
│   └── STUDIO_IMPORT_GUIDE.md           # Explorer hierarchy & non-destructive UI smoke-test guide
├── Blender/
│   └── ASSET_PIPELINE.md                # Mesh export & scale/pivot conventions
├── Docs/
│   └── IMPLEMENTATION_NOTES.md          # Technical & runtime architecture notes
├── GDD/                                 # Approved game design specifications (Parts 1–10)
├── Art/VisualReference/                 # Submarine, station, biome & creature art direction boards
├── .github/workflows/texture-qa.yml     # CI pipeline validating texture manifests & archives
├── ASSET_READINESS.md                   # Component-by-component production readiness matrix
├── PROJECT_STATE.md                     # Current implementation state
└── CHANGELOG.md
```

---

## Core Systems & Runtime Constraints

Deep Lantern is built around an active exploration loop (**`PLAN → DIVE → DECIDE → DEBRIEF → UPGRADE → GO DEEPER`**) engineered for solo parity and 2–4 player co-op across mobile and desktop:

- **Performance-First Simulation:** Underwater currents use lightweight spatial triggers and vector scripts rather than per-frame fluid physics to maintain smooth mobile frame pacing.
- **Deterministic Progression Economy:** Strictly two currencies (*Credits* and *Research Data*) driven by discovery rather than RNG loot boxes or passive tycoon timers.
- **Non-Destructive Studio Workflow:** Repository scripts and generators produce immutable manifests and import-ready modules without overwriting live `.rbxl` Studio binaries (`Roblox/STUDIO_IMPORT_GUIDE.md`).

---

## Documentation Index

- [Asset Readiness Audit](ASSET_READINESS.md) — Current validation matrix across models, textures, and UI
- [Texture Generator & Luau Atlas Docs](Assets/Textures/TEXTURES/README.md) ([العربية](Assets/Textures/TEXTURES/README.ar.md))
- [Roblox Studio Import & Smoke Test Guide](Roblox/STUDIO_IMPORT_GUIDE.md)
- [Blender Procedural & Export Pipeline](Blender/ASSET_PIPELINE.md)
- [Implementation Notes](Docs/IMPLEMENTATION_NOTES.md) · [Project State](PROJECT_STATE.md) · [Changelog](CHANGELOG.md)
