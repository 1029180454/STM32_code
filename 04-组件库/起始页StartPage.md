# 起始页 (Start Page)

## 容器

<details><summary>📋 模板 - 容器CSS</summary>

```css
/* 类名: .start-page-container_N-nfN */
min-height: 100%;
display: flex;
```

### 左侧页面
```css
/* 类名: .start_left_page_KyUqw */
width: calc(80% - 8px);
display: flex;
flex-direction: column;
```

</details>

## 轮播图

<details><summary>📋 模板 - 轮播图CSS</summary>

```css
/* 类名: .carousel-chart_cjoui */
height: auto;
overflow: hidden;
padding-bottom: 25%;
position: relative;
width: 100%;
```

### 轮播图片
```css
/* 类名: .carousel-chart-img_5zr-K */
height: 100%;
position: absolute;
/* 内部链接 */
display: inline-block;
height: 100%;
overflow: hidden;
```

### 分页圆点
```css
/* 类名: .carousel-chart-pagination-dot_j5x5r */
background: #fff;
border-radius: 50%;
cursor: pointer;
display: inline-block;
height: 8px;
margin-right: 12px;
width: 8px;
position: absolute;
bottom: 14px;
text-align: center;
width: 100%;

/* 悬停 */
background: #40a9ff;

/* 激活 */
background: #1890ff;
```

### 导航箭头
```css
/* 类名: .carousel-chart-prev / .carousel-chart-next */
color: #fff;
cursor: pointer;
opacity: .5;
transition: opacity .15s ease;
width: 15%;

/* 悬停/聚焦 */
opacity: .9;

/* 箭头图标 */
height: 20px;
width: 20px;
```

</details>

## 快速启动区

<details><summary>📋 模板 - 快速启动区CSS</summary>

```css
/* 类名: .editor_start_use_page_ZZJRz */
display: flex;
flex: 1;
overflow-x: auto;
overflow-y: hidden;
padding: 10px 0;
```

### 快速启动区域
```css
/* 类名: .use_page_quick_start_N-reG */
flex: 0 1 50%;
min-width: 190px;
padding: 8px;
vertical-align: top;
color: var(--common-font-color);
```

### 动作项 (新建/导入/其他)

```css
/* 类名: .new-list / .import-list / .other-list (通用 .item_qIsDM) */
background-position: center 8px;
background-repeat: no-repeat;
background-size: 36px;
box-sizing: border-box;
cursor: pointer;
float: left;
margin-bottom: 6px;
padding: 54px 6px 4px;
position: relative;
text-align: center;
width: 80px;
```

### 项目卡片阴影
```css
/* 类名: .item_qIsDM */
box-shadow: 1px 1px 6px var(--common-border-color-1);
```

### 项目内分割线
```css
/* 类名: .item_qIsDM::after */
background: var(--common-border-color-1);
content: "";
display: block;
height: 1px;
left: 50%;
margin-left: -40%;
position: absolute;
top: 50px;
width: 80%;
```

### 服务工具网格
```css
/* 类名: .service-tool-grids_uZkLO > a.tool-grid_HN--v */
position: relative;
/* 悬停 */
background: var(--common-hover-bg-color);
```

</details>

## 主题背景色

| 变量 | Light | Dark |
|------|-------|------|
| `--bg-color-startPage` | `#fff` | `#353535` |
