# 画布与网格 (Canvas & Grid)

## 画布容器

### 画布元素

<details><summary>📋 模板 - 画布/SVG/文本选择样式</summary>

```css
/* canvas#canvas */
width: 100%;
height: 100%;
cursor: default;
```

### 编辑器背景

```css
body { background: #000; }  /* 纯黑背景 */
```

### SVG 容器

```css
svg { overflow: hidden; }
```

### 文本选择

```css
svg, text {
  user-select: none;
  -webkit-user-select: none;
  -moz-user-select: none;
}
```

</details>

## 网格系统

### 网格渲染

<details><summary>📋 模板 - 网格渲染样式</summary>

```css
/* 水平网格: #gridOH */
shape-rendering: crispEdges;

/* 垂直网格: #gridOV */
shape-rendering: crispEdges;
```

</details>

### 网格尺寸

| 参数 | 值 |
|------|-----|
| 默认网格大小 | `5.0` mil / `0.05` inch |
| 网格类型 | 点阵 (dot) / 线条 (line) |
| 网格类型图标 | `icon-eda-grid-dot` |

## 形状渲染模式

### 按元素类型

<details><summary>📋 模板 - 形状渲染模式</summary>

```css
/* #g1 基础形状 (circle, ellipse, line, path, polygon, polyline, rect) */
shape-rendering: auto;

/* #g1 path (含弧线/贝塞尔曲线) */
shape-rendering: initial;

/* #gCurParts * (当前拖拽部件) */
shape-rendering: crispEdges;
```

### 线端与连接

```css
/* 全局线段属性 */
stroke-linecap: round;
stroke-linejoin: round;
```

</details>

## 选择指示器

### 选中元素高亮

<details><summary>📋 模板 - 选中高亮/选择框/控制点/控制线/控制矩形</summary>

```css
/* .selected / .highlight (stroke=none 的元素) */
stroke-width: 1;
vector-effect: non-scaling-stroke;
```

### 选择框

```css
/* #selectBox1 */
fill: none;
shape-rendering: crispEdges;
stroke-dasharray: 3, 3;
```

### 控制点（缩放手柄）

```css
/* #gControlDots rect / circle */
shape-rendering: auto;
vector-effect: non-scaling-stroke;  /* 仅 circle */

/* 亮色控制点 */
#gControlDots circle.light {
  fill: #AEA;  /* 浅绿色 */
}
```

### 控制线

```css
/* #gControlLines line */
fill: none;
stroke: #00C;       /* 蓝色 */
stroke-dasharray: 3, 3;
shape-rendering: auto;
```

### 控制矩形

```css
/* #gControlRects rect */
fill: none;
stroke: #00C;       /* 蓝色 */
stroke-dasharray: 3, 3;
shape-rendering: auto;
```

</details>

### 未选中状态

<details><summary>📋 模板 - 未选中状态与点击区域</summary>

```css
/* .objectUnSelected 及其子元素 */
pointer-events: none;  /* 不可交互 */
```

### 点击区域（Hit Box）

```css
/* svg rect.hitbox */
fill: none;
pointer-events: all;
stroke: none;  /* 不可见但可点击 */
```

</details>

## 线条样式

### 线宽

<details><summary>📋 模板 - 线宽与虚线模式</summary>

```css
/* 类名: .stroke-width-1 到 .stroke-width-10 */
/* #g1 .stroke-width-N { stroke-width: Npx } */
/* 1–10px 的线宽级别 */
```

### 虚线模式

```css
/* 实线 */
.stroke-dasharray-0 { stroke-dasharray: 0; }

/* 长虚线 */
.stroke-dasharray-1 { stroke-dasharray: 6, 6; }

/* 短虚线 */
.stroke-dasharray-2 { stroke-dasharray: 3, 10; }
```

</details>

## 原理图专用样式

### 导线颜色与选择

<details><summary>📋 模板 - 原理图专用样式</summary>

