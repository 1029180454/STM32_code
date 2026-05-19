# PCB 图层色彩规范


## 标准 PCB 图层色

| 图层 | 英文名 | 色值 | 色彩预览 | 备注 |
|------|--------|------|---------|------|
| 顶层铜箔 | Top Copper | `#ff0000` | 红色 | Layer 1 |
| 底层铜箔 | Bottom Copper | `#0000ff` | 蓝色 | Layer 2 |
| 顶层丝印 | Top Silkscreen | `#ffcc00` | 黄色 | Layer 3 |
| 底层丝印 | Bottom Silkscreen | `#66cc33` | 绿色 | Layer 4 |
| 顶层阻焊 | Top Solder Mask | `#800080` | 紫色 | Layer 5 |
| 底层阻焊 | Bottom Solder Mask | `#aa00ff` | 紫罗兰 | Layer 6 |
| 顶层锡膏 | Top Paste Mask | `#808080` | 灰色 | Layer 7 |
| 底层锡膏 | Bottom Paste Mask | `#800000` | 栗色 | Layer 8 |
| 顶层装配 | Top Assembly | `#33cc99` | 青绿 | Layer 9 |
| 底层装配 | Bottom Assembly | `#5555ff` | 亮蓝 | Layer 10 |
| 板框 | Board Outline | `#ff00ff` | 品红 | Layer 11 |
| 多层 | Multi-Layer | `#c0c0c0` | 银色 | Layer 12 |
| 文档 | Document | `#ffffff` | 白色 | Layer 13 |
| 机械层 | Mechanical | `#f022f0` | 粉紫 | Layer 14 |

## 特殊图层色

| 图层 | 色值 | 色彩预览 | 备注 |
|------|------|---------|------|
| 元件模型 Component Model | `#ffffff` | 白色 | Layer 52 |
| 3D外壳轮廓 3D Shell Outline | `#00cccc` | 青色 | Layer 53 |
| 元件标记 Component Mark | `#66ffcc` | 浅青绿 | Layer 49 |
| 引脚焊接 Pin Solder | `#cc9999` | 粉色 | Layer 50 |
| 引脚浮动 Pin Float | `#ff99ff` | 浅粉 | Layer 51 |
| 3D外壳顶部 3D Shell Top | `#ffccff` | 薰衣草 | Layer 54 |
| 3D外壳底部 3D Shell Bottom | `#0066cc` | 中蓝 | Layer 55 |
| 钻孔图 Drill Drawing | `#008080` | 水鸭色 | Layer 56 |
| 飞线 Ratlines | `#6464ff` | 淡紫蓝 | Layer 57 |

## 图层颜色选择器 UI

- 颜色色块尺寸: `24x24px`，`border-radius: 2px`
- 行内小色块: `20x20px`，`border-radius: 2px`
- 紧凑色块: `15x15px`，`display: inline-block`
- 色块间距: `margin-right: 2px`, `margin-left: 2px`
- 背景色: `#000` 时为 `24x24px` 色块
