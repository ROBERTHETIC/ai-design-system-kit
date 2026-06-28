# Figma 组件与布局调用系统

> 目的：允许 AI 按需求重新组织体验，但必须使用稳定的组件语法、布局分组和审查规则。  
> 适用：媒体库、设置、账号、权限、表单、列表、弹窗、选择器等移动端业务 UI。

## 1. 核心原则

- 不是照抄参考页，而是先理解需求，再用参考组件重新组合。
- 组件不是“整页模板”，而是设计语法：导航、Tab、Sheet、Row、Button、Picker、Dialog 各自承担固定职责。
- 手机 UI 内只放用户真实操作的内容；业务解释、AC、跳转说明放在屏幕外侧。
- 先决定“这个需求应该出现在哪里”，再拿组件：主页、设置页、底部弹窗、选择页、菜单、确认弹窗、权限弹窗。
- 可以新增页面组合，但不自造视觉风格；颜色、圆角、按钮、字体、行高、密度必须来自参考页或 token。
- 缺组件时，不硬画。先在说明区标注“需要补组件/状态”，再等设计系统补齐。

Figma 画布落点：

- `103:11218`：`AI Design System / Components 原样组件库`
- `88:22039`：`Generated / AI Component Usage Guide / 组件调用规范`
- `99:11218`：`Component Instance Gallery / 组件实例索引`
- `88:22039` 现已标记为 legacy，不作为组件库来源。
- `11:5069`：`icon` 页，作为全量图标 source of truth。
- `108:12847`：`Icon Policy / 图标统一规则`，说明如何从 icon 页调用图标。
- 原样组件库审查：`outputs/figma_flat_design_system_audit.json`
- 审查结果：`outputs/figma_component_usage_guide_audit.json`
- 图标调用策略：`outputs/figma_icon_usage_policy.md`

## 1.1. 新需求的工作顺序

1. 把需求拆成页面职责：浏览、创建、编辑、选择、设置、权限、危险确认、异常反馈。
2. 给每个职责选择承载位置：主页、设置页、底部弹窗、全屏选择器、Popover、Confirm。
3. 建组件映射：每个职责只拿对应组件，不为了覆盖需求把所有东西堆进一个 screen。
4. 设计体验流程：决定用户从哪里进入、在哪里确认、哪里返回、异常在哪里出现。
5. 再开始画 Figma：先放 shell，再放业务内容，再放状态和说明。
6. 最后跑 JSON 审查：组件、布局、token、字体、重叠、状态覆盖。

## 2. 需求落点判断

| 需求类型 | 应放位置 | 应用组件 | 不应该做 |
|---|---|---|---|
| 内容浏览、媒体列表、空内容 | 主页面 Body | Navbar、Tab、列表/卡片、空状态 CTA | 把设置项塞进内容流 |
| 创建/编辑实体 | 底部弹窗 | Bottom Sheet、Text Field、Picker Entry、Footer Buttons | 在主页面直接展开复杂表单 |
| 选择语言/路径/选项 | Picker 页或底部弹窗 | Picker List、Radio/Check、Confirm | 在表单里堆满所有候选项 |
| 更多操作 | Popover Menu | Menus 菜单_子项、二级菜单 | 自造悬浮按钮组 |
| 危险操作确认 | Confirm Dialog/Sheet | Confirm Modal、Danger Button、Cancel | 只用 Toast 代替确认 |
| 设置项管理 | Setting 页 | Setting Tabs、Grouped Table Header、List Row、Tag | 放到主页菜单里混杂 |
| 权限共享 | Permission Sheet/Page | User Row、Checkbox、Select All、Footer Buttons | 和视频来源/路径编辑混在一个弹窗 |
| 状态提示 | 当前页面的状态区或行内 Tag | Tag、Toast、Progress、Banner（若设计系统已有） | 临时画高饱和色 Banner |
| 业务规则说明 | 屏幕外侧说明区 | Text note / documentation panel | 放进手机界面 |

