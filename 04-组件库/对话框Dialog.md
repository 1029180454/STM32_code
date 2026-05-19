# 对话框与弹窗 (Dialog & Modal)

> **强制规则**: 弹窗有两套系统 — **新版 lc_modal**（优先使用）和旧版 `.window-mask`+`.panel`。弹窗尺寸固定，打开后不自适应。弹窗分**标题栏、内容区、按钮区**三大区域，内容区和按钮区之间有自然间隔。新版 `lc_modal` 使用 `border-radius: 4px`，关闭按钮 hover 变红 `#e81123`。所有弹窗必须使用 flex 列布局，内容不得溢出容器。**构建弹窗内容时，必须优先使用规范中的组件（按钮、输入框、下拉菜单、表格、树等），不要自行从头编写。**

## 禁止事项

- ❌ 禁止弹窗尺寸自适应窗口或内容（宽度和高度都必须固定，按尺寸表选择）
- ❌ 禁止弹窗高度由内容撑开（必须设置固定 `height`值，如 `500px`）
- ❌ 禁止弹窗内容溢出容器（必须 `display:flex; flex-direction:column; max-height:calc(100vh - 32px)`）
- ❌ 禁止底部按钮区被挤出弹窗外（按钮区必须 `flex-shrink:0`，内容区必须 `flex:1; overflow-y:auto; min-height:0`）
- ❌ 禁止内容区和按钮区之间没有分隔（按钮区必须有 `border-top:1px solid var(--common-border-color)`+`padding:16px`形成明确间隔）
- ❌ 禁止新版弹窗 `.lc_modal_dialog` 添加自定义 `border-radius`（固定 `4px`）
- ❌ 禁止旧版弹窗 `.panel` 添加 `border-radius`（固定 `0`）
- ❌ 禁止使用 Ant Design 的 Modal 组件样式（无 `.ant-modal` 类）
- ❌ 禁止遮罩层 `opacity` 超过 0.2
- ❌ 禁止标题栏使用白色背景
- ❌ 禁止标题字号大于 12px
- ❌ 禁止底部按钮区左对齐（固定 `justify-content: flex-end`）
- ❌ 禁止弹窗内按钮间距使用非 8px 值
- ❌ 禁止弹窗内元素紧贴无间距（表单行之间至少8px，大区块之间16px）
- ❌ 禁止自行从头编写弹窗内部组件（必须先查组件库文档再使用）
- ❌ 禁止使用原生 `<select>`元素（浏览器无法控制下拉选项颜色，必须用自定义dropdown+CSS变量）
- ❌ 禁止使用 `backdrop-filter: blur()` 等磨砂效果

---

## 一、新版弹窗系统 (lc_modal)

> 优先使用此系统。V3.2+ 版本的 React 渲染弹窗均使用此结构。

### 整体结构

```
.lc_modal (全屏遮罩容器, z-index:9999)
├── .lc_modal_mask (半透明遮罩, z-index:10000)
├── .lc_modal_dialog_box (对话框阴影容器, z-index:10001)
│   └── .lc_modal_dialog (对话框主体)
│       ├── .lc_modal_dialog__header (标题栏)
│       │   ├── .header_left (标题区)
│       │   │   └── .header_left_title (标题文字)
│       │   └── .header_right (操作按钮区)
│       │       ├── .icon_pop_up (弹出/克隆图标, 36×28px)
│       │       ├── .icon_maximize (最大化图标, 36×28px)
│       │       ├── .icon_initialization (还原图标, 36×28px)
│       │       ├── .icon_fold_up (折叠图标, 28×36px, rotate(90deg))
│       │       └── .header_right_close (关闭按钮, 36×28px)
│       ├── .lc_modal_dialog__body (内容区, flex:1)
│       └── .lc_modal_dialog__footer (底部按钮区)
```

### 遮罩容器 (.lc_modal)

