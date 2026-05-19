# 提示与通知 (Toast & Tooltip)

> **强制规则**: Toast 容器固定定位，z-index `99999`，消息图标 `20x20px` 通过 filter 着色。Tooltip 背景 `#404040`（Light）。所有颜色通过 CSS 变量支持双主题。

## 禁止事项

- ❌ 禁止 Toast 使用大圆角（固定 `2px` 或无圆角）
- ❌ 禁止消息图标使用 `fill` 直接着色（必须用 filter 链）
- ❌ 禁止使用 `alert()` / `confirm()` / `prompt()` 替代 Toast/Dialog
- ❌ 禁止 Toast 动画时长超过 `0.2s`
- ❌ 禁止 z-index 使用非 `99999` 值
- ❌ 禁止 Tooltip 使用白色背景

## 工具提示 (Tooltip)

```css
background: var(--bg-color-tooltip); /* Light: #404040, Dark: #505050 */
```

## Toast 消息容器

```css
/* 类名: .toast-messager-container */
position: fixed;
left: calc(50% - 229px);
top: 100px; /* 带标尺时: 118px */
z-index: 99999;
display: flex;
flex-direction: column;
align-items: center;
pointer-events: none;
```

### 过渡动画
```css
transition: opacity .1s, height .2s ease-out, transform .1s ease-out;
```

### 消息行高

| 行数 | 高度 |
|------|------|
| 单行 | `38px` |
| 双行 | `61px` |

## 消息图标

### 尺寸
```css
width: 20px;
height: 20px;
position: absolute;
```

### 图标着色 (CSS filter)

| 类型 | CSS Filter |
|------|-----------|
| 错误 (Error) | `invert(30%) sepia(84%) saturate(1524%) hue-rotate(331deg)` |
| 信息 (Info) | `invert(28%) sepia(94%) saturate(1583%) hue-rotate(210deg)` |
| 警告 (Warning) | `invert(63%) sepia(81%) saturate(2292%) hue-rotate(14deg)` |
| 成功 (Success) | `invert(50%) sepia(97%) saturate(355%) hue-rotate(114deg)` |

### 图标来源
16x16 SVG，base64 内联编码

## 进度条

```css
/* 类名: .editor-progress .messager-body .progressbar */
height: 8px;

/* 进度文本 */
height: 8px;
```