## 3. 组件放置说明

| 组件 | 放在哪里 | 用途 | 关键约束 |
|---|---|---|---|
| General Navbar 标题栏 | 每个手机 screen 顶部 | 返回、标题、右侧动作入口 | 不改高度和安全区，不手画返回/关闭 |
| Home Indicator | 每个手机 screen 底部 | iOS 安全区 | 保留原组件实例 |
| Top Tab / Setting Tab | Navbar 下或 Setting 内容顶部 | 页面内一级切换 | 激活色使用 token，不新增奇怪下划线 |
| Search Bar | 内容列表或 Picker 顶部 | 搜索媒体库/路径 | 只放在可搜索列表，不放在确认弹窗 |
| Grouped Table Header | 设置页和表单分组上方 | 分组标题 | 宽度和左右留白跟参考页 |
| Text fields 输入框 | 表单弹窗 Body | 名称、语言入口、路径入口 | 标签、输入框、计数器保持组件内部结构 |
| 列表_子项 | Setting / Picker / Permission | 路径、设置项、用户行 | 行内用 prefix / content / trailing 三段 |
| Menus 菜单_子项 | 更多菜单 | Edit、Scan、Remove 等操作 | 菜单项 44px 左右；危险项用既有 red token |
| Button Container / Buttons | Sheet/Footer/Dialog | Confirm、Cancel、Save、Create | 高度 48，radius 1000，标准按钮不描边 |
| 选择框 / 单选 | Permission、Video Source、Picker | 勾选、单选 | 不手画勾选图标，优先复用图标/组件 |
| Icon 图标 | 控件内部或状态位置 | 返回、关闭、添加、删除、搜索、筛选、更多、状态 | 全量来源是 `icon / 11:5069`；组件库只放代表样例，不重复维护全套 icon |
| Tag 标签 | 列表行尾、状态旁 | Shared、Inaccessible、Owner 等短状态 | Tag 不替代正文；右侧预留宽度 |
| Confirm Modal | 删除、不可逆操作 | 二次确认 | 内容简短，按钮明确主次 |
| Bottom Sheet | 创建、编辑、视频来源、共享管理 | 表单或配置 | Header / Body / Footer 三段 |

选项行补充：

- 只有当用户需要当前已选、多选或单选反馈时，才展示勾选、单选圆点或选择框。
- 普通角色说明、权限说明、只读信息列表不默认加勾，避免让用户误以为可以选择或已经选中。

## 4. 布局分组规范

### 手机 Screen

每个手机页面最外层：

```text
Screen / 业务名
  Shell
    Navbar
    Optional Tabs
    Body
    Home Indicator
  Optional Overlay
```

- 新建组合用 Frame，不用 Group；Group 只保留 clone 参考页时的原结构。
- Screen 固定 375 宽；高度跟参考页，通常 812 或 913。
- Body 可以重组，但 Navbar、Tab、Home Indicator 不重画。

### Bottom Sheet

```text
Bottom Sheet / 功能名
  Header / Sheets 模态弹窗
  Body
    Form Group / List Group
  Footer
    Button Container
```

- Header 优先使用库组件实例 `Sheets 模态弹窗`，不要手画标题和关闭按钮。
- Header 和 Footer 是结构段，不让内容漂到外面。
- 表单字段按 label -> field -> helper/error 的顺序。
- 按钮区只放动作按钮，不放解释文案。
- 底部弹窗必须贴底：`sheet.y + sheet.height = screen.height`。
- Sheet 只使用顶部圆角：左上/右上 24，左下/右下 0。
- Sheet 内容边距使用 24；Footer 内按钮高 48，圆角 1000，标准按钮不描边。
- 全屏 Sheet/Dialog 遮罩覆盖 375 x 812；Popover/Menu 遮罩不覆盖顶部导航，按参考页从内容区开始。
- 表单类 Sheet 有确认/保存动作时，Footer 优先使用双按钮并排：Cancel 151 x 48，主操作 164 x 48，左右边距 24，间距 12，Footer 高 72。
- 单个全宽按钮只用于唯一动作、添加条目、不可拆分动作或参考页明确如此时；不要把所有 Sheet 默认做成一个全宽大按钮。