```css
display: flex;
align-items: center;
justify-content: center;
box-sizing: border-box;
z-index: 9999;
height: 100vh;
left: 0;
position: fixed;
top: 0;
width: 100vw;
```

### 遮罩层 (.lc_modal_mask)

```css
background-color: #000;
opacity: 0.2;
z-index: 10000;
height: 100vh;
left: 0;
position: fixed;
top: 0;
width: 100vw;
```

### 对话框阴影 (.lc_modal_dialog_box)

```css
box-shadow: 0 0 15px rgba(50, 50, 50, 0.3);
opacity: 1;
z-index: 10001;
```

### 对话框主体 (.lc_modal_dialog)

```css
display: flex;
height: auto;
max-height: calc(100vh - 32px);
max-width: calc(100vw - 32px);
width: 400px;                      /* 默认宽度，可自定义 */
z-index: 10001;
flex-direction: column;
background-color: var(--bg-color-pop-up-content);  /* Light: #fff, Dark: #404040 */
border: calc(var(--has-border-dialog) * 1px) solid #222;  /* Light: 0px(无边框), Dark: 1px */
border-radius: 4px;
overflow: hidden;
position: relative;
```

**关键差异（对比旧版）：**

| 属性          | 新版 lc_modal                  | 旧版 .panel                    |
| ------------- | ------------------------------ | ------------------------------ |
| border-radius | `4px`                        | `0`                          |
| max-height    | `calc(100vh - 32px)`         | `calc(100vh - 60px)`         |
| border        | CSS变量控制，Light无边框       | `1px solid #e9e9e9`          |
| box-shadow    | `0 0 15px rgba(50,50,50,.3)` | `2px 2px 3px rgba(0,0,0,.2)` |
| 标题栏高度    | `28px`                       | 不固定                         |
| 关闭按钮hover | `#e81123`（红色）+ 白色图标  | `opacity: 1`                 |

### 标题栏 (.lc_modal_dialog__header)

```css
display: flex;
height: 28px;
padding-left: 16px;
width: 100%;
align-items: center;
background-color: var(--bg-color-pop-up-title);   /* Light: #f1f1f1, Dark: #505050 */
box-sizing: border-box;
cursor: move;                    /* 标题栏可拖动 */
```

#### 标题文字 (.header_left_title)

```css
color: var(--font-color-pop-up);
font-size: 12px;
line-height: 16px;
```

#### 标题栏操作按钮

```css
/* 通用：图标按钮 */
width: 36px;
height: 28px;
display: flex;
align-items: center;
justify-content: center;
cursor: pointer;

/* 通用 hover */
background-color: #d0d2d5;

/* 关闭按钮特殊 hover */
.header_right_close:hover {
  background-color: #e81123;   /* 红色 */
}
.header_right_close:hover i:before,
.header_right_close:hover i:after {
  background-color: #fff;      /* 白色X */
}
```

#### 关闭按钮X图标

```css
/* CSS绘制的X图标 */
i {
  height: 16px;
  width: 16px;
  position: relative;
  transform: rotate(45deg);
}
i:before {
  content: "";
  height: 1px;
  width: 12px;
  background-color: var(--common-font-color);
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
}
i:after {
  content: "";
  height: 12px;
  width: 1px;
  background-color: var(--common-font-color);
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
}
```

### 内容区 (.lc_modal_dialog__body)

内容区有三种视觉风格，根据场景选择（直线分割使用频率最低，优先矩形框和纯空白）：

**风格A — 矩形框住内容（最常用，表单/设置/属性弹窗）**

```css
flex: 1;
background-color: var(--bg-color-pop-up-content);
border: 1px solid var(--common-border-color);  /* 矩形边框 */
color: var(--font-color-pop-up);
width: 100%; box-sizing: border-box; overflow: auto;
padding: 16px;  /* 内容与边框之间有16px白色间隔 */
```

**风格B — 纯空白隔开（常用，简单确认/消息/信息展示弹窗）**

