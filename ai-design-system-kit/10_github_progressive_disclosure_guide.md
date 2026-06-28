# 10 / GitHub 渐进式读取指南

> 目标：把 AI Design System Kit 放到 GitHub 后，让下次 Codex 只读取入口和必要文件，而不是一次性读完整仓库。

## 1. 是否困难

不困难，但要满足一个前提：Codex 必须能访问 GitHub 内容。

| GitHub 类型 | Codex 读取方式 | 风险 |
|---|---|---|
| Public repo | 直接读取 raw URL 或 clone | 最稳定 |
| Private repo + GitHub connector / 授权 | 通过 connector 或已认证 git 读取 | 需要提前授权 |
| Private repo 无授权 | 不能直接读取 | 需要用户上传 zip、复制 raw 内容，或本地 clone |
| 网络受限环境 | 不能远程拉取 | 需要把 repo 放到本地 workspace |

## 2. 推荐仓库结构

```text
ai-design-system-kit/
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
  10_github_progressive_disclosure_guide.md
  source_binding_template.json
  component_registry_template.json
  token_sources_manifest_template.json
  projects/
    fp8_media_library/
      project_binding.json
      component_registry.json
      token_sources.json
  design-tokens/
    fp8_media_library/
      System Colors 颜色/
      Font 字号/
      Spacing 间距/
      Corner 圆角/
      Line 描边/
```

## 3. 下次给 Codex 的启动语

公开仓库：

```text
请读取这个 manifest raw URL，并严格按渐进式披露执行：
<manifest_raw_url>

规则：
1. 先读 manifest、README、CONSTITUTION。
2. 不要一次性读取整个仓库。
3. 根据 task_type 只读取 manifest 里列出的必要文件。
4. 进入 Figma 前，必须读取项目 Source Binding、Component Registry、Token Sources。
5. 如果缺少任何 token family 或核心组件来源，先问我，不要凭记忆生成。
```

私有仓库：

```text
这个知识库在私有 GitHub 仓库。请优先使用 GitHub connector 或当前 workspace 里的本地 clone。
入口文件是 ai-design-system-kit/manifest.json。
如果你无法访问仓库，请告诉我缺少 GitHub 授权，不要改用记忆生成。
```

## 4. Manifest 必须包含

```json
{
  "entrypoint": "README.md",
  "constitution": "CONSTITUTION.md",
  "projectSourceBinding": {
    "protocol": "08_source_binding_protocol.md",
    "template": "source_binding_template.json"
  },
  "tokenSourceContract": {
    "file": "09_token_json_source_contract.md",
    "requiredFamilies": ["system_colors", "font", "spacing", "corner", "line"]
  },
  "readByTaskType": {
    "new_ui": ["CONSTITUTION.md", "08_source_binding_protocol.md", "09_token_json_source_contract.md"],
    "repair_ui": ["CONSTITUTION.md", "08_source_binding_protocol.md", "09_token_json_source_contract.md"],
    "audit_ui": ["05_audit_and_stability_checklist.md"]
  }
}
```

## 5. Codex 渐进式披露是否可行

可行。关键不是 Codex 自动“知道少读”，而是 manifest 和启动语要强制它少读：

1. 先读入口。
2. 根据 `task_type` 读下一层。
3. 需要组件时读 component registry。
4. 需要 token 时读 token source manifest。
5. 需要业务时读 project binding / PRD / PDF 摘要。
6. 每一步读完再决定下一步。

## 6. 不要这样做

- 不要只给仓库首页 URL，然后说“你自己看一下”。
- 不要让 Codex 一次读取全部 Markdown。
- 不要把项目绑定写死在 Constitution 里。
- 不要把本地 token 路径当作长期云端路径。
- 不要在缺 GitHub 权限时让 AI 凭记忆继续。

