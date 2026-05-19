# 右键菜单 (Context Menu)

> **强制规则**: 右键菜单复用下拉菜单样式，背景 `#fff`(Light) / `#404040`(Dark)，菜单项高度 `28px`，字号 `12px`，通过 CSS 变量支持双主题。

## 禁止事项

- ❌ 禁止使用浏览器原生右键菜单替代自定义菜单
- ❌ 禁止菜单项高度非 `28px`
- ❌ 禁止使用非 `12px` 字号
- ❌ 禁止悬停背景使用纯蓝色（固定下拉菜单的悬停色）

## 菜单容器

<details><summary>📋 模板 - 菜单容器CSS</summary>

```css
/* 类名: .ctxmenu-ulist */
margin: 0;
padding: 4px 0;
```

</details>

## 菜单项

<details><summary>📋 模板 - 菜单项CSS</summary>

```css
/* 类名: .ctxmenu-item */
background-color: #fff;     /* Light */
font-size: 12px;
height: 31px;
margin: 0;
padding: 0 2px;
position: relative;
```

### 菜单项内容
```css
/* 类名: .ctxmenu-item-content */
display: flex;
width: 100%;
justify-content: space-between;
```

### 文本区
```css
/* 类名: .ctxmenu-item-text */
overflow: hidden;
text-align: left;
text-overflow: ellipsis;
white-space: nowrap;
width: 100%;
```

### 标签区 (左侧图标/标记)
```css
/* 类名: .ctxmenu-item-tag */
width: 24px;
flex: 0 0 24px;
text-align: left;
```

### 展开箭头 (右侧)
```css
/* 类名: .ctxmenu-item-extend-icon */
border: 5px dashed transparent;
border-left: 5px solid #666;
height: 0;
overflow: hidden;
position: absolute;
right: 6px;
top: 10px;
width: 0;
```

### 快捷键提示区
```css
/* 类名: .ctxmenu-item-tips-extend */
text-align: right;
flex: 0 0 30px;
padding-right: 13px;
position: relative;
top: 1px;
```

</details>

## 分隔线

<details><summary>📋 模板 - 分隔线CSS</summary>

```css
/* 类名: .ctxmenu-item-separate::after */
background-color: #d9d9d9;
content: " ";
display: block;
height: 1px;
width: 100%;
```

</details>

## 状态

| 状态 | 效果 |
|------|------|
| 悬停 | `background: #e6f7ff` |
| 选中 | `background: #e6f7ff; color: #1890ff` |
| 禁用 | `color: #999; cursor: default` |
| 选中标签 | `border-color: #093` (绿色) |

## 文件树右键菜单

<details><summary>📋 模板 - 文件树右键菜单CSS</summary>

```css
/* 类名: .tr-menu-* */
font-size: 12px;
min-width: 135px;
```

### 文件夹项
```css
/* 类名: .tr-menu-item-folder */
border-bottom: 1px solid var(--border-color-panel-divider);
/* 悬停 */
background-color: #e6f7ff;
```

### 叶子项
```css
/* 类名: .tr-menu-item-leaf */
display: flex;
width: 100%;
justify-content: space-between;
line-height: 16px;
```

### 展开/折叠图标
```css
/* 类名: .tr-menu-folder-exticon */
border: 5px dashed transparent;
border-left: 5px solid #666;
height: 0;
transform: rotate(90deg) translate3d(2px, 1px, 0);
```

</details>