```css
flex: 1;
background-color: var(--bg-color-pop-up-content);
/* 无矩形边框，子组件（toolbar/table/tree）自带分隔线 */
color: var(--font-color-pop-up);
width: 100%; box-sizing: border-box; overflow: auto;
padding: 16px;  /* 左右16px间隔，内容不贴弹窗边框 */
```

**风格C — 直线隔开（少用，toolbar+table/tree等管理类弹窗）**

```css
flex: 1;
background-color: var(--bg-color-pop-up-content);
/* 无边框、无分隔线，仅靠padding形成视觉间隔 */
color: var(--font-color-pop-up);
width: 100%; box-sizing: border-box; overflow: auto;
padding: 16px;  /* 四周16px白色间隔是唯一的视觉分隔 */
```

> **选择原则**: A=表单/设置/属性(最常用) | B=确认/消息/信息展示(常用) | C=toolbar+table/tree管理类(少用)。**无论哪种风格，左右padding都是16px，内容不能直接贴弹窗边框。**

### 底部按钮区 (.lc_modal_dialog__footer)

```css
display: flex;
width: 100%;
box-sizing: border-box;
padding: 16px;                 /* 四周16px，与内容区形成明确间隔 */
position: relative;
align-items: center;
justify-content: flex-end;     /* 右对齐 */
gap: 8px;                      /* 按钮间距 */
border-top: 1px solid var(--common-border-color); /* 分隔线 */
```

> **关键**: footer 必须有 `padding:16px`（不是 `0 16px 16px`）和 `border-top` 分隔线，确保内容区和按钮区之间有足够的视觉间隔。

## 弹窗内元素间距规范

> 元素之间必须有间隔，不能紧贴。间距来源自源码实际值。

```css
/* 表单行间距 */
.form-item { margin: 8px 0; }       /* 紧凑行间距8px */
.line { margin: 16px 0; }           /* 宽松行间距16px */

/* label与输入控件 */
.form-item .label { margin-right: 8px; }

/* 表单内子元素 */
.form-box > :not(:last-child) { margin-bottom: 8px; }

/* 内容区四边 */
.dialog-body { padding: 16px; }     /* 左右16px，内容不贴边 */

/* 大区块间隔（fieldset/分组） */
.div-fieldset { margin-top: 10px; }
```

### 拖拽代理 (.lc_modal_proxy)

```css
border: 1px dashed var(--common-border-color) !important;
border-radius: 2px;
display: block;
position: fixed;
z-index: 20000;
```

<details>
<summary>📖 背景 - 旧版弹窗系统与按钮规格（维护旧弹窗时展开，新建弹窗无需关注）</summary>

---

## 二、旧版弹窗系统 (.window-mask + .panel)

> 维护旧弹窗时使用，新建弹窗应使用 lc_modal。

### 整体结构

```
.window-mask (全屏遮罩)
└── .panel (对话框容器)
    ├── .panel-header (标题栏)
    │   ├── .panel-title (标题文字)
    │   ├── .panel-icon (图标, 16x16)
    │   └── .panel-tool (工具按钮区)
    │       ├── .panel-tool-close (关闭)
    │       ├── .panel-tool-max (最大化)
    │       └── .panel-tool-min (最小化)
    ├── .panel-body.window-body (内容区)
    └── .dialog-button (底部按钮区)
```

### 对话框容器 (.panel)

```css
border: 1px solid #e9e9e9;
box-sizing: border-box;
/* Dark模式: border: 1px solid var(--common-border-color) */
```

### 遮罩层 (.window-mask)

```css
background: #000;
filter: alpha(opacity=20);
opacity: 0.2;
height: 100%;
width: 100%;
left: 0;
top: 0;
position: absolute;
overflow: hidden;
```

### 标题栏 (.panel-header)

