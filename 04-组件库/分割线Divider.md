# 分割线 (Divider / Separator)

## 面板分割线

### 垂直分割线（左右面板调整）

<details><summary>📋 模板 - 面板垂直分割线CSS</summary>

```css
/* 类名: .split-line_by2YD */
border: none;
cursor: col-resize;
font-size: 1px;
height: 100%;
left: -5px;
margin: 0;
overflow: hidden;
padding: 0;
position: absolute;
top: 0;
width: 5px;
background-color: var(--border-color-panel-divider);

/* 悬停 */
visibility: visible;
```

</details>

### 底部面板分割线

<details><summary>📋 模板 - 底部面板分割线CSS</summary>

```css
/* 类名: .bottomBar-splitLine */
border: none;
cursor: col-resize;
flex-shrink: 0;
font-size: 1px;
height: 100%;
margin: 0;
overflow: hidden;
padding: 0;
position: relative;
width: 5px;
z-index: 99999;
```

</details>

### 关闭状态

<details><summary>📋 模板 - 分割线关闭状态CSS</summary>

```css
/* 类名: .bottomBar-splitLine.close */
overflow: visible;

/* 切换按钮 */
.bottomBar-splitLine.close > div.toggle::before {
  content: "";
  display: block;
  height: 100%;
  left: -3px;
  position: relative;
  width: 3px;
}
```

</details>

## 布局切换器

<details><summary>📋 模板 - 布局切换器CSS</summary>

```css
/* 类名: .layout-toggler */
box-sizing: border-box;
cursor: col-resize;
height: 100%;
margin: 0;
overflow: hidden;
padding: 0;
position: absolute;
top: 0;
z-index: 10;
left: -5px;

/* 管理器切换器（水平） */
/* 类名: .layout-toggler-manager */
background: #e0e0e0;
cursor: row-resize;
font-size: 1px;
height: 4px;
width: 100%;
z-index: 1;
```

</details>

## 工具栏分割线

### 水平分割线

<details><summary>📋 模板 - 水平分割线CSS</summary>

```css
/* 类名: .splitLine */
background: #aaa;
width: 1px;

/* 类名: .splitLine_4PC3a */
background: var(--border-color-panel-divider);
height: 16px;
width: 1px;
```

</details>

### 按钮间分割线

<details><summary>📋 模板 - 按钮间分割线CSS</summary>

```css
/* 类名: .split-line */
background: #dcdcdc;
height: 16px;
width: 1px;
```

</details>

### 垂直分割线（通用）

<details><summary>📋 模板 - 垂直分割线通用CSS</summary>

```css
/* 类名: .vertical-separator */
display: inline-block;
min-width: 1px;
```

</details>

### 垂直分割线（SDS风格）

<details><summary>📋 模板 - SDS垂直分割线CSS</summary>

```css
/* 类名: .vertical-divider */
position: absolute;
width: 1px;
height: 12px;
background: var(--sds-color-grey-line2-normal, rgba(114, 118, 139, .16));
top: 6px;
right: 26px;
```

</details>

### 水平分割线（SDS风格）

<details><summary>📋 模板 - SDS水平分割线CSS</summary>

```css
/* 类名: .divider */
width: 1px;
height: 56px;
margin: 0 6px;
background-color: #eaddf6;
```

</details>

## 数据网格按钮分隔线

<details><summary>📋 模板 - 数据网格按钮分隔线CSS</summary>

```css
/* 类名: .datagrid-btn-separator */
border-left: 1px solid #ccc;
border-right: 1px solid #fff;
float: left;
height: 24px;
margin: 2px 1px;
```

</details>

## 对话框工具栏分隔线

<details><summary>📋 模板 - 对话框工具栏分隔线CSS</summary>

```css
/* 类名: .dialog-tool-separator */
border-left: 1px solid #ccc;
border-right: 1px solid #fff;
float: left;
height: 24px;
margin: 2px 1px;
```

</details>

## 菜单分隔线

### Ant Design 菜单分隔线

<details><summary>📋 模板 - Ant Design菜单分隔线CSS</summary>

