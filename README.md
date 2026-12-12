# T8 Asset Restore

**Tekken 8 / Polaris Character Asset Restoration Toolkit**

[简体中文](#简体中文) | [English](#english)

---

# 简体中文

## 项目简介

T8 Asset Restore 是一套面向《铁拳8》（Tekken 8 / Polaris）的角色资产提取、材质还原、模型绑定与工程检查工具。

它主要解决从游戏资产中提取资源后，在 Blender 中经常遇到的问题：

- 材质节点缺失、贴图连接不完整。
- 服装、头发、眼睛、皮肤等不同材质类型无法使用同一套构建逻辑。
- OBD 透明度逻辑丢失或连接错误。
- 角色网格与骨架之间出现位置偏移。
- ID 颜色配置错误或覆盖已有的人工修改。
- 重复运行构建脚本时，产生重复节点或破坏手工编辑。
- 自动化操作失败后，缺少可追溯的备份和恢复记录。

本项目通过 CLI、资源提取、Blender Python 自动化、来源记录、SHA256 校验和事务恢复机制，将这些操作组织成可重复执行的工作流程。

**项目的核心原则：不凭外观猜测、不静默覆盖、不把未验证的结果报告为成功。**

## 项目声明：AI 生成项目

本项目主要由 AI 辅助生成和迭代开发，属于实验性工程项目。

- 代码、脚本、文档和测试流程均经过 AI 辅助设计或生成。
- 项目包含自动化测试、真实资产样本测试及数据完整性检查，但这些测试不代表所有游戏资产、所有材质类型或所有运行环境均已验证。
- 某些功能仍存在明确的能力边界和未解决问题，具体以文档、测试结果和运行报告为准。
- 使用者应具备基本的 Blender、文件管理和命令行操作能力。
- 项目维护者不保证能够为所有使用者提供技术支持。

代码结构和工程保护机制的复杂程度，不应被理解为项目已经通过全面的生产环境验证。

## 核心特性

### 1. 资源提取

通过资产名称从游戏 Paks 中提取所需资源。

支持的主要资产类型：

- 材质实例（MI）
- 静态网格（SM）
- 骨骼网格（SK）
- 相关贴图和资源引用

提取结果可包括：

| 资产类型 | 主要输出 |
|---|---|
| MI | JSON 参数视图、引用贴图 |
| SM | GLB、材质和贴图 |
| SK | GLB、骨骼、蒙皮权重、UV、顶点色 |

骨骼网格的 GLB 输出可包含骨骼层级、`JOINTS_0`、`WEIGHTS_0` 等蒙皮信息。实际输出内容取决于源资产中存在的数据。

### 2. 自动化材质还原

根据材质名称和材质族自动选择对应的构建流程。

主要覆盖：

- 服装与通用材质
- 头发、眉毛、睫毛及胡须
- 眼球
- 皮肤
- 面妆
- 口腔
- 泪线

材质构建可处理：

- Base Color
- ID Mask
- OBD
- RMA
- Normal
- TSE
- 可选的叠加贴图和图案贴图
- `T8_Basecolor16` BaseColor 合成节点组
- 材质 Alpha 逻辑
- ID 掩码与颜色重映射
- 污渍权重、湿面虹彩和细节法线解码等功能组

具体节点结构和参数行为以对应材质族的实现及文档为准。

### 3. 非破坏性材质构建

构建器通过节点身份标记识别自己创建的节点。

设计目标：

- 重复执行时复用已有构建节点。
- 不随意删除用户创建的节点。
- 不覆盖身份不明确的用户连线。
- 对共享材质进行必要的对象级隔离。
- 限制修改范围，避免影响非目标材质和材质槽。

如果节点身份、连接来源或材质状态无法确认，构建器应报告冲突，而不是猜测或强行覆盖。

### 4. ID 颜色五态管理

`idcolor` 使用 S1–S5 五态判定机制管理 ID 颜色写入。

| 状态 | 含义 | 普通 Apply |
|---|---|---|
| S1 | MATCH_CI：当前值与目标值一致 | 不写入 |
| S2 | MANAGED_MATCH：有有效管理记录，允许更新 | 允许 |
| S3 | USER_MODIFIED：存在明确的用户修改声明 | 跳过 |
| S4 | PROVENANCE_CONFLICT：来源记录冲突 | BLOCKED |
| S5 | UNKNOWN：没有可信来源记录 | BLOCKED |

`--force` 只允许覆盖符合条件的 S3，不允许绕过 S4 或 S5。

历史材质没有可信来源记录时，应通过重新构建材质建立来源记录，而不是通过 `adopt` 或仅凭当前颜色值推断来源。

### 5. 骨架绑定

支持将网格绑定到角色的 canonical armature。

绑定流程使用 GLB 中的 `inverseBindMatrices` 计算骨骼变换，并通过导入后检查验证结果。

需要注意：

- 本项目负责单件网格重绑和验收。
- canonical armature 的建立、合并和权重整理属于独立的一次性工程流程。
- 眼镜等静态装备可以使用骨骼父级关系，不应一律作为蒙皮网格处理。
- 真实骨架和真实资产的验证范围以具体测试记录为准。

### 6. OBD 透明度检查与修复

提供 `obd check` 和 `obd fix`，用于检查和修复 OBD 透明度连接。

Alpha 处理根据材质的 `BlendMode` 进行分派：

- `Masked` / `Translucent`：按对应逻辑处理 OBD Alpha。
- `Opaque`：Alpha 使用恒定值。

当无法可靠读取源材质信息时，应明确报告限制，不能将推断值当作已确认的游戏参数。

### 7. 事务安全与恢复

项目在关键写入流程中采用多层保护：

- 写入前备份。
- 临时文件与正式文件放在同一卷。
- 验证通过后使用 `os.replace` 执行替换。
- 记录 journal 和 sidecar。
- 记录操作前后 SHA256。
- 对异常中断后的状态进行恢复扫描。
- 恢复前验证备份与当前文件的哈希。

这些机制旨在降低构建中断、重复执行和误操作造成的数据损坏风险。

**注意：原子替换不等于对所有断电、文件系统故障或硬件故障提供绝对保护。重要的 `.blend` 文件仍应保留独立备份。**

## 环境要求

### 基础环境

| 组件 | 要求 |
|---|---|
| 操作系统 | Windows x64 |
| Blender | 4.4 |
| Python | 使用 Blender Python 或项目脚本所要求的 Python 环境 |
| 游戏文件 | Tekken 8 的 Paks（需要现场提取资源时） |

### 按功能安装

不要一次性安装所有工具。根据实际需要配置：

| 功能 | 必需组件 | 说明 |
|---|---|---|
| 读取已有导出资源 | Blender 4.4 | 不需要游戏 Paks |
| `fetch` | 游戏 Paks、uex | 也可使用 FModel 手动导出资源 |
| 材质还原 | Blender 4.4 | 已有资源时不一定需要 uex |
| OBD / audit / skin / idcolor | Blender 4.4 | 具体依赖取决于处理的材质和资源 |
| PSK/PSA 导入 | PSK/PSA 扩展 | 使用 GLB 时不需要该扩展 |
| 毛发预处理 | Python、numpy、Pillow、texture2ddecoder | 仅毛发预处理流程需要 |
| 面妆预处理 | 对应脚本及其依赖 | 需要先生成面妆预处理数据 |
| 蓝图字节码分析 | .NET 10 SDK、CUE4Parse 工具链 | 不属于普通材质还原流程 |

### 可选工具

- **uex**：用于从游戏资源中读取和提取资产。
  - https://github.com/3L0935/uex/releases
- **FModel**：可作为手动资源导出替代方案。
- **PSK/PSA Importer**：用于导入 PSK/PSA 文件。
  - Blender 4.4 对应版本：8.2.4
  - https://extensions.blender.org/add-ons/io-scene-psk-psa/versions/

本项目不会自动安装这些外部工具，也不会擅自修改 Blender 的全局环境。

## 快速开始

### 1. 初始化配置

在项目根目录打开终端：

```bash
python scripts/t8.py setup
```

按照提示配置游戏目录、工作目录和输出目录。

### 2. 开工前自检

```bash
python scripts/t8.py doctor
```

只有退出码为 `0` 才能继续执行后续操作。

### 3. 提取资源

例如提取一个骨骼网格：

```bash
python scripts/t8.py fetch SK_CH_lon_fah_lazy_msl
```

提取材质实例：

```bash
python scripts/t8.py fetch MI_CH_lon_bdu_1p_suit
```

### 4. 还原材质

```bash
python scripts/t8.py material MI_CH_lon_bdu_1p_suit
```

服装和通用材质族支持在符合条件时自动从 Paks 获取缺失资源。

其他材质族可能需要先运行对应的预处理脚本，或准备好指定目录中的贴图。不能假定所有材质族都能自动从 Paks 获取全部前置资源。

### 5. 绑定网格

```bash
python scripts/t8.py bind SK_CH_lon_gla_blind
```

具体输入要求和绑定规则请参考 `references/mesh-bind.md`。

### 6. 检查材质

```bash
python scripts/t8.py audit
```

检查项目中的材质、节点和相关状态。

## 常用命令

所有命令均从项目根目录执行。

| 需求 | 命令 |
|---|---|
| 环境自检 | `python scripts/t8.py doctor` |
| 提取资源 | `python scripts/t8.py fetch <资产名>` |
| 还原材质 | `python scripts/t8.py material <MI名称>` |
| 绑定网格 | `python scripts/t8.py bind <SK名称>` |
| 皮肤预览 | `python scripts/t8.py skin preview --material <MI名称>` |
| 重建单个皮肤材质 | `python scripts/t8.py skin build --material <MI名称>` |
| 重建选中对象的皮肤 | `python scripts/t8.py skin build --selected` |
| 重建全部皮肤 | `python scripts/t8.py skin build --all` |
| 恢复上次皮肤操作 | `python scripts/t8.py skin restore --op latest` |
| 检查 OBD | `python scripts/t8.py obd check` |
| 修复 OBD | `python scripts/t8.py obd fix` |
| ID 颜色扫描 | `python scripts/t8.py idcolor scan` |
| ID 颜色预演 | `python scripts/t8.py idcolor preview --object <对象名>` |
| ID 颜色写入 | `python scripts/t8.py idcolor apply --object <对象名>` |
| 恢复 ID 颜色操作 | `python scripts/t8.py idcolor restore --object <对象名> --op <op-id> --yes` |
| 全面检查 | `python scripts/t8.py audit` |

### 写入前预演

支持 `--dry` 的命令可以先预演，不修改正式文件：

```bash
python scripts/t8.py material MI_CH_lon_bdu_1p_suit --dry
```

### 皮肤构建范围

皮肤构建默认不执行全量操作。

- `--material <名称>`：只处理指定材质。
- `--selected`：只处理选中对象使用的目标材质。
- `--all`：全量重建，必须明确指定。

## 资产名称查询

本项目不内置资产名称数据库，也不通过模糊匹配猜测资产名称。

请先查询：

https://tekken-tkdata.com/#/items

常见资产命名形式：

| 前缀 | 类型 |
|---|---|
| `IP_` | 装备预制体 |
| `BI_` | BaseItem |
| `BCI_` | BaseCharacterItem |
| `MI_CH_` | 材质实例 |
| `SK_CH_` | 骨骼网格 |
| `SM_CH_` | 静态网格 |
| `T_CH_` | 贴图 |

骨骼网格通常需要完整名称，包括 `_msl` 或 `_prp` 后缀。

### IP 资产链

`IP_` 是装备资产链的入口。

通过 IP 资产可以进一步定位：

- `BaseItemRef`
- `BaseCharacterItemRef`
- `CustomizeItemRef`

角色代码与实际引用的资源角色代码可能不同。例如，某些角色装备可能引用通用角色资源。因此，不应直接将 IP 名称替换成 MI 或 SK 名称。

应先解析资产引用，再使用确切的资源名称。

## 资产来源与解析原则

本项目区分派生数据与权威源数据。

### 权威源数据

在需要验证材质参数、纹理引用或资源结构时，应优先使用：

- `retoc to-legacy` 提取的 `.uasset`
- 对应的 `.uexp`
- 已验证的源对象映射结果

以下内容不能单独作为权威证据：

- FModel 的 `export_raw` 输出。
- 依赖不完整映射文件生成的 properties JSON。
- 仅通过字符串搜索得到的引用关系。
- 仅凭贴图文件名、大小或相邻索引推断的资源关联。

### 未解析数据

当资源引用、属性类型或对象映射无法可靠确认时，应报告：

- `UNRESOLVED`
- `AMBIGUOUS`
- `UNKNOWN`
- `UNSUPPORTED_LAYOUT`

不允许通过猜测生成看似完整的材质连接或来源结论。

## 目录结构与文档

项目包含以下主要目录：

```text
T8-Asset-Restore/
├── scripts/
│   ├── t8.py
│   ├── t8_mi_parse.py
│   ├── t8_tex_legacy.py
│   ├── t8_hair_prep.py
│   ├── t8_facepaint.py
│   └── ...
├── references/
│   ├── material-restore.md
│   ├── material-families.md
│   ├── basecolor-id.md
│   ├── skin-builder.md
│   ├── mesh-bind.md
│   ├── obd-alpha.md
│   ├── error-ledger.md
│   └── ...
├── docs/
│   ├── README.md
│   ├── BLENDER_INDEX.md
│   ├── ASSET_RESTORE_SOP.md
│   ├── MATERIAL_KNOWLEDGE_BASE.md
│   ├── MATERIAL_ERROR_LEDGER.md
│   ├── MATERIAL_CASEBOOK.md
│   ├── IDCOLOR_DERIVATION.md
│   ├── KNOWN_ISSUES.md
│   ├── RELEASE_GUIDE.md
│   ├── SOURCE_MAPPING.md
│   └── ...
├── tools/
├── exports/
├── out/
└── README.md
```

### 推荐阅读

| 文档 | 用途 |
|---|---|
| `docs/README.md` | 完整文档索引 |
| `docs/ASSET_RESTORE_SOP.md` | 资产还原总流程 |
| `docs/BLENDER_INDEX.md` | 材质族、节点组和渲染管线索引 |
| `docs/MATERIAL_KNOWLEDGE_BASE.md` | 材质参数与 Shader 知识 |
| `docs/MATERIAL_ERROR_LEDGER.md` | 已记录的问题与错误案例 |
| `docs/IDCOLOR_DERIVATION.md` | ID 颜色的来源与计算依据 |
| `docs/KNOWN_ISSUES.md` | 已知限制 |
| `docs/SOURCE_MAPPING.md` | 源对象映射能力与限制 |
| `docs/RENDER_AND_LIGHTING.md` | Blender 渲染与灯光设置 |
| `docs/EQUIPMENT_ATTACHMENT_EVIDENCE.md` | 装备绑定和落位依据 |
| `docs/RELEASE_GUIDE.md` | 发布和交付流程 |

## 测试与验证

项目包含自动化测试、沙箱测试和真实资产样本测试。

已有测试记录涉及：

- 真实 Mesh 样本的 OBJ / FBX 导出。
- FBX 几何和蒙皮信息检查。
- 合成测试夹具中的骨架与动画验证。
- 多 DB 回归测试。
- 材质构建与恢复机制。
- ID 颜色五态判定。
- 非破坏性皮肤构建。
- 操作记录与 SHA256 校验。

**测试结果必须按实际测试对象和测试范围解释。**

例如：

- 合成 FBX 夹具通过，不代表所有真实角色资产的动画都已验证。
- 少量真实 Mesh 样本通过，不代表所有角色、装备和皮肤均已验证。
- 容器解析成功，不代表所有属性的语义都已正确解析。
- `audit` 通过，不代表 Blender 渲染结果与游戏引擎完全一致。

具体测试范围和已知限制以 `docs/KNOWN_ISSUES.md`、测试报告及版本发布说明为准。

## 重要限制

1. 不保证所有 Tekken 8 资产均可被正确解析或导出。
2. 不保证所有材质族均能自动从 Paks 获取全部资源。
3. 不保证未解析的纹理引用、蓝图连接或 Shader 公式能够被还原。
4. 不保证所有真实骨架、装备和动画均已完成验证。
5. 不保证 Blender 渲染与游戏引擎的最终画面完全一致。
6. 游戏更新可能改变资产结构、容器格式或参数布局。
7. 某些高级分析工具和依赖不包含在本项目中，需要单独配置。

遇到未验证的情况时，工具应报告限制，而不是伪造成功结果。

## 安全与数据保护

执行任何写入操作前，请确认：

- `.blend` 文件可正常打开。
- 当前工作目录和输出目录正确。
- 有足够的磁盘空间。
- 已保留重要文件的独立备份。
- 目标对象、材质和材质槽符合预期。

项目内部的备份、journal、sidecar 和恢复机制是额外保护，不应取代使用者自己的备份。

不要在未经确认的情况下运行会清空沙箱或覆盖正式工程的命令。

## 免责声明

### 按原样提供

本项目免费提供，按“原样”（AS IS）提供，不附带任何明示或暗示的保证。

项目可能存在 Bug、逻辑缺陷、兼容性问题或尚未发现的数据处理错误。

### 数据风险

虽然项目包含备份、校验和恢复机制，但不能保证在所有硬件故障、系统崩溃、文件系统异常或人为误操作下避免数据损失。

使用者应自行备份重要的 `.blend` 文件和其他工程数据。

### 游戏文件与账号风险

游戏文件提取、修改和 Mod 使用可能受到游戏服务条款、平台规则或其他适用规定的约束。

使用者应自行了解并遵守相关规则。本项目不保证使用相关工具或 Mod 不会产生账号、游戏运行或其他方面的风险。

### 版权与资产归属

本项目不拥有 Tekken 8 的游戏资产。

从游戏中提取的模型、贴图、动画、音频及其他内容，其权利归 Bandai Namco Entertainment 及相应权利人所有。

本项目提供的是资产处理工具和代码逻辑，不授予使用者对游戏资产的额外版权或商业使用许可。

使用者应自行确认其提取、保存、修改、传播和使用行为符合适用法律及相关权利人的规定。

### 技术支持

本项目不承诺提供一对一技术支持，也不保证能够处理所有用户环境中的问题。

提交问题时，请尽可能提供：

- 操作系统和 Blender 版本。
- 项目版本。
- 完整命令。
- 完整错误日志。
- `RESULT` 行和退出码。
- 相关测试报告。

请勿上传包含个人隐私、账号凭据或其他敏感信息的文件。

---

# English

## Overview

T8 Asset Restore is a toolkit for extracting, restoring, binding, and inspecting character assets from **Tekken 8 (Polaris)**.

It addresses common problems encountered when bringing game assets into Blender:

- Missing material nodes and incomplete texture connections.
- Different material families requiring different reconstruction workflows.
- Missing or incorrect OBD transparency connections.
- Incorrect mesh-to-skeleton alignment.
- Incorrect ID color configuration or accidental overwriting of manual edits.
- Duplicate nodes and damaged manual edits after repeated build operations.
- Insufficient backup and recovery records when automated operations fail.

The project combines a command-line interface, asset extraction, Blender Python automation, provenance records, SHA256 verification, and transaction recovery mechanisms into repeatable workflows.

**Core principles: do not guess, do not silently overwrite, and do not report unverified results as successful.**

## Project Statement: AI-Generated Project

This project was primarily generated and iteratively developed with AI assistance. It is an experimental engineering project.

- Code, scripts, documentation, and test workflows were designed or generated with AI assistance.
- The project includes automated tests, real-asset sample tests, and data-integrity checks. These tests do not establish compatibility with every game asset, material family, or runtime environment.
- Some features have explicit limitations and unresolved issues. Refer to the documentation, test reports, and actual execution results.
- Users should have basic familiarity with Blender, file management, and command-line operations.
- The project maintainer does not guarantee technical support for every user or environment.

The complexity of the codebase and its safety mechanisms should not be interpreted as proof of comprehensive production validation.

## Features

### 1. Asset Extraction

Extract assets from Tekken 8 Paks by specifying their asset names.

The main supported asset types include:

- Material Instances (MI)
- Static Meshes (SM)
- Skeletal Meshes (SK)
- Referenced textures and related resources

Typical outputs include:

| Asset type | Main outputs |
|---|---|
| MI | JSON parameter view and referenced textures |
| SM | GLB, materials, and textures |
| SK | GLB, skeleton, skinning weights, UVs, and vertex colors |

Skeletal mesh GLB exports can contain skeleton hierarchies, `JOINTS_0`, `WEIGHTS_0`, and other skinning data. Actual output depends on the data available in the source asset.

### 2. Automated Material Restoration

The toolkit selects a material-building workflow based on the material name and material family.

Supported workflow families include:

- Clothing and general materials
- Hair, eyebrows, eyelashes, and facial hair
- Eyes
- Skin
- Face paint
- Inner mouth
- Tear lines

Material construction can handle:

- Base Color
- ID Mask
- OBD
- RMA
- Normal
- TSE
- Optional overlay and pattern textures
- `T8_Basecolor16` BaseColor composition node group
- Material Alpha logic
- ID masking and color remapping
- Dirt weighting, wet-surface iridescence, and detail-normal decoding groups

The actual node structure and parameter behavior depend on the implemented material family and its documentation.

### 3. Non-Destructive Material Building

The builder uses node identity markers to identify nodes it owns.

Its design goals include:

- Reusing existing builder nodes on repeated runs.
- Avoiding unnecessary deletion of user-created nodes.
- Preserving connections whose ownership cannot be established.
- Isolating shared materials when required.
- Restricting modifications to the intended targets.

If node ownership, connection provenance, or material state cannot be established reliably, the builder should report a conflict instead of guessing or forcing an overwrite.

### 4. Five-State ID Color Management

The `idcolor` system uses five states, S1–S5, to determine whether ID color values can be written.

| State | Meaning | Normal Apply |
|---|---|---|
| S1 | MATCH_CI: current value matches the target | No write |
| S2 | MANAGED_MATCH: valid management record; update permitted | Allowed |
| S3 | USER_MODIFIED: explicit user-modification declaration exists | Skipped |
| S4 | PROVENANCE_CONFLICT: provenance record conflict | BLOCKED |
| S5 | UNKNOWN: no trusted provenance record | BLOCKED |

`--force` only permits overwriting eligible S3 states. It cannot bypass S4 or S5.

Historical materials without trusted provenance records must be rebuilt to establish provenance. The system does not provide an `adopt` operation or treat matching color values alone as proof of provenance.

### 5. Skeleton Binding

The toolkit supports rebinding meshes to a character's canonical armature.

The binding workflow uses the GLB `inverseBindMatrices` to calculate bone transformations and performs post-import checks.

Important limitations:

- The toolkit handles individual mesh rebinding and verification.
- Creating, merging, and cleaning up a canonical armature is a separate one-time engineering workflow.
- Static equipment such as glasses may use bone parenting rather than being treated as a skinned mesh.
- Real-skeleton and real-asset validation must be evaluated against the actual test records.

### 6. OBD Transparency Inspection and Repair

The toolkit provides `obd check` and `obd fix` for inspecting and repairing OBD transparency connections.

Alpha handling is dispatched according to the material's `BlendMode`:

- `Masked` / `Translucent`: use the corresponding OBD Alpha logic.
- `Opaque`: use a constant Alpha value.

When source material information cannot be read reliably, the tool should report the limitation rather than treating an inferred value as a confirmed game parameter.

### 7. Transaction Safety and Recovery

Critical write operations use multiple protection mechanisms:

- Pre-operation backups.
- Temporary files on the same volume as the target file.
- `os.replace` after validation.
- Journal and sidecar records.
- Before-and-after SHA256 hashes.
- Recovery scans for interrupted operations.
- Hash verification before restoration.

These mechanisms are designed to reduce the risk of data corruption caused by interrupted builds, repeated operations, and accidental modifications.

**Important: atomic replacement does not guarantee protection against every power failure, filesystem failure, or hardware failure. Keep independent backups of important `.blend` files.**

## Requirements

### Basic Environment

| Component | Requirement |
|---|---|
| Operating system | Windows x64 |
| Blender | 4.4 |
| Python | Blender Python or the Python environment required by the relevant scripts |
| Game files | Tekken 8 Paks, when extracting assets directly |

### Install Dependencies by Feature

Do not install every tool in advance. Configure only what your workflow requires.

| Feature | Required components | Notes |
|---|---|---|
| Inspect existing exports | Blender 4.4 | Game Paks are not required |
| `fetch` | Game Paks and uex | FModel manual exports can be used as an alternative |
| Material restoration | Blender 4.4 | uex may not be required when resources already exist |
| OBD / audit / skin / idcolor | Blender 4.4 | Additional requirements depend on the material and resources |
| PSK/PSA import | PSK/PSA extension | Not required for GLB imports |
| Hair preprocessing | Python, numpy, Pillow, texture2ddecoder | Required only for the hair preprocessing workflow |
| Face-paint preprocessing | Relevant scripts and dependencies | Preprocessing data must be generated first |
| Blueprint bytecode analysis | .NET 10 SDK and CUE4Parse toolchain | Not part of the normal material restoration workflow |

### Optional Tools

- **uex**: for reading and extracting game assets.
  - https://github.com/3L0935/uex/releases
- **FModel**: an alternative for manual asset export.
- **PSK/PSA Importer**: for importing PSK/PSA files.
  - Version 8.2.4 for Blender 4.4.
  - https://extensions.blender.org/add-ons/io-scene-psk-psa/versions/

The project does not automatically install these external tools or modify Blender's global environment.

## Quick Start

### 1. Initialize Configuration

Open a terminal in the project root:

```bash
python scripts/t8.py setup
```

Follow the prompts to configure the game directory, working directory, and output directory.

### 2. Run the Environment Check

```bash
python scripts/t8.py doctor
```

Continue only when the exit code is `0`.

### 3. Extract Assets

For example, extract a skeletal mesh:

```bash
python scripts/t8.py fetch SK_CH_lon_fah_lazy_msl
```

Extract a material instance:

```bash
python scripts/t8.py fetch MI_CH_lon_bdu_1p_suit
```

### 4. Restore a Material

```bash
python scripts/t8.py material MI_CH_lon_bdu_1p_suit
```

The clothing/general material family can automatically retrieve missing resources from Paks when the required conditions are met.

Other material families may require preprocessing scripts or textures to be prepared in specific directories. Do not assume that every material family can automatically retrieve all its prerequisites from Paks.

### 5. Bind a Mesh

```bash
python scripts/t8.py bind SK_CH_lon_gla_blind
```

Refer to `references/mesh-bind.md` for input requirements and binding rules.

### 6. Inspect Materials

```bash
python scripts/t8.py audit
```

This checks material, node, and related project states.

## Common Commands

Run all commands from the project root.

| Task | Command |
|---|---|
| Environment check | `python scripts/t8.py doctor` |
| Extract an asset | `python scripts/t8.py fetch <asset-name>` |
| Restore a material | `python scripts/t8.py material <MI-name>` |
| Bind a mesh | `python scripts/t8.py bind <SK-name>` |
| Preview a skin material | `python scripts/t8.py skin preview --material <MI-name>` |
| Rebuild one skin material | `python scripts/t8.py skin build --material <MI-name>` |
| Rebuild selected skin materials | `python scripts/t8.py skin build --selected` |
| Rebuild all skin materials | `python scripts/t8.py skin build --all` |
| Restore the latest skin operation | `python scripts/t8.py skin restore --op latest` |
| Check OBD | `python scripts/t8.py obd check` |
| Fix OBD | `python scripts/t8.py obd fix` |
| Scan ID colors | `python scripts/t8.py idcolor scan` |
| Preview ID color changes | `python scripts/t8.py idcolor preview --object <object-name>` |
| Apply ID colors | `python scripts/t8.py idcolor apply --object <object-name>` |
| Restore an ID color operation | `python scripts/t8.py idcolor restore --object <object-name> --op <op-id> --yes` |
| Run a full audit | `python scripts/t8.py audit` |

### Preview Before Writing

Commands supporting `--dry` can be previewed without modifying the production file:

```bash
python scripts/t8.py material MI_CH_lon_bdu_1p_suit --dry
```

### Skin Build Scope

Skin builds do not run globally by default.

- `--material <name>`: process only the specified material.
- `--selected`: process target materials used by selected objects.
- `--all`: rebuild all skin materials; this must be explicitly specified.

## Finding Asset Names

The project does not include an internal asset-name database and does not guess asset names through fuzzy matching.

Use:

https://tekken-tkdata.com/#/items

Common asset prefixes:

| Prefix | Asset type |
|---|---|
| `IP_` | Equipment prefab |
| `BI_` | BaseItem |
| `BCI_` | BaseCharacterItem |
| `MI_CH_` | Material Instance |
| `SK_CH_` | Skeletal Mesh |
| `SM_CH_` | Static Mesh |
| `T_CH_` | Texture |

Skeletal mesh names generally require the complete name, including the `_msl` or `_prp` suffix.

### The IP Asset Chain

`IP_` is the entry point of the equipment asset chain.

An IP asset can reference:

- `BaseItemRef`
- `BaseCharacterItemRef`
- `CustomizeItemRef`

The character code in an equipment asset may differ from the character code used by the referenced resource. For example, an item belonging to one character may reference a shared generic character resource.

Do not directly replace an IP name with an MI or SK name. Resolve the asset references first, then use the exact resource names.

## Asset Provenance and Parsing Principles

The project distinguishes derived data from authoritative source data.

### Authoritative Source Data

When verifying material parameters, texture references, or asset structures, prefer:

- `.uasset` files extracted through `retoc to-legacy`.
- Their corresponding `.uexp` files.
- Source-object mapping results from verified layouts.

The following are not sufficient as standalone authoritative evidence:

- FModel `export_raw` output.
- Properties JSON generated from incomplete mapping files.
- Reference relationships obtained only through string searches.
- Resource associations inferred only from texture filenames, file sizes, or nearby indices.

### Unresolved Data

When a resource reference, property type, or object mapping cannot be reliably confirmed, report an appropriate status:

- `UNRESOLVED`
- `AMBIGUOUS`
- `UNKNOWN`
- `UNSUPPORTED_LAYOUT`

Do not generate apparently complete material connections or provenance conclusions based on guesses.

## Project Structure and Documentation

The project contains the following main directories:

```text
T8-Asset-Restore/
├── scripts/
│   ├── t8.py
│   ├── t8_mi_parse.py
│   ├── t8_tex_legacy.py
│   ├── t8_hair_prep.py
│   ├── t8_facepaint.py
│   └── ...
├── references/
│   ├── material-restore.md
│   ├── material-families.md
│   ├── basecolor-id.md
│   ├── skin-builder.md
│   ├── mesh-bind.md
│   ├── obd-alpha.md
│   ├── error-ledger.md
│   └── ...
├── docs/
│   ├── README.md
│   ├── BLENDER_INDEX.md
│   ├── ASSET_RESTORE_SOP.md
│   ├── MATERIAL_KNOWLEDGE_BASE.md
│   ├── MATERIAL_ERROR_LEDGER.md
│   ├── MATERIAL_CASEBOOK.md
│   ├── IDCOLOR_DERIVATION.md
│   ├── KNOWN_ISSUES.md
│   ├── RELEASE_GUIDE.md
│   ├── SOURCE_MAPPING.md
│   └── ...
├── tools/
├── exports/
├── out/
└── README.md
```

### Recommended Documentation

| Document | Purpose |
|---|---|
| `docs/README.md` | Complete documentation index |
| `docs/ASSET_RESTORE_SOP.md` | Overall asset restoration workflow |
| `docs/BLENDER_INDEX.md` | Material families, node groups, and rendering pipeline |
| `docs/MATERIAL_KNOWLEDGE_BASE.md` | Material parameters and shader knowledge |
| `docs/MATERIAL_ERROR_LEDGER.md` | Recorded issues and error cases |
| `docs/IDCOLOR_DERIVATION.md` | ID color provenance and derivation |
| `docs/KNOWN_ISSUES.md` | Known limitations |
| `docs/SOURCE_MAPPING.md` | Source-object mapping capabilities and limitations |
| `docs/RENDER_AND_LIGHTING.md` | Blender rendering and lighting |
| `docs/EQUIPMENT_ATTACHMENT_EVIDENCE.md` | Evidence for equipment attachment and placement |
| `docs/RELEASE_GUIDE.md` | Release and delivery workflow |

## Testing and Verification

The project includes automated tests, sandbox tests, and real-asset sample tests.

Existing test records cover:

- OBJ / FBX exports from real Mesh samples.
- FBX geometry and skinning checks.
- Skeleton and animation validation using synthetic fixtures.
- Multi-DB regression testing.
- Material construction and recovery mechanisms.
- Five-state ID color classification.
- Non-destructive skin material building.
- Operation records and SHA256 verification.

**Test results must be interpreted according to their actual targets and scope.**

For example:

- Passing a synthetic FBX fixture does not prove that animation is verified for every real character asset.
- Passing a small number of real Mesh samples does not prove that every character, equipment item, or skin has been validated.
- Successful container parsing does not prove that every property has been semantically decoded correctly.
- A successful `audit` does not prove that Blender rendering is identical to the game engine.

Refer to `docs/KNOWN_ISSUES.md`, test reports, and release notes for the actual validation scope and known limitations.

## Important Limitations

1. Not every Tekken 8 asset is guaranteed to be parsed or exported correctly.
2. Not every material family can automatically retrieve all required resources from Paks.
3. Unresolved texture references, Blueprint connections, and shader formulas cannot be guaranteed to be reconstructed.
4. Not every real skeleton, equipment item, or animation has been validated.
5. Blender rendering is not guaranteed to match the game engine's final output exactly.
6. Game updates may change asset structures, container formats, or parameter layouts.
7. Some advanced analysis tools and dependencies are not included in this project and must be configured separately.

When an operation is not verified, the tool should report the limitation instead of presenting a fabricated success result.

## Safety and Data Protection

Before running any operation that writes to files, make sure that:

- The `.blend` file opens correctly.
- The working and output directories are correct.
- Sufficient disk space is available.
- Independent backups of important files exist.
- The target objects, materials, and material slots are correct.

The project's internal backups, journals, sidecars, and recovery mechanisms provide additional protection. They do not replace independent user backups.

Do not run commands that clear a sandbox or overwrite a production project without first confirming their scope.

## Disclaimer

### Provided As Is

This project is provided free of charge and on an **AS IS** basis, without warranties of any kind, express or implied.

The project may contain bugs, logical defects, compatibility issues, or undiscovered data-processing errors.

### Data Risks

Although the project includes backup, verification, and recovery mechanisms, it cannot guarantee prevention of data loss under every hardware failure, system crash, filesystem error, or user mistake.

Users are responsible for maintaining independent backups of important `.blend` files and other project data.

### Game Files and Account Risks

Extracting, modifying, or using mods with game files may be subject to the game's terms of service, platform rules, or other applicable requirements.

Users are responsible for understanding and complying with the relevant rules. This project does not guarantee that using its tools or related mods is free from account, gameplay, or other risks.

### Copyright and Asset Ownership

This project does not own Tekken 8 or its game assets.

Models, textures, animations, audio, and other content extracted from the game remain the property of Bandai Namco Entertainment and the respective rights holders.

This project provides asset-processing tools and code logic. It does not grant users additional copyright or commercial-use rights over extracted game assets.

Users are responsible for ensuring that their extraction, storage, modification, distribution, and use of assets comply with applicable laws and the rights of the relevant owners.

### Technical Support

This project does not guarantee one-to-one technical support or resolution of every user-specific issue.

When reporting an issue, please provide as much of the following information as possible:

- Operating system and Blender version.
- Project version.
- Full command used.
- Complete error log.
- `RESULT` line and exit code.
- Relevant test reports.

Do not upload files containing personal information, account credentials, or other sensitive data.

---

*Built with AI assistance for the Tekken modding community.*
