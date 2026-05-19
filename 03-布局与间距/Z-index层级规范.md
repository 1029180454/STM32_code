# Z-index 层级规范

## 层级总览

| 层级范围 | 用途 | 典型值 |
|----------|------|--------|
| -1 | 隐藏层 | `z-index: -1` |
| 0 | 默认/基础内容 | `z-index: 0` |
| 1–4 | 内部叠层（面板内元素） | `1, 2, 3, 4` |
| 9–11 | 面板容器/标签栏 | `9, 10, 11` |
| 19–20 | 内部浮层 | `19, 20` |
| 30–50 | 次要UI浮层 | `30, 40, 50` |
| 98–101 | 选择器/下拉图标 | `98, 99, 100, 101` |
| 556 | 栅格层 | `556` |
| 900–1100 | 下拉菜单/弹出选项 | `900, 999, 1000, 1001, 1010, 1030, 1050, 1070, 1100` |
| 2000+ | 分隔条 | `2000, 3010` |
| 9000+ | 验证提示 | `9060, 9072, 9088, 9119, 9121, 9187, 9190, 9224–9227` |
| 9900000+ | 验证弹层 | `9900000, 9900001, 9900002` |
| 9999 | 分页器/面板工具 | `9999` |
| 10000–11001 | 模态对话框 | `10000, 10001, 11000, 11001` |
| 19999–20000 | 对话框调整手柄 | `19999, 20000` |
| 90000 | 输入选项浮层 | `90000` |
| 99999 | Toast/底部栏 | `99999` |
| 100000 | 极高层 | `100000` |
| 999999 | 右键菜单/拖拽 | `999999` |
| 9999999 | 拖拽片段表格 | `9999999` |
| 10000000 | 最高层 | `10000000` |
| 2147483645–2147483647 | 系统最高层 (INT32_MAX) | `2147483645, 2147483646, 2147483647` |

## 常用层级详细说明

### 基础层 (z-index: 0–4)

```css
/* 默认内容层 */
/* z-index: 0 — 默认文档流 */

/* 面板内元素 */
/* z-index: 1 — 固定列阴影 */
.shadow_cS-hp { z-index: 3; }
/* 固定列 */
.fixed_UcNZU { z-index: 1; }

/* 面板容器 */
.tab-container_usfqJ { z-index: 2; }
/* 标签包装器 */
.tabsWrap_vqNPl { z-index: 9; }
```

### 选择器层 (z-index: 98–101)

```css
/* 搜索框下拉 */
.global-search-wrapper-input_IJqmJ { z-index: 98; }

/* 下拉图标 */
.eda-select-right-icon_SJuyw { z-index: 99; }
.dropdown_ZKped { z-index: 99; }

/* 输入选项列表 */
.eda-input-option { z-index: 100; }

/* 新版下拉菜单 */
.eda-new-select-dropdown_aVebt { z-index: 999; }
```

### 浮层/下拉 (z-index: 900–1100)

```css
/* 旧版输入选项（固定定位） */
.option-wrap-body_YEVBV { z-index: 90000; }

/* 旧版下拉列表 */
.easyui-comboboxdrop-select-droplist { z-index: 999; }

/* 可搜索下拉 */
.searchable-select-dropdown { z-index: 9; }
.searchable-has-privious { z-index: 10; }

/* 面板工具按钮 */
.ntnGroup { z-index: 100; }
.more-operations_VDgkP { z-index: 99; }

/* 表头菜单 */
.th-cell-content-menu_WWJqg { z-index: 11001; }
```

### 面板分隔/调整 (z-index: 999–20000)

```css
/* 布局切换器 */
.layout-toggler { z-index: 10; }

/* 底部分隔线 */
.bottomBar-splitLine { z-index: 99999; }

/* 面板分割线 */
.split-line_by2YD { z-index: 1; }

/* 右侧面板 */
.layoutRight { z-index: 11; }

/* 范围滑块容器 */
.range-container_UAwne { z-index: 11; }

/* 拖拽透明图像 */
.drag-transparent-image { z-index: 999; }
```

### 验证层 (z-index: 9000+)

```css
/* 验证提示容器 */
.validatebox-tip { z-index: 9900000; }

/* 验证提示内容 */
.validatebox-tip-content { z-index: 9900001; }

/* 验证提示指针 */
.validatebox-tip-pointer { z-index: 9900002; }
```

### 模态对话框层 (z-index: 9999–11001)

```css
/* 模态容器 */
.lc_modal_RVdjQ { z-index: 9999; }

/* 遮罩层 */
.lc_modal_mask_e-kyk { z-index: 10000; }

/* 对话框主体 */
.lc_modal_dialog_zvEgQ { z-index: 10001; }

/* 旧版模态 */
.modal { z-index: 10000; }

/* 对话框调整手柄 */
.nw-resize_znovQ,
.se-resize_OjZiL,
.sw-resize_gVvNl { z-index: 20000; }
```

### 通知/Toast层 (z-index: 99999)

```css
/* Toast容器 */
.toast-messager-container { z-index: 99999; }
```

### 最高交互层 (z-index: 999999+)

```css
/* 右键菜单子菜单 */
.ctxmenu-item-extend { z-index: 999999; }

/* 拖拽片段表格 */
.draging-fragment-table { z-index: 999999; }

/* 图层锁定遮罩 */
.lock-layer_uOWgB { z-index: 9999; }

/* 选择容器（固定定位） */
.select-container_Yeiqw { z-index: 9999; }

/* 按钮扩展菜单 */
.btns-extend { z-index: 9999; }

/* 活动输入框 */
.fittinginput-wrapper-active_LNVBo { z-index: 999; }
```

## Z-index 使用原则

- **同区域内避免冲突**: 同一父容器内的 z-index 值不应重叠
- **使用量级区分层级**: 0–10 面板内, 98–999 选择器, 9999–10000 模态, 99999 Toast, 999999 右键菜单
- **验证系统使用极高值**: 9900000+ 确保始终可见
- **INT32_MAX (2147483647)**: 系统最高层，仅用于极端场景
