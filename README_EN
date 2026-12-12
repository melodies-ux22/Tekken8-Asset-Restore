# T8 Asset Restore

**Tekken 8 / Polaris — AI Agent Skill for Character Asset Restoration**

An AI Agent Skill designed to help restore, inspect, and process character assets from Tekken 8.

T8 Asset Restore provides an organized workflow for AI agents to interact with supporting scripts and external tools to extract game assets, rebuild Blender materials, bind meshes to character skeletons, reconstruct skin materials, inspect transparency connections, and manage ID colors.

**This is not a standalone GUI application or merely a collection of extraction scripts. It is a specialized set of instructions, tools, and safety procedures that enables AI agents to perform Tekken 8 asset restoration tasks in a structured and verifiable way.**

---

## 1. What Is This Skill?

Extracting character assets from Tekken 8 is only part of the workflow. The exported assets may still require substantial processing before they can be used in Blender projects.

Common problems include:

- Missing or incorrect material node connections.
- Different material requirements for clothing, skin, hair, eyes, and facial makeup.
- Incorrect mesh alignment or skeletal binding.
- Missing or incorrect transparency and Alpha connections.
- Incorrect character ID colors.
- Shared materials causing unintended changes to multiple objects.
- Automated scripts overwriting manually edited nodes or connections.

T8 Asset Restore helps an AI agent handle these tasks through defined procedures rather than guessing parameters or making uncontrolled modifications.

## 2. What Can It Do?

| Feature | Agent capabilities |
|---|---|
| Asset extraction | Retrieve specified meshes, materials, and textures from game Paks |
| Material restoration | Reconstruct Blender materials using material instance data and textures |
| Material family detection | Dispatch clothing, skin, hair, eye, and facial makeup workflows |
| Mesh binding | Rebind individual meshes to an existing character skeleton |
| Skin reconstruction | Preview and rebuild selected skin materials |
| OBD transparency | Inspect and repair OBD Alpha connections |
| ID color management | Inspect, preview, and safely update ID01–ID16 colors |
| Project auditing | Inspect materials, objects, resources, and project state |
| Operation recovery | Restore projects using backups, SHA256 checks, and transaction records |

### 2.1 Asset Extraction

The `fetch` command retrieves assets using their exact game asset names.

Supported primary asset types:

- `MI_`: Material Instances. Exports parameter JSON and referenced textures.
- `SM_`: Static Meshes. Exports GLB and associated material resources.
- `SK_`: Skeletal Meshes. Exports GLB with available skeleton and skinning information.

Example:

```bash
python scripts/t8.py fetch SK_CH_lon_fah_lazy_msl
```

Skeletal mesh names must include their complete suffix, such as `_msl` or `_prp`.

### 2.2 Material Restoration

Material restoration goes beyond connecting textures to a Principled BSDF node.

The Skill identifies material families and dispatches the corresponding builder.

Supported families include:

- Clothing and general-purpose materials
- Skin
- Hair, eyebrows, eyelashes, and facial hair
- Eyes
- Inner mouth
- Tearline
- Facial makeup

The restoration workflow can handle:

- Base color and BaseColor16 composition.
- ID masks and per-ID color remapping.
- OBD Alpha transparency.
- Roughness, metallic, and ambient occlusion.
- Normal maps.
- Dirt weighting, wet-surface iridescence, and detail normal groups.

Example:

```bash
python scripts/t8.py material MI_CH_lon_bdu_1p_suit
```

Use `--dry` to preview material builder dispatch without performing the actual modification.

**Important:** Automatic retrieval of missing resources from game Paks is currently implemented only for the clothing/general-purpose material family. Other families require their corresponding resources and preprocessing outputs to be prepared beforehand.

### 2.3 Mesh and Skeleton Binding

The Skill supports rebinding an individual mesh to an existing canonical character skeleton.

```bash
python scripts/t8.py bind SK_CH_lon_gla_blind
```

The binding workflow uses the GLB `inverseBindMatrices` to calculate bone positions individually and verifies the imported model through a separate validation script.

The current Skill handles individual mesh rebinding and verification.

It does not include the complete workflow for importing multiple GLBs, merging skeletons, establishing a unique canonical armature, or normalizing weights. The canonical skeleton must already exist.

### 2.4 Skin Material Reconstruction

Three explicit processing scopes are supported:

```bash
# Read-only analysis
python scripts/t8.py skin preview --material MI_CH_lon_body_skin

# Rebuild one specified material
python scripts/t8.py skin build --material MI_CH_lon_body_skin

# Rebuild materials used by selected objects
python scripts/t8.py skin build --selected

# Full rebuild (must be explicitly requested)
python scripts/t8.py skin build --all
```

