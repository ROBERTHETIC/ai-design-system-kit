# 02 / 设计生成规则契约

> 目标：把“不要乱做”变成可执行的设计契约。

## 1. 视觉来源

AI 生成页面前必须回答：

- 母版是谁？
- 继承哪些区域？
- 哪些只允许改业务内容区？
- 使用的是 Light 还是 Dark？
- accent、error、surface、text、divider 来自哪个 token？

如果回答不完整，不允许进入 Figma 写入。

## 2. 页面结构契约

```text
Screen / 业务名
  Shell
    Navbar
    Optional Tabs
    Body
    Home Indicator
  Optional Overlay
  Notes / Spec outside phone
```

规则：

- Navbar、Tab、Home Indicator 优先复用母版，不手画。
- Body 使用 Auto Layout 组织普通内容。
- 弹窗、Popover、全屏遮罩可以 absolute，但必须有明确父级和尺寸。
- 说明和业务逻辑放在 screen 外侧，不塞进手机 UI。

## 3. 组件优先级

| 优先级 | 做法 |
|---:|---|
| 1 | 直接复用当前页面已有实例 |
| 2 | 复用同文件组件库实例 |
| 3 | 复用 icon 页、按钮、Sheet、Dialog、List Row 等局部组件 |
| 4 | 若没有组件，用母版视觉语言临时组合，并在说明区标记组件缺口 |

禁止直接创建新视觉体系。

## 4. 颜色和 token

已知项目 token 摘要：

| 语义 | Light | Dark |
|---|---|---|
| Brand | `#005D8E` | `#008CD6` |
| Error | `#F05049` | `#DB5953` |
| Background | `#F5F5F5` | `#000000` |
| Surface | `#FFFFFF` | `#141414` / `#1F1F1F` |
| Text Primary | `#1F1F1F` | `#FFFFFF` |
| Text Secondary | `#666666` | `#D6D6D6` |

规则：

- 业务页面颜色以 token 为准。
- 不新增奇怪高饱和按钮色。
- 危险操作只用 error token。
- 弹窗遮罩使用黑色 60%。

## 5. 按钮规则

- 标准按钮高度：48。
- 标准按钮圆角：1000。
- 标准按钮描边：0。
- 双按钮 footer：左右边距 24，间距 12。
- 文案必须单行，不能换行。
- 不把解释文字塞进按钮区域。

## 6. 弹窗规则

### Bottom Sheet

- Header 必须优先用库组件 `Sheets 模态弹窗`。
- Body 放表单、列表或选择内容。
- Footer 放确认/取消按钮，不放说明文案。
- Sheet 贴底，顶部圆角 24，底部圆角 0。

### Confirm Dialog

- 必须优先用库组件 `Dialog 弹窗/弹窗`。
- Dialog 覆盖完整手机 screen：375 x 812。
- Actions 使用库组件 `Buttons 按钮/按钮组`。
- 危险确认只保留 Cancel + Danger Action。
- 不新增无意义第三按钮。

## 7. 状态规则

页面按需求至少考虑：

- Default：有数据。
- Empty：无数据，说明和 CTA 必须克制。
- Loading：骨架或 loading 状态，不使用夸张插画。
- Error：错误说明 + Retry。
- Permission：权限不足、不可访问、共享角色。
- Destructive Confirm：删除、移除、取消收藏等不可逆动作。

