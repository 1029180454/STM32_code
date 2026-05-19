# SDS 设计令牌 (SDS Design Tokens)


## 品牌色 (Brand)

| 令牌名 | 用途 |
|--------|------|
| `--sds-color-brand-primary-normal` | 品牌主色 |
| `--sds-color-brand-primary-hover` | 品牌主色-悬停 |
| `--sds-color-brand-primary-click` | 品牌主色-点击 |
| `--sds-color-brand-primary-disable` | 品牌主色-禁用 |
| `--sds-color-brand-primary-focus` | 品牌主色-聚焦 |
| `--sds-color-brand-primary-bg` | 品牌主色-背景 |
| `--sds-color-brand-primary-bg2` | 品牌主色-背景2 |
| `--sds-color-brand-primary-bg3` | 品牌主色-背景3 |
| `--sds-color-brand-secondary-normal` | 品牌辅色-标准 |
| `--sds-color-brand-secondary-hover` | 品牌辅色-悬停 |
| `--sds-color-brand-secondary-click` | 品牌辅色-点击 |

<details><summary>📖 背景 - 灰色系令牌 (填充/层级/线条/其他)</summary>

## 灰色系 (Grey)

### 填充 (Fill)
| 令牌名 | 用途 |
|--------|------|
| `--sds-color-grey-fill1-normal` | 灰色填充1-标准 |
| `--sds-color-grey-fill1-hover` | 灰色填充1-悬停 `rgba(114,118,139,.08)` |
| `--sds-color-grey-fill1-hover05` | 灰色填充1-悬停0.5 |
| `--sds-color-grey-fill1-hover1` | 灰色填充1-悬停1 |
| `--sds-color-grey-fill1-hover2` | 灰色填充1-悬停2 |
| `--sds-color-grey-fill1-click` | 灰色填充1-点击 |
| `--sds-color-grey-fill1-click2` | 灰色填充1-点击2 |
| `--sds-color-grey-fill2-normal` | 灰色填充2-标准 |
| `--sds-color-grey-fill2-hover` | 灰色填充2-悬停 |
| `--sds-color-grey-fill2-click` | 灰色填充2-点击 |

### 层级 (Layer)
| 令牌名 | 用途 |
|--------|------|
| `--sds-color-grey-layer1-normal` | 层级1-标准 |
| `--sds-color-grey-layer1-semitrans` | 层级1-半透明 |
| `--sds-color-grey-layer1-white` | 层级1-白色 |
| `--sds-color-grey-layer2-normal` | 层级2-标准 `#ffffff` |
| `--sds-color-grey-layer2-semitrans` | 层级2-半透明 |
| `--sds-color-grey-layer3-normal` | 层级3-标准 `#ffffff` |
| `--sds-color-grey-layer3-reserve` | 层级3-保留 |

### 线条 (Line)
| 令牌名 | 用途 |
|--------|------|
| `--sds-color-grey-line1-normal` | 线条1-标准 |
| `--sds-color-grey-line1-hover` | 线条1-悬停 |
| `--sds-color-grey-line1-click` | 线条1-点击 |
| `--sds-color-grey-line2-normal` | 线条2-标准 |
| `--sds-color-grey-line2-hover` | 线条2-悬停 |
| `--sds-color-grey-line2-click` | 线条2-点击 |

### 其他
| 令牌名 | 用途 |
|--------|------|
| `--sds-color-grey-overlay1` | 灰色遮罩 |
| `--sds-color-primary-1` | 主色1 |

</details>

## 文字色 (Text)

| 层级 | Primary | Secondary | Black | White |
|------|---------|-----------|-------|-------|
| 1 (最强) | `text-primary-1` `rgba(0,0,0,.96)` | `text-secondary-1` | `text-black-1` | `text-white-1` |
| 2 | `text-primary-2` `rgba(6,8,31,.88)` | `text-secondary-2` | `text-black-2` | `text-white-2` |
| 3 | `text-primary-3` `rgba(10,13,51,.6)` | `text-secondary-3` | `text-black-3` | `text-white-3` |
| 4 | `text-primary-4` | `text-secondary-4` | `text-black-4` | `text-white-4` |
| 5 (最弱) | `text-primary-5` | `text-secondary-5` | `text-black-5` | `text-white-5` |

<details><summary>📖 背景 - 状态色令牌 (错误/成功/警告)</summary>

## 状态色 (Semantic)