### Confirm Dialog

```text
Confirm Dialog / 功能名
  Instance / Dialog 弹窗
    Title
    Body
    Actions / Buttons 按钮组
```

- 确认弹窗优先使用库组件实例 `Dialog 弹窗/弹窗`，不要手搭遮罩和白色内容卡片。
- Dialog 实例必须覆盖完整手机 screen：375 x 812，`x=0`、`y=0`；如果父级是 Auto Layout，实例需要设为 absolute 后再定位。
- Dialog 内按钮组优先使用库组件 `Buttons 按钮/按钮组`，只保留业务需要的两个动作。
- 居中确认弹窗圆角使用 16。
- 内容边距使用 24；标题、正文、按钮组按垂直 Auto Layout 组织。
- Actions 内按钮高 48，圆角 1000，标准按钮不描边。
- 危险确认只保留一个危险主动作和一个取消动作，不新增解释性按钮。
- 简短危险确认弹窗优先使用紧凑尺寸：311 x 188；按钮区 y=116，两个按钮各 124 x 48，间距 15。
- 确认弹窗不要默认加大图标区；只有参考组件或业务场景需要强状态提示时才放 icon。
- 组件内部的 `选择器`、`分页器`、未使用第三按钮等隐藏变体不能在当前状态有效可见。
- 审查弹窗时必须按“自身及祖先都 visible=true”统计可见文字，不能只看 Text 节点自身的 visible。

### Button

```text
Button
  Label
  Optional Icon
```

- 按钮文字必须单行显示；Label 优先用 `WIDTH_AND_HEIGHT`，不要把多词按钮压成窄文本框。
- 标准按钮高 48，圆角 1000，描边 0。
- 组件自带倒计时或辅助文本时，业务没有明确需要必须隐藏，避免挤压主 Label。
- Footer CTA 主按钮在 375 页面中使用 x=16、宽 343。
- 主页面底部 CTA 不放在普通 Body 流末尾；应放入独立 Footer CTA 区，避免内容少时悬在页面中部。
- 组件实例内部文字命名可能是 `Label`、`Button Text` 或 `Button`；审查按钮文案时必须按“可见文本”检查，不只检查固定层名。

### Form Group

```text
Form Group / 字段组
  Field Block
    Label
    Text Field
    Optional Helper/Error
```

- 标签到输入框保持紧凑，字段组之间保持清晰分隔。
- 错误信息属于 Field Block，不应压到下一个字段。
- 字数计数、箭头、前缀图标优先用 Text Field 组件已有结构。

### List Row

```text
List Row
  Prefix Icon / Avatar
  Content Stack
    Title
    Subtitle / Meta
  Trailing
    Tag / Check / Arrow / More
```

- Trailing 只放一个主状态，避免 tag、check、arrow 同时抢空间。
- 两行文字至少保留 4px 视觉间距。
- 长状态文案用短 tag，例如 `Inaccessible`，不要压标题。

### Avatar

```text
Avatar
  Initials Text
```

- 头像容器固定 36 x 36，圆角 18。
- 字母缩写文本框必须与头像同尺寸：36 x 36，x=0，y=0。
- 字母缩写必须水平/垂直居中；不要用 32 x 16 文本框顶对齐。
- 头像 initials 可不用 Auto Layout，优先使用固定文本框居中，避免一行文字偏上或偏左。
- 字体缺失时统一回退到 Inter，字重按 Regular / Medium / Semi Bold / Bold。

### Menu

```text
Popover Menu
  Menu Item
  Menu Item with Submenu
  Danger Item
```

