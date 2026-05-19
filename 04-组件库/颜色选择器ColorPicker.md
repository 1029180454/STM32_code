# 颜色选择器 (Color Picker)

## 完整颜色选择器

### 容器

<details><summary>📋 模板 - 颜色选择器容器CSS</summary>

```css
/* 类名: .color-picker_FUznp */
height: 174px;
opacity: 0;            /* 默认隐藏 */
pointer-events: none;
position: absolute;
width: 252px;
z-index: -1;
box-sizing: border-box;  /* 所有子元素 */

/* 激活状态: opacity → 1, pointer-events → auto, z-index → auto */
```

</details>

### 头部区域

<details><summary>📋 模板 - 头部区域CSS</summary>

```css
/* 类名: .color-picker-header_6sVVn */
height: 30px;
width: 100%;
background-color: #ccc;
border-left: 1px solid #333;
border-right: 1px solid #333;
border-top: 1px solid #333;
display: flex;
align-items: center;
justify-content: space-between;
```

#### 头部左侧

```css
/* 类名: .left_PhwCU */
display: flex;
align-items: center;
gap: 4px;
```

##### 颜色预览

```css
/* 类名: .show_IjFV6 */
border: 1px solid #333;
border-radius: 2px;
height: 20px;
margin-left: 4px;
width: 40px;
/* 显示当前选中的颜色 */
```

##### 颜色值输入

```css
/* 类名: .value_ncM0A */
border: 1px solid #d9d9d9;
border-radius: 2px;
box-shadow: none;
color: #333;
color: var(--common-font-color);
font-family: Microsoft YaHei;
font-size: 12px;
height: 20px;
max-width: 64px;
padding: 0 4px;
```

##### 无色按钮

```css
/* 类名: .none_81C1k */
background-image: url("data:image/gif;base64,...");  /* 斜线图案 */
cursor: pointer;
height: 20px;
width: 20px;
```

##### 默认颜色按钮

```css
/* 类名: .default_p5B7w */
background-color: #fff;
border-radius: 2px;
color: #2e88d6;
cursor: pointer;
font-size: 12px;
height: 20px;
line-height: 20px;
min-width: 48px;
text-align: center;
```

#### 头部右侧（确认/取消按钮）

```css
/* 类名: .right_AcNwW */
height: 30px;

/* 按钮通用 */
/* 类名: .right_AcNwW i */
cursor: pointer;
display: inline-block;
height: 30px;
position: relative;
width: 30px;

/* 悬停 */
background-color: rgba(0, 0, 0, .1);
```

##### 确认按钮（勾号）

```css
/* 类名: .confirm_mRRlj::before */
border-bottom: 1px solid #333;
border-left: 1px solid #333;
content: "";
height: 5px;
left: 10px;
position: absolute;
top: 10px;
transform: rotate(-45deg);
width: 10px;
```

##### 取消按钮（叉号）

```css
/* 类名: .cancel_uXtOW::before */
border-bottom: 1px solid #333;
bottom: 14px;
content: "";
height: 0;
left: 7px;
position: absolute;
width: 14px;
transform: rotate(-45deg);

/* 类名: .cancel_uXtOW::after */
/* 同 before，但 transform: rotate(45deg) */
```

</details>

### 色板主体

<details><summary>📋 模板 - 色板主体CSS</summary>

```css
/* 类名: .color-picker-body_hYg2d */
display: grid;
height: 144px;
width: 100%;
grid-gap: 0;
grid-template-columns: repeat(21, 12px);  /* 21列 */
grid-template-rows: repeat(12, 12px);     /* 12行 */
/* 总计 252 个色块 */
```

</details>

### 色板格子

<details><summary>📋 模板 - 色板格子CSS</summary>

```css
/* 类名: .color-picker-body-item_eCxtH */
border-bottom: 1px solid #333;
border-right: 1px solid #333;
height: 12px;
width: 12px;

/* 首列加左边框 */
&:first-child { border-left: 1px solid #333; }

/* 首行加上边框 */
&:nth-child(-n+21) { border-top: 1px solid #333; }

/* 整体悬停加外边框 */
.color-picker-body_hYg2d:hover { box-shadow: inset 0 0 0 1px #333; }
```

</details>

## 简化颜色内容组件

### 颜色内容容器

<details><summary>📋 模板 - 简化颜色内容容器CSS</summary>

```css
/* 类名: .color-content-cn */
display: flex;
align-items: center;
width: 100%;
```

</details>

### 颜色色块

<details><summary>📋 模板 - 颜色色块CSS</summary>

```css
/* 类名: .color-content */
border: 1px solid #d9d9d9;
color: transparent !important;
cursor: pointer;
display: inline-block;
flex-shrink: 0;
height: 24px;
margin-right: 2px;
outline: none;
vertical-align: middle;
width: 24px;
/* 背景色通过 inline style 设置 */
```

</details>

### 颜色选择器（内联）

<details><summary>📋 模板 - 内联颜色选择器CSS</summary>

```css
/* 类名: .color_picker_lCbQM */
display: flex;
align-items: center;
```

</details>

## 边框颜色选择器模式

<details><summary>📋 模板 - 边框颜色选择器CSS</summary>

```css
/* 类名: .border-color-picker_n9BF- * */
cursor: auto;
/* 所有子元素光标为 auto */
```

</details>

## 尺寸规格

| 元素 | 尺寸 | 备注 |
|------|------|------|
| 选择器整体 | 252 × 174 px | 21列 × 12行 + 头部 30px |
| 头部高度 | 30 px | 含预览/输入/操作按钮 |
| 色板区域 | 252 × 144 px | 21列 × 12行 |
| 单个色块 | 12 × 12 px | 含 1px 边框 |
| 简化色块 | 24 × 24 px | 属性面板内使用 |
| 预览区 | 40 × 20 px | 当前颜色 |
| 值输入框 | max 64 × 20 px | 十六进制值 |
| 操作按钮 | 30 × 30 px | 确认/取消 |
| 无色按钮 | 20 × 20 px | 斜线图案 |
| 默认按钮 | min 48 × 20 px | "默认"文字 |

## 颜色规范

| 元素 | 颜色 | 说明 |
|------|------|------|
| 头部背景 | `#ccc` | 灰色 |
| 格子边框 | `#333` | 深灰 |
| 值输入边框 | `#d9d9d9` | 标准输入框色 |
| 默认按钮文字 | `#2e88d6` | 蓝色 |
| 默认按钮背景 | `#fff` | 白色 |
| 确认/取消图标 | `#333` | 深灰 CSS 绘制 |
| 悬停反馈 | `rgba(0,0,0,.1)` | 半透明黑 |
| 简化色块边框 | `#d9d9d9` | 标准边框色 |
