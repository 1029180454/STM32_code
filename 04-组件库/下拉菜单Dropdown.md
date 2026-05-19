# 下拉菜单 (Dropdown Menu)

> **强制规则**: 下拉菜单必须通过 CSS 变量实现双主题。悬停色使用 `--bg-color-hover-drop-down-menuItem`（Light:`#e6f7ff`/Dark:`#6283a2`）和 `--font-color-hover-drop-down-menuItem`（Light:`#1890ff`/Dark:`#e5e5e5`），不得硬编码色值。下拉触发器高度 `24px`（与输入框等高），宽度 `min-width:96px`（不比按钮窄），不得使用原生 `<select>` 元素。

## 禁止事项

- ❌ 禁止使用 Ant Design Dropdown 样式（无 `.ant-dropdown` 类）
- ❌ 禁止使用原生 `<select>` 元素（浏览器无法控制下拉选项颜色，必须自定义dropdown组件+CSS变量）
- ❌ 禁止硬编码悬停色值（必须用 `var(--bg-color-hover-drop-down-menuItem)` 和 `var(--font-color-hover-drop-down-menuItem)`）
- ❌ 禁止悬停文字色使用白色（Light模式是 `#1890ff`，不是白色）
- ❌ 禁止菜单项高度非 28px
- ❌ 禁止下拉选项项高度非 24px
- ❌ 禁止下拉触发器高度非 24px（与输入框等高）
- ❌ 禁止下拉触发器宽度小于按钮宽度（`min-width:96px`）
- ❌ 禁止菜单项字号非 12px
- ❌ 禁止使用 `border-radius: 4px` 以上圆角
- ❌ 禁止使用 `box-shadow` 超过 `0 1px 6px rgba(0,0,0,0.2)`
- ❌ 禁止禁用色使用 `#999` 或其他灰色（固定 `#868686` Light / `#8d8d8d` Dark）

## 菜单容器

<details><summary>📋 模板 - 菜单容器CSS</summary>

```css
/* 类名: .eda-menu_Evt3D */
background: var(--bg-color-drop-down-menu); /* Light: #fff, Dark: #404040 */
border: 1px solid var(--border-color-drop-down-menu); /* Light: #d9d9d9, Dark: #222 */
box-shadow: 0 1px 6px rgba(0,0,0, calc(var(--has-shadow-drop-down-menu) * .2));
min-width: 150px;
```

</details>

## 菜单项

<details><summary>📋 模板 - 菜单项基础CSS</summary>

```css
/* 类名: .eda-menu-item_g86Ag */
height: 28px;
line-height: 28px;
font-size: 12px;
padding: 0 12px 0 32px;
cursor: pointer;
```

### 左侧指示箭头

```css
border-left: 4px solid var(--font-color-drop-down-menuItem);
```

### 快捷键文本

```css
font-family: "Arial Regular";
font-size: 12px;
position: absolute;
right: 12px;
```

</details>

## 菜单项状态

```css
/* 悬停（.eda-menu-item-active） */
background: var(--bg-color-hover-drop-down-menuItem); /* Light: #e6f7ff, Dark: #6283a2 */
color: var(--font-color-hover-drop-down-menuItem);     /* Light: #1890ff, Dark: #e5e5e5 */

/* 选中（.selected） */
background: var(--bg-color-selected-drop-down-menuItem); /* Light: #e6f7ff, Dark: #6283a2 */
color: var(--font-color-selected-down-menuItem);         /* Light: #1890ff, Dark: #e5e5e5 */

/* 禁用（.eda-menu-item-disable） */
cursor: default;
color: var(--font-color-disabled-drop-down-menuItem); /* Light: #868686, Dark: #8d8d8d */
pointer-events: none;
/* 图标 */
opacity: 0.5;
```

## 下拉选择器 (option-list / select)

<details><summary>📋 模板 - 下拉选择器CSS</summary>

```css
/* 选项列表容器 */
.option-wrap-body {
  background-color: var(--bg-color-input);
  border: 1px solid var(--border-color-drop-down-menu);
  border-radius: 2px;
  box-shadow: 0 0 15px rgba(50, 50, 50, 0.3);
}

.option-list {
  background-color: var(--bg-color-drop-down-menu);
  overflow: auto;
}

/* 选项项 */
.option-list-item {
  height: 24px;
  display: flex;
  align-items: center;
  color: var(--font-color-drop-down-menuItem);
  cursor: pointer;
  padding: 0 7px;
}

/* 选项悬停 */
.option-list-item.hovered {
  background-color: var(--bg-color-hover-drop-down-menuItem);
  color: var(--font-color-hover-drop-down-menuItem);
}

/* 选项选中 */
.option-list-item.selected {
  background-color: var(--bg-color-selected-drop-down-menuItem);
  color: var(--font-color-selected-down-menuItem);
}

/* 选项禁用 */
.select-item-disabled {
  color: var(--font-color-disabled-drop-down-menuItem);
  pointer-events: none;
}
```

</details>

## 完整CSS变量

| 变量 | Light | Dark |
|------|-------|------|
| `--bg-color-drop-down-menu` | `#fff` | `#404040` |
| `--bg-color-drop-down-menuItem` | `#fff` | `#404040` |
| `--bg-color-hover-drop-down-menuItem` | `#e6f7ff` | `#6283a2` |
| `--bg-color-selected-drop-down-menuItem` | `#e6f7ff` | `#6283a2` |
| `--border-color-drop-down-menu` | `#d9d9d9` | `#222` |
| `--font-color-drop-down-menuItem` | `#333` | `#e5e5e5` |
| `--font-color-hover-drop-down-menuItem` | `#1890ff` | `#e5e5e5` |
| `--font-color-selected-down-menuItem` | `#1890ff` | `#e5e5e5` |
| `--font-color-disabled-drop-down-menuItem` | `#868686` | `#8d8d8d` |
| `--separator-color-drop-down-menu` | CSS变量 | CSS变量 |
| `--icon-color-drop-down-menuItem` | CSS filter | CSS filter |

## 分隔线

<details><summary>📋 模板 - 分隔线CSS</summary>

```css
border-bottom: 1px solid var(--separator-color-drop-down-menu);
```

</details>

## 子菜单指示器

<details><summary>📖 背景 - 子菜单指示器</summary>

```css
/* 右箭头三角形 */
/* 选中指示器: 左侧 4px 实线边框 */
```

</details>

## 工具栏下拉菜单

<details><summary>📋 模板 - 工具栏下拉菜单CSS</summary>

```css
position: absolute;
right: -8px;
top: 30px;
z-index: 900;
```

</details>
