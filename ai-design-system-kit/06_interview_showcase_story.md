# 06 / 面试展示叙事

> 目标：把这套系统讲成一个设计工程案例，而不是“AI 帮我画了几个页面”。

## 1. 一句话介绍

我把一次不稳定的 AI 生成 UI 流程，沉淀成了可复用的 Design System 工作流：它会先读需求和 token，再按组件决策矩阵组合 Figma 页面，最后用结构化 audit 检查组件来源、重叠、弹窗和状态覆盖。

## 2. 展示顺序

1. **问题背景**：AI 初稿容易照抄页面、乱加按钮、颜色不按 token、弹窗手搭、组件错位。
2. **系统方法**：建立渐进式文档、组件决策矩阵、Figma 执行协议、审查清单。
3. **Figma 展示**：展示 Design System Kit 页面里的 Foundations、Component Roles、Modal Rules、Workflow。
4. **真实修复案例**：用户管理页里头像、按钮、选项 check、弹窗组件、文字重叠逐步被修正。
5. **结果价值**：后续需求可以稳定复用规则，不靠单次 prompt 运气。

## 3. 面试官可能问什么

### 你怎么避免 AI 胡乱发挥？

回答要点：

- 把输入拆成 source of truth：用户需求、Figma 母版、token、PDF AC、历史规范。
- 让 AI 先生成组件映射，再进入 Figma。
- 用 audit 检查实际节点结构，而不是只看截图。

### 为什么不直接复制设计师页面？

回答要点：

- 复制只能解决局部视觉，不能保证新需求的 UX 合理。
- 正确方法是理解页面职责，再复用组件语言组合。
- 组件系统提供边界，UX 设计决定内容怎么放。

### 这套东西能扩展吗？

回答要点：

- 文档是渐进式披露的，后续 AI 只读当前任务需要的部分。
- Figma 里有展示页，文档里有机器可读 manifest。
- 每次修复都会把原因写回规则，系统会越来越稳定。

## 4. 可以展示的交付物

- Figma：`AI Design System / Components 原样组件库` 页面里的 Design System Kit。
- 文档：`outputs/ai_design_system_kit/README.md`。
- 审查：`outputs/user_management_v1_library_modal_component_fix_audit.json`。
- 核心规则：`outputs/figma_component_layout_system.md`。

