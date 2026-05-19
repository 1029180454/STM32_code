# 加载指示器与进度条 (Loading & Progress)

## 旋转加载图标

<details><summary>📋 模板 - 旋转加载图标CSS</summary>

```css
/* 类名: .icon-eda-loading / .icon-eda-loading-white */
/* 8点圆形旋转器 SVG */
background-repeat: no-repeat;
background-size: 100%;
display: block;
height: 100%;
width: 100%;

/* 变体: 16x16 */
background-size: 16px 16px;
display: inline-block;
```

### 白色加载图标
```css
/* 类名: .icon-eda-loading-white */
filter: invert(99%) sepia(2%) saturate(428%) hue-rotate(313deg) brightness(117%) contrast(100%);
```

</details>

## 进度条

<details><summary>📋 模板 - 进度条CSS</summary>

```css
/* 类名: .progressbar */
border: 1px solid #d3d3d3;
border-radius: 5px;
overflow: hidden;
position: relative;
```

### 进度值
```css
/* 类名: .progressbar-value */
background-color: #096dd9;
border-radius: 5px 0 0 5px;
left: 0;
overflow: hidden;
position: absolute;
top: 0;
width: 0; /* 动态设置 */
```

### 进度文本
```css
/* 类名: .progressbar-text */
color: #000; /* 未填充区 */
color: #fff; /* 填充区内 (嵌套在 .progressbar-value 内) */
text-align: center;
```

</details>

## 编辑器进度 (底部内联)

<details><summary>📋 模板 - 编辑器进度CSS</summary>

```css
/* 类名: .progress_pS--j */
background: #f9f9f9;
border: 1px solid #d1d1d1;
border-radius: 0;
font-size: 12px;
overflow: visible;
text-align: left;
position: fixed;
bottom: 0;
```

### 进度头部
```css
/* 类名: .progress-header_ohS7F */
background: #f1f1f1;
border-bottom: none;
font-family: "Microsoft YaHei";
font-size: 12px;
line-height: 16px;
width: calc(100% - 20px);
```

### 内联进度条
```css
height: 8px;
line-height: 8px;
border: 0;
border-radius: 0;
```

</details>

## 面板/树加载遮罩

<details><summary>📋 模板 - 面板树加载遮罩CSS</summary>

```css
/* 类名: .panel-loading / .tree-loading */
/* 使用动画 GIF 旋转器 */
background: url("data:gif;base64,...") no-repeat;

/* 面板加载 */
background-position: 10px;
padding: 11px 0 10px 30px;

/* 树加载 */
background-position: 0 0;
```

</details>

## 数据网格加载遮罩

<details><summary>📋 模板 - 数据网格加载遮罩CSS</summary>

```css
/* 类名: .datagrid-mask */
background: #ccc;
opacity: .3;
position: absolute;
top: 0;
left: 0;
display: none;

/* 类名: .datagrid-mask-msg */
background-position: 5px;
border: 2px solid #6593cf;
color: #222;
height: 16px;
left: 100px;
padding: 12px 5px 10px 30px;
position: absolute;
top: 50px;
```

</details>

## 缩略图加载

<details><summary>📋 模板 - 缩略图加载CSS</summary>

```css
/* 类名: .thumb-loading */
background-color: #e2e2e2;
display: flex;
height: 100%;
left: 0;
position: absolute;
top: 0;
width: 100%;
z-index: 999;
justify-content: center;
align-items: center;
```

</details>

## 加载动画

<details><summary>📋 模板 - 加载动画CSS</summary>

```css
/* 旋转 */
animation: elementRotate 1s linear 0s infinite alternate;

/* 旋转图标 */
animation: rotateIcon .5s infinite;

/* 按钮加载态 */
animation: rotation 1.4s linear infinite;
cursor: default;
pointer-events: none;
```

</details>
