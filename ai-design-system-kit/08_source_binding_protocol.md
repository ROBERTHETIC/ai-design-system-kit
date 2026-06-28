# 08 / Project Source Binding 协议

> 目标：把“通用规则”和“当前项目具体 Figma 节点”分开。  
> 任何项目开始前，AI 必须先建立或读取 Project Source Binding，再决定组件从哪里拿。

## 1. 为什么需要 Source Binding

不同项目的起点不同：

- 有些项目有完整母版页。
- 有些项目只有 token 和 icon。
- 有些项目是从 0-1 做新产品，没有现成参考页。
- 有些项目有多个设计系统或多个 Figma 文件。

因此，Constitution 不能硬编码某个项目的节点。它只定义“必须有哪些来源角色”。每个项目用 Source Binding 填入这些角色对应的实际文件、页面、节点或缺口。

## 2. Source Binding 的职责

Source Binding 回答这些问题：

| 问题 | 字段 |
|---|---|
| 本项目 Figma 文件在哪里？ | `figma.fileKey` |
| 新生成内容放在哪里？ | `figma.generatedArea` |
| 有无母版？ | `figma.masterReference` |
| 设计师参考页在哪里？ | `figma.designerReferences` |
| 组件库在哪里？ | `figma.componentSources` |
| icon 来源在哪里？ | `figma.iconSources` |
| 5 类 token 来源在哪里？ | `tokenManifest` + `tokens` |
| 是否 0-1 项目？ | `projectMode` |
| 搜不到组件时怎么办？ | `fallbackPolicy` |

## 3. 项目模式

| 模式 | 使用条件 | AI 行为 |
|---|---|---|
| `reference_based` | 用户给了明确母版或参考页 | 保留母版结构，业务区重组 |
| `component_library_based` | 有组件库但无具体母版 | 用组件库组合页面，先建立页面 shell |
| `token_based_zero_to_one` | 只有 token / 品牌 / 需求 | 先建立最小设计系统，再生成页面 |
| `exploratory_zero_to_one` | 什么都不完整 | 先问用户确认风格方向和组件范围 |

## 4. 必填字段

```json
{
  "projectId": "string",
  "projectMode": "reference_based | component_library_based | token_based_zero_to_one | exploratory_zero_to_one",
  "figma": {
    "fileKey": "string",
    "generatedArea": { "name": "string", "nodeId": "string | null", "required": true },
    "masterReference": { "name": "string | null", "nodeId": "string | null", "required": false },
    "designerReferences": [],
    "componentSources": [],
    "iconSources": []
  },
  "tokens": {
    "system_colors": [],
    "font": [],
    "spacing": [],
    "corner": [],
    "line": []
  },
  "fallbackPolicy": {
    "askUserWhenMissingCoreComponent": true,
    "allowTemporaryComposition": true,
    "requiresGapNote": true
  }
}
```

## 5. 0-1 项目的处理

如果没有母版，AI 不能假装有母版。必须先写：

```json
{
  "projectMode": "token_based_zero_to_one",
  "figma": {
    "masterReference": null,
    "componentSources": [],
    "iconSources": []
  },
  "knownGaps": [
    "No reference page",
    "No verified component library"
  ]
}
```

然后按以下顺序工作：

1. 从 5 类 token 建立 foundation：System Colors、Font、Spacing、Corner、Line。
2. 建立最小组件集：Button、Input、List Row、Sheet、Dialog、Icon policy。
3. 生成页面 shell。
4. 生成业务状态。
5. 审查并把新组件写入项目 registry。

如果连 token 也没有，必须先问用户确认品牌、平台、风格方向和基础组件范围。

## 5.1 Token Source Binding

每个项目必须绑定 5 类 token 文档：

| 字段 | 对应文档 |
|---|---|
| `tokens.system_colors` | System Colors 颜色，可含 light/dark mode 文件 |
| `tokens.font` | Font 字号 |
| `tokens.spacing` | Spacing 间距 |
| `tokens.corner` | Corner 圆角 |
| `tokens.line` | Line 描边 |

推荐同时提供 `tokenManifest` 字段，指向一份云端或本地 token manifest：

```json
{
  "tokenManifest": {
    "source": "token_sources_fp8_media_library.json",
    "cloudSource": null,
    "requiredFamilies": ["system_colors", "font", "spacing", "corner", "line"]
  }
}
```

若任一 token family 缺失，AI 必须问用户，不能用历史记忆替代。

## 6. 参考型项目的处理

如果有母版，AI 必须写清：

- 哪个节点是视觉母版。
- 哪些结构必须保留。
- 哪些区域允许重组。
- 哪些组件直接从母版 clone。
- 哪些组件从组件库或 icon 页拿。

## 7. Binding 文件命名

推荐：

```text
project_binding_<project_slug>.json
```

示例：

- `project_binding_fp8_media_library.json`
- `project_binding_user_management.json`
- `project_binding_zero_to_one_template.json`

## 8. 与 Registry 的关系

- Source Binding 说明“本项目有哪些来源”。
- Component Registry 说明“组件角色如何映射到具体来源”。

一个通用 registry 可以定义 Button、Dialog、Sheet 的字段规则；一个项目 binding 则告诉 AI 当前项目里 Button、Dialog、Sheet 实际在哪里。
