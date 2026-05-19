# 头像 (Avatar)

## 用户头像

### 顶部栏头像
```css
/* 类名: .avatar_Z177d */
display: flex;
align-items: center;
padding: 3px 16px;
```

#### 头像图片
```css
/* 类名: .avatar_Z177d img */
border: 1px solid #ddd;
border-radius: 50%;
height: 26px;
width: 26px;
margin-right: 10px;
```

#### 头像旁文字
```css
/* 类名: .avatar_Z177d span */
line-height: 20px;
max-width: 100px;
overflow: hidden;
text-overflow: ellipsis;
white-space: nowrap;
```

#### 悬停
```css
background: var(--bg-color-hover-drop-down-menuItem);
color: var(--font-color-hover-drop-down-menuItem);
```

#### 按下
```css
color: #39f;
```

### 小头像变体
```css
/* 类名: .avatar-wrap_Vm1mU */
border-right: 1px solid var(--common-border-color);
margin: 0 8px;
```

#### 小头像图片
```css
/* 类名: .avatar-img_oKFMa / .avatar-wrap_Vm1mU img */
border: 1px solid var(--common-border-color);
border-radius: 50%;
height: 24px;
width: 24px;
```

#### 在线状态指示点
```css
/* 类名: .avatar-wrap_Vm1mU span */
border: 1px solid var(--common-border-color);
border-radius: 50%;
box-sizing: border-box;
display: inline-block;
height: 8px;
width: 8px;
left: -7px;
position: relative;
top: 18px;
```

### 更多用户容器
```css
/* 类名: .more-container_WYbye */
background-color: var(--bg-color-top-bar-more);
border: 1px solid var(--common-border-color);
border-radius: 50%;
color: var(--common-font-color);
cursor: pointer;
height: 26px;
justify-content: center;
```

## 头像尺寸

| 变体 | 尺寸 | 边框圆角 |
|------|------|---------|
| 标准头像 | `26x26px` | `50%` (圆形) |
| 小头像 | `24x24px` | `50%` (圆形) |
| 状态指示点 | `8x8px` | `50%` (圆形) |

## 头像边框

| 状态 | 边框 |
|------|------|
| 默认 | `1px solid #ddd` |
| 小头像 | `1px solid var(--common-border-color)` |
