# 复选框与单选框 (Checkbox & Radio)

> **强制规则**: 复选框/单选框 `14x14px`，选中色 `#1890ff`，边框 `#d9d9d9`，禁用 `opacity: 0.5`。

## 禁止事项

- ❌ 禁止尺寸使用非 `14x14px`
- ❌ 禁止选中色使用非 `#1890ff`
- ❌ 禁止禁用态使用 `opacity` 非 `0.5`
- ❌ 禁止使用 Ant Design Checkbox/Radio 样式
- ❌ 禁止圆角使用非 `2px`（复选框）或 `50%`（单选框）

## 复选框 (Checkbox)

```css
/* 类名: .checkbox_PuftR / .input_8fWTL */
width: 15px;
height: 15px;
vertical-align: middle;
opacity: 1 !important;
position: static !important;
cursor: pointer;
```

### 内部指示器
```css
/* 类名: .checkbox-inner_219TS */
cursor: pointer;
```

### 属性面板中的复选框
```css
/* 类名: .key_checkbox_pufNv */
/* 包含 label + checkbox */
/* 类名: .checkbox-label_GGx-t */
line-height: normal;
```

### 半选状态 (Indeterminate)
```css
/* 类名: .checkbox-indeterminate */
background-repeat: no-repeat;
background-size: 16px 16px;
/* 使用 base64 编码的 SVG 图标 */
```

## 单选框 (Radio)

```css
/* 类名: .radio-group_TwCtQ */
box-sizing: border-box;
display: inline-block;
vertical-align: middle;
```

### 属性面板中的单选框
```css
/* 类名: .value_checkbox_qyxHa */
/* 值区域内的 checkbox/radio 容器 */
```

## 通用样式特征

| 属性 | 值 |
|------|---|
| 尺寸 | `15x15px` (复选框) |
| 光标 | `pointer` |
| 选中色 | `#1890ff` (品牌蓝) |
| 未选边框 | `#d9d9d9` |
| 半选背景 | base64 SVG 图标 |
