# 03 / 组件决策矩阵

> 目标：告诉 AI 哪些组件应该放在哪里，避免“直接复制页面再乱加”。

## 1. 页面职责到组件

| 需求职责 | 承载位置 | 应用组件 | 禁止做法 |
|---|---|---|---|
| 浏览列表 | 主页面 Body | Navbar、Tab、筛选、List Row / Card | 把设置项混进列表 |
| 创建 / 编辑 | Bottom Sheet | Sheet Header、Form Field、Footer Buttons | 在主页面展开复杂表单 |
| 文件夹选择 | 全屏选择页或独立 Picker | Navbar、Search、Folder Row、Confirm Footer | 表单里堆满文件树 |
| 权限管理 | Sheet 或全屏管理页 | User Row、Role、Allow Access、Select All | 和媒体路径编辑混在一起 |
| 更多操作 | Popover Menu | Menu Item、Submenu、Danger Item | 自造悬浮按钮组 |
| 删除确认 | Confirm Dialog | Dialog、Button Group、Danger Button | Toast 代替确认 |
| 异常反馈 | 当前状态区 | Error State、Retry Button | 高饱和 Banner |

## 2. 组件使用说明

### Navbar

- 放每个 screen 顶部。
- 只承担返回、标题、右侧主要入口。
- 不改变安全区和高度。

### Tab

- 放 Navbar 下方或母版原位置。
- 激活项只改变状态，不新增独立下划线风格。
- 如果需求切换业务域，Tab 文案跟业务域一致。

### List Row

```text
List Row
  Prefix
  Content Stack
    Title
    Subtitle
  Trailing
```

- Trailing 只放一个主状态：Arrow、Tag、Switch、More 选一个。
- 两行文字至少 4px 视觉间距。
- 长文案要截断或换到下一层，不挤压 trailing。

### Form Field

- Label、Field、Helper/Error 是一个 Field Block。
- Label 到 Field 保持紧凑，不要拉得太宽。
- Error 属于该字段，不得压到下一个字段。

### Button

- 按钮来自按钮组件，不手画。
- 多词按钮要保证 label 单行。
- 主页面 CTA 放 Footer CTA 区，不悬在内容中部。

### Sheet

- 标题栏用 `Sheets 模态弹窗`。
- Body 和 Footer 分段清晰。
- 双按钮用于表单保存、邀请、编辑角色。
- 单按钮只用于唯一动作。

### Dialog

- 用 `Dialog 弹窗/弹窗`。
- 短危险确认不用大图标区，除非参考组件本身需要。
- 只保留一个危险动作和一个取消动作。

### Icon

- 图标来自 `icon / 11:5069`。
- 按语义搜索，不按形状猜。
- 不 detach，不手画 SVG，不改线宽。

## 3. 组件缺口记录

如果当前库没有合适组件，AI 必须在说明区记录：

```text
组件缺口：
- 需要组件：Permission User Row
- 临时方案：使用 List Row + Avatar + Role Tag 组合
- 风险：后续角色选择状态需要正式组件支持
```

不能因为缺组件而创造一套新的视觉风格。

## 4. 组件来源要求

本文件只回答“用什么组件承载什么职责”。真正进入 Figma 前，必须继续读取：

- `07_component_source_map_and_search_protocol.md`：组件在哪里拿、怎么搜、搜不到怎么处理。
- `component_registry.json`：机器可读的组件来源、已知 node、字段映射和 hard rules。

AI 不能只根据本决策矩阵就开始画。必须先把组件职责映射到具体 Figma 来源。