- 主页面菜单只放与当前内容直接相关的动作。
- 设置页菜单可放配置入口。
- 二级菜单只用于 Scan 这类明确分支，不新增复杂树。

### Icon

```text
Icon Source
  icon page / 11:5069
  Search by semantic name
  Clone or swap instance
```

- 图标页是唯一来源；组件库 `08 Icon Rules` 只保留代表样例。
- 新需求先按语义找 icon，不按形状凑近似图标。
- 图标尺寸跟随所在组件：顶部导航 24px，列表 20/24px，chip 16/20px，海报状态 14/16px。
- 不手画 SVG、不改变线宽、不 detach、不把 icon 页全量复制到业务组件库。

## 5. 字体规范

- 优先读取参考页真实字体。
- 如果无法读取或字体不可用，使用 Inter。
- Inter 字重使用 Figma 可用命名：`Regular`、`Medium`、`Semi Bold`、`Bold`。
- 不使用负 letter spacing。
- 紧凑面板、列表、弹窗内不要用 hero 字号。
- 当前字号 JSON `Font 字号/ds.tokens.json` 只提供字号变量，不提供字体 family；因此字体缺失时直接用 Inter，不再临时猜字体。

已核对字号 token：

| Token | 值 |
|---|---:|
| `caption1` | 10 |
| `caption 2` | 12 |
| `body` | 14 |
| `title1` | 16 |
| `title2` | 18 |
| `display` | 20 |
| `display 2` | 28 |

建议层级：

| 场景 | 字号 token | 字重 | 行高 |
|---|---:|---|---:|
| 页面标题 | `title1` / `title2` | Semi Bold | 22-24 |
| 弹窗标题 | `title1` | Semi Bold | 22-24 |
| 行标题 | `body` | Semi Bold / Medium | 19-22 |
| 行副标题 | `caption 2` | Regular | 16-18 |
| 表单 Label | `caption 2` | Regular / Medium | 16-18 |
| 按钮文字 | `body` | Semi Bold | 20 |
| 说明面板 | `caption 2` / `body` | Regular | 18-20 |

## 5.1. 已核对 Token 硬规则

来源：

- `Corner 圆角/eufy.tokens.json`
- `Spacing 间距/eufy.tokens.json`
- `Line 描边/eufy.tokens.json`
- `System Colors 颜色/eufy_light.tokens.json`
- `System Colors 颜色/eufy_dark.tokens.json`

| 类型 | Token | 已核对值 | 用法 |
|---|---|---:|---|
| 按钮圆角 | `按钮_btn_radius -> ref.radius.max` | 1000 | 标准按钮胶囊圆角 |
| Sheet 圆角 | `模态弹窗_sheet_radius -> ref.radius.xxl` | 24 | 底部弹窗顶部圆角 |
| Dialog 圆角 | `弹窗_dialog_radius -> ref.radius.l` | 16 | 居中确认弹窗 |
| Input 圆角 | `输入框_input_radius -> ref.radius.l` | 16 | 输入框容器 |
| 按钮描边 | `按钮_btn_line -> ref.line.min` | 0 | 标准按钮不描边 |
| 组件最小高 | `min_height.m` | 48 | Button / Menu / Toast |
| List 最小高 | `min_height.l` | 56 | 列表行起点 |
| 按钮文字水平 padding | `padding.l` | 16 | 按钮文本左右 |
| 按钮组 gap | `padding.m` | 12 | 按钮之间、按钮组顶部 |
| 弹窗内容 padding | `padding.xl` | 24 | Sheet / Dialog 内容边距 |
| Light brand | `ref.brand.100` | `#005D8E` | 亮色主按钮、品牌强调 |
| Dark brand | `ref.brand.100` | `#008CD6` | 暗色主按钮、品牌强调 |
| Light danger | `ref.red.L70` | `#F05049` | 亮色危险动作 |
| Dark danger | `ref.red.D86` | `#DB5953` | 暗色危险动作 |

