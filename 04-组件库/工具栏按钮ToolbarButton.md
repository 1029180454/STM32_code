# 工具栏按钮 (Toolbar Button)

> **强制规则**: 底部工具栏按钮固定尺寸 `27×27px`，hover 时 `30×30px`，`border-radius:3px`。图标 `16×16px`。

## 禁止事项

- ❌ 禁止按钮尺寸使用非 `27px`
- ❌ 禁止 hover 尺寸使用非 `30px`
- ❌ 禁止 border-radius 使用非 `3px`
- ❌ 禁止图标尺寸使用非 `16×16`

## 工具栏按钮 (.toolbar-bottom-item)

<details><summary>📋 模板 - 工具栏按钮CSS</summary>

```css
.toolbar-bottom-item {
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 3px;
  box-sizing: border-box;
  cursor: pointer;
  height: 27px;
  justify-content: center;
  text-align: center;
  width: 27px;
}

/* 图标 */
.toolbar-bottom-item > span {
  display: inline-block;
  filter: var(--icon-color-toolbar);
  font-size: 16px;
  height: 16px;
  padding: 0;
  width: 16px;
}

/* 悬停 */
.toolbar-bottom-item:hover {
  background-color: var(--bg-toolbar-icon-hover);
  border: none;
  height: 30px;
}
.toolbar-bottom-item:hover span {
  filter: var(--icon-color-hover-toolbar);
}

/* 禁用 */
.toolbar-bottom-item.toolbar-button-disable {
  cursor: default;
}
.toolbar-bottom-item.toolbar-button-disable span {
  filter: var(--icon-color-disabled-toolbar);
}

/* 高亮选中 */
.toolbar-bottom-item.toolbar-bottom-light-high {
  background-color: var(--bg-toolbar-icon-selected);
  color: #1890ff;
  height: 30px;
}
.toolbar-bottom-item.toolbar-bottom-light-high span {
  filter: var(--icon-color-selected-toolbar);
}
```

</details>

## 带下拉菜单的工具按钮 (.toolbar-bottom-item-menu)

<details><summary>📋 模板 - 带下拉菜单工具按钮CSS</summary>

```css
/* 外层容器 */
.toolbar-bottom-item-menu {
  display: flex;
  align-items: center;
  box-sizing: border-box;
  height: 30px;
  position: relative;
}

/* 图标按钮 */
.toolbar-bottom-item-menu-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 3px;
  cursor: pointer;
  height: 27px;
  width: 27px;
}

.toolbar-bottom-item-menu-icon > span {
  background-repeat: no-repeat;
  background-size: 16px 16px;
  display: inline-block;
  filter: var(--icon-color-toolbar);
  font-size: 16px;
  height: 16px;
  padding: 0;
  width: 16px;
}

/* 禁用 */
.toolbar-bottom-item-menu-icon.toolbar-button-disable {
  cursor: default;
}
```

</details>

## 顶部菜单栏按钮 (.top-bar-menu-btn)

<details><summary>📋 模板 - 顶部菜单栏按钮CSS</summary>

```css
div[class*="eda-menu-btn"] {
  color: var(--font-color-top-bar);
  height: 22px;
  line-height: 30px;
  margin-right: 4px;
  vertical-align: middle;
}

/* 顶部按钮 */
span[class*="eda-menu-btn-top"] {
  border-radius: 2px;
  color: var(--font-color-top-bar);
  padding: 0 8px;
}

/* 顶部按钮 hover */
span[class*="eda-menu-btn-top"]:hover {
  background: var(--bg-color-hover-top-bar);      /* Light: #7aa2ff, Dark: #6283a2 */
  color: var(--font-color-hover-top-bar);
  text-shadow: 1px 0 0 currentColor;
}

/* 选中态 */
span[class*="eda-menu-btn-active"] {
  background: var(--bg-color-selected-top-bar);    /* Light: #7aa2ff, Dark: #6283a2 */
  color: var(--font-color-selected-top-bar);
  text-shadow: 1px 0 0 currentColor;
}
```

</details>

## CSS变量

| 变量 | Light | Dark |
|------|-------|------|
| `--bg-toolbar-icon-hover` | ? | ? |
| `--icon-color-toolbar` | ? | ? |
| `--icon-color-hover-toolbar` | ? | ? |
| `--icon-color-selected-toolbar` | ? | ? |
| `--icon-color-disabled-toolbar` | ? | ? |
| `--bg-toolbar-icon-selected` | ? | ? |
| `--font-color-top-bar` | `#fff` | ? |
| `--bg-color-hover-top-bar` | `#7aa2ff` | `#6283a2` |
| `--bg-color-selected-top-bar` | `#7aa2ff` | `#6283a2` |

## 模板

### 底部工具栏按钮组

<details><summary>📋 模板 - 底部工具栏按钮组HTML</summary>

```html
<div style="display:flex; align-items:center; gap:2px;">
  <div class="toolbar-bottom-item" title="撤销">
    <span class="icon-eda-undo"></span>
  </div>
  <div class="toolbar-bottom-item toolbar-button-disable" title="重做">
    <span class="icon-eda-redo"></span>
  </div>
  <div class="toolbar-bottom-item toolbar-bottom-light-high" title="选择">
    <span class="icon-eda-select"></span>
  </div>
</div>
```

</details>

### 顶部菜单项

<details><summary>📋 模板 - 顶部菜单项HTML</summary>

```html
<div class="eda-menu-btn">
  <span class="eda-menu-btn-top">文件</span>
</div>
<div class="eda-menu-btn">
  <span class="eda-menu-btn-top">编辑</span>
</div>
<div class="eda-menu-btn">
  <span class="eda-menu-btn-top">视图</span>
</div>
```

</details>
