# 07 / 组件来源地图与搜索协议

> 目标：告诉 AI 去哪里拿组件、怎么搜、每个规则代表什么、搜不到何时问用户，以及组件字段如何映射。

## 1. 读取顺序

接到需要生成或修改 Figma UI 的任务时，AI 必须按顺序读取：

1. `CONSTITUTION.md`
2. `manifest.json`
3. `08_source_binding_protocol.md`
4. 当前项目的 Project Source Binding，例如 `project_binding_fp8_media_library.json`
5. `02_design_rules_contract.md`
6. `03_component_decision_matrix.md`
7. `component_registry.json` 或当前项目 registry
8. 需要进入 Figma 时再读 `04_figma_execution_protocol.md`
9. 交付前读 `05_audit_and_stability_checklist.md`

## 2. 组件来源层级

| 层级 | 来源 | 代表什么 | 什么时候用 |
|---|---|---|---|
| Source 0 | 当前 Project Source Binding | 本项目所有来源角色 | 每个任务开始时 |
| Source 1 | 用户指定母版 | 本次任务最高视觉参考 | reference-based 项目 |
| Source 2 | 当前页面已有实例 | 最可靠的复用对象 | 相同业务或相同组件语境 |
| Source 3 | 设计师参考页 | 设计意图和布局密度 | 对比样式、弹窗、设置页、表单 |
| Source 4 | 同文件组件源 | 可克隆的 component / component set | 需要稳定组件实例时 |
| Source 5 | icon 页 | 全量图标 source of truth | 需要图标时 |
| Source 6 | 已验证生成稿 | 可复用的修复后实例 | 已有 audit pass 的组件组合 |
| Source 7 | 临时组合 | 组件缺口 fallback | 只能在标注缺口后使用 |

## 3. 关键 Figma 位置

关键位置不写死在本协议里，必须从 Project Source Binding 读取：

| Binding 字段 | 用途 |
|---|---|
| `figma.fileKey` | 当前设计文件 |
| `figma.generatedArea` | 新生成内容放置区 |
| `figma.masterReference` | 本次或默认视觉母版 |
| `figma.designerReferences[]` | 设计师参考页 |
| `figma.componentSources[]` | 组件库、组件展示页、已验证组件实例 |
| `figma.iconSources[]` | icon source of truth |
| `figma.auditedGeneratedSources[]` | 已通过 audit 的生成稿 |

FP8 当前项目的绑定在 `project_binding_fp8_media_library.json`。新项目必须复制 `source_binding_template.json` 生成自己的 binding。

## 4. 已知组件源

| 组件 | 优先来源 | 已知 node / set | 用途 |
|---|---|---|---|
| Dialog | 库组件实例 | component set `0:2124`; variant `0:2125`; verified instance `145:13038` | 危险确认、二次确认 |
| Sheet Header | 库组件实例 | component set `0:2694`; variant `0:2695`; verified instances `145:12186`, `145:12570` | 底部弹窗标题栏 |
| Button Group | 库组件实例 | component set `0:2086`; verified nested `I145:13038;454:23164` | Dialog / Footer actions |
| Button | 库组件实例 | component set `0:753`; verified `116:18915`, `136:12161` | 主按钮、取消按钮、footer button |
| Icon | icon page | page `11:5069` | 返回、关闭、搜索、更多、删除、确认、文件夹 |
| Design Kit Showcase | 已验证展示板 | root `154:12274` | 面试展示和规则讲解 |

以上 node 是 FP8 当前绑定下的已知节点，不是通用默认。其他项目必须重新扫描或创建自己的 project-specific registry。

## 5. 搜索协议

### 5.1 搜索前先判断语义

不要先按形状搜索。必须先回答：

- 这个组件承担什么职责？
- 它是页面级、区域级、输入级、动作级、反馈级，还是图标级？
- 它应该放在主页面、Sheet、Dialog、Picker、Popover 还是说明区？

### 5.2 Figma 搜索关键词

| 需求 | 搜索关键词 |
|---|---|
| 顶部导航 | `Navbar`, `General Navbar`, `标题栏`, `导航` |
| Tab | `Tab`, `Tabs`, `Setting Tab`, `Media Library` |
| 按钮 | `Buttons 按钮`, `Button`, `按钮组`, `Primary`, `Cancel` |
| 底部弹窗 | `Sheets 模态弹窗`, `Bottom Sheet`, `Sheet Header` |
| 确认弹窗 | `Dialog 弹窗`, `Confirm`, `Dialog`, `Remove` |
| 列表行 | `列表_子项`, `List Row`, `Row`, `Cell` |
| 表单 | `Text Field`, `Input`, `Form`, `字段` |
| 菜单 | `Menus 菜单_子项`, `Menu`, `Popover`, `More` |
| 图标 | 到 icon 页搜中文语义，如 `图标_关闭`、`图标_删除`、`图标_放大镜-搜索` |

### 5.3 搜索范围顺序

