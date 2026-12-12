# T8 Asset Restore

[English](README_EN.md) | **简体中文**

**Tekken 8 / Polaris — AI Agent Skill for Character Asset Restoration**

一个面向 AI Agent 的《铁拳8》角色资产还原 Skill。

它让 AI Agent 能够按照明确的工作流程，调用配套脚本和外部工具，完成 Tekken 8 游戏资产的提取、材质重建、模型绑定、皮肤材质处理及资源检查。

**它不是一个独立的 GUI 软件，也不只是一个资源提取脚本集合。它是一套让 AI Agent 能够安全、可验证地执行 Tekken 8 资产还原任务的专业工作规范。**

---

## 1. 这个 Skill 是做什么的？

在从 Tekken 8 游戏文件中提取角色资产之后，通常还需要处理一系列问题：

- Blender 中的材质节点不完整，贴图没有正确连接。
- 角色服装、皮肤、眼睛、头发等材质需要不同的重建逻辑。
- 网格导入 Blender 后，骨架位置或蒙皮绑定不正确。
- 服装透明度、镂空区域或 Alpha 通道表现异常。
- 角色的 ID 颜色与游戏中的染色配置不一致。
- 多个对象共享材质，修改一个对象却意外影响其他对象。
- 修改 Blender 工程时，意外覆盖原有节点、连接或用户手工调整。

T8 Asset Restore 的目标就是让 AI Agent 按照项目规定的流程处理这些问题，而不是临时猜测材质参数、盲目连接贴图或直接覆盖 Blender 工程。

## 2. 它能做什么？

| 功能 | Agent 可以执行的任务 |
|---|---|
| 资源提取 | 从游戏 Paks 获取指定角色的网格、材质和贴图 |
| 材质还原 | 根据材质实例参数和贴图重建 Blender 材质 |
| 材质族识别 | 自动分派服装、皮肤、头发、眼睛、面妆等构建流程 |
| 模型绑定 | 将单件网格绑定到指定的角色骨架 |
| 皮肤重建 | 预览、单材质重建、选中对象重建 |
| 透明度修复 | 检查和修复 OBD Alpha 连接 |
| ID 颜色管理 | 检查、预览和安全更新 ID01–ID16 颜色 |
| 工程检查 | 检查材质、对象、资源及工程状态 |
| 操作恢复 | 通过备份、SHA256 校验和事务记录恢复工程 |

### 2.1 资源提取

Agent 可以根据用户提供的游戏资产名称，调用 `fetch` 获取对应资源。

支持的主要对象：

- `MI_`：材质实例，输出参数 JSON 和引用的贴图。
- `SM_`：静态网格，输出 GLB 及相关材质和贴图。
- `SK_`：骨骼网格，输出 GLB，保留可用的骨骼和蒙皮信息。

示例：

```bash
python scripts/t8.py fetch SK_CH_lon_fah_lazy_msl
```

骨骼网格需要使用完整名称，包括 `_msl` 或 `_prp` 后缀。

### 2.2 材质重建

材质重建不只是将几张贴图连接到 Principled BSDF。

Skill 会根据材质名称识别材质族，并调用对应的构建脚本。

支持的材质族：

- 服装及通用材质
- 皮肤
- 头发、眉毛、睫毛及胡须
- 眼睛
- 内口腔
- 泪线
- 面部妆容

主要处理内容包括：

- 基础颜色与 BaseColor16 合成。
- ID 颜色遮罩及重映射。
- OBD Alpha 透明度。
- 粗糙度、金属度和 AO。
- 法线贴图。
- 污渍权重、湿面虹彩及细节法线等功能组。

示例：

```bash
python scripts/t8.py material MI_CH_lon_bdu_1p_suit
```

支持使用 `--dry` 预览材质构建分派，不执行实际修改。

**注意：只有服装/通用材质族具备缺失资源时自动从 Paks 获取的流程。其他材质族需要预先准备对应的资源和预处理产物。**

### 2.3 模型与骨架绑定

支持将单件网格绑定到已有的角色 Canon 骨架。

```bash
python scripts/t8.py bind SK_CH_lon_gla_blind
```

绑定流程使用 GLB 中的 `inverseBindMatrices` 逐骨计算位置，并通过独立验证脚本检查导入后的模型。

当前 Skill 负责单件网格重绑和验收。

它不包含完整的多模型导入、骨架合并、唯一 Canon 建立及权重统一流程。Canon 骨架需要事先建立。

### 2.4 皮肤材质

支持三种明确的处理范围：

```bash
# 只分析，不修改
python scripts/t8.py skin preview --material MI_CH_lon_body_skin

# 只重建指定材质
python scripts/t8.py skin build --material MI_CH_lon_body_skin

# 只重建当前选中对象涉及的皮肤材质
python scripts/t8.py skin build --selected

# 全量重建（必须明确指定）
python scripts/t8.py skin build --all
```

