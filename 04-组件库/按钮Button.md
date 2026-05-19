# 按钮 (Button)

> **强制规则**: 按钮圆角固定 `2px`，标准高度 `28px`，品牌蓝 `#1890ff`，悬停 `#40a9ff`。新版 lc_btn 使用 `min-width:96px; padding:0 10px`，旧版 l-btn 使用 `min-width:72px; padding:0 8px`。不得使用其他圆角值、其他蓝色、或其他高度。

## 禁止事项

- ❌ 禁止 `border-radius` 使用 `4px`、`6px`、`8px`（固定 `2px`）
- ❌ 禁止品牌蓝使用 `#1677ff`、`#096dd9`、`#0050b3` 等（固定 `#1890ff`）
- ❌ 禁止悬停蓝使用 `#69c0ff` 等（固定 `#40a9ff`）
- ❌ 禁止新版危险按钮使用 `#d73843`（新版 lc_btn 固定 `#fd4f54`，旧版 l-btn 固定 `#d73843`）
- ❌ 禁止标准按钮高度使用 `32px`、`36px`、`40px`（固定 `28px`）
- ❌ 禁止按钮字号使用 `13px`、`14px`（标准固定 `12px`，大按钮固定 `14px`）
- ❌ 禁止按钮间距使用非 `8px` 值
- ❌ 禁止使用 Ant Design Button 样式
- ❌ 禁止使用 `text-transform: uppercase`
- ❌ 禁止给按钮添加 `font-weight: bold`（除选中态外）

## 按钮类型系统

### 主要按钮 (Primary)

<details><summary>📋 模板 - Primary按钮完整样式</summary>

```css
/* 类名: .lc_btn__type_primary_sIPu0 */
background: #1890ff;
border: 1px solid #1890ff;
color: #fff;
border-radius: 2px;

/* 悬停 */
background: #40a9ff;
border-color: #40a9ff;

/* 禁用: .lc_btn__type_primary_disabled_rjDZo */
background: var(--bg-color-disabled-primary-button); /* Light: #d9d9d9, Dark: #8d8d8d */
color: #fff;
cursor: not-allowed;
pointer-events: none;
```

</details>

### 默认按钮 (Default)

<details><summary>📋 模板 - Default按钮完整样式</summary>

```css
/* 类名: .lc_btn__type_default_1e9FJ */
background: #fff;
border: 1px solid #d9d9d9;
color: #1890ff;
border-radius: 2px;

/* 悬停 */
border-color: #1890ff;
color: #1890ff;

/* 按下 */
background: #e6f7ff;
border-color: #1890ff;

/* 禁用: .lc_btn__type_default_disabled_zWib3 */
background: var(--bg-color-disabled-button);
color: var(--font-color-disabled-button);
cursor: not-allowed;
pointer-events: none;
```

</details>

### 危险按钮 (Danger)

<details><summary>📋 模板 - Danger按钮完整样式</summary>

```css
/* 新版 lc_btn */
background: #fd4f54;
border: 1px solid #fd4f54;
color: #fff;

/* 新版悬停 */
background: #fd7978;
border-color: #fd7978;

/* 旧版 l-btn */
background: #d73843;
border: 1px solid #d73843;
```

</details>

> **注意**: 新版 lc_btn Danger 使用 `#fd4f54`，旧版 l-btn 使用 `#d73843`。

### 文字按钮 (Text)

<details><summary>📋 模板 - Text按钮完整样式</summary>

```css
/* 类名: .lc_btn__type_text */
background-color: transparent;
border: 0;
color: #40a9ff;
outline: 0;
```
```css
/* 悬停 */
color: #1890ff;
```

</details>

### 禁止按钮 (Forbidden)

<details><summary>📋 模板 - Forbidden按钮样式</summary>

```css
/* 类名: .lc_btn__type_forbidden */
background-color: #c4c4c5;
border-color: #c4c4c5;
color: #fff;
cursor: default;
pointer-events: none;
```

</details>

### 填充按钮 (Fill variant)

<details><summary>📋 模板 - Fill按钮样式</summary>

```css
/* 类名示例: .generate-symbol_2-lbT.fill */
/* 同 Primary 样式 */
```

</details>

### 帮助按钮 (.l-btn-help)

<details><summary>📋 模板 - 帮助按钮样式</summary>

```css
color: #2875ec;
padding-right: 5px;
background: none;
```

</details>

### 朴素按钮 (.l-btn-plain)

<details><summary>📋 模板 - 朴素按钮样式</summary>

```css
background: transparent;
border: 1px solid transparent;
padding-right: 5px;
```

</details>

## 按钮尺寸

| 尺寸 | 高度 | 内边距 | 字号 | min-width |
|------|------|--------|------|-----------|
| 小 | `24px` | `3px 10px` | 12px | — |
| 新版标准(lc_btn) | `28px` | `0 10px` | 12px | 96px |
| 旧版标准(l-btn) | `28px` | `6px 8px` | 12px | 72px |
| 大 | `32px` | `8px 16px` | 14px | — |
| 最大宽度按钮 (.maxWidthBtn) | `28px` | `0 8px` | 12px | 140px |