```css
background: #f1f1f1;
border-bottom: none;
font-family: Microsoft YaHei;
font-size: 12px;
line-height: 16px;
padding: 8px 16px;
position: relative;

/* 窗口头部变体 */
padding: 6px 10px 6px 16px;
box-sizing: border-box;
```

### 内容区 (.window-body)

```css
background: #fff;
padding: 16px;
box-sizing: border-box;
border: 1px solid #e9e9e9;
```

### 底部按钮区 (.dialog-button)

```css
height: 28px;
margin-top: 16px;
text-align: right;
border-top: none;
padding: 5px;
```

---

## 三、按钮规格（弹窗内使用）

### lc_btn 按钮系统（新版）

```css
/* 基础 */
.lc_btn {
  border: 1px solid transparent;
  border-radius: 2px;
  box-sizing: border-box;
  cursor: pointer;
  display: inline-block;
  font-family: Arial Regular, Arial, Microsoft YaHei, serif;
  font-size: 12px;
  height: 28px;
  line-height: 28px;
  min-width: 96px;
  outline: none;
  padding: 0 10px;
  text-align: center;
  text-decoration: none;
}
```

#### 按钮类型

| 类型      | 背景色          | 边框色      | 文字色      | hover背景   | hover边框   |
| --------- | --------------- | ----------- | ----------- | ----------- | ----------- |
| Primary   | `#1890ff`     | `#1890ff` | `#fff`    | `#40a9ff` | `#40a9ff` |
| Default   | CSS变量         | CSS变量     | CSS变量     | CSS变量     | CSS变量     |
| Danger    | `#fd4f54`     | `#fd4f54` | `#fff`    | `#fd7978` | `#fd7978` |
| Text      | `transparent` | `none`    | `#40a9ff` | —          | —          |
| Forbidden | `#c4c4c5`     | `#c4c4c5` | `#fff`    | —          | —          |

#### 禁用状态

```css
/* Primary 禁用 */
background-color: var(--bg-color-disabled-primary-button);  /* Light: #d9d9d9, Dark: #8d8d8d */
border: 1px solid var(--bg-color-disabled-primary-button);
color: var(--font-color-disabled-primary-button);
cursor: not-allowed;
pointer-events: none;

/* Default 禁用 */
background-color: var(--bg-color-disabled-button);  /* Light: #fff, Dark: #2e2e2e */
color: var(--font-color-disabled-button);
cursor: not-allowed;
pointer-events: none;

/* Readonly（半禁用） */
color: #c0c4cc;
cursor: default;
pointer-events: none;
```

#### Text 按钮（文字链接风格）

```css
.lc_btn__type_text {
  background-color: transparent;
  border: 0;
  color: #40a9ff;
  outline: 0;
}
.lc_btn__type_text:hover {
  color: #1890ff;
}
```

#### Danger 按钮

```css
/* 注意：Danger按钮色值 #fd4f54 与旧版 #d73843 不同 */
.lc_btn__type_danger {
  background-color: #fd4f54;
  border-color: #fd4f54;
  color: #fff;
}
.lc_btn__type_danger:hover {
  background-color: #fd7978;
  border-color: #fd7978;
}
```

### 旧版按钮 (.l-btn)

```css
.l-btn {
  color: #444;
  cursor: pointer;
  font-size: 12px;
  display: inline-block;
  padding: 6px 0 4px;
  line-height: 16px;
  height: 28px;
  min-width: 72px;
  max-width: 140px;
  border: 1px solid #1890ff;
  border-radius: 2px;
  background: #1890ff;
  color: #fff;
  text-align: center;
  outline: none;
  box-sizing: border-box;
}

/* 弹窗按钮 min-width: 96px */
/* 最大宽度按钮 .maxWidthBtn min-width: 140px */
```

### 按钮间距

```css
/* 新版 footer 使用 gap: 8px */
/* 旧版使用 margin-left: 8px; 首个按钮 margin-left: 0 */
```

</details>

---

