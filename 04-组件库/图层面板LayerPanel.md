# 图层管理面板 (Layer Panel)


## 面板容器

```css
/* 类名: .layer-main-container_gShSU */
background: var(--bg-color-panel);
border-left: 0;
```

## 标签栏

```css
height: 26px;
font-size: 12px;
```

## 图层行

```css
height: 24px;
```

### 行内单元格

| 区域 | 宽度 | Flex |
|------|------|------|
| 活跃颜色指示器 | `35px` | `flex: 0 0 35px` |
| 可见性切换 | `32px` | `flex: 0 0 32px` |
| 锁定切换 | 自适应 | — |
| 图层名 | 自适应 | `flex: 1` |

## 悬停/选中状态

```css
/* 悬停 */
background-color: var(--bg-color-hover-layer-panel-tab);
/* Light: #efefef, Dark: #6283a2 */

/* 选中 */
background-color: var(--bg-color-selected-layer-panel-tab);
/* Light: #faebd7 (杏色), Dark: #4e4e4e */
```

## 分组箭头

```css
/* CSS 三角形 */
border-left: 6px solid transparent;
border-right: 6px solid transparent;
border-top: 6px solid #ccc;

/* 展开: transform: rotate(-90deg) */
/* 折叠: transform: rotate(-45deg) */
```

## 图标

### 尺寸
```css
width: 16px;
height: 16px;
```

### 眼睛图标 (可见性)
- SVG base64 编码
- 通过 CSS filter 着色

### 锁定图标

```css
/* 锁定状态 */
color: rgba(85,122,234,.84); /* 蓝色 */
filter: invert(46%) sepia(90%) saturate(2771%) hue-rotate(190deg);

/* 解锁状态 */
opacity: 0.45;
/* 灰色滤镜 */
```

## PCB 层条 (深色)

```css
background: #464646; /* 层条背景 */
background: #363636; /* 层项背景 */
background: #515151; /* 选中层项 */
background: #545454; /* 箭头按钮背景 */
background: #5f5f5f; /* 悬停态背景 */
```
