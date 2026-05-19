# 表格 (Table)


## 表格组件

```css
/* 类名: .lc-table_RqTIK */
```

## 表头

```css
background: var(--bg-color-table-header); /* Light: #ebebeb, Dark: #5e5e5e */
height: 25px;
border-color: var(--border-color-table-header); /* Light: #e1e1e1, Dark: #222 */
position: sticky;
top: 0;
```

### 排序箭头
```css
/* CSS 三角形 */
border: 6px solid transparent;
color: var(--icon-color-table-header);
```

## 表格行

```css
/* 奇数行 */
background: var(--bg-color-table-row); /* Light: #fff, Dark: #3b3b3b */

/* 偶数行 */
background: var(--bg-color-1-table-row); /* Light: #f5f5f5, Dark: #4e4e4e */
```

### 行状态

```css
/* 悬停 */
background: var(--bg-color-hover-tr); /* Light: #e6f7ff, Dark: #434950 */
color: #1890ff; /* Light */

/* 选中 */
background: var(--bg-color-selected-tr); /* Light: #e6f7ff, Dark: #434950 */

/* 禁用 */
background: var(--bg-color-disabled-td); /* Light: #e9e9e9, Dark: #484848 */
color: var(--font-color-disabled-td); /* Light: #868686, Dark: #aeaeae */
```

## 单元格

```css
/* 悬停 */
background: var(--bg-color-hover-td); /* Light: #e6f7ff, Dark: #6283a2 */

/* 选中 */
border-color: var(--border-color-selected-td); /* #1890ff */

/* 边框 */
border-color: var(--border-color-table-body); /* Light: #e3e3e3, Dark: #222 */
```

## 状态行颜色

| 状态 | Light | Dark |
|------|-------|------|
| 未检查 | `#e6f7ff` | `#2e2e49` |
| 预匹配 | `#f6ffed` | `#2c422c` |
| 待确定 | `#fffbe6` | `#474720` |
| 待分配 | `#fff2f0` | `#452d2d` |

## 分页器

```css
/* 类名: .default-pagination */
font-size: 12px;
/* select 高度: 18px */
```

## 旧版数据网格

```css
.datagrid {
  position: relative;
  overflow: hidden;
}
.datagrid-header {
  background: #dedede;
}
```