Full reconstruction is never the default.

The skin builder follows non-destructive rules:

- Does not clear the entire node tree.
- Preserves manually created nodes.
- Does not overwrite connections whose ownership cannot be verified.
- Does not modify unrelated materials.
- Isolates shared materials when required to prevent unintended changes to other objects.

### 2.5 OBD Transparency

Inspect OBD transparency connections:

```bash
python scripts/t8.py obd check
```

Apply the repair after confirming an issue:

```bash
python scripts/t8.py obd fix
```

Alpha handling is determined using the material's `BlendMode`. Opaque materials are not automatically treated as transparent materials.

### 2.6 ID Color Management

The Skill uses a five-state classification system, S1–S5:

| State | Meaning | Handling |
|---|---|---|
| S1 | MATCH_CI | Already matches the target; no modification |
| S2 | MANAGED_MATCH | Valid management record; update permitted |
| S3 | USER_MODIFIED | Explicit user modification declaration; skipped by normal apply |
| S4 | PROVENANCE_CONFLICT | Conflicting provenance; modification blocked |
| S5 | UNKNOWN | No provenance record; modification blocked |

Examples:

```bash
# Inspect ID color states
python scripts/t8.py idcolor scan

# Read-only preview
python scripts/t8.py idcolor preview --object SK_CH_lon_bdf_1p_msl

# Apply
python scripts/t8.py idcolor apply --object SK_CH_lon_bdf_1p_msl
```

Historical materials cannot be considered trustworthy merely because their current values happen to match the expected CI values. They must be rebuilt through the defined material workflow to establish provenance records.

## 3. How to Use the Skill

### Step 1: Install the Skill

Place the complete Skill directory into a Skill directory supported by your AI agent.

Preserve the complete directory structure, including:

- `SKILL.md`
- `scripts/`
- `references/`
- `docs/`

Do not copy only `SKILL.md`. The Skill depends on its supporting scripts and reference documentation.

The exact installation location depends on the AI agent being used.

### Step 2: Prepare the Environment

The Skill does not automatically install external tools or modify your global Blender environment.

Prepare dependencies according to the task:

| Task | Requirements |
|---|---|
| Inspect an existing project | Blender 4.4 + a Blend file |
| Extract game assets | Game Paks + uex |
| Rebuild materials from existing resources | Blender 4.4 + required resources |
| Automatically retrieve clothing resources from Paks | Game Paks + uex |
| Import PSK/PSA files | Blender 4.4 + PSK/PSA extension 8.2.4 |
| Texture preprocessing | Python dependencies required by the material family |
| Source Mapping | Depending on the backend: usmap, Au0Dump, and related configuration |

PSK/PSA extension:

https://extensions.blender.org/add-ons/io-scene-psk-psa/versions/

uex:

https://github.com/3L0935/uex/releases

### Step 3: Give the Agent a Task

After installation, describe your task in natural language.

Examples:

**Extract a model**

> Extract this outfit model for Lidia and show me the output file location.

**Restore a material**

> Restore this character's suit material. Check the dependencies and resources before building it.

**Repair transparency**

> Inspect the current project's OBD transparency connections and repair them if necessary.

**Rebuild skin materials**

> Analyze the skin materials used by the currently selected objects and rebuild only those materials.

**Audit the project**

> Run a complete audit of the current Blender project and report every failed check.

The agent should interpret the request, follow `SKILL.md`, select the appropriate commands, verify dependencies, execute the workflow, and report the results.

## 4. Safety and Data Protection

A core design goal is to prevent automated operations from unnecessarily damaging existing Blender projects.

### 4.1 Backups and Recovery

Write operations create backups and record operation IDs, file paths, and SHA256 hashes.

If validation fails, the workflow performs a rollback.

### 4.2 Atomic Replacement

Material builds first create a temporary Blend file in the same directory as the original project:

```text
.build_tmp/
    build_<op>.blend
```

After validation, `os.replace` performs the final replacement.

This avoids cross-volume copy operations that could leave a partially written project in place.

### 4.3 Sidecar and Journal Records

Successful builds require two records:

- Journal: operation state and recovery information.
- Sidecar: operation targets, before/after SHA256 values, backup location, and related metadata.

If required records cannot be written, the operation must not be reported as successful.

### 4.4 Non-Destructive Editing

The Skill enforces the following rules:

- Do not arbitrarily delete user-created nodes.
- Do not overwrite connections whose ownership cannot be verified.
- Do not modify unrelated objects or materials.
- Isolate shared materials when necessary.
- Block ID color writes when provenance is unknown or conflicting.

### 4.5 Operation Results

Primary commands use the following exit codes:

| Exit code | Meaning |
|---|---|
| 0 | PASS |
| 1 | FAIL |
| 2 | BLOCKED |

The agent must distinguish execution failures from safety blocks. An operation that was blocked or never executed must never be reported as successful.

## 5. Finding Game Asset Names

The Skill does not contain a complete built-in database of Tekken 8 asset names and does not rely on fuzzy name guessing.

Use:

https://tekken-tkdata.com/#/items

to identify character, equipment, and asset names.

Common naming prefixes:

| Prefix | Asset type |
|---|---|
| `IP_` | Equipment prefab entry |
| `BI_` | BaseItem |
| `BCI_` | BaseCharacterItem |
| `MI_` | Material Instance |
| `SK_` | Skeletal Mesh |
| `SM_` | Static Mesh |
| `T_` | Texture |

Asset names may be connected through several reference layers. For example, an equipment entry may reference a generic character's BI rather than an MI or SK with the same character code.

Follow the actual asset references instead of guessing names by replacing prefixes.

## 6. Current Capabilities and Limitations

This project distinguishes between implemented functionality, verified behavior, and unverified areas.

| Area | Current status |
|---|---|
| Specified asset extraction | Verified with real samples |
| OBJ/FBX mesh export | Verified with real Mesh samples |
| FBX skinning preservation | Verified with samples |
| Animated FBX export | Animation handling tested with synthetic fixtures |
| Real database animation samples | Corresponding real-sample verification remains incomplete |
| Canonical skeleton creation and merging | Not included as a complete workflow |
| Custom Source Mapping parser | Some layouts remain unimplemented |
| General FPackageIndex semantic resolution | Not fully solved |
| Shader formula reconstruction | Requires the corresponding shader library as evidence |
| Compatibility with every character and outfit | Not comprehensively verified |

When an unsupported asset layout, unresolved reference, or missing dependency is encountered, the agent must report the appropriate status, such as `UNKNOWN`, `UNRESOLVED`, `UNSUPPORTED_LAYOUT`, or `BLOCKED`.

It must not invent missing information.

Further details:

- `docs/KNOWN_ISSUES.md`
- `docs/MATERIAL_ERROR_LEDGER.md`
- `docs/SOURCE_MAPPING.md`

## 7. Documentation

| File | Description |
|---|---|
| `SKILL.md` | Core agent instructions and command entry points |
| `references/` | Detailed workflow specifications |
| `docs/BLENDER_INDEX.md` | Blender material and rendering index |
| `docs/ASSET_RESTORE_SOP.md` | Overall asset restoration procedure |
| `docs/MATERIAL_ERROR_LEDGER.md` | Material error and troubleshooting records |
| `docs/IDCOLOR_DERIVATION.md` | ID color derivation and evidence |
| `docs/KNOWN_ISSUES.md` | Known issues and limitations |
| `docs/INVENTORY.md` | Python script inventory |
| `docs/SOURCE_MAPPING.md` | Asset references and Source Mapping |
| `docs/RELEASE_GUIDE.md` | Release and acceptance procedures |

Refer to the actual repository files for complete documentation.

## 8. Project Declaration and Disclaimer

### AI-Assisted Development

The code, scripts, documentation, and engineering specifications in this project were generated with AI assistance as part of an exploration of AI-assisted engineering.

The project author does not claim original authorship of every underlying algorithm, reverse-engineering method, or external tool implementation.

Automated validation and safety mechanisms do not guarantee that the code is free of defects. Users should understand the scope of each operation and maintain independent backups before modifying important projects.

### Usage Risks

This project is provided on an "AS IS" basis, without guarantees of compatibility with every game version, asset layout, external tool version, or Blender project.

Unpacking game files, extracting assets, and creating mods may be subject to game terms of service and applicable laws. Users are responsible for determining and complying with the relevant rules.

All extracted models, textures, audio, and other game assets remain the property of their respective copyright holders. This project does not grant any commercial usage rights to those assets.

The included safety mechanisms should not be interpreted as an absolute guarantee against data loss. Always maintain independent backups of important files.

---

## 9. Project Philosophy

**T8 Asset Restore is an AI Agent Skill, not a standalone asset editor.**

It organizes practical Tekken 8 asset restoration procedures, tool integrations, engineering rules, and safety mechanisms into a workflow that AI agents can follow.

Its purpose is not to let an agent modify Blender projects arbitrarily, but to enable it to:

1. Understand the requested restoration task.
2. Identify the correct game assets.
3. Determine the required tools and dependencies.
4. Execute the defined workflow.
5. Verify the results and preserve operation records.
6. Stop when evidence is insufficient instead of guessing.

*Built with AI assistance for the Tekken 8 modding and asset restoration community.*
