# 四大面板详细规范 (Four Panel Specifications)

## 面板总览

| 面板 | 位置 | 默认宽度/高度 | 可调 | 背景 |
|------|------|--------------|------|------|
| 顶部面板 | 固定顶部 | 32px高 | 否 | var(--bg-color-top-bar) |
| 左侧面板 | 左侧 | ~220px宽 | 是(拖拽) | var(--bg-color-panel) |
| 右侧面板 | 右侧 | ~200-342px宽 | 是(拖拽) | var(--bg-color-panel) |
| 底部面板 | 底部 | min-height: 24px | 是(拖拽) | var(--bg-color-panel) |

---

## 一、顶部面板 (Top Panel)

### 1.1 整体结构

```
┌──────────────────────────────────────────────────────────────┐
│ .top-wrap (height: 32px, width: 100%)                        │
│ ┌────────┬──────────────────────────────┬─────────────────┐  │
│ │  Logo  │   菜单 + 搜索 + 用户区域       │  窗口控制按钮   │  │
│ │ 108px  │   flex-grow: 1               │   50px × 32px   │  │
│ └────────┴──────────────────────────────┴─────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

<details><summary>📋 模板 - 顶部面板各子区域CSS</summary>

### 1.2 Logo区域

```css
/* Logo容器 */
width: 108px;
height: 33px;
padding: 0 7px;

/* SVG Logo */
width: 96px;
height: 33px;
border: 0;
```

### 1.3 菜单按钮区

```css
/* 菜单容器 */
.top-bar-menu-container { display: flex; flex-grow: 1; }
.top-bar-menu { display: flex; align-items: center; flex-shrink: 0; }

/* 单个菜单按钮 */
.eda-menu-btn {
  height: 22px;
  line-height: 30px;
  margin-right: 4px;
  padding: 0 8px;
  border-radius: 2px;
  font-size: 14px;
  cursor: pointer;
}

/* 菜单按钮文本 */
.eda-menu-btn-top-text {
  font-size: 12px;
  border-radius: 2px;
}

/* 菜单按钮箭头 */
.eda-menu-btn-top-arrow {
  border-top-color: #fff;
}

/* 悬停态 */
background: var(--bg-color-hover-top-bar);    /* Light: #7aa2ff, Dark: #6283a2 */
text-shadow: 1px 0 0 currentColor;

/* 选中态 */
background: var(--bg-color-selected-top-bar);
text-shadow: 1px 0 0 currentColor;
```

### 1.4 搜索框

```css
background: var(--bg-color-top-search);    /* Light: #58f */
/* 内部输入框 */
background: hsla(0,0%,100%,.3);            /* 半透明白色 */
color: white;
```

### 1.5 用户区域

```css
/* 右侧区域包含 */
/* - 通知铃铛图标 */
/* - 用户头像 (标准26x26px, 圆形) */
/* - 版本信息 (font-size: 14px, line-height: 32px) */
```

### 1.6 窗口控制按钮

```css
width: 50px;
height: 32px;
background: transparent;
border: none;
color: white;

/* 悬停 */
background: hsla(0,0%,100%,.5);

/* 关闭按钮悬停 */
background: #e81123;    /* 红色 */
```

### 1.7 更多溢出菜单

```css
.tool-bottom-menu-more {
  width: 32px;
  height: 30px;
  cursor: pointer;
  position: relative;
}

/* 溢出菜单容器 */
min-height: 32px;
padding: 4px 8px;
border: 1px solid var(--border-color-top-bar-menu-more);
box-shadow: 0 1px 6px rgba(0,0,0,0.2);
z-index: 1100;
```

</details>

---

## 二、左侧面板 (Left Panel)

### 2.1 整体结构

```
┌─────────────────┐
│ 左侧面板 ~220px  │
│ ┌───────────────┐│
│ │ 标签页栏 25px  ││
│ │ [项目][库][..] ││
│ ├───────────────┤│
│ │ 搜索框         ││
│ │ margin:0 0 15px││
│ ├───────────────┤│
│ │               ││
│ │ 树形视图       ││
│ │ row: 26px     ││
│ │ icon: 16x16   ││
│ │               ││
│ │               ││
│ └───────────────┘│
└─────────────────┘
```

<details><summary>📋 模板 - 左侧面板各子区域CSS</summary>

### 2.2 容器

```css
width: 208px;                              /* 或 ~220px */
border-right: 1px solid var(--common-border-color-1);
padding: 5px;
flex-shrink: 0;
background: var(--bg-color-panel);

/* 内容区变体 */
width: 35%;
max-width: 384px;
border-right: 1px solid var(--common-border-color);
padding: 8px;
```

### 2.3 标签页栏

```css
/* 高度 */
height: 25px;      /* .left-tree-tab */
height: 27px;      /* .tab-area */

/* 背景 */
background: #f0f0f0;                    /* .left-tree-tab */
background: var(--common-bg-color);      /* .tab-area */