```css
/* 导线选择器: polyline[c_etype=wire] */

/* 设计管理器高亮 */
polyline[c_etype=wire].designManager_selected {
  stroke-width: 3 !important;  /* 选中时加粗 */
}
```

### 网络标签

```css
/* g[c_partid=part_netLabel_text] > path */
stroke: #5a5757;
stroke-linecap: inherit;
```

### 引脚点样式

```css
/* 默认 (#g1) */
fill: none;
stroke: none;
pointer-events: fill;

/* 当前部件 (#gCurParts) */
fill: silver (#C0C0C0);
fill-opacity: 0.6;
stroke: none;

/* 选中 (#g1 .selected) */
fill: silver;
fill-opacity: 0.6;
stroke: none;
```

</details>

## PCB 专用样式

### 绘图边框默认色

<details><summary>📋 模板 - PCB专用样式</summary>

```css
/* 默认绘图边框 */
color: #A00000;  /* 深红色 */
```

### 网络/飞线高亮

```css
/* 网络引导线 (默认隐藏) */
.net-guideline { display: none; }

/* 选中状态 */
.selected .net-guideline {
  display: inline/initial;
  stroke: #FFFFFF;
  stroke-dasharray: 3, 3;
}

/* 拖拽状态 */
.is-draging .net-guideline { display: none; }
```

</details>

## 字体系统（画布内）

### 字体族

<details><summary>📋 模板 - 字体族定义</summary>

```css
/* 类名: .fm-0 到 .fm-11 */
.fm-0  { font-family: 宋体; }
.fm-1  { font-family: "Times New Roman"; }
.fm-2  { font-family: Arial; }
.fm-3  { font-family: helvetica; }
.fm-4  { font-family: sans-serif; }
.fm-5  { font-family: monospace; }
.fm-6  { font-family: Tahoma; }
.fm-7  { font-family: "Courier New"; }
.fm-8  { font-family: "MS Gothic"; }
.fm-9  { font-family: "Arial Black"; }
.fm-10 { font-family: "Arial Narrow"; }
.fm-11 { font-family: Verdana; }
```

</details>

### 字重

<details><summary>📋 模板 - 字重/字号/字体样式</summary>

```css
/* 类名: .fw-1 到 .fw-9 */
/* 100–900, 步进100 */
.fw-normal { font-weight: 400; }
.fw-bold   { font-weight: 700; }
.fw-lighter { font-weight: lighter; }
.fw-bolder  { font-weight: bolder; }
```

### 字号

```css
/* 类名: .fs-* (单位: pt) */
/* 可用值: 4, 5.5, 6.5, 7, 7.5, 8, 9, 10, 11, 12, 14, 16, 18, 20, 22, 24, 26, 28, 36, 48, 72 */
```

### 字体样式

```css
.font-style-0 { font-style: normal; }
.font-style-1 { font-style: italic; }
.font-style-2 { font-style: inherit; }
```

</details>

## 标尺系统

### 标尺结构

<details><summary>📋 模板 - 标尺系统</summary>

```css
/* 标尺面板: .tabbar-panel.ruler-theme */
position: fixed;
z-index: 10;

/* 水平标尺: .rulerhc.ruler-theme */
/* canvas.rulerh */

/* 垂直标尺: .rulervc.ruler-theme */
/* canvas.rulerv */

/* 原点标记: .ruler-origin */
draggable: true;

/* 光标X指示器: .ruler-cursor-x */
/* 光标Y指示器: .ruler-cursor-y */

/* 辅助线: .ruler-auxiliary-box */
```

</details>

## 画布信息栏

### 坐标显示

<details><summary>📋 模板 - 画布信息栏组件</summary>

```css
/* 类名: .mousecoordination-container_VhoRF */
/* 显示 X, Y, dX, dY 坐标 */

/* 坐标数值 */
/* 类名: .mousecoordination-container-display-number_DmoNW */
```

### 缩放比例

