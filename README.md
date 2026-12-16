# T8 Asset Restore

[English](README_EN.md) | **简体中文**

无需预先手动解包整套游戏资源——仅需 **游戏本体（Paks）+ Blender 4.4 + uex**，即可从零开始完成资产提取、全族材质节点还原、CI 染色、骨骼 bind pose 对位、静态配饰落位与结构审计。

---

## 核心特性

- **按材质族精准还原**：支持服装通用（含 440 节点 `T8_Basecolor16`）、躯体/面部皮肤（含非破坏性构建与共享材质隔离）、毛发/眉睫、眼球（直读 `uex props` 权威覆盖）、内口腔、泪线、面妆等材质族，自动校正色彩空间与 Alpha（OBD.R）连线。
- **CI ID 颜色还原与安全事务**：对象级五态判定（S1~S5）、自动检索导出 `CI_*.json`、支持 `--ci` 多造型消歧、写操作前原子备份与 SHA-256 校验回滚。
- **骨骼与配饰对位**：基于 glTF `inverseBindMatrices` 逐骨修正 bind pose 并重绑至 `canon` 主骨架；支持静态配饰（如眼镜）按 `OSD` 偏移与坐标映射自动落位绑骨。
- **冷启动与磁盘保护**：支持全新空白工程起手（`Filmic` + `Look=None`）、glTF 空壳自动剥离与 `MI_Cal_Mesh` 归并；内置写前磁盘空间预检、滚动备份保留与临时文件清理。

---

## 环境要求

| 组件 | 说明 |
|---|---|
| **OS** | Windows 10 / 11 |
| **Blender** | **4.4.x**（强制要求 4.x `surface_render_method` 等 API） |
| **Python** | **3.9+**（主入口 `t8.py` 仅依赖标准库） |
| **uex** | [uex CLI](https://github.com/3L0935/uex/releases)（从 Paks 现场导出模型 `.glb` / 贴图 `.png` / 属性 JSON；安装后需配置游戏 profile） |
| **可选** | PSK/PSA Blender 扩展 **8.2.4**（仅手动导入 `.psk` 时需要；`fetch` 默认走 `.glb` 无需安装） |

> 本工具集**不内置任何游戏资源与资产名称**。确切资产名（`IP_` / `MI_` / `SK_` / `SM_`）请先前往 [tkdata](https://tekken-tkdata.com/#/items) 查询。

---

## 快速开始

```bash
S=<skill目录>/scripts

# 1. 首次配置工作区与工具路径（生成 scripts/t8_config.json）
python $S/t8.py setup

# 2. 环境自检（确认 Blender / uex / Paks 可用）
python $S/t8.py doctor

# 3. 新建干净工作工程（空场景 + View Transform = Filmic + Look = None）
python $S/t8.py init-blend --out <workdir>/blend/t8_work.blend
```

---

## 常用命令

所有操作均通过统一入口 `t8.py` 执行，末行固定输出 `RESULT: PASS|FAIL`（加 `--dry` 可只预演不落盘）：

```bash
# 资源提取与导入准备
python $S/t8.py fetch <资产名>                  # 从 Paks 取网格(.glb)/材质(.json)/贴图(.png)
python $S/t8.py set-canon                       # 为唯一 *_fac_msl 骨架打标 t8_canonical_armature
python $S/t8.py clean-shells                    # 归并 MI_Cal_Mesh* 与同名 glTF 副本

# 材质还原（按材质名自动分派族，服装类缺图自动 fetch）
python $S/t8.py material <MI_材质名> [--ci <CI造型名>]
python $S/t8.py skin preview|build|restore --material <名> | --selected | --all
python $S/t8.py obd check | fix                 # 检查 / 修复 OBD.R Alpha 开关连线

# 模型对位与配饰落位
python $S/t8.py bind <SK_对象名> [--canon <骨架名>]
python $S/t8.py place-accessory [--obj <SM_对象名>] [--char <3码>] [--slot POS_GLASSES]

# ID 颜色写入与恢复
python $S/t8.py idcolor scan [--ci <CI名>]
python $S/t8.py idcolor preview --object <对象名>
python $S/t8.py idcolor apply --object <对象名> [--force] [--ci <CI名>]
python $S/t8.py idcolor restore --object <对象名> --op <op-id> --yes

# 体检与备份清理
python $S/t8.py audit                           # 材质族、模型绑定、OBD 全量体检
python $S/t8.py prune-backups --keep 3          # 清理超出保留份数的自动备份
```

---

## 目录结构

```text
t8-asset-restore/
├── SKILL.md              # Agent 操作总纲与强约束说明
├── scripts/              # 核心 CLI (t8.py)、各族构建器、自检与辅助工具
├── references/           # 精简实操手册（从零搭建、材质族、绑定、ID 颜色等）
├── docs/                 # 完整技术文档、错误台账 (E-01~E-59) 与资产二进制解析指南
├── assets/               # 运行必需公共资产 (N_2048_g128.png)
└── tools/Au0Dump/        # 可选：用于源对象映射的 CUE4Parse (.NET 10) 只读后端
```

---

## 已知边界与约束

- **默认不降标**：还原角色/装备默认要求完整材质节点与 ID 染色，严禁仅绑定白模或直接用 `_C` 贴图交差。
- **游戏目录只读**：所有导出与中间产物仅落在 `t8_config.json` 配置的 `workdir` 下，绝不写入游戏目录。
- **能力边界**：
  - 面妆预处理（`t8_facepaint*.py`）已移除角色硬编码，但非 `lon` 角色尚未端到端实测；
  - 其余归档工具（如发片外层 `t8_hair_outer.py`、shaderlib 查询与蓝图字节码反编译）不在本精简发布包内。
- 更多排查与已知限制请查阅 `references/setup-from-zero.md` 与 `docs/KNOWN_ISSUES.md`。

*Built with AI assistance for the Tekken 8 modding and asset restoration community.*
