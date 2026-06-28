# 05 / 审查与稳定性清单

> 目标：交付前用结构检查发现问题，而不是只靠截图感觉。

## 1. 必跑检查

| 检查 | 方法 | 通过标准 |
|---|---|---|
| 组件来源 | 遍历 INSTANCE 的 mainComponent / componentSet | 关键按钮、Sheet、Dialog 来自库组件 |
| 文本重叠 | 计算可见 Text bounding box | 无有效可见文本重叠 |
| 按钮文案 | 按有效可见文本检查 | 无换行、无占位 `Button` |
| 弹窗结构 | 查 Dialog / Sheet 实例 | 无手搭遮罩和白卡片残留 |
| token 颜色 | 查 fills/strokes | 不出现奇怪色或高饱和临时色 |
| 隐藏变体 | 按祖先 visible 过滤 | 隐藏 selector / pagination 不出现在 active state |
| 状态覆盖 | 查 screen 名称和说明区 | Default / Empty / Loading / Error 覆盖 |
| 业务完整性 | 对照 PDF / AC | 入口、流程、异常、权限齐全 |

## 2. 失败处理

发现问题后按优先级修：

1. 结构错误：组件没用对、弹窗手搭、父子层级错。
2. 交互错误：入口不对、按钮放错、流程缺失。
3. 视觉错误：token 不对、间距不对、字体层级不对。
4. 文案错误：换行、截断、占位、说明太长。

不允许用“截图看着还行”覆盖结构错误。

## 3. Audit 输出格式

```json
{
  "pass": true,
  "target": {
    "fileKey": "...",
    "wrapperId": "...",
    "wrapperName": "..."
  },
  "checks": {
    "componentSource": "pass",
    "textOverlap": "pass",
    "modalStructure": "pass",
    "buttonLabels": "pass",
    "stateCoverage": "pass"
  },
  "issues": [],
  "createdOrMutatedNodeIds": []
}
```

## 4. 典型问题和根因

| 问题 | 常见根因 | 修复方式 |
|---|---|---|
| 两行字贴太近 | 组件内部文本不是 Auto Layout 或行高不适配 | 改文字容器、line-height、父级 gap |
| 按钮文字换行 | label 文本框太窄 | 设置 label `WIDTH_AND_HEIGHT`，扩大按钮或改更短文案 |
| 弹窗像手搭 | 没用库 Dialog / Sheet | 替换为库实例 |
| 文件夹页错位 | 表单和内容使用绝对定位 | 改为 Header / Body / Footer 分段 Auto Layout |
| 选项莫名打勾 | 把信息行误当选择行 | 只在多选/单选场景显示 check |

