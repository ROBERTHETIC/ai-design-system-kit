# 04 / Figma 执行协议

> 目标：让 AI 在 Figma 修改时少犯结构性错误。

## 1. 写入前检查

进入 Figma 修改前必须完成：

- 已读取当前任务需要的规范文档。
- 已读取 `CONSTITUTION.md`。
- 已读取或创建当前项目的 Project Source Binding。
- 已读取 `07_component_source_map_and_search_protocol.md` 和 `component_registry.json`。
- 已确定目标 fileKey、page、Generated 区、wrapper。
- 已知道只改哪些 screen。
- 已列出要复用的组件名。
- 已列出每个组件的来源 node、字段映射和 fallback 规则。
- 已确认是否需要 icon 页。

## 2. 节点命名

推荐结构：

```text
Generated / 业务名 / 版本
  Screen / Default
  Screen / Empty
  Screen / Loading
  Screen / Error
  Bottom Sheet / Create
  Bottom Sheet / Edit
  Screen / Confirm Delete
  Notes / Reuse
  Notes / Flow
  Notes / Component Gaps
```

## 3. Auto Layout 规则

- 有结构关系的内容必须使用 Auto Layout。
- 不用 Group 承载新结构。
- Body、Footer、Form Group、List Row、Card Grid 都应该有明确布局方向和 gap。
- 文本不能依赖绝对 y 值堆叠。

## 4. 组件实例规则

- 不 detach 原组件。
- clone 实例可以，但 clone 后仍要保持 instance。
- 不直接改组件源文件，除非任务明确要求建立组件库。
- 如果要覆盖文案，优先用组件属性；没有属性时再改可见 Text。
- 修改 Text 前必须加载字体。

## 5. 弹窗专项规则

- Sheet Header：用 `Sheets 模态弹窗` 实例。
- Confirm：用 `Dialog 弹窗/弹窗` 实例。
- 如果父级是 Auto Layout，overlay/dialog 需要 absolute 后再设 x/y。
- 审查可见文字时，必须看“祖先可见性”，避免隐藏变体误露出。

## 6. 输出说明区

每个生成需求旁边至少有三类说明：

```text
复用结构：
- Navbar from ...
- Tabs from ...
- Buttons from ...

新增内容：
- Filter area
- User role list
- Error state

业务流：
1. User taps Invite
2. Open Invite User sheet
3. Submit success returns Default
4. Remove opens Confirm Dialog
```

说明区在手机 screen 外侧，不进入 app UI。
