# 09 / Token JSON Source Contract

> 目标：防止 AI 忘记 token 来源，或只记住颜色却忘记字号、间距、圆角、描边。  
> 任何 Figma UI 生成、修复、审查前，都必须确认本项目的 5 类 token 文档。

## 1. 五类必需 Token 文档

每个项目的 Source Binding 必须声明以下 5 类 token 来源：

| Token Family | 中文 | 用途 | 是否必须 |
|---|---|---|---|
| `system_colors` | System Colors 颜色 | 背景、文字、品牌色、错误色、分割线、surface | 必须 |
| `font` | Font 字号 | 字体族、字号、字重、行高、层级 | 必须 |
| `spacing` | Spacing 间距 | 页面边距、组件 gap、列表/表单间距 | 必须 |
| `corner` | Corner 圆角 | 按钮、卡片、Sheet、Dialog、头像圆角 | 必须 |
| `line` | Line 描边 | stroke、divider、border、描边粗细 | 必须 |

颜色可以包含 Light / Dark 两个 mode 文件，但仍属于同一个 token family：`system_colors`。

## 2. 云端存储规则

放到云端时，推荐结构：

```text
design-tokens/
  System Colors 颜色/
    eufy_light.tokens.json
    eufy_dark.tokens.json
  Font 字号/
    ds.tokens.json
  Spacing 间距/
    eufy.tokens.json
  Corner 圆角/
    eufy.tokens.json
  Line 描边/
    eufy.tokens.json
```

Source Binding 中必须保存云端 URL。若本地也有路径，本地路径只能作为 fallback。

## 3. AI 读取规则

AI 不能凭记忆使用 token。执行前必须：

1. 从 Project Source Binding 读取 5 类 token 来源。
2. 确认每类 token 有可访问路径或 URL。
3. 若任务涉及颜色、字号、间距、圆角、描边中任一项，读取对应 token。
4. 若按钮、Sheet、Dialog、表单、列表出现，必须同时检查 spacing、corner、line、font。
5. 若缺少某类 token，必须问用户，不能用历史记忆替代。

## 4. 必须问用户的情况

- `system_colors` 缺失或只有 light 没有 dark，而项目需要深色模式。
- `font` 缺失，但页面需要精确字体层级。
- `corner` 缺失，但按钮、Sheet、Dialog 需要圆角。
- `spacing` 缺失，但页面需要按设计规范排版。
- `line` 缺失，但存在描边、分割线、border。
- 云端 URL 不可访问，且没有本地 fallback。

## 5. Token Source Manifest 模板

```json
{
  "tokenFamilies": {
    "system_colors": {
      "required": true,
      "modes": {
        "light": "https://...",
        "dark": "https://..."
      }
    },
    "font": { "required": true, "source": "https://..." },
    "spacing": { "required": true, "source": "https://..." },
    "corner": { "required": true, "source": "https://..." },
    "line": { "required": true, "source": "https://..." }
  }
}
```

## 6. 审查规则

交付前 audit 必须确认：

- 5 类 token family 均已声明。
- 颜色没有使用未授权的临时色。
- 字体层级没有凭空新增。
- 按钮圆角、Sheet 圆角、Dialog 圆角来自 `corner`。
- 表单、列表、Footer 间距来自 `spacing` 或母版已验证间距。
- 描边和分割线来自 `line` 或母版已验证描边。