默认不会执行全量重建。

皮肤构建遵循非破坏性原则：

- 不清空整个节点树。
- 保留用户自行添加的节点。
- 不覆盖无法确认归属的用户连线。
- 不修改非目标材质。
- 共享材质按需隔离，避免影响其他对象。

### 2.5 OBD 透明度

检查服装材质的透明度连接：

```bash
python scripts/t8.py obd check
```

确认问题后执行：

```bash
python scripts/t8.py obd fix
```

根据材质的 `BlendMode` 判断 Alpha 处理方式，不将所有材质一律当成透明材质。

### 2.6 ID 颜色管理

提供 S1–S5 五态判断：

| 状态 | 含义 | 处理方式 |
|---|---|---|
| S1 | MATCH_CI | 已符合目标，不需要修改 |
| S2 | MANAGED_MATCH | 有效管理记录，允许更新 |
| S3 | USER_MODIFIED | 存在明确用户修改声明，普通操作跳过 |
| S4 | PROVENANCE_CONFLICT | 来源记录冲突，阻止修改 |
| S5 | UNKNOWN | 没有来源记录，阻止修改 |

示例：

```bash
# 检查
python scripts/t8.py idcolor scan

# 只读预览
python scripts/t8.py idcolor preview --object SK_CH_lon_bdf_1p_msl

# 应用
python scripts/t8.py idcolor apply --object SK_CH_lon_bdf_1p_msl
```

对于历史材质，不能仅凭当前颜色恰好等于目标值就认定其来源可信。需要通过重新构建材质建立来源记录。

## 3. 如何使用？

### 第一步：安装 Skill

将整个 Skill 文件夹放入所使用的 AI Agent 支持的 Skill 目录。

必须保留完整目录结构，包括：

- `SKILL.md`
- `scripts/`
- `references/`
- `docs/`

不要只复制 `SKILL.md`，因为它依赖配套脚本和参考文档。

具体安装位置取决于所使用的 Agent。

### 第二步：准备环境

本 Skill 不会自动安装外部工具，也不会擅自修改 Blender 全局环境。

根据任务准备对应依赖：

| 任务 | 必需环境 |
|---|---|
| 检查已有工程 | Blender 4.4 + Blend 文件 |
| 提取游戏资源 | 游戏 Paks + uex |
| 重建已有资源的材质 | Blender 4.4 + 对应资源 |
| 从 Paks 自动获取服装材质资源 | 游戏 Paks + uex |
| 导入 PSK/PSA | Blender 4.4 + PSK/PSA 扩展 8.2.4 |
| 贴图预处理 | 根据材质族准备 Python 依赖 |
| Source Mapping | 根据后端准备 usmap、Au0Dump 等 |

Blender 扩展：

https://extensions.blender.org/add-ons/io-scene-psk-psa/versions/

uex：

https://github.com/3L0935/uex/releases

### 第三步：让 Agent 执行任务

安装完成后，直接使用自然语言描述需求。

例如：

**提取模型**

> 提取 lon 的这件服装模型，并告诉我输出文件的位置。

**重建材质**

> 帮我还原 lon 的西装材质，先检查依赖和资源，再执行构建。

**修复透明度**

> 检查当前工程的 OBD 透明度连接，有问题再修复。

**重建皮肤**

> 分析当前选中对象的皮肤材质，只重建选中对象使用的材质。

**检查工程**

> 对当前 Blender 工程执行完整 audit，列出所有未通过项。

Agent 应根据 `SKILL.md` 的工作规范判断任务、选择命令、检查依赖并报告结果。

## 4. 安全机制

这个 Skill 的一个核心设计目标是：**不能因为自动化操作而破坏用户原有工程。**

### 4.1 备份与恢复

写入操作前创建备份，记录操作 ID、文件路径和 SHA256。

发生验证失败时，执行回滚。

### 4.2 原子替换

材质构建先在真实 Blend 文件同目录下生成临时文件：

```text
.build_tmp/
    build_<op>.blend
```

验证通过后使用 `os.replace` 替换目标文件，避免跨卷复制导致的半成品覆盖问题。

### 4.3 Sidecar 与 Journal

成功构建需要留下两份记录：

- Journal：操作状态与恢复信息。
- Sidecar：操作目标、前后 SHA256、备份位置等记录。

缺少必要记录时，不允许把操作报告为成功。

### 4.4 非破坏性修改

- 不随意删除用户节点。
- 不覆盖身份无法确认的用户连线。
- 不擅自修改非目标对象和材质。
- 共享材质需要隔离时，避免影响其他使用者。
- 对来源不明的 ID 颜色拒绝写入。

### 4.5 操作结果

主要命令使用退出码：

| 退出码 | 含义 |
|---|---|
| 0 | PASS |
| 1 | FAIL |
| 2 | BLOCKED |