## 6. 允许自主设计的范围

AI 可以自主做：

- 页面顺序、流程编排、状态覆盖矩阵。
- 哪些 screen 展示默认态、哪些展示异常态。
- 右侧说明面板、流程标注、需求映射。
- 在已有组件基础上组合新的页面结构。

AI 不应自主做：

- 自造按钮样式、临时 Banner、临时 Tag 色。
- 在手机 UI 内添加业务解释。
- 为了覆盖需求把多个不同职责放进同一个弹窗。
- detach 组件后手改内部结构。
- 用截图感觉替代结构审查。

## 7. JSON 审查规范

审查优先看结构化 JSON，不依赖截图。

### 必查字段

```json
{
  "screenCount": 0,
  "screenOverlaps": [],
  "componentInstances": 0,
  "detachedOrManualControls": [],
  "v4LeakOrTempLayer": [],
  "phoneInternalAnnotations": [],
  "hardcodedUnexpectedColors": [],
  "buttonAudit": {
    "badRadius": [],
    "badHeight": [],
    "badStroke": [],
    "overflowLabels": [],
    "visibleUnexpectedAuxText": []
  },
  "layoutGroups": {
    "missingShell": [],
    "missingBody": [],
    "badSheetStructure": [],
    "badRowStructure": [],
    "badOverlayScope": [],
    "badFooterCtaPlacement": [],
    "badModalButtonLayout": []
  },
  "textAudit": {
    "overlaps": [],
    "tooTightTwoLineText": [],
    "badAvatarInitials": [],
    "fontFallbackUsed": []
  }
}
```

### 失败条件

- `screenOverlaps` 非空。
- 手机 screen 内出现 `State /`, `Repair /`, `Banner /`, `Layout note`, `Ready for Review` 等临时层。
- 组件实例数明显偏低，说明大量手画。
- 按钮不是 48 高或 radius 1000，或标准按钮带描边。
- 按钮 Label 换行，或按钮里露出未使用的倒计时/辅助文本。
- 手机 UI 内出现 AC、需求说明、长段解释文字。
- 使用 token 外颜色作为主视觉。
- Sheet 没有 Header / Body / Footer 分层。
- Row 没有 prefix / content / trailing 逻辑。
- Avatar initials 没有使用 36 x 36 文本框居中。
- Bottom Sheet 没有贴底，或底部圆角没有清零。
- Popover/Menu 遮罩覆盖顶部导航区域。
- 底部 CTA 按钮放在 Body 普通流里，导致内容少时位置悬空。
- 普通信息/角色选项行无明确选择任务却展示勾选或单选图标。
- 表单类 Sheet 明明需要取消和确认，却只放一个全宽主按钮，导致操作区臃肿。
- 简短确认弹窗高度过大、按钮区位置过低，或按钮宽度没有按参考页收紧。

## 8. 新项目进入流程

1. 读需求，列出页面职责，而不是先画页面。
2. 找参考页中相同职责的 screen / component。
3. 建组件映射表：需求 -> 页面位置 -> 组件。
4. 只在组件体系内组合新 layout。
5. 缺组件时标注缺口，不硬画。
6. 跑 JSON 审查。
7. 必要时再截图做辅助视觉检查。

## 9. 对媒体库项目的稳定结论

- 主页：只承载内容浏览、空状态、主菜单、扫描入口。
- 创建/编辑：只承载 Name、Language、Folder。
- 路径选择：只承载路径列表和选择。
- 设置页：承载 Library Management、Data Source、User permission。
- 设置菜单：承载 Edit、Video Information Source、Shared Management、Scan、Remove。
- Shared Management：承载用户权限，只读授权，全选，Confirm/Cancel。
- Remove Confirm：承载自建库删除确认。
- 被共享方限制、恢复入口、异常规则：先放说明区；等组件齐全再做 UI 状态。
