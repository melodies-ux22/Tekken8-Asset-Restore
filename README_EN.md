# T8 Asset Restore

**A self-contained Blender 4.4 restoration toolkit for Tekken 8 (Polaris) character and equipment assets.**

No pre-extracted game dump required—with only the **game installation (Paks) + Blender 4.4 + uex**, you can run an end-to-end workflow covering asset extraction, full material node reconstruction, CI ID-color application, skeletal bind-pose alignment, accessory placement, and structural auditing from a clean `.blend`.

---

## Key Features

- **Family-Specific Material Restoration**: Automatically routes and builds nodes for Clothing/Items (including the 440-node `T8_Basecolor16` group), Body/Face Skin (non-destructive updates & per-object material isolation), Hair/Brows/Lashes, Eyes (reading authoritative overrides via `uex props`), Inner Mouth, Tearline, and Facepaint, with automated colorspace and OBD.R alpha wiring.
- **CI ID-Color & Safe Transactions**: Object-level 5-state classification (S1–S5), automatic `CI_*.json` fetching, `--ci` disambiguation for multi-costume assets, and atomic pre-write backups with SHA-256 verified rollback.
- **Skeletal Alignment & Accessories**: Per-bone bind-pose correction via glTF `inverseBindMatrices` to re-bind `SK_*` meshes onto the canonical armature; automated static accessory placement (e.g., glasses) via `OSD` offsets, UE-to-Blender axis mapping, and bone weighting.
- **Cold-Start & Disk Safety**: Starts from a clean `.blend` (`Filmic` + `Look=None`), strips glTF placeholder shells, merges `MI_Cal_Mesh*` duplicates, and enforces pre-write disk space checks, rolling backup retention, and temp file cleanup.

---

## Requirements

| Component | Notes |
|---|---|
| **OS** | Windows 10 / 11 |
| **Blender** | **4.4.x** (requires Blender 4.x APIs such as `surface_render_method`) |
| **Python** | **3.9+** (`t8.py` requires standard library only) |
| **uex** | [uex CLI](https://github.com/3L0935/uex/releases) (exports `.glb`, `.png`, and property JSONs on the fly from Paks; configure the game profile after install) |
| **Optional** | PSK/PSA Blender extension **8.2.4** (only required if manually importing `.psk`; `fetch` uses `.glb` by default) |

> This toolkit **does not bundle any game assets or hardcoded asset names**. Look up exact asset names (`IP_` / `MI_` / `SK_` / `SM_`) on [tkdata](https://tekken-tkdata.com/#/items).

---

## Quick Start

```bash
S=<skill_dir>/scripts

# 1. Configure workspace and tool paths (creates scripts/t8_config.json)
python $S/t8.py setup

# 2. Run environment preflight check (Blender / uex / Paks)
python $S/t8.py doctor

# 3. Initialize a clean working .blend (empty scene + View Transform = Filmic + Look = None)
python $S/t8.py init-blend --out <workdir>/blend/t8_work.blend
```

---

## Common Commands

All commands run through `t8.py` and end with `RESULT: PASS|FAIL` (append `--dry` to preview without writing):

```bash
# Asset Extraction & Scene Prep
python $S/t8.py fetch <asset_name>              # Fetch mesh (.glb), MI (.json), and textures (.png) from Paks
python $S/t8.py set-canon                       # Tag the unique *_fac_msl armature with t8_canonical_armature
python $S/t8.py clean-shells                    # Merge MI_Cal_Mesh* and duplicate glTF materials

# Material Restoration (auto-routed by family; clothing auto-fetches missing textures)
python $S/t8.py material <MI_name> [--ci <CI_costume>]
python $S/t8.py skin preview|build|restore --material <name> | --selected | --all
python $S/t8.py obd check | fix                 # Audit / fix OBD.R alpha switch links

# Mesh Binding & Accessory Placement
python $S/t8.py bind <SK_object> [--canon <armature>]
python $S/t8.py place-accessory [--obj <SM_object>] [--char <3char_code>] [--slot POS_GLASSES]

# ID Color Application & Recovery
python $S/t8.py idcolor scan [--ci <CI_name>]
python $S/t8.py idcolor preview --object <object_name>
python $S/t8.py idcolor apply --object <object_name> [--force] [--ci <CI_name>]
python $S/t8.py idcolor restore --object <object_name> --op <op-id> --yes

# Audit & Backup Cleanup
python $S/t8.py audit                           # Full check across material families, bindings, and OBD links
python $S/t8.py prune-backups --keep 3          # Trim rolling backups beyond retention limit
```

---

## Directory Structure

```text
t8-asset-restore/
├── SKILL.md              # Agent workflow guide & mandatory constraints
├── scripts/              # Main CLI (t8.py), family builders, selftests, and utilities
├── references/           # Concise manuals (setup, material families, binding, ID colors, etc.)
├── docs/                 # Full technical docs, error ledger (E-01–E-59), and binary parsing guides
├── assets/               # Required shared asset (N_2048_g128.png)
└── tools/Au0Dump/        # Optional: CUE4Parse (.NET 10) read-only backend for source mapping
```

---

## Constraints & Known Limitations

- **Full Restoration by Default**: Model/skeleton binding alone is not considered complete; full material nodes and CI ID-colors must be restored without falling back to raw `_C` wiring or glTF shells.
- **Game Directory Read-Only**: All exports and intermediate files remain strictly inside your configured `workdir`.
- **Scope Boundaries**:
  - Facepaint preprocessing (`t8_facepaint*.py`) has been generalized, though non-`lon` characters have not yet been verified end-to-end.
  - Archived specialized scripts (e.g., `t8_hair_outer.py`, shaderlib lookup, and Kismet bytecode decompilation) are excluded from this standalone distribution.
- See `references/setup-from-zero.md` and `docs/KNOWN_ISSUES.md` for troubleshooting and detailed limitations.

*Built with AI assistance for the Tekken 8 modding and asset restoration community.*