## 新版按钮 (lc_btn)

<details><summary>📋 模板 - lc_btn 基础样式</summary>

```css
.lc_btn {
  border: 1px solid transparent;
  border-radius: 2px;
  box-sizing: border-box;
  cursor: pointer;
  display: inline-block;
  font-family: Arial Regular, Arial, Microsoft YaHei, serif;
  font-size: 12px;
  height: 28px;
  line-height: 28px;
  min-width: 96px;
  outline: none;
  padding: 0 10px;
  text-align: center;
  text-decoration: none;
}
```

</details>

### Primary

<details><summary>📋 模板 - lc_btn Primary 状态</summary>

```css
/* 类名: .lc_btn__type_primary */
background-color: #1890ff;
border-color: #1890ff;
color: #fff;

/* 悬停 */
background-color: #40a9ff;
border-color: #40a9ff;

/* 禁用 */
background-color: var(--bg-color-disabled-primary-button);  /* Light: #d9d9d9, Dark: #8d8d8d */
border: 1px solid var(--bg-color-disabled-primary-button);
color: var(--font-color-disabled-primary-button);
cursor: not-allowed;
pointer-events: none;
```

</details>

### Default

<details><summary>📋 模板 - lc_btn Default 状态</summary>

```css
/* 类名: .lc_btn__type_default */
background-color: var(--bg-color-button);        /* Light: #fff, Dark: #4e4e4e */
border-color: var(--border-color-button);         /* Light: #d9d9d9, Dark: #222 */
color: var(--font-color-button);

/* 悬停 */
background-color: var(--bg-color-hover-button);   /* Light: #fff, Dark: #4e4e4e */
border-color: var(--border-color-hover-button);   /* Light: #1890ff */

/* 按下 */
background-color: var(--bg-color-active-button);  /* Light: #e6f7ff, Dark: #353535 */
border-color: var(--border-color-active-button);  /* #1890ff */

/* 禁用 */
background-color: var(--bg-color-disabled-button);  /* Light: #fff, Dark: #2e2e2e */
color: var(--font-color-disabled-button);
cursor: not-allowed;
pointer-events: none;
```

</details>

---

## 旧版按钮 (Legacy `.l-btn`)

<details><summary>📋 模板 - 旧版 l-btn 基础样式</summary>

```css
.l-btn {
  color: #444;
  cursor: pointer;
  font-size: 12px;
  display: inline-block;
  padding: 6px 0 4px;
  line-height: 16px;
  height: 28px;
  min-width: 72px;
  max-width: 140px;
  border: 1px solid #1890ff;
  border-radius: 2px;
  background: #1890ff;
  color: #fff;
  text-align: center;
  outline: none;
  box-sizing: border-box;
}

.l-btn-disabled {
  color: #ccc;
  cursor: default;
  filter: invert(.9);
}
```

</details>

### 旧版按钮内部结构

<details><summary>📋 模板 - 旧版按钮内部结构样式</summary>

```css
/* 按钮左侧容器 */
.l-btn-left {
  padding: 6px 0 4px;
  line-height: 16px;
  display: block;
}

/* 按钮文本 */
.l-btn-text {
  height: 16px;
  line-height: 16px;
  padding: 0;
  display: inline-block;
}

/* 空按钮(仅图标) */
.l-btn-empty {
  width: 16px;
  padding: 0;
  display: inline-block;
  margin-top: 2px;
}
```

</details>

### 按钮间距

<details><summary>📋 模板 - 按钮间距样式</summary>

```css
margin-left: 8px;       /* 按钮之间间距 */

/* 首个按钮无左边距 */
.l-btn:first-child {
  margin-left: 0;
}
```

</details>

## 特殊按钮样式

### 图层预设重置按钮

<details><summary>📋 模板 - 图层预设重置按钮样式</summary>

```css
height: 16px;
padding: 3px 10px;
min-width: 30px;
border: 1px solid var(--border-color-button);
```

</details>

### 窗口控制按钮

<details><summary>📋 模板 - 窗口控制按钮样式</summary>

```css
width: 50px;
height: 32px;
background: transparent;
/* 悬停 */
background: hsla(0,0%,100%,.5);
/* 关闭按钮悬停 */
background: red; /* #ff0000 系列 */
```

</details>

### 浮动按钮

<details><summary>📋 模板 - 浮动按钮样式</summary>

```css
/* 类名: .float-btn */
position: relative;
display: flex;
align-items: center;
justify-content: center;
background: var(--sds-color-grey-layer2-normal);
user-select: none;
```

</details>

## 按钮完整规格汇总

| 属性 | 标准值 |
|------|--------|
| border-radius | 2px |
| font-size | 12px |
| text-align | center |
| cursor | pointer |
| display | inline-block |
| outline | none |
| box-sizing | border-box |
| border-width | 1px |
