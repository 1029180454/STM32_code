---
name: eda-extension-dev-skill
description: >-
  EasyEDA Pro (嘉立创EDA专业版) 全栈开发技能: API 参考 (120+ 类/62 枚举/70 接口)、
  WebSocket 桥接实时调试、扩展插件开发 (extension.json/i18n/构建打包)、
  UI 设计规范 (色彩/排版/布局/组件/图标)、文档源格式参考。
  Trigger on: "嘉立创EDA", "EasyEDA", "EDA plugin", "EDA extension",
  "PCB", "schematic", "footprint", "原理图", "PCB设计", "嘉立创EDA，启动",
  "我想开发一个插件", "开发插件", "写一个插件", "新建插件", "创建插件".
tags:
  - EasyEDA
  - EDA
  - PCB
  - schematic
  - plugin
  - extension
  - 嘉立创
license: MIT
compatibility: Node.js 18+, EasyEDA Pro desktop client with extension support
metadata:
  author: JLCEDA
  version: "3.1.0"
---

# EasyEDA Pro 全栈开发技能

本技能合并了 API 参考、桥接调试、扩展开发、UI 规范四大领域，是 EasyEDA Pro 扩展开发的唯一入口。

## 目录

1. [插件开发初始化](#插件开发初始化) — "我想开发一个插件" 入口
2. [快速启动](#快速启动) — 桥接服务器 + EDA 连接
3. [API 参考](#api-参考) — 120 类 / 62 枚举 / 70 接口
4. [代码执行上下文](#代码执行上下文) — 运行时规则与约束
5. [扩展开发](#扩展开发) — extension.json / i18n / 构建 / 导入
6. [常用模式](#常用模式) — PCB / 原理图 / 库 / 系统操作
7. [UI 设计规范](#ui-设计规范) — 色彩 / 排版 / 组件 / 图标
8. [文档源格式](#文档源格式) — 工程 / 原理图 / PCB 源文件结构
9. [调试与排错](#调试与排错)

---

## 插件开发初始化

当用户说 **"我想开发一个插件"** / **"开发插件"** / **"写一个插件"** / **"新建插件"** / **"创建插件"** 时，**不要直接克隆仓库**。必须先判断意图：

### 第一步：询问用户意图

使用 `AskUserQuestion` 工具询问用户：

> **问题:** "您想创建全新的插件项目，还是在已有项目基础上继续开发？"
>
> **选项:**
> - **新建项目** — 从官方 SDK 模板创建新插件
> - **已有项目** — 在当前目录的已有插件上继续开发

### 第二步 A：新建项目

如果用户选择"新建项目":

1. 确认当前工作目录无冲突文件
2. 克隆官方 SDK 模板:

```bash
git clone https://github.com/easyeda/pro-api-sdk .
```

3. 安装依赖:

```bash
npm install
```

4. 告知用户项目已就绪，列出关键文件:

```
插件项目已创建。关键文件:
- extension.json — 插件配置 (名称/版本/UUID/入口)
- src/index.ts   — 插件主入口
- .edaignore     — 打包忽略规则
```

5. **自动启动桥接服务**（执行快速启动流程）
6. 进入正常对话流程 — 用户可以描述插件功能，AI 按 UI 规范生成代码

### 第二步 B：已有项目

如果用户选择"已有项目":

1. 读取当前目录的 `extension.json` 确认项目身份
2. **自动启动桥接服务**（如未运行）
3. 进入正常对话流程 — 用户可以描述要修改/新增的功能

### 第三步：自动化开发闭环

无论新建还是已有，后续流程自动串联:

```
用户描述功能
    ↓
AI 查询 API 参考 + UI 规范 → 生成代码
    ↓
npm run build && node build/import.mjs  (自动桥接导入)
    ↓
桥接 /execute 在线调试验证
    ↓
迭代修复
```

**首次构建前**，确认项目中存在 `build/import.mjs`（参见下方"构建与自动导入"章节）。如果不存在则自动创建。

---

## 快速启动

### 启动语

当用户说 **"嘉立创EDA，启动！"** 或 **"EDA，启动！"** 时，回复以下文本设定会话标题：

```
📋 EasyEDA Session
```

然后执行启动流程。

### 1. 安装依赖

```bash
cd ${CLAUDE_SKILL_DIR} && npm install
```

### 2. 启动桥接服务器

> **必须在后台运行**，否则 AI 会卡住等待服务器退出。

```bash
# 检查是否已运行
for port in $(seq 49620 49629); do
  resp=$(curl -s http://localhost:$port/health 2>/dev/null)
  if echo "$resp" | grep -q '"easyeda-bridge"'; then
    echo "Bridge already running on port $port"
    BRIDGE_PORT=$port; break
  fi
done

# 未运行则启动
if [ -z "$BRIDGE_PORT" ]; then
  node ${CLAUDE_SKILL_DIR}/scripts/bridge-server.mjs &
  sleep 2
  for port in $(seq 49620 49629); do
    resp=$(curl -s http://localhost:$port/health 2>/dev/null)
    if echo "$resp" | grep -q '"easyeda-bridge"'; then
      BRIDGE_PORT=$port; break
    fi
  done
fi
echo "Bridge running on port: ${BRIDGE_PORT:-unknown}"
```

### 3. 连接 EDA

安装 `run-api-gateway.eext` 扩展: https://ext.lceda.cn/item/oshwhub/run-api-gateway

### 4. 验证连接

```bash
curl http://localhost:${BRIDGE_PORT:-49620}/health
curl http://localhost:${BRIDGE_PORT:-49620}/eda-windows
```

| 窗口数 | 处理 |
|--------|------|
| 0 | "No EasyEDA window connected. Install run-api-gateway.eext" |
| 1 | 自动选中。告知用户: "Connected! Active EDA window: xxx" |
| 2+ | 列出窗口让用户选择 |

```bash
# 选择窗口
curl -X POST http://localhost:${BRIDGE_PORT}/eda-windows/select \
  -H "Content-Type: application/json" -d '{"windowId": "xxx"}'
```

### 5. 执行代码

```bash
curl -X POST http://localhost:${BRIDGE_PORT:-49620}/execute \
  -H "Content-Type: application/json" \
  -d '{"code": "return await eda.dmt_Project.getCurrentProjectInfo();"}'
```

---

## API 参考

所有 API 文档位于 `references/` 目录:

| 路径 | 内容 |
|------|------|
| `references/_index.md` | 所有类/枚举/接口/类型的总索引 |
| `references/_quick-reference.md` | 全部方法签名速查 |
| `references/classes/` | 120 个类文档 |
| `references/enums/` | 62 个枚举文档 |
| `references/interfaces/` | 70 个接口文档 |
| `references/types/` | 19 个类型别名文档 |

### 模块速查

| 前缀 | 领域 | 核心类 |
|------|------|--------|
| `DMT_` | 文档管理 | Board, EditorControl, Project, Schematic, Team, Workspace |
| `PCB_` | PCB & 封装 | Document, Drc, Layer, Net, Primitive, SelectControl |
| `SCH_` | 原理图 | Document, Event, Primitive, PrimitiveComponent, PrimitiveWire |
| `LIB_` | 库 | 3DModel, Device, Footprint, LibrariesList, Symbol |
| `SYS_` | 系统 | Dialog, FileSystem, IFrame, Message, Storage, Timer, Window |
| `IPCB_` | PCB 图元接口 | PrimitiveArc, PrimitiveComponent, PrimitivePad, PrimitiveVia |
| `ISCH_` | 原理图图元接口 | PrimitiveArc, PrimitiveComponent, PrimitiveWire, PrimitiveText |

### 查 API 流程

1. 从 `_index.md` 找到对应类
2. 读 `references/classes/ClassName.md` 获取方法签名
3. 用 `_quick-reference.md` 快速查找方法
4. 查枚举/接口文档确定参数类型

---

## 代码执行上下文

所有通过 `/execute` 发送的代码在 EDA 浏览器运行时中执行:

```javascript
async function(eda) {
  // eda 是全局 EDA API 对象
  // 必须 return 才能获取结果
  // 不要添加注释（代码通常以单行形式执行）
}
```

### 关键规则

- 所有返回 Promise 的方法必须 `await`
- `return` 获取结果，`console.log` **不会**被捕获
- 代码在浏览器上下文中运行，没有 Node.js API
- 使用 `eda.sys_Message.showToastMessage(msg)` 通知用户
- **永远用枚举值，不要猜数字** — 如 `EPCB_LayerId.TOP` 而非 `1`

### 扩展主进程禁止项

| 目的 | 禁止 | 使用 |
|------|------|------|
| 用户输入 | — | `eda.sys_Dialog.showInputDialog()` |
| 消息弹窗 | `alert()` | `eda.sys_Dialog.showInformationMessage()` |
| 确认 | `confirm()` | `eda.sys_Dialog.showConfirmationMessage()` |
| Toast | DOM 操作 | `eda.sys_Message.showToastMessage()` |
| 存储 | `localStorage` | `eda.sys_Storage.setExtensionUserConfig()` |
| 自定义 UI | `document.*` | `eda.sys_IFrame.openIFrame()` |
| 打开链接 | `window.open()` | `eda.sys_Window.open()` |

### 坐标单位 (关键)

| 领域 | 单位 | 换算 |
|------|------|------|
| **PCB** | 1mil | 1mm ≈ 39.37 单位 |
| **原理图** | 0.01inch (10mil) | 1mm ≈ 3.937 单位 |

**这是最常见的 AI 错误来源。**

---

## 扩展开发

### 项目结构

```
my-extension/
├── extension.json     # 必须: 插件清单
├── src/index.ts       # 必须: 入口文件
├── iframe/            # 可选: iframe UI 资源
├── locales/           # 可选: i18n 多语言
├── build/             # 构建脚本
│   ├── packaged.ts    # 打包为 .eext
│   └── import.mjs     # 桥接自动导入
└── .edaignore         # 打包忽略规则
```

### extension.json 规范

详见 `guide/extension-json.md`。

### i18n 多语言

详见 `guide/i18n.md`。

### 构建与自动导入

**一次命令完成构建+导入（需要桥接已连接）:**

```bash
npm run build && node build/import.mjs
```

**工作原理:**
1. `npm run build` → 产出 `build/dist/name_vX.Y.Z.eext`
2. `import.mjs` 扫描桥接端口 → 临时 HTTP 服务托管 .eext → 通过 `/execute` 发送 `window.top._MSG_BUS2_EXTAPI_.rpcCall('extensionApi.importExtensionPackages', ...)` → 清理

**手动词条:**

```bash
# 终端 1: 构建
npm run build

# 终端 2: 托管文件
npx http-server build/dist -p 9876 --cors

# 终端 3: 桥接导入
curl -X POST http://localhost:49620/execute \
  -H "Content-Type: application/json" \
  -d '{"code":"var r=await fetch(\"http://127.0.0.1:9876/NAME_vVER.eext\");var b=await r.arrayBuffer();var f=new File([b],\"p.eext\",{type:\"application/zip\"});return await window.top._MSG_BUS2_EXTAPI_.rpcCall(\"extensionApi.importExtensionPackages\",{files:[f],action:\"import\"},15000);","timeout":30000}'
```

> **禁止使用 MCP `import_plugin`/`dev_plugin` 导入。桥接已连接时直接用上述方法。**

### 扩展开发指南

完整开发指南见 `guide/` 目录:
- `guide/how-to-start.md` — 从零开始
- `guide/extension-json.md` — 配置文件详解
- `guide/i18n.md` — 多语言
- `guide/invoke-apis.md` — API 调用
- `guide/inline-frame.md` — iframe UI
- `guide/error-handling.md` — 错误处理
- `guide/stability.md` — 稳定性
- `guide/extensions-marketplace.md` — 上架市场

### 代码示例 (Recipes)

`recipes/` 包含 40+ 场景代码示例，涵盖 PCB/原理图/库/系统操作。

---

## 常用模式

### PCB 图元操作

```javascript
// 获取选中图元
const selected = eda.pcb_SelectControl.getAllSelectedPrimitives_PrimitiveId();

// 在顶层铜创建走线 (单位: mil)
await eda.pcb_PrimitiveLine.create(
  "GND", EPCB_LayerId.TOP, 0, 0, 1000, 0, 10, false
);

// 异步修改模式
const prim = await eda.pcb_PrimitiveComponent.get([id]);
const asyncPrim = prim.toAsync();
asyncPrim.setState_X(newX);
asyncPrim.setState_Y(newY);
asyncPrim.done();
```

### 原理图操作

```javascript
// 放置元件 (坐标单位: 0.01inch = 10mil)
await eda.sch_PrimitiveComponent.create(
  { libraryUuid: "...", uuid: "device-uuid" },
  5000, 5000, "", 0, false, true, true
);
```

### 更多模式

详细代码模式参见 `recipes/` 目录，涵盖:
- 项目管理 / PCB 操作 / 原理图操作 / 库管理
- SelectControl / Event / DRC / Layer / Net
- 文件系统 / 存储 / 通知 / 定时器

---

## UI 设计规范

**强制标准，所有 EasyEDA UI 开发必须遵守。默认 Light 模式。**

### 快速参考

| 类别 | 标准值 |
|------|--------|
| 品牌蓝 | `#1890ff` / hover `#40a9ff` |
| 字号 | `12px` (标准) / `14px` (大按钮) |
| 字体 | `"Microsoft YaHei", Arial, sans-serif` |
| 按钮圆角 | `2px` |
| 按钮高度 | `28px`, min-width: `96px` |
| 输入框高度 | `24px`, border-radius: `2px` |
| 新弹窗圆角 | `4px` (lc_modal) |
| 旧弹窗圆角 | `0` |
| 组件查找 | 先查 `04-组件库/00-索引.md` |

### 禁止事项

禁止 emoji 作图标 | fill/color 直着色 | Ant Design 样式 | 自行推断色值/尺寸/圆角 | 非规范圆角 | 非 12px 字号 | 弹窗内容区无 border | 弹窗内容溢出 | 从头写组件

### 详细规范索引

| 类别 | 路径 |
|------|------|
| 色彩系统 | `01-色彩系统/00-索引.md` |
| 排版系统 | `02-排版系统/00-索引.md` |
| 布局与间距 | `03-布局与间距/00-索引.md` |
| 组件库 | `04-组件库/00-索引.md` |
| 图标系统 | `05-图标系统/图标总索引.md` (655 图标) |
| 动效系统 | `06-动效系统/00-索引.md` |
| 设计落地 | `07-设计落地/00-索引.md` |

---

## 文档源格式

直接读写 EasyEDA 文档源文件时的格式参考 (`format/`):

| 路径 | 内容 |
|------|------|
| `format/index.md` | 总览与版本说明 |
| `format/project/` | 工程源结构、元数据、blob、变体 |
| `format/schematic/` | 原理图源: 结构/导线/形状/引脚/元件/表格 |
| `format/pcb/` | PCB 源: 图元/焊盘过孔/形状/文本/属性/规则/拼板 |

---

## 调试与排错

### 常见错误

1. **未 await** — 几乎所有 API 返回 Promise，忘记 await 得到 Promise 对象而非实际值
2. **用数字代替枚举** — 永远用 `EPCB_LayerId.BOARD_OUTLINE` 而非 `11`
3. **参数类型错误** — 不同 API 用不同单位/ID 格式/可选参数，必须读签名
4. **文档类型不匹配** — PCB API 需要 PCB 文档激活 (documentType === 3)
5. **坐标单位混淆** — PCB 用 mil，原理图用 0.01inch
6. **`getAllPrimitiveId(null, layer)`** — 传 `null` 作为 net 参数会返回 0 条，改为不传参

### 排错流程

1. `GET /health` — 确认桥接和 EDA 连接
2. 验证文档状态: `dmt_Project.getCurrentProjectInfo()` + `dmt_SelectControl.getCurrentDocumentInfo()`
3. 确认文档类型正确: PCB=3, SCH_PAGE=1
4. 检查返回值 — 很多方法失败返回 `null`，检查返回值
5. 权限错误 — 某些 API 受 EDA 权限系统限制，可能被阻止

### 失败处理

| 情况 | 动作 |
|------|------|
| API 方法在文档中不存在 | 立即停止 — 告知用户 |
| 签名不确定 | 停止生成 — 回退查询 |
| 使用了被禁的浏览器 API | 自动替换为 `eda.sys_*` |
| 权限被阻止 | 告知用户可能需要其他版本/许可证 |

---

## 会话管理

### 主题切换检测

如果用户连续 3 次切换到与 EDA 无关的话题，主动询问是否关闭桥接。

### 关闭桥接

```bash
for port in $(seq 49620 49629); do
  pid=$(lsof -ti :$port 2>/dev/null)
  if [ -n "$pid" ]; then
    kill $pid
    echo "Bridge stopped (PID: $pid, Port: $port)"
    break
  fi
done
```
