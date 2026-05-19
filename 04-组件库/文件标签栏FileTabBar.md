# 文件标签栏 (File Tab Bar)

## 标签栏容器

<details><summary>📋 模板 - 标签栏容器CSS</summary>

```css
/* 类名: .tabbar / .tabbar-panel */
background: #f0f0f0;        /* Light */
background: #ddd;           /* Light 备选 */
border-bottom: 1px solid #d1d1d1;
color: #333;
font-size: 12px;
height: 30px;
overflow: hidden;
position: relative;
width: 100%;
```

</details>

## 标签页

<details><summary>📋 模板 - 标签页CSS</summary>

```css
/* 类名: .tabbar-tab */
border-right: 1px solid #d1d1d1;
box-sizing: border-box;
float: left;
height: 100%;
overflow: hidden;
position: relative;
width: 115px;
```

### 固定标签
```css
/* 类名: .tabbar-tab.pinned */
min-width: 66px;
width: auto !important;
```

</details>

## 标签页内容

### 图标

<details><summary>📋 模板 - 标签页图标CSS</summary>

```css
/* 类名: .tabbar-icon */
background-position: 50%;
background-repeat: no-repeat;
background-size: 16px 16px;
color: #1890ff;
display: inline-block;
font-size: 12px;
height: 18px;
margin-right: 5px;
margin-top: 5px;
vertical-align: middle;
```

#### 实例标签 (红色标记)
```css
/* 类名: .tabbar-icon.instance */
color: red;
```

</details>

### 标签文字

<details><summary>📋 模板 - 标签文字CSS</summary>

```css
/* 类名: .tabbar-label */
float: left;
font-size: 12px;
font-weight: 400;
line-height: 30px;
padding-left: 8px;
```

#### 标签内输入 (重命名)
```css
/* 类名: .tabbar-label .input */
height: 20px;
margin-top: 2px;
width: calc(100% - 9px);
/* 聚焦时 */
border: none;
box-shadow: none;
```

</details>

### 未固定标签

<details><summary>📋 模板 - 未固定标签CSS</summary>

```css
/* 非pinned标签文字最大宽度 */
max-width: calc(100% - 5px);
```

</details>

## 面板工具按钮

<details><summary>📋 模板 - 面板工具按钮CSS</summary>

```css
/* 类名: .panel-tool */
background: inherit;
display: none;
/* 悬停或选中时显示 */
```

</details>

## 标签栏主体区域

<details><summary>📋 模板 - 标签栏主体区域CSS</summary>

```css
/* 类名: .tabbar-bodies */
border-top: none;
height: 100%;
overflow: hidden;
```

</details>

## 尺寸规范

| 元素 | 尺寸 |
|------|------|
| 标签栏高度 | `30px` |
| 标签页宽度 | `115px` (固定) / `66px` (pinned最小) |
| 图标 | `16x16px` |
| 字号 | `12px` |
| 行高 | `30px` |
| 左内边距 | `8px` |
| 标签间距 | `1px` (右边框分隔) |

## 隐藏状态

<details><summary>📋 模板 - 隐藏状态CSS</summary>

```css
/* 类名: .tabbar.hidden ~ .tabbar-bodies */
height: 100%;
/* 标签栏隐藏时, 主体区域占满 */
```

</details>
