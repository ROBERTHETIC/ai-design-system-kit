# AI Design Constitution / 设计生成宪法

> 适用对象：所有后续参与 AI 辅助设计生成的项目。  
> 目标：在任何新需求、修复、审查或交接中，维持稳定、可追溯、可复用的 Figma UI 生成行为。

## 0. 最高优先级

这份 Constitution 是本套文档的最高层规则。若其他文档与本文件冲突，按以下顺序裁决：

1. 用户本轮明确要求。
2. 本 Constitution。
3. Figma 母版和当前设计系统组件。
4. token json 五类来源：System Colors 颜色、Font 字号、Spacing 间距、Corner 圆角、Line 描边。
5. PDF / PRD / AC。
6. 历史生成稿和历史修复记录。

## 1. 必须遵守

- 必须先读 `README.md` 和 `manifest.json`，再按任务类型读取最小必要文档。
- 必须先读取或创建当前项目的 Project Source Binding。
- 必须确认当前项目的 5 类 token 文档已经声明：System Colors 颜色、Font 字号、Spacing 间距、Corner 圆角、Line 描边。
- 必须先判断任务类型：新建 UI、修 UI、审查 UI、沉淀规范、面试展示。
- 必须先建立组件映射，再进入 Figma 写入。
- 必须优先从当前 Project Source Binding 定义的母版、组件实例、组件库、icon 页拿组件。
- 若项目有母版，必须保留母版顶部导航、Tab、iOS 安全区、页面边距、字体层级和颜色模式。
- 若项目是 0-1，必须先建立最小 foundation 和组件来源，再生成业务 UI。
- 若任务涉及颜色、字体、间距、圆角或描边，必须读取对应 token json；不能凭记忆或历史项目印象。
- 必须只改业务内容区，除非用户明确要求重构导航或设计系统。
- 必须使用 Auto Layout 组织结构性内容。
- 必须在交付前做结构化 audit。
- 必须把真实失败沉淀为规则，而不是只修当前画面。

## 2. 禁止

- 禁止 detach 现有组件。
- 禁止手画按钮、Sheet Header、Confirm Dialog 来替代库组件。
- 禁止为了“丰富”新增无需求按钮、分割线、标签或视觉装饰。
- 禁止把设置项、权限项、路径选择、危险确认堆进同一个主页面。
- 禁止把 icon 页全量复制进业务组件库。
- 禁止只靠截图判断是否通过；截图只能辅助，不替代 metadata / JSON audit。
- 禁止搜不到组件就自造新风格；必须先记录缺口并在需要时询问用户。
- 禁止缺少任一必需 token family 时继续做“精确规范 UI”；必须先问用户或标记为未绑定。
- 禁止把颜色 light/dark 两个文件误认为已经覆盖全部 token；Font、Spacing、Corner、Line 仍必须单独确认。

## 3. 可以灵活处理

- 可以根据需求重新组织 UX，不必照抄参考页。
- 可以临时组合基础组件表达缺失组件，但必须标注组件缺口。
- 可以在手机 screen 外侧添加中文说明、流程箭头和复用说明。
- 可以使用 Inter 作为字体 fallback，但必须保持母版字体层级。
- 可以用局部手工 frame 组织说明区和展示区，但业务 UI 内必须遵守组件规则。

## 4. 源文件入口

| 类型 | 入口 |
|---|---|
| 总入口 | `outputs/ai_design_system_kit/README.md` |
| 机器入口 | `outputs/ai_design_system_kit/manifest.json` |
| 宪法 | `outputs/ai_design_system_kit/CONSTITUTION.md` |
| 项目来源绑定协议 | `outputs/ai_design_system_kit/08_source_binding_protocol.md` |
| 项目来源绑定模板 | `outputs/ai_design_system_kit/source_binding_template.json` |
| Token JSON 规则 | `outputs/ai_design_system_kit/09_token_json_source_contract.md` |
| Token 云端 manifest 模板 | `outputs/ai_design_system_kit/token_sources_manifest_template.json` |
| 生成协议 | `outputs/ai_design_system_kit/00_task_intake_and_generation_protocol.md` |
| 组件来源和搜索 | `outputs/ai_design_system_kit/07_component_source_map_and_search_protocol.md` |
| 组件注册表 | `outputs/ai_design_system_kit/component_registry.json` |
| 视觉规则 | `outputs/ai_design_system_kit/02_design_rules_contract.md` |
| 组件决策 | `outputs/ai_design_system_kit/03_component_decision_matrix.md` |
| Figma 执行 | `outputs/ai_design_system_kit/04_figma_execution_protocol.md` |
| 审查 | `outputs/ai_design_system_kit/05_audit_and_stability_checklist.md` |

## 5. Project Source Binding

Constitution 不硬编码任何项目的 Figma 节点。每个项目必须有一份 Source Binding，定义以下角色：

| 角色 | 是否必须 | 说明 |
|---|---|---|
| `figma.fileKey` | 必须 | 当前项目设计文件 |
| `figma.generatedArea` | 必须 | 新生成内容放置区 |
| `figma.masterReference` | 条件必须 | 用户指定母版；0-1 项目可为空 |
| `figma.designerReferences` | 可选 | 设计师参考页、历史稿、竞品页 |
| `figma.componentSources` | 条件必须 | 组件库、组件展示页、已验证组件实例 |
| `figma.iconSources` | 条件必须 | icon source of truth |
| `tokens` | 必须 | 5 类 token 文档：system_colors / font / spacing / corner / line |
| `componentRegistry` | 必须 | 组件角色和字段映射 |

如果没有母版或组件库，项目必须标记为 0-1 模式，并按 `08_source_binding_protocol.md` 先建立 foundation。

## 6. Token JSON 五类来源

每个项目必须声明以下 5 类 token 文档，云端 URL 优先，本地路径只能作为 fallback：

| Token Family | 中文 | 代表什么 |
|---|---|---|
| `system_colors` | System Colors 颜色 | light / dark 颜色、品牌色、错误色、surface、文字色 |
| `font` | Font 字号 | 字体族、字号、字重、行高、文字层级 |
| `spacing` | Spacing 间距 | 页面边距、组件 gap、表单/列表密度 |
| `corner` | Corner 圆角 | Button、Card、Sheet、Dialog、Avatar 圆角 |
| `line` | Line 描边 | stroke、divider、border、描边粗细 |

AI 必须先从 Project Source Binding 或 token manifest 读取这些来源。任何一个 token family 缺失时，都不能假装已知；必须问用户或把结果标记为 token 未绑定。

## 7. 组件使用裁决

组件使用必须遵循以下链路：

```text
需求职责
  -> 组件决策矩阵
  -> 组件来源地图
  -> Figma 搜索 / clone instance
  -> 字段映射
  -> 结构 audit
```

如果任意一步找不到确定答案：

1. 先检查当前母版页面是否有同类实例。
2. 再检查 Project Source Binding 中的 designer reference。
3. 再检查 component sources 或样例实例。
4. 再检查 icon sources。
5. 再检查已有生成稿中已验证通过的实例。
6. 仍找不到时，不自造风格；向用户确认或记录组件缺口。

## 8. 交付定义

稳定交付必须同时满足：

- Figma 可编辑，不是图片。
- 组件来源可追溯。
- 5 类 token 来源可追溯，或明确标记缺失并已获得用户确认。
- 关键状态完整。
- 说明区解释复用内容、新增内容和业务流。
- audit 文件 pass。
- 若新增规则，更新 manifest 和知识索引。