<details>
<summary>📖 背景 — 消息弹窗系统（Toast/Messager完整规格）</summary>

---

## 四、消息弹窗 (Messager / Toast)

### 消息弹窗 (.messager-body)

```css
padding: 5px 10px;
min-height: 100px;
```

### 消息按钮区 (.messager-button)

```css
height: 28px;
overflow: hidden;
padding-top: 14px;
float: right;
```

```css
/* 消息弹窗按钮间距不同于普通弹窗 */
.messager-button .l-btn { margin-left: 5px; }
.messager-button .l-btn:first-child { margin-left: 0; }
```

### 消息图标 (.messager-icon)

```css
width: 20px;
height: 20px;
position: absolute;
background-position: top;
background-repeat: no-repeat;
background-size: auto 100%;
```

### 图标CSS filter着色（完整版）

```css
/* 错误 (Error) */
filter: invert(30%) sepia(84%) saturate(1524%) hue-rotate(331deg) brightness(91%) contrast(99%);

/* 错误2 (Error2 - 深色变体) */
filter: invert(21%) sepia(36%) saturate(5476%) hue-rotate(345deg) brightness(109%) contrast(101%);

/* 信息 (Info) */
filter: invert(28%) sepia(94%) saturate(1583%) hue-rotate(210deg) brightness(81%) contrast(98%);

/* 信息2 (Info2 - 深色变体) */
filter: invert(45%) sepia(43%) saturate(5169%) hue-rotate(193deg) brightness(91%) contrast(103%);

/* 疑问 (Question) */
filter: invert(13%) sepia(78%) saturate(3822%) hue-rotate(246deg) brightness(87%) contrast(98%);

/* 警告 (Warning) */
filter: invert(63%) sepia(81%) saturate(2292%) hue-rotate(14deg) brightness(113%) contrast(103%);

/* 警告2 (Warning2 - 深色变体) */
filter: invert(35%) sepia(92%) saturate(543%) hue-rotate(345deg) brightness(92%) contrast(87%);

/* 成功 (Success) */
filter: invert(50%) sepia(97%) saturate(355%) hue-rotate(114deg) brightness(88%) contrast(90%);
```

### 消息图标旁内容

```css
padding-left: 25px;
line-height: 20px;
min-height: 100px;
/* 错误消息限高 */
.messager-error + div { max-height: 100px; overflow-y: auto; }
```

### 消息输入框 (.messager-input)

```css
width: 350px;
height: 22px;
border: 1px solid #ccc;
font-size: 14px;
padding: 0 4px;
```

### Toast 消息面板样式

```css
/* Toast 容器 */
.toast-messager-container {
  display: flex;
  left: calc(50% - 229px);
  margin: 0 auto;
  pointer-events: none;
  position: absolute;
  top: 100px;
  transform: translate3d(calc(229px - 50%), 0, 0);
  z-index: 99999;
  flex-direction: column;
  align-items: center;
}

/* 位置变体 */
.toast-messager-container.on-ruler { top: 118px; }
.toast-messager-container.on-ruler2 { top: 121px; }
.toast-messager-container.on-home { top: 37px; }
```

### Toast 消息面板行高度

```css
.line1 { height: 38px; }
.line2 { height: 61px; }
.line3 { height: 83px; }
```

### Toast 消息类型颜色

```css
/* 面板背景 + 边框色 */
.info > .panel    { background: #e6f7ff; border-color: #499df2; }
.error > .panel   { background: #fff2f0; border-color: #ff4c4c; }
.warn > .panel    { background: #fffbe6; border-color: #ff8935; }
.success > .panel { background: #f5fcfa; border-color: #3dcaa6; }
.question > .panel { background: #dae3ff; border-color: #8776ff; }
```

### Toast 面板通用样式

