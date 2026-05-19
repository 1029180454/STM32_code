# 数值步进器与滑块 (Number Stepper & Slider)

## 数值步进输入框

<details><summary>📋 模板 - 数值步进输入框容器CSS</summary>

```css
/* 类名: .numberInput-container */
display: inline-block;
position: relative;
width: max-content;
```

</details>

### 增减按钮

<details><summary>📋 模板 - 增减按钮CSS</summary>

```css
/* 类名: .numberInput-valueAdded (增加) / .numberInput-valueRm (减少) */
cursor: pointer;
display: inline-block;
height: 16px;
margin-top: -4px;
padding: 2px;
position: absolute;
right: 0;
text-align: center;
vertical-align: middle;
width: 16px;

/* 增加按钮位置 */
top: 5px;

/* 减少按钮位置 */
top: 14px;
```

</details>

### 输入框

<details><summary>📋 模板 - 步进输入框CSS</summary>

```css
border: 1px solid #d9d9d9;
border-radius: 2px;
box-shadow: none;
box-sizing: border-box;
color: #333;
font-family: "Microsoft Yahei";
font-size: 12px;
height: 22px;
padding: 0 8px;
```

</details>

## 旧版 Spinner (带上下箭头)

<details><summary>📋 模板 - 旧版Spinner CSS</summary>

```css
/* 类名: .spinner */
border: 1px solid #a4bed4;
display: inline-block;
font-size: 12px;
margin: 0;
padding: 0;
white-space: nowrap;
```

### 文本输入
```css
/* 类名: .spinner-text */
border: 0;
font-size: 12px;
height: 20px;
line-height: 20px;
padding: 0;
```

### 箭头按钮
```css
/* 类名: .spinner-arrow-up / .spinner-arrow-down */
background: #e0ecf9;
display: block;
font-size: 1px;
height: 10px;
width: 18px;
/* 使用 GIF 背景箭头 */

/* 悬停 */
background-color: #ecf9f9;
```

</details>

## 滑块/范围 (Range)

### CSS 变量

| 变量 | Light | Dark |
|------|-------|------|
| `--range-current-background` | `#1890ff` | `#a2d2fd` |
| `--range-background` | `#f1f1f1` | `#4e4e4e` |

## 组合输入框 (Fitting Input)

<details><summary>📋 模板 - 组合输入框CSS</summary>

```css
/* 类名: .fittinginput-container */
height: 100%;
width: 100%;
```

### 包装器
```css
/* 类名: .comm-fittinginput-wrapper */
border: 1px solid var(--common-border-color);
border-radius: 2px;
display: flex;
align-items: center;
```

### 聚焦
```css
/* 类名: .comm-fittinginput-wrapper-active */
border: 1px solid #1890ff;
background-color: var(--bg-color-focus-input);
```

### 输入
```css
/* 类名: .comm-fittinginput-input */
border: 0;
line-height: 24px;
min-width: 50px;
outline: 0;
padding: 0 5px 0 10px;
width: 100%;
```

### 清除按钮
```css
/* 类名: .comm-fittinginput-clear */
cursor: pointer;
padding: 1px 5px 0 0;
height: 12px;
width: 12px;
/* 悬停 */
color: #1890ff;
```

### 前进/后退按钮
```css
/* 类名: .comm-fittinginput-last / .comm-fittinginput-next */
height: 22px;
/* 内部图标 */
background-position: 50%;
cursor: pointer;
display: inline-block;
height: 22px;
width: 22px;
```

</details>

## 分段控件 (Switch Bar)

<details><summary>📋 模板 - 分段控件CSS</summary>

```css
/* 类名: .switch-bar */
display: inline-flex;
height: 24px;
line-height: 24px;
```

### 段按钮
```css
border: 1px solid #d9d9d9;
border-right: 1px solid transparent;
cursor: pointer;
height: 100%;
min-width: 72px;
padding: 0 8px;
text-align: center;
white-space: nowrap;
box-sizing: border-box;

/* 首项 */
border-radius: 2px 0 0 2px;

/* 末项 */
margin-right: -1px;

/* 选中 */
background: #e6f7ff;
color: #1890ff;

/* 禁用 */
background: #d9d9d9;
border-color: #d9d9d9;
color: #fff;
```

</details>