/* 底部分隔线 */
border-bottom: 1px solid #ccc;                    /* .left-tree-tab */
border-bottom: 1px solid var(--border-color-panel-tab);  /* .tab-area */

/* 标签项 - 固定宽度 */
width: 70px;
height: 25px;
line-height: 25px;

/* 标签项 - 自适应宽度 */
height: 23px;
line-height: 23px;
flex: 1;
text-align: center;

/* 激活态 */
background-color: var(--bg-color-selected-panel-tab);
border-bottom: none;
color: var(--font-color-selected-panel-tab);
font-weight: bolder;
```

### 2.4 搜索框

```css
.left-search-input {
  margin: 0 0 15px;
  padding-left: 8px;
  width: 100%;
}

.search-area {
  padding-left: 2px;
}
```

### 2.5 树形视图

```css
/* 容器 */
.tree-container { width: 100%; }

/* 行 */
.tree-rowline {
  min-height: 26px;
  display: flex;
  white-space: nowrap;
  word-break: break-all;
  position: relative;
  cursor: pointer;
  font-size: 12px;
}

/* 内容 */
.tree-content {
  padding: 3px 0 3px 3px;
  font-size: 12px;
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: flex-start;
}

/* 选中态 */
.tree-content-selected {
  background-color: var(--bg-color-selected-drop-down-menuItem);
  color: var(--font-color-selected-down-menuItem);
}

/* 禁用态 */
.tree-content-disabled {
  color: var(--font-color-disabled-drop-down-menuItem);
  pointer-events: none;
}

/* 标题 */
.tree-title { padding: 2px; }

/* 图标 */
.tree-icon {
  width: 16px;
  height: 16px;
  background-position: 50%;
  background-repeat: no-repeat;
  background-size: 16px 16px;
}

/* 展开/折叠 */
.tree-expand, .tree-collapse {
  width: 16px;
  height: 16px;
  filter: var(--icon-color-tree);
}

/* 标签 */
.tree-tag {
  background-color: #ecf5ff;
  border: 1px solid #d9ecff;
  border-radius: 2px;
  color: #409eff;
  display: inline-block;
  font-size: 12px;
  margin: 0 4px;
  padding: 0 4px;
  white-space: nowrap;
}

/* 标签-成功变体 */
.tree-tag-success {
  background-color: #f0f9eb;
  border-color: #e1f3d8;
  color: #67c23a;
}

/* 复选框列 */
.left-check {
  width: 13px;
  padding-left: 8px;
}

/* 选择区 */
.left-choose {
  width: 200px;
  height: calc(100% - 33px);
  margin-right: 10px;
}

/* 扩展复选框 */
.tree-extends-box {
  width: 14px;
  height: 14px;
  border: 1px solid rgba(0,0,0,0.4);
  box-sizing: border-box;
}
```

</details>

---

## 三、右侧面板 (Right Panel)

### 3.1 整体结构

```
┌──────────────────────┐
│ 右侧面板 ~200-342px   │
│ ┌────────────────────┐│
│ │ 面板头部            ││
│ │ 图页名 + 选中数     ││
│ ├────────────────────┤│
│ │ 属性行1            ││
│ │ 键50% | 值50%      ││
│ │ 属性行2            ││
│ │ 键50% | 值50%      ││
│ │ ────────────       ││
│ │ 折叠区段标题        ││
│ │ 属性行3            ││
│ │ ...                ││
│ ├────────────────────┤│
│ │ 预览区 397px        ││
│ │ (图片90x90)         ││
│ ├────────────────────┤│
│ │ 排序按钮 27px       ││
│ └────────────────────┘│
└──────────────────────┘
```

<details><summary>📋 模板 - 右侧面板各子区域CSS</summary>

### 3.2 容器

```css
/* 右侧面板 */
width: 45%;
/* 或 ~200-342px */

/* 右侧内容区 */
width: 65%;
max-width: 683px;
display: inline-block;
vertical-align: top;
```

### 3.3 面板头部

```css
/* 包含图页名称和选中数量 */
.head {
  /* 图页名称 */
  .head-title { /* 图页名称文本 */ }

  /* 选中数量 */
  .select_num { /* 当前选中元素数量 */ }
}
```

### 3.4 属性行

```css
/* 属性行容器 */
.property {
  display: flex;
  align-items: center;
}

/* 键区域 - 占50% */
.key_section {
  flex: 0 0 50%;
}

/* 键复选框 */
.key_checkbox {
  /* checkbox input + 指示器 */
  .input { /* checkbox input */ }
  .checkbox-inner { /* 指示器 */ }
}

/* 键文字 */
.key_text { /* 标签名 */ }

/* 可点击标签 (如 @创建日期) */
.key_text (clickable) {
  color: rgb(24, 144, 255);    /* #1890ff */
  cursor: pointer;
}

