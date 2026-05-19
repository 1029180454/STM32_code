# 滚动条规范 (Scrollbar)


## 现代模式 (标准属性)

```css
scrollbar-width: thin;
scrollbar-color: var(--bg-scrollbar-thumb) var(--bg-scrollbar-track);
```

### 色值

| 属性 | Light | Dark |
|------|-------|------|
| 轨道 (track) | `transparent` | `#f1f1f1` |
| 滑块 (thumb) | `#bfbfbf` | `#868686` |
| 滑块悬停 | `#8b8b8c` | `#5d5d5e` |
| 滑块选中 | `#8b8b8c` | `#5d5d5e` |

## Webkit 自定义滚动条

```css
/* 轨道 */
::-webkit-scrollbar-track {
  background: transparent; /* 或 #f1f1f1 */
}

/* 整体 */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

/* 滑块 */
::-webkit-scrollbar-thumb {
  background: #bfbfbf; /* Light */
  border-radius: 8px;
}

/* 滑块悬停 */
::-webkit-scrollbar-thumb:hover {
  background: #999; /* Light */
  background: #8b8b8c; /* Dark */
}
```

## 画布专用滚动条

```css
/* Canvas body 滚动条 */
height: 12px;
/* 滑块 */
background: rgba(205,227,255,.8);
border: 1px solid #62b0ff;
```

## 项目树滚动

```css
overflow-x: overlay;
scrollbar-width: thin;
```

## 输入选项列表滚动

```css
max-height: 192px;
overflow-y: auto;
```