```css
.panel {
  display: flex;
  pointer-events: all;
  align-items: center;
  border: 1px solid;
  border-radius: 2px;
  font-size: 14px;
  line-height: 20px;
  margin-bottom: 6px;
  max-width: 550px;
  padding: 6px 0;
}
.panel > div { margin: 0 8px; }
.panel .msg {
  color: #000;
  flex: auto;
  max-height: 42px;
  overflow: hidden;
  overflow-y: auto;
  padding: 0 1px;
  text-overflow: ellipsis;
}
```

### Toast 动画

```css
/* 进入动画 */
.enter-in {
  height: 0 !important;
  opacity: 0;
  transform: translateY(-16px) scale(0.8);
}
/* 离开动画 */
.leave-to {
  height: 0 !important;
  opacity: 0;
  transform: scale(0.8);
}
/* 过渡 */
.messager-panel {
  transition: opacity 0.1s, transform 0.1s ease-out, height 0.2s ease-out;
}
```

---

## 五、弹窗输入框 (.dialog-input)

```css
width: 100%;
height: 24px;
border: 1px solid #d9d9d9;
border-radius: 2px;
padding: 0 4px;
font-size: 12px;
```

---

## 六、弹出框分层

```css
/* 标题 */
background: var(--bg-color-pop-up-title); /* Light: #f1f1f1, Dark: #505050 */

/* 内容 */
background: var(--bg-color-pop-up-content); /* Light: #fff, Dark: #404040 */

/* 分隔线 */
background: var(--bg-color-pop-up-sep); /* Light: #ddd, Dark: #404040 */
```

## 边框控制变量

```css
--has-border-dialog: 0; /* Light模式 - 无边框 */
--has-border-dialog: 1; /* Dark模式 - 有边框 */
/* 实际渲染: border: calc(var(--has-border-dialog) * 1px) solid #222; */
```

</details>

---

## 七、固定弹窗尺寸（实际产品中的尺寸）

> 弹窗宽度固定，不随窗口缩放。按用途选择对应尺寸。

| 尺寸类型 | 宽度   | 居中定位              | 用途                     | 实际产品示例 |
| -------- | ------ | --------------------- | ------------------------ | ------------ |
| 小       | 400px  | `calc(50% - 200px)` | 简单确认、消息提示、输入 | 默认宽度     |
| 中小     | 500px  | `calc(50% - 250px)` | 少量表单项               | —           |
| 中       | 600px  | `calc(50% - 300px)` | 标准设置对话框           | —           |
| 中大     | 720px  | `calc(50% - 360px)` | 向导/多步骤对话框        | wizard向导   |
| 大       | 750px  | `calc(50% - 375px)` | 管理面板、表格型弹窗     | 参考位号管理 |
| 超大     | 850px  | `calc(50% - 425px)` | 导入/复杂表格            | 导入变更检查 |
| 特大     | 1300px | `calc(50% - 650px)` | 全功能管理器             | 元件库管理器 |

<details>
<summary>📋 模板 - Z-Index层级、弹窗HTML模板与窗口控制</summary>

---

## 八、弹窗Z-Index层级

| 元素                 | z-index | 说明         |
| -------------------- | ------- | ------------ |
| .lc_modal            | 9999    | 全屏容器     |
| .lc_modal_mask       | 10000   | 半透明遮罩   |
| .lc_modal_dialog     | 10001   | 对话框主体   |
| .lc_modal_dialog_box | 10001   | 阴影容器     |
| .lc_modal_proxy      | 20000   | 拖拽代理     |
| .lc_modal_proxy_sub  | 19999   | 拖拽代理背景 |
| .window-proxy        | 19999   | 旧版拖拽代理 |

---

## 九、弹窗模板

### 模板1：标准确认对话框