```css
/* 类名: .ant-dropdown-menu-item-divider */
height: 1px;
margin: 4px 0;
overflow: hidden;
line-height: 0;
background-color: rgba(5, 5, 5, 0.06);
```

</details>

### SDS 菜单分隔线

<details><summary>📋 模板 - SDS菜单分隔线CSS</summary>

```css
/* Tailwind 组合类 */
.ant-menu-item-divider { margin-left: 12px; margin-right: 12px; }
.ant-menu-item-divider { margin-top: 20px; margin-bottom: 20px; }
.ant-menu-item-divider { height: 1px; }
.ant-menu-item-divider { border-style: none; }
.ant-menu-item-divider { background-color: var(--sds-color-grey-line2-normal, rgba(114, 118, 139, .16)); }
```

</details>

### 预设列表分隔线

<details><summary>📋 模板 - 预设列表分隔线CSS</summary>

```css
/* 类名: .presetlist-separator_v0znE */
background-color: var(--separator-color-drop-down-menu);
display: block;
height: 1px;
margin: 1px 2px;
```

</details>

## 分隔线切换器高亮

<details><summary>📋 模板 - 切换器高亮CSS</summary>

```css
/* 类名: .divider-toggler */
background: #e0e0e0;

/* 高亮状态 */
/* 类名: .divider-toggler .divider-hightlight */
background: #39f !important;
```

</details>

## 面板边框分割线

### 常用 CSS 变量分割线

<details><summary>📋 模板 - CSS变量分割线引用</summary>

```css
/* 面板分割线变量 */
border-color: var(--border-color-panel-divider);

/* 面板标签分割线 */
border-color: var(--border-color-panel-tab);

/* 表格分割线 */
border-color: var(--table-border-color);

/* 通用分割线 */
border-color: var(--common-border-color);
border-color: var(--common-border-color-1);
border-color: var(--common-border-color-2);

/* 下拉菜单分隔线 */
background-color: var(--separator-color-drop-down-menu);
```

</details>

### 常用分割线颜色值

| 变量 | 用途 | 硬编码备选 |
|------|------|-----------|
| `--border-color-panel-divider` | 面板间分割 | — |
| `--border-color-panel-tab` | 标签面板分割 | — |
| `--common-border-color` | 通用边框 | — |
| `--common-border-color-1` | 通用分割1 | — |
| `--separator-color-drop-down-menu` | 下拉菜单分隔 | — |
| `--sds-color-grey-line2-normal` | SDS灰线 | `rgba(114, 118, 139, .16)` |
| `#ccc` | 旧版分隔线 | — |
| `#dcdcdc` | 工具栏分隔 | — |
| `#aaa` | 通用细线 | — |
| `#eaddf6` | 紫色分割 | — |

## 拖拽调整条

<details><summary>📋 模板 - 拖拽调整条CSS</summary>

```css
/* 类名: .resizebar */
background: #04ff52;  /* 调试用颜色 */
cursor: col-resize;
height: 100%;
opacity: 0;  /* 默认不可见 */
position: absolute;
right: -2px;
width: 4px;
z-index: 2;

/* 悬停时通过JS控制 opacity */
```

</details>

## 栅格分割线

<details><summary>📋 模板 - 栅格分割线CSS</summary>

```css
/* 类名: .barSpliter */
background: var(--common-bg-color);
height: 100%;
left: 33.3%;
position: absolute;
top: 0;
width: 1px;
z-index: 9;
```

</details>

## 分割线规范原则

- **宽度**: 面板分割线 5px，UI内分割线 1px
- **颜色**: 面板分割线使用 CSS 变量，UI内分割线使用 `#ccc`/`#dcdcdc`
- **交互**: 面板分割线使用 `col-resize`/`row-resize` 光标
- **菜单分隔**: 1px 高度，4px 上下间距，`rgba(5,5,5,0.06)` 或 `var(--separator-color-drop-down-menu)`
- **按钮分隔**: 左右各1px边框（左灰右白），形成凹槽效果
