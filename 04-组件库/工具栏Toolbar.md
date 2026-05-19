# 工具栏 (Toolbar)


## 主工具栏

```css
/* 类名: .tool-bottom-container_lUlY0 */
height: 32px; /* 内项 30px */
background: var(--bg-color-toolbar); /* Light: #fff, Dark: #404040 */
```

### 底部分隔线
```css
border-bottom: calc(var(--has-bottom-border-toolbar) * 1px) solid var(--border-bottom-color-toolbar);
/* Light: #d1d1d1, Dark: #222 */
```

## 工具栏项

```css
/* 类名: .toolbar-bottom-item_MNZ-- */
padding-right: 4px;
```

### 图标尺寸
```css
width: 16px;
height: 16px;
```

## 图标着色系统 (CSS Filter)

### 默认图标
```css
filter: var(--icon-color-toolbar);
/* Light: invert(17%) sepia(6%) saturate(13%) hue-rotate(5deg) brightness(93%) contrast(88%) */
/* Dark: invert(100%) sepia(76%) saturate(72%) hue-rotate(247deg) brightness(120%) contrast(80%) */
```

### 悬停图标
```css
filter: var(--icon-color-hover-toolbar);
/* 蓝色: invert(55%) sepia(79%) saturate(4636%) hue-rotate(191deg) brightness(101%) contrast(101%) */
```

### 选中图标
```css
filter: var(--icon-color-selected-toolbar);
/* 同蓝色滤镜 */
```

### 禁用图标
```css
filter: var(--icon-color-disabled-toolbar);
/* 灰色: invert(92%) sepia(0%) saturate(5%)... */
cursor: default;
```

## 工具栏选中高亮

```css
background-color: var(--bg-toolbar-icon-selected);
/* Light: #e6f7ff */
/* Dark: #6283a2 */
```

## 下拉展开按钮

```css
position: absolute;
right: -8px;
top: 30px;
z-index: 900;
```

## 颜色选择器行

```css
width: 57px;
display: inline-flex;
```

## 浮动工具栏

```css
/* 类名: .pcb3d-toolbar-btn-container_Y-1HS */
/* 悬停 */
background-color: var(--bg-toolbar-icon-hover);
/* 选中 */
background-color: var(--bg-toolbar-icon-selected);

/* 图标 */
background-position: 50% 50%;
background-size: 100% 100%;
```