```css
/* 类名: .canvas-scale-container_IG1wX */
/* 输入框: .canvas-scale-input_uuruJ */
```

### 网格大小

```css
/* 类名: .canvas-grid-size-container_e-PM- */
```

### 单位选择

```css
/* 类名: .canvas-unit-container_KlxAK */
```

### 网格样式

```css
/* 类名: .canvas-grid-style-container_7uP4w */
```

</details>

## 光标消息覆盖层

<details><summary>📋 模板 - 光标消息覆盖层</summary>

```css
/* 类名: .cursorMsg */
background: transparent;
display: none;
left: 0;
padding: 5px 10px;
pointer-events: none;
position: absolute;
top: 0;
z-index: 10;
```

</details>

## 文本编辑框（画布内）

<details><summary>📋 模板 - 文本编辑框</summary>

```css
/* #textBoxContainer */
background: var(--bg-color-input);
box-shadow: 0 0 10px 5px #666;
font-size: 12px;
padding: 2px;
position: absolute;
resize: both;

/* 提示文字 */
color: #978E8E;
```

</details>

## 一次性提示

<details><summary>📋 模板 - 一次性提示样式</summary>

```css
/* 类名: .one-time-tip */
background: rgba(0, 0, 0, .6);
color: #FFFFFF;
font-family: Arial;
padding: 10px;
position: absolute;
z-index: 4;

/* 强调文字 */
em { color: #FFFF00; }

/* 内容最大宽度 */
max-width: 700px;
```

</details>

## 隐藏文本模式

<details><summary>📋 模板 - 隐藏文本模式</summary>

```css
/* 类名: .hidetext */
.hidetext g text { display: none; }
.hidetext text,
text.hidetext { display: none; }
```

</details>

## 命令窗口

<details><summary>📋 模板 - 命令窗口</summary>

```css
/* #commandWin */
visibility: hidden;

/* 输入框: #enterCommand */
placeholder: "输入命令(ESC键退出)";

/* 关闭图标 */
font-size: 1.5rem;
```

</details>

## 3D 预览图标

| 图标名称 | 用途 |
|----------|------|
| `eda-3d-preview-front` | 正视图 |
| `eda-3d-preview-back` | 后视图 |
| `eda-3d-preview-top` | 顶视图 |
| `eda-3d-preview-bottom` | 底视图 |
| `eda-3d-preview-left` | 左视图 |
| `eda-3d-preview-right` | 右视图 |
| `eda-3d-preview-normalview` | 标准视图 |
| `eda-3d-preview-outlineview` | 轮廓视图 |
| `eda-3d-preview-gerberview` | Gerber 视图 |
| `eda-3d-preview-cross-section` | 截面视图 |
| `eda-3d-preview-explode` | 爆炸视图 |
| `eda-3d-model` / `eda-3d-model-new` | 3D 模型管理 |

## DRC/ERC 标记

<details><summary>📋 模板 - DRC/ERC标记</summary>

```css
/* DRC 面板: #drcResult */
display: none;

/* 按钮 */
#checkDRC   — 检查 DRC
#clearErrors — 清除错误

/* 工具栏图标 */
/* DRC: icon-eda-check-drc */
/* ERC: icon-eda-check-erc */

/* 日志区域 */
/* 原理图DRC日志 */
/* 面板DRC日志 */
/* 仿真ERC日志 */
```

</details>

## CSS 变量

| 变量 | 用途 |
|------|------|
| `--bg-color-input` | 文本编辑框背景 |
| `--bg-color-focus-input` | 输入框聚焦背景 |
| `--bg-color-project-blank-page` | 空白页/画布背景 |
| `--border-color-input` | 输入框边框 |
| `--border-color-focus-input` | 输入框聚焦边框 |
| `--common-bg-color` | 通用背景 |
| `--common-font-color` | 通用文字色 |
| `--font-color-input-placeholder` | 输入框占位文字色 |