```html
<div class="lc_modal_RVdjQ" esc="true" mask="true">
  <div class="lc_modal_mask_e-kyk"></div>
  <div class="lc_modal_dialog_box_5wCN6">
    <div class="lc_modal_dialog_zvEgQ" style="width: 400px;">
      <!-- 标题栏 -->
      <div class="lc_modal_dialog__header_HB6Bb">
        <div class="header_left_0eE3m">
          <span class="header_left_title_Hlg2C">确认操作</span>
        </div>
        <div class="header_right_0VxmO">
          <div class="header_right_close_o8Wlu">
            <i></i>
          </div>
        </div>
      </div>
      <!-- 内容区 -->
      <div class="lc_modal_dialog__body_3-SF9">
        <p>确定要执行此操作吗？</p>
      </div>
      <!-- 按钮区 -->
      <div class="lc_modal_dialog__footer_T5iZR">
        <button class="lc_btn lc_btn__type_default_1e9FJ">取消</button>
        <button class="lc_btn lc_btn__type_primary_sIPu0">确定</button>
      </div>
    </div>
  </div>
</div>
```

### 模板2：危险操作确认对话框

```html
<div class="lc_modal_RVdjQ" esc="true" mask="true">
  <div class="lc_modal_mask_e-kyk"></div>
  <div class="lc_modal_dialog_box_5wCN6">
    <div class="lc_modal_dialog_zvEgQ" style="width: 400px;">
      <div class="lc_modal_dialog__header_HB6Bb">
        <div class="header_left_0eE3m">
          <span class="header_left_title_Hlg2C">删除确认</span>
        </div>
        <div class="header_right_0VxmO">
          <div class="header_right_close_o8Wlu"><i></i></div>
        </div>
      </div>
      <div class="lc_modal_dialog__body_3-SF9">
        <p>此操作不可撤销，确定要删除吗？</p>
      </div>
      <div class="lc_modal_dialog__footer_T5iZR">
        <button class="lc_btn lc_btn__type_default_1e9FJ">取消</button>
        <button class="lc_btn lc_btn__type_danger_gkXRv">删除</button>
      </div>
    </div>
  </div>
</div>
```

### 模板3：表单输入对话框

```html
<div class="lc_modal_RVdjQ" esc="true" mask="true">
  <div class="lc_modal_mask_e-kyk"></div>
  <div class="lc_modal_dialog_box_5wCN6">
    <div class="lc_modal_dialog_zvEgQ" style="width: 500px;">
      <div class="lc_modal_dialog__header_HB6Bb">
        <div class="header_left_0eE3m">
          <span class="header_left_title_Hlg2C">新建项目</span>
        </div>
        <div class="header_right_0VxmO">
          <div class="header_right_close_o8Wlu"><i></i></div>
        </div>
      </div>
      <div class="lc_modal_dialog__body_3-SF9">
        <!-- 属性行 -->
        <div style="display:flex; align-items:center; height:28px; margin-bottom:8px;">
          <label style="width:80px; padding:0 8px; flex-shrink:0; font-size:12px;">名称</label>
          <div style="flex:1; padding:0 4px;">
            <input class="input_LMIeb" style="width:100%;" placeholder="请输入名称">
          </div>
        </div>
        <div style="display:flex; align-items:center; height:28px; margin-bottom:8px;">
          <label style="width:80px; padding:0 8px; flex-shrink:0; font-size:12px;">描述</label>
          <div style="flex:1; padding:0 4px;">
            <input class="input_LMIeb" style="width:100%;" placeholder="请输入描述">
          </div>
        </div>
      </div>
      <div class="lc_modal_dialog__footer_T5iZR">
        <button class="lc_btn lc_btn__type_default_1e9FJ">取消</button>
        <button class="lc_btn lc_btn__type_primary_sIPu0">确定</button>
      </div>
    </div>
  </div>
</div>
```

### 模板4：消息提示对话框（Toast式）

```html
<!-- 在 .toast-messager-container 内 -->
<div class="messager-panel info">
  <div class="panel">
    <div class="messager-icon messager-info"></div>
    <div class="msg">操作成功完成</div>
  </div>
</div>
```

### 模板5：消息确认对话框（含图标）