/* 值区域 - 占剩余宽度 */
.value_section { /* 剩余宽度 */ }

/* 值复选框 */
.value_checkbox { /* 值区复选框 */ }

/* 值内容 */
.content {
  overflow: hidden;
  width: 100%;
  height: 100%;
}
```

### 3.5 折叠区段

```css
/* 折叠区域容器 */
.lc-collapse-box { /* 折叠区域 */ }

/* 折叠标题栏 */
.lc-collapse-header {
  background-color: var(--common-bg-color-panel-header);
  /* data-status="open" 表示展开 */
}
```

### 3.6 带对话框按钮的输入

```css
.input_open_dialog {
  display: flex;
  height: 24px;
  width: 100%;
  /* 输入框 + 打开对话框按钮 */
}
```

### 3.7 多行文本输入

```css
.textarea {
  color: var(--font-color-input);
}
```

### 3.8 预览区域

```css
.preview {
  height: 397px;
  width: 100%;
  overflow-y: auto;
}
```

### 3.9 图片区域

```css
.left-img {
  height: 90px;
  width: 90px;
  margin-right: 10px;
}
```

### 3.10 排序按钮组

```css
.order-button-group {
  height: 27px;
  display: flex;
}
```

### 3.11 面板顶部间距

```css
height: 8px;    /* 面板内容顶部留白 */
```

</details>

---

## 四、底部面板 (Bottom Panel)

### 4.1 整体结构

```
┌──────────────────────────────────────┐
│ 底部面板 min-height: 24px             │
│ ┌──────────────────────────────────┐ │
│ │ 标签页栏                          │ │
│ │ [DRC][ERC][网络表][搜索]           │ │
│ ├──────────────────────────────────┤ │
│ │                                  │ │
│ │ 内容区                            │ │
│ │ (表格/列表/树形视图)               │ │
│ │                                  │ │
│ │ 表头: 25px, 行: 交替色             │ │
│ └──────────────────────────────────┘ │
└──────────────────────────────────────┘
```

<details><summary>📋 模板 - 底部面板各子区域CSS</summary>

### 4.2 容器

```css
#layoutBottom {
  min-height: 24px;
  background: var(--bg-color-panel);
  border-top: 1px solid var(--common-border-color);
}

.bottom-table-wrap {
  height: 100%;
  width: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
```

### 4.3 标签页栏

```css
/* 同标签页组件规范 */
/* 见 04-组件库/标签页Tabs.md */

/* 标签项 */
height: 23px;
line-height: 23px;
font-size: 12px;
padding: 3px 18px;

/* 激活态 */
background: var(--bg-color-selected-panel-tab);
border-top: 3px solid #1890ff;     /* 顶部指示线 */
```

### 4.4 内容区

```css
/* 表格 */
/* 同表格组件规范, 见 04-组件库/表格Table.md */

/* 分隔线 */
border-bottom: 1px solid #d1d1d1;
```

### 4.5 底部定位工具类

```css
.bottom-0  { bottom: 0; }
.bottom-1  { bottom: 4px; }
.bottom-2  { bottom: 8px; }
.bottom-3  { bottom: 12px; }
.bottom-4  { bottom: 16px; }
.bottom-6  { bottom: 24px; }
.bottom-8  { bottom: 32px; }
.bottom-10 { bottom: 40px; }
```

</details>

---

<details><summary>📖 背景 - 面板分隔线与面板间关系</summary>

## 五、面板分隔线 (Panel Dividers)

### 5.1 分隔线切换器

```css
/* 左右分隔线 */
.layout-toggler {
  width: 5px;
  cursor: col-resize;
  z-index: 10;
  background: var(--border-color-panel-divider);
}

/* 底部分隔线 */
.layout-toggler {
  height: 5px;
  cursor: row-resize;
  z-index: 10;
  background: var(--border-color-panel-divider);
}

/* 内部toggle */
.layout-toggler > div {
  width: 1px;     /* 水平分隔线 */
  /* 或 height: 1px; 垂直分隔线 */
}

/* 关闭状态 */
width/height: 0;
visibility: hidden;
```

---

## 六、面板间关系

```
布局方向: flex
┌─── .top-wrap (flex, 32px固定) ──────────────────────┐
├─── 主内容区 (flex, flex-grow: 1) ──────────────────┤
│    ├── 左侧面板 (flex-shrink: 0, ~220px)            │
│    ├── 分隔线 (5px)                                  │
│    ├── 画布 (flex-grow: 1)                           │
│    ├── 分隔线 (5px)                                  │
│    └── 右侧面板 (flex-shrink: 0, ~200-342px)        │
├─── 分隔线 (5px) ──────────────────────────────────┤
├─── 底部面板 (min-height: 24px) ───────────────────┤
├─── 状态栏 (23px) ─────────────────────────────────┤
└──────────────────────────────────────────────────┘
```

</details>
