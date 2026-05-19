# Pop悬浮卡片 (Popover)

## 基础 Popover

```css
/* 类名: .ant-popover */
box-sizing: border-box;
margin: 0;
padding: 0;
color: rgba(0, 0, 0, 0.88);
font-size: 14px;
line-height: 1.57142857;
position: absolute;
top: 0;
left: 0;
```

### 内容容器
```css
/* 类名: .ant-popover-inner */
background-color: var(--sds-color-grey-layer3-normal);
background-clip: padding-box;
border-radius: 16px;
box-shadow: 0 0 0 1px #ffffff1f,
            0 4px 16px var(--sds-color-shadow-overflow-8),
            0 2px 8px -4px var(--sds-color-shadow-overflow-12),
            0 8px 32px 8px var(--sds-color-shadow-overflow-4);
```

### 标题
```css
/* 类名: .ant-popover-title */
min-width: 177px;
margin-bottom: 8px;
color: rgba(0, 0, 0, 0.88);
font-weight: 600;
border-bottom: none;
padding: 0;
```

### 内容
```css
/* 类名: .ant-popover-inner-content */
color: rgba(0, 0, 0, 0.88);
padding: 0;
```

### 箭头
```css
/* 类名: .ant-popover-arrow */
z-index: 1;
width: 16px;
height: 16px;
overflow: hidden;
pointer-events: none;
```

## 颜色变体

| 变体 | 背景色 |
|------|--------|
| 蓝色 | `#1677ff` |
| 紫色 | `#722ed1` |
| 青色 | `#13c2c2` |
| 绿色 | `#52c41a` |
| 品红 | `#eb2f96` |
| 红色 | `#f5222d` |
| 橙色 | `#fa8c16` |
| 黄色 | `#fadb14` |
| 火山橙 | `#fa541c` |
| 极客蓝 | `#2f54eb` |
| 金黄 | `#faad14` |
| 柠檬绿 | `#a0d911` |

## 箭头位置

| 位置 | 偏移 |
|------|------|
| 顶部 | `bottom: 0; transform: translateY(100%) rotate(180deg)` |
| 底部 | `top: 0; transform: translateY(-100%)` |
| 左侧 | `right: 0; transform: translateX(100%) rotate(90deg)` |
| 右侧 | `left: 0; transform: translateX(-100%) rotate(-90deg)` |
| 顶部左 | `left: 18px` |
| 顶部右 | `right: 18px` |
| 底部左 | `left: 18px` |
| 底部右 | `right: 18px` |
| 左侧上 | `top: 8px` |
| 左侧下 | `bottom: 8px` |
| 右侧上 | `top: 8px` |
| 右侧下 | `bottom: 8px` |