### 错误 (Error)
| 令牌名 | 用途 |
|--------|------|
| `--sds-color-error-normal` | 错误-标准 |
| `--sds-color-error-hover` | 错误-悬停 |
| `--sds-color-error-click` | 错误-点击 |
| `--sds-color-error-disabled` | 错误-禁用 |
| `--sds-color-error-focus` | 错误-聚焦 `rgba(215,65,52,.16)` |
| `--sds-color-error-bg` | 错误-背景 |
| `--sds-color-error-bg2` | 错误-背景2 |
| `--sds-color-error-bg3` | 错误-背景3 |
| `--sds-color-error-secondary` | 错误-辅色 |
| `--sds-color-error-secondary-hover` | 错误-辅色悬停 |

### 成功 (Success)
| 令牌名 | 用途 |
|--------|------|
| `--sds-color-success-normal` | 成功-标准 |
| `--sds-color-success-hover` | 成功-悬停 |
| `--sds-color-success-click` | 成功-点击 |
| `--sds-color-success-disabled` | 成功-禁用 |
| `--sds-color-success-focus` | 成功-聚焦 `rgba(0,136,98,.16)` |
| `--sds-color-success-bg` | 成功-背景 |
| `--sds-color-success-bg2` | 成功-背景2 |
| `--sds-color-success-bg3` | 成功-背景3 |
| `--sds-color-success-secondary` | 成功-辅色 |
| `--sds-color-success-text` | 成功-文字 |

### 警告 (Warning)
| 令牌名 | 用途 |
|--------|------|
| `--sds-color-warning-normal` | 警告-标准 |
| `--sds-color-warning-hover` | 警告-悬停 |
| `--sds-color-warning-click` | 警告-点击 |
| `--sds-color-warning-disabled` | 警告-禁用 |
| `--sds-color-warning-focus` | 警告-聚焦 |
| `--sds-color-warning-bg` | 警告-背景 |
| `--sds-color-warning-bg2` | 警告-背景2 |
| `--sds-color-warning-bg3` | 警告-背景3 |

</details>

<details><summary>📖 背景 - 辅助色/聚焦环/毛玻璃/阴影/高级填充/表格边框令牌</summary>

## 辅助色 (Assistive)

| 色系 | 令牌 |
|------|------|
| 蓝 | `assitive-blue`, `assitive-blue-bg`, `assitive-blue-bg2`, `assitive-blue-bg3`, `assitive-blue-disable`, `assitive-blue-focus`, `assitive-blue-hover`, `assitive-blue-normal` |
| 绿 | `assitive-green`, `assitive-green-bg` |
| 品红 | `assitive-magenta`, `assitive-magenta-bg` |
| 红 | `assitive-red`, `assitive-red-bg` |
| 黄 | `assitive-yellow`, `assitive-yellow-bg`, `assitive-yellow-bg2`, `assitive-yellow-bg3`, `assitive-yellow-focus` |

## 聚焦环 (Focus)

| 令牌名 | 用途 |
|--------|------|
| `--sds-color-focus-primary-1` | 主色聚焦环 |
| `--sds-color-focus-gray-1` | 灰色聚焦环 |
| `--sds-color-focus-error-1` | 错误聚焦环 |

## 毛玻璃 (Glass)

| 令牌名 | 用途 |
|--------|------|
| `--sds-color-glass-fill1-normal` | 毛玻璃填充1-标准 |
| `--sds-color-glass-fill1-hover` | 毛玻璃填充1-悬停 |
| `--sds-color-glass-fill2-normal` | 毛玻璃填充2-标准 |
| `--sds-color-glass-fill2-hover` | 毛玻璃填充2-悬停 |

## 阴影溢出 (Shadow Overflow)

| 令牌名 | Light 值 | Dark 值 |
|--------|----------|---------|
| `--sds-color-shadow-overflow-2` | `#0c0d1905` | `#0c0d191f` |
| `--sds-color-shadow-overflow-4` | `#0c0d190a` | `#0c0d193d` |
| `--sds-color-shadow-overflow-8` | `#0c0d1914` | `#0c0d197a` |
| `--sds-color-shadow-overflow-12` | `#0c0d191f` | `#0c0d19b8` |
| `--sds-color-shadow-overflow-16` | `#0c0d1929` | `#0c0d19eb` |

## 高级填充 (Advanced Fill)

| 令牌名 | 用途 |
|--------|------|
| `--sds-color-advanced-fill-normal` | 高级填充-标准 |
| `--sds-color-advanced-fill-hover` | 高级填充-悬停 |
| `--sds-color-advanced-fill-click` | 高级填充-点击 |

## 表格边框

| 令牌名 | 用途 |
|--------|------|
| `--sds-color-table-border` | 表格边框色 |

</details>
