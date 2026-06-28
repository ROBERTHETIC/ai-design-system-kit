# AI Design System Kit / 入口索引

> 用途：给后续 AI、设计师和面试展示使用。  
> 原则：先读入口，再按任务读取最小必要文档；不要一次性读取所有历史资料。

## GitHub 入口

推荐仓库名：`ai-design-system-kit`

给后续 Codex 使用时，优先提供这个入口：

```text
https://raw.githubusercontent.com/{owner}/ai-design-system-kit/main/manifest.json
```

如果仓库是 private，需要先确认 Codex 的 GitHub 连接器有读取权限。Codex 读取时必须先读 `manifest.json`，再按 `task_type` 读取对应文件，不要全量读取整个仓库。

## 读取顺序

| 层级 | 什么时候读 | 文件 |
|---|---|---|
| L0 | 新任务进入、上下文丢失、换 AI 接手 | `CONSTITUTION.md` + `00_task_intake_and_generation_protocol.md` |
| L0.5 | 绑定当前项目来源 | `08_source_binding_protocol.md` + 当前项目 binding |
| L0.6 | 绑定 5 类 token JSON | `09_token_json_source_contract.md` + 当前项目 token manifest |
| L1 | 准备生成或修改 Figma UI | `02_design_rules_contract.md` |
| L2 | 判断组件应该放在哪里 | `03_component_decision_matrix.md` |
| L2.5 | 需要找组件、图标、字段映射 | `07_component_source_map_and_search_protocol.md` + `component_registry.json` |
| L3 | 需要实际进入 Figma 修改 | `04_figma_execution_protocol.md` |
| L4 | 交付前检查质量 | `05_audit_and_stability_checklist.md` |
| L5 | 要发布到云端或给别人接手 | `01_progressive_disclosure_cloud_playbook.md` |
| Show | 面试或复盘展示 | `06_interview_showcase_story.md` |

## 当前项目绑定

- 当前 FP8 项目绑定：`project_binding_fp8_media_library.json`
- 当前 FP8 token manifest：`token_sources_fp8_media_library.json`
- 0-1 或新项目请复制：`source_binding_template.json`
- 新项目 token 来源请复制：`token_sources_manifest_template.json`
- 不要把 FP8 的 node id 当成通用默认；每个项目都要先生成或读取自己的 Source Binding。
- 组件和布局总规范：`project-notes/figma_component_layout_system.md`
- 图标策略：`project-notes/figma_icon_usage_policy.md`
- 机器审查契约：`project-notes/figma_design_audit_schema.json`
- GitHub 内 token 根目录：`design-tokens/`
- GitHub 内配套沉淀：`project-notes/`

## 对后续 AI 的最低要求

1. 先读 `CONSTITUTION.md`，它是最高层规则。
2. 先判断任务类型：新建 UI、修 UI、审查 UI、沉淀规范、做展示。
3. 先读取或创建当前项目的 Source Binding。
4. 先确认 5 类 token 文档：System Colors、Font、Spacing、Corner、Line。
5. 先读 L0，再只读当前任务需要的下一层文档。
6. 生成 UI 前必须建立组件映射：页面结构、业务区、组件来源、token 来源、状态覆盖。
7. 找组件必须按 `07_component_source_map_and_search_protocol.md` 和 `component_registry.json`。
8. 搜不到关键组件时，必须向用户确认或记录组件缺口。
9. 不照抄旧页面，也不自造视觉风格；先设计体验，再用组件系统组合。
10. Figma 修改后必须输出结构审查结果，至少覆盖组件来源、按钮文字、弹窗结构、token、重叠和隐藏变体。
