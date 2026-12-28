# 贡献指南

感谢你参与 YITA4robot 的项目。本组织围绕 YITA 硬件平台与机器人软件栈的集成展开，因此贡献内容通常同时涉及**硬件参数**、**机器人模型**和**训练/部署配置**。请先阅读下面的约定。

## 开始之前

1. 先搜索已有的 Issue 和 Pull Request，避免重复。
2. 较大的改动（新增机型、修改执行器参数、更换闭链机构）请先开 Issue 讨论，达成一致后再动手。
3. 涉及机器人模型的改动，请附上验证命令与输出。

## 分支与提交

- 从 `main` 切出功能分支：`feat/<主题>`、`fix/<主题>`、`model/<机器人>-<版本>`、`docs/<主题>`。
- 提交信息使用 Conventional Commits（如 `feat(control): ...`、`docs: ...`、`fix(yita_alita/v101): ...`），
  祈使句、主题行约 72 字符以内；正文说明**改了什么**和**为什么**。各仓库根目录有 `.gitmessage` 时以它为准。
- 一个提交只做一件事，不要把格式化与逻辑改动混在一起。
- 各仓库的 `AGENTS.md` 记录了该仓库的目录边界、Docker/本地约定和必跑校验；提交前请先阅读。

## 机器人模型改动

以 `YITA-robot` 为例，机器人模型（MJCF / URDF / `model.yaml`）修改时请遵守：

- 模型按机型族和版本放在 `yita_alita/vNNN/`（新版本需同时登记到 `yita_alita/model.yaml` 的 `versions` / `latest`）。
  对已有版本目录的物理或结构修改要在 `yita_alita/CHANGELOG.md`（`[Unreleased]`）写明原因和实测数值。
- 物理、质量、DOF、入口 MJCF 或格式变化时同步更新 `<version>/model.yaml`；只有关节名、限位、PD 增益或执行器身份
  变化时才修改 `meta/*.yaml`（位置限位优先用 `scripts/sync_position_limits.py --apply` 从 MJCF 同步，不手改）。
- 执行器参数（力矩上限、减速比、转子惯量、armature、`kp`/`kd`）必须能追溯到 YITA 硬件资料或实测标定。
- 由 `build_mjcf.py` 生成的 MJCF 模块不要手改，改生成器或 `config/*.yaml` 后重新生成。
- 提交前在 `YITA-robot` 根目录运行模型校验脚本（参数是 `model.yaml` 路径或 `--all`），并在 PR 中贴出结果：

```bash
uv run python scripts/validate_model.py yita_alita/v100/model.yaml
uv run python scripts/validate_model.py --all
uv run python scripts/check_metadata_consistency.py
uv run python scripts/parallel_check.py --samples 5 --dynamics   # 含并联闭链的机型（默认 yita_alita v101）
```

- 网格文件走 Git LFS，不要直接提交大体积二进制；DVC 管理的语料不要直接 `git add`。

## 数据与权重

运动数据、检查点等大文件通过 DVC 或对象存储管理，仓库中只提交指针与元数据。**不要**把数据集、模型权重、机器人实拍素材直接提交到 Git。

## Pull Request

- 描述改动范围、影响机型/仓库、验证方式。
- 关联相关 Issue（`Closes #123`）。
- 保持 PR 聚焦，一个 PR 只解决一个问题。
- 提交前确认没有密钥、内网地址、个人隐私数据。

## 安全

发现安全漏洞请勿公开提交 Issue，按 [SECURITY.md](SECURITY.md) 的流程私密报告。