```html
<!-- 旧版 messager 风格 -->
<div class="window-mask"></div>
<div class="panel" style="width: 350px;">
  <div class="panel-header">
    <span class="panel-title">确认</span>
  </div>
  <div class="messager-body">
    <div class="messager-icon messager-question"></div>
    <div>是否保存当前更改？</div>
  </div>
  <div class="messager-button">
    <a class="l-btn cancel"><span class="l-btn-left"><span class="l-btn-text">不保存</span></span></a>
    <a class="l-btn"><span class="l-btn-left"><span class="l-btn-text">取消</span></span></a>
    <a class="l-btn"><span class="l-btn-left"><span class="l-btn-text">保存</span></span></a>
  </div>
</div>
```

### 模板6：大型Tab对话框

```html
<div class="lc_modal_RVdjQ" esc="true" mask="true">
  <div class="lc_modal_mask_e-kyk"></div>
  <div class="lc_modal_dialog_box_5wCN6">
    <div class="lc_modal_dialog_zvEgQ" style="width: 750px;">
      <div class="lc_modal_dialog__header_HB6Bb">
        <div class="header_left_0eE3m">
          <span class="header_left_title_Hlg2C">设置</span>
        </div>
        <div class="header_right_0VxmO">
          <div class="header_right_close_o8Wlu"><i></i></div>
        </div>
      </div>
      <!-- Tab 区域（在 body 内部） -->
      <div class="lc_modal_dialog__body_3-SF9" style="padding: 0; display: flex; max-height: unset;">
        <!-- 左侧导航 -->
        <div style="width: 160px; border-right: 1px solid var(--common-border-color); padding: 8px 0;">
          <div style="padding: 6px 16px; font-size: 12px; background: var(--bg-color-hover-tab); color: #1890ff;">常规</div>
          <div style="padding: 6px 16px; font-size: 12px;">快捷键</div>
          <div style="padding: 6px 16px; font-size: 12px;">主题</div>
        </div>
        <!-- 右侧内容 -->
        <div style="flex: 1; padding: 16px;">
          <!-- 表单内容 -->
        </div>
      </div>
      <div class="lc_modal_dialog__footer_T5iZR">
        <button class="lc_btn lc_btn__type_default_1e9FJ">取消</button>
        <button class="lc_btn lc_btn__type_primary_sIPu0">应用</button>
      </div>
    </div>
  </div>
</div>
```

### 模板7：无遮罩对话框

```html
<!-- mask="false" 时不显示遮罩层 -->
<div class="lc_modal_RVdjQ" esc="true" mask="false">
  <div class="lc_modal_dialog_box_5wCN6">
    <div class="lc_modal_dialog_zvEgQ" style="width: 400px;">
      <div class="lc_modal_dialog__header_HB6Bb">
        <div class="header_left_0eE3m">
          <span class="header_left_title_Hlg2C">提示</span>
        </div>
        <div class="header_right_0VxmO">
          <div class="header_right_close_o8Wlu"><i></i></div>
        </div>
      </div>
      <div class="lc_modal_dialog__body_3-SF9">
        <p>请选择一个元件。</p>
      </div>
      <div class="lc_modal_dialog__footer_T5iZR">
        <button class="lc_btn lc_btn__type_primary_sIPu0">确定</button>
      </div>
    </div>
  </div>
</div>
```

---

## 十、边框控制变量

```css
--has-border-dialog: 0; /* Light模式 - 弹窗无边框 */
--has-border-dialog: 1; /* Dark模式 - 弹窗有1px边框 */
/* 实际使用: border: calc(var(--has-border-dialog) * 1px) solid #222; */
```

## 十一、窗口控制按钮（桌面端标题栏）

```css
width: 50px;
height: 32px;
background: transparent;
/* 悬停 */
background: hsla(0, 0%, 100%, 0.5);
/* 关闭按钮悬停 */
background: red;
```

</details>