Agent 必须区分操作失败与安全阻断，不能将未执行的操作报告为成功。

## 5. 资产名称从哪里查？

本 Skill 不内置完整的游戏资产名称数据库，也不通过模糊猜测确定资产。

使用：

https://tekken-tkdata.com/#/items

查询角色、部位及装备对应的资产名称。

常见命名：

| 前缀 | 类型 |
|---|---|
| `IP_` | 装备预制体入口 |
| `BI_` | BaseItem |
| `BCI_` | BaseCharacterItem |
| `MI_` | 材质实例 |
| `SK_` | 骨骼网格 |
| `SM_` | 静态网格 |
| `T_` | 贴图 |

注意：角色资产名称与实际网格、材质之间可能存在引用关系。例如角色装备入口可能指向通用角色代码对应的 BI，而不是同名 MI 或 SK。

应沿实际引用关系定位资产，而不是直接替换名称猜测。

## 6. 当前能力边界

本项目强调证据和实际验证，不将设计目标等同于已经验证的能力。

| 项目 | 当前状态 |
|---|---|
| 指定资产提取 | 已有实际样本验证 |
| OBJ/FBX 网格导出 | 已有真实 Mesh 样本验证 |
| FBX 蒙皮保留 | 已有样本验证 |
| 动画 FBX 导出 | 使用合成夹具验证动画处理逻辑 |
| 真实数据库动画样本 | 尚未完成对应真实样本验证 |
| Canon 骨架建立与合并 | 不属于当前 Skill 的完整能力 |
| Source Mapping 自研解析器 | 部分布局仍未实现 |
| FPackageIndex 通用语义解析 | 尚未完全解决 |
| Shader 公式还原 | 需要对应 Shader 库作为依据 |
| 全角色、全皮肤兼容性 | 不应视为已经全面验证 |

遇到未支持的资产布局、未知引用或缺失依赖时，应明确报告 `UNKNOWN`、`UNRESOLVED`、`UNSUPPORTED_LAYOUT` 或 `BLOCKED`，不得通过猜测补齐结果。

更多限制见：

- `docs/KNOWN_ISSUES.md`
- `docs/MATERIAL_ERROR_LEDGER.md`
- `docs/SOURCE_MAPPING.md`

## 7. 项目文档

| 文档 | 内容 |
|---|---|
| `SKILL.md` | Agent 的核心行为规范与命令入口 |
| `references/` | 各功能的详细执行规范 |
| `docs/BLENDER_INDEX.md` | Blender 材质与渲染流程索引 |
| `docs/ASSET_RESTORE_SOP.md` | 资产还原总流程 |
| `docs/MATERIAL_ERROR_LEDGER.md` | 材质错误台账 |
| `docs/IDCOLOR_DERIVATION.md` | ID 颜色推导依据 |
| `docs/KNOWN_ISSUES.md` | 已知问题和能力限制 |
| `docs/INVENTORY.md` | Python 脚本清单 |
| `docs/SOURCE_MAPPING.md` | 资产引用与 Source Mapping |
| `docs/RELEASE_GUIDE.md` | 发布和验收流程 |

完整文档请以仓库内实际文件为准。

## 8. 项目声明与免责声明

### AI 生成声明

本项目的代码、脚本、文档和工程规范由 AI 辅助生成，属于 AI 工程实践与能力探索项目。

项目作者不应被视为所有底层算法、逆向解析方法或外部工具实现的原始作者。

项目中包含的自动化检查和安全机制并不意味着代码绝对没有缺陷。使用者应理解操作范围，并在处理重要工程前保留独立备份。

### 使用风险

本项目按原样提供，不对特定游戏版本、资产布局、外部工具版本或 Blender 工程提供绝对兼容性保证。

游戏文件解包、资产提取和 Mod 制作可能受到游戏服务条款及当地法律限制。使用者应自行确认相关规则。

从游戏提取的模型、贴图、音频及其他资产，其版权归原权利人所有。本项目不授予这些资产的商业使用权。

请勿将本项目的脚本安全机制理解为对数据安全的绝对保证。重要文件应始终保留独立备份。

---

## 9. 项目定位

**T8 Asset Restore is an AI Agent Skill, not a standalone asset editor.**

它将 Tekken 8 资产还原工作中的经验、工具调用、工程规范和安全机制组织成一套可供 AI Agent 使用的工作流程。

目标不是让 Agent 随意修改 Blender 工程，而是让它能够：

1. 理解用户的资产还原需求。
2. 找到正确的游戏资产。
3. 判断任务所需的工具和依赖。
4. 按照指定流程执行操作。
5. 验证结果并保留操作记录。
6. 在无法确认时停止，而不是猜测。

*Built with AI assistance for the Tekken 8 modding and asset restoration community.*
