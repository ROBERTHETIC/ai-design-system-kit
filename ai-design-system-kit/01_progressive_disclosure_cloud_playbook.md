# 01 / 渐进式披露与云端发布指南

> 目标：把知识库放到云端，让后续 AI 先拉入口，再按任务逐层读取。

## 1. 云端目录建议

推荐目录名：

```text
AI-Design-System-Kit/
  README.md
  manifest.json
  CONSTITUTION.md
  00_task_intake_and_generation_protocol.md
  01_progressive_disclosure_cloud_playbook.md
  02_design_rules_contract.md
  03_component_decision_matrix.md
  04_figma_execution_protocol.md
  05_audit_and_stability_checklist.md
  06_interview_showcase_story.md
  07_component_source_map_and_search_protocol.md
  08_source_binding_protocol.md
  09_token_json_source_contract.md
  source_binding_template.json
  component_registry_template.json
  token_sources_manifest_template.json
  token_sources_fp8_media_library.json
  design-tokens/
    System Colors 颜色/
    Font 字号/
    Spacing 间距/
    Corner 圆角/
    Line 描边/
  linked_outputs/
    figma_component_layout_system.md
    figma_icon_usage_policy.md
    figma_design_audit_schema.json
```

## 2. 推荐平台

| 平台 | 适合场景 | 用法 |
|---|---|---|
| GitHub | 版本管理、AI 通过 raw URL 拉取 | 建 `docs/ai-design-system-kit`，提交所有 md/json |
| Google Drive | 给设计/产品直接看 | 上传整个文件夹，固定分享链接 |
| 飞书 / Notion | 团队阅读和评论 | Markdown 转页面，json 作为附件 |

当前环境没有可用云端写入连接器，所以本轮只生成 cloud-ready 文件。真正上传时，先上传 `manifest.json`、`README.md`、`CONSTITUTION.md`，再上传 Source Binding、Component Registry 和 Token Manifest。

## 3. 后续 AI 的渐进式读取协议

AI 不应该一次读取所有文档。按这个流程：

1. 读取 `manifest.json`，确认版本、文件清单、任务类型映射。
2. 读取 `README.md`，确认入口说明。
3. 根据任务类型读取最小文件：
   - 新建 UI：`CONSTITUTION` + `00` + `08` + token manifest + `02` + `03` + `07` + `04`
   - 修 UI：`CONSTITUTION` + `08` + token manifest + `02` + `07` + `04` + `05`
   - 审查 UI：`05`
   - 写规范：`00` + `01` + `05`
   - 面试展示：`06`
4. 只要任务涉及 Figma UI，就必须确认 5 类 token family：System Colors、Font、Spacing、Corner、Line。
5. 每次完成后更新 `manifest.json` 的版本、变更说明和新增文件。

## 4. 云端发布步骤

### GitHub

1. 新建或选择一个私有仓库。
2. 创建目录 `docs/ai-design-system-kit/`。
3. 上传本目录所有文件。
4. 上传 5 类 token json 到 `design-tokens/`。
5. 更新 `token_sources_fp8_media_library.json` 里的 cloud URL，保留本地 fallback。
6. 上传 `outputs/figma_component_layout_system.md`、`outputs/figma_icon_usage_policy.md`、`outputs/figma_design_audit_schema.json` 到 `linked_outputs/`。
7. 复制 `manifest.json` 的 raw URL。
8. 给后续 AI 的启动语：

```text
请先读取这个 manifest raw URL，然后按 task_type 进行渐进式披露，不要一次性读取全部文档。
```

### Google Drive

1. 新建文件夹 `AI Design System Kit`。
2. 上传本目录所有文件。
3. 上传 5 类 token json 文件夹：System Colors、Font、Spacing、Corner、Line。
4. 上传 `linked_outputs` 依赖文件。
5. 设置“知道链接的人可查看”。
6. 固定 `README.md` 或 `manifest.json` 为入口。
7. 把 token 文件共享链接写回 `token_sources_fp8_media_library.json`。

### 飞书 / Notion

1. 把每个 Markdown 转成独立页面。
2. 页面标题保留编号，例如 `00 / 需求进入与生成协议`。
3. 建一个入口页链接所有页面。
4. `manifest.json` 作为附件，供 AI 或脚本读取。

## 5. 版本规则

- 文档版本格式：`YYYY-MM-DD.n`。
- Figma 展示页版本跟文档版本同步。
- 每次修复一个真实问题，都要把“原因 + 规则 + 审查方法”写回对应文档。
