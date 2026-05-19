# 颜色选择器 (ColorPicker)

> **强制规则**: 颜色选择器面板固定尺寸 `252×174px`，使用 `z-index` 层级控制显隐。默认隐藏 (`opacity:0; pointer-events:none`)。

## 禁止事项

- ❌ 禁止面板宽度使用非 `252px`
- ❌ 禁止面板高度使用非 `174px`
- ❌ 禁止使用第三方颜色选择器样式（如 Ant Design ColorPicker）

## 颜色选择器面板 (.color-picker)

```css
.color-picker {
  height: 174px;
  opacity: 0;
  pointer-events: none;
  position: absolute;
  width: 252px;
  z-index: -1;
}

/* 显示态 */
.color-picker.active {
  opacity: 1;
  pointer-events: all;
  z-index: 100;
}

/* 所有子元素 border-box */
.color-picker * {
  box-sizing: border-box;
}
```

## 结构

```
.color-picker (252×174px)
├── 色谱区域 (渐变选择)
├── 色相条
├── 透明度条
├── 预设色块区域
└── HEX/RGB 输入
```

## 模板

### 基础颜色选择触发器

```html
<div style="position: relative;">
  <!-- 触发按钮 -->
  <div style="width:24px; height:24px; border:1px solid #d9d9d9; border-radius:2px; cursor:pointer; background:#1890ff;"
       onclick="toggleColorPicker()"></div>
  <!-- 颜色选择面板 -->
  <div class="color-picker">
    <!-- 色谱、色相条等内部结构 -->
  </div>
</div>
```

### 属性面板中的颜色选择器

```html
<!-- 属性行中的颜色选择器 -->
<div style="display:flex; align-items:center; height:28px;">
  <label style="width:80px; padding:0 8px; flex-shrink:0; font-size:12px;">颜色</label>
  <div style="flex:1; padding:0 4px; display:flex; align-items:center; gap:4px;">
    <div style="width:20px; height:20px; border:1px solid #d9d9d9; border-radius:2px; background:#ff0000;"></div>
    <input class="input" style="width:70px;" value="#ff0000">
  </div>
</div>
```
