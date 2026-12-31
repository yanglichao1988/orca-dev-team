# 项目注册入口

[注册表](projects.json)映射项目 ID、Orca Repo UUID、路径和 QMD Collection。在团队目录执行，`project` 取本机已接入的项目 ID。空白包先按[新机配置](AI_INSTALL.md#生成新机配置)选仓。

```sh
python3 scripts/project_registry.py "$project" --document MODULES.md
```

带 `--document` 返回可用作 Task `context` 的集合引用，省略则只定位项目。

本机已登记项目（2026-12-30）：

| 项目 ID | 仓库路径 | 基线分支 | Orca Repo UUID |
| --- | --- | --- | --- |
| `assess-backend` | `/Users/yanglichao/project/assess_backend` | `master` | `8a5eba7a-4b9f-4faf-bbd2-71ec01b587e2` |
| `assess-front` | `/Users/yanglichao/project/assess_front` | `master` | `95f0c82e-a586-4e60-8b64-f883ce001a48` |
| `assess-mcp-gateway` | `/Users/yanglichao/assess-mcp-gateway-master` | `master` | `57cd82d0-35f7-42a7-b3af-bd1f01b1474e` |

当前授权：Analyst、Verifier 只读（`local`）；未开放 Executor 写入；合并、推送与生产发布未授权。模型统一 Codex `gpt-6.2-sol` / `medium`。

- 按 Repo UUID 查 [Harness](policies/harness.json) 和 [QMD](policies/qmd.json)。派单受策略及 Task 授权约束。[知识维护](workflows/knowledge-maintenance.md)限登记稳定 ref、基线和文档。
- 业务、架构、模块有疑点才查项目 QMD，无法访问时用获授权的文件引用。技术版本和验证命令查锁定 ref 的 POM、`package.json`、README 及仓规。
- 未指定来源分支时，按仓库的 `default_baseline_branch` 取已核实的当前提交。[合并目标](workflows/delivery.md)另行确认。