1. 当前任务指定母版 subtree。
2. Project Source Binding 的 `designerReferences[]`。
3. Project Source Binding 的 `auditedGeneratedSources[]`。
4. Project Source Binding 的 `componentSources[]`。
5. Project Source Binding 的 `iconSources[]`。
6. 全文件 component / component set。
7. 如果是 0-1 项目且以上为空，先建立最小组件源，再生成业务页面。

## 6. 搜不到时的处理

### 必须问用户的情况

- 找不到承载关键业务的组件，例如权限用户行、文件夹选择器、角色选择器。
- 找到两个视觉接近但语义不同的组件，且会影响交互。
- token 和组件样式冲突，且无法判断谁是新版本。
- 用户明确要求“不新增视觉风格”，但现有组件无法覆盖需求。

### 可以先临时组合的情况

- 只是说明区展示，不进入真实 app UI。
- 组件缺口不影响核心流程。
- 可以由现有 List Row / Button / Tag / Icon 组合表达，且在说明区标注缺口。

### 组件缺口记录格式

```text
组件缺口：
- 缺失组件：Folder Picker Row
- 已搜索位置：母版、媒体库管理&设置、组件库、icon 页
- 临时方案：List Row + folder icon + subtitle + trailing arrow
- 需要用户确认：是否允许作为临时组合，还是等待正式组件
```

## 7. 字段映射协议

AI 在创建或修改页面前必须生成字段映射表。

### 7.1 通用字段

| 字段 | 含义 | 来源 |
|---|---|---|
| `componentRole` | 组件职责 | 组件决策矩阵 |
| `sourceNodeId` | 克隆或参考的 Figma 节点 | Figma metadata |
| `sourceName` | 组件或实例名称 | Figma metadata |
| `mainComponentSet` | 实例所属 component set | Figma instance |
| `variant` | 当前变体 | componentProperties |
| `textOverrides` | 文案覆盖 | 用户需求 / PDF |
| `iconSemantic` | 图标语义 | icon 策略 |
| `tokenBindings` | 颜色、间距、圆角、字号 | token json / 母版 |
| `states` | Default / Empty / Loading / Error 等 | 用户需求 / AC |
| `auditRule` | 对应审查规则 | audit checklist |

### 7.2 Button 字段

| 字段 | 示例 | 规则 |
|---|---|---|
| `label` | `Send Invite` | 必须单行 |
| `intent` | `primary`, `secondary`, `danger` | 危险操作用 error |
| `height` | `48` | 标准按钮 |
| `radius` | `1000` | 来自圆角 token |
| `usage` | `footer`, `dialog`, `cta` | 决定宽度和位置 |

### 7.3 Sheet 字段

| 字段 | 示例 | 规则 |
|---|---|---|
| `title` | `Invite User` | Header 用 `Sheets 模态弹窗` |
| `bodyType` | `form`, `list`, `picker` | 决定 Body 结构 |
| `footerActions` | `Cancel`, `Send Invite` | 表单类优先双按钮 |
| `height` | `content-fit` | 贴底，不遮挡内容 |

### 7.4 Dialog 字段

| 字段 | 示例 | 规则 |
|---|---|---|
| `title` | `Remove this user?` | 简短明确 |
| `description` | `Mia Chen will lose access...` | 不写长规则 |
| `actions` | `Cancel`, `Remove` | 一个取消，一个危险动作 |
| `overlay` | `black 60%` | 覆盖完整 screen |
| `component` | `Dialog 弹窗/弹窗` | 不手搭 |

### 7.5 List Row 字段

| 字段 | 示例 | 规则 |
|---|---|---|
| `prefix` | avatar / folder icon | 来自组件或 icon 页 |
| `title` | `Mia Chen` | 主信息 |
| `subtitle` | `Can manage library` | 次信息，至少 4px 间距 |
| `trailing` | arrow / tag / more | 只放一个主状态 |
| `interaction` | open / select / menu | 决定是否需要 check |

## 8. 写入前组件映射表模板

```json
{
  "screen": "User Management / Default",
  "master": "媒体库管理&设置",
  "components": [
    {
      "componentRole": "Navbar",
      "sourceName": "reference navbar from master",
      "sourceNodeId": "to be discovered",
      "reuseMode": "clone-instance-or-preserve",
      "fields": { "title": "User Management" },
      "auditRule": "navbar preserved"
    },
    {
      "componentRole": "Button",
      "sourceName": "Buttons 按钮",
      "sourceNodeId": "116:18915",
      "reuseMode": "clone-instance",
      "fields": { "label": "Invite User", "intent": "primary", "usage": "footer" },
      "auditRule": "button label single-line"
    }
  ],
  "unresolvedComponents": []
}
```

## 9. 交付前必须证明

AI 交付时必须能说明：

- 每个关键组件从哪里来。
- 每个新增组合为什么放在那个位置。
- 哪些规则是硬约束，哪些是可灵活处理。
- 哪些组件没找到，是否已经问用户或记录缺口。
- audit 如何证明没有重叠、换行、错用组件或隐藏变体暴露。
