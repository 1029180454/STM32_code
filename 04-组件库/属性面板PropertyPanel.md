# 属性面板 (Property Panel)

## 面板容器

<details><summary>📋 模板 - 面板容器CSS</summary>

```css
/* 类名: .property_panel_* */
background-color: var(--bg-color-panel);
overflow-x: hidden;
height: 100%;
overflow-y: auto;
```

</details>

## 面板头部

<details><summary>📋 模板 - 面板头部CSS</summary>

```css
/* 类名: .head_XoeTK */
/* 包含:
   - 图页名称 (head-title)
   - 选中数量 (select_num)
*/
```

### 选中数量
```css
/* 类名: .select_num_aFa2k */
/* 显示当前选中元素的数量 */
```

</details>

## 属性行结构

```
.property_6MCf8 (属性行容器)
├── .key_section_0u0Ra (标签区域, flex: 0 0 50%)
│   ├── .key_checkbox_pufNv (复选框)
│   │   ├── .input_8fWTL (checkbox input)
│   │   └── .checkbox-inner_219TS (指示器)
│   └── .key_text_t5fFL (标签文字)
└── .value_section_vhzfM (值区域)
    ├── .value_checkbox_qyxHa (值区复选框)
    └── .content_YnLzw (值内容)
```

## 标签区域 (Key Section)

<details><summary>📋 模板 - 标签区域CSS</summary>

```css
/* 类名: .key_section_0u0Ra */
flex: 0 0 50%;  /* 占面板宽度50% */
/* 作为 key_section 使用 */
```

### 标签文字
```css
/* 类名: .key_text_t5fFL */
/* 标签名 */

/* 可点击标签 (如 @创建日期) */
color: rgb(24, 144, 255);  /* #1890ff 蓝色 */
cursor: pointer;
```

</details>

## 值区域 (Value Section)

<details><summary>📋 模板 - 值区域CSS</summary>

```css
/* 类名: .value_section_vhzfM */
/* 占剩余宽度 */
```

### 值内容
```css
/* 类名: .content_YnLzw */
overflow: hidden;
width: 100%;
height: 100%;
```

</details>

## 折叠面板 (Collapse)

<details><summary>📋 模板 - 折叠面板CSS</summary>

```css
/* 类名: .lc-collapse-box_r7km1 */
/* 折叠区域容器 */

/* 类名: .lc-collapse-header_ABr06 */
background-color: var(--common-bg-color-panel-header);
/* 标题栏, 可展开/折叠 */

/* data-status="open" */
/* 展开状态 */
```

</details>

## 带对话框按钮的输入

<details><summary>📋 模板 - 对话框按钮输入CSS</summary>

```css
/* 类名: .input_open_dialog_zPmec */
display: flex;
height: 24px;
width: 100%;
/* 包含输入框 + 打开对话框按钮 */
```

</details>

## 多行文本输入

<details><summary>📋 模板 - 多行文本输入CSS</summary>

```css
/* 类名: .textarea_7vWwb */
color: var(--font-color-input);
/* 用于描述等长文本属性 */
```

</details>

## 常见属性类型

| 类型 | 控件 | 说明 |
|------|------|------|
| 文本 | 输入框 | 单行文本输入 |
| 数值 | 数值输入框 | 带步进按钮 |
| 选择 | 下拉选择框 | 预定义选项 |
| 开关 | Checkbox | 布尔属性 |
| 颜色 | 颜色选择器 | 颜色属性 |
| 长文本 | Textarea | 多行描述 |
| 对话框 | 输入框+按钮 | 打开对话框选择 |
| 参考 | 蓝色可点击文字 | 如 @创建日期 |

## 面板顶部间距

<details><summary>📋 模板 - 面板顶部间距CSS</summary>

```css
height: 8px; /* 面板内容顶部留白 */
```

</details>

## 属性面板尺寸汇总

| 元素 | 宽度 | 高度 | 备注 |
|------|------|------|------|
| 面板整体 | ~200-342px | 100% | 可拖拽调整 |
| 键区域 | 50% | — | flex: 0 0 50% |
| 值区域 | 剩余50% | — | — |
| 带对话框输入 | 100% | 24px | 输入框+按钮 |
| 顶部留白 | — | 8px | 面板内容顶部 |
| 预览区域 | 100% | 397px | overflow-y: auto |
| 图片区域 | 90px | 90px | margin-right: 10px |
| 排序按钮组 | — | 27px | display: flex |

## 右侧面板容器

<details><summary>📋 模板 - 右侧面板容器CSS</summary>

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

</details>
