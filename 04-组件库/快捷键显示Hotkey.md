# 键盘快捷键显示 (Keyboard Shortcut Display)

## 菜单内快捷键

### 标准快捷键文本
```css
/* 类名: .hotkey-text_B8VUa */
min-width: 96px;
display: flex;
justify-content: flex-end;
box-sizing: border-box;
padding-left: 16px;
```

### 自定义快捷键文本
```css
/* 类名: .customHotkey-text_0p-KD */
min-width: 66px;
display: flex;
justify-content: flex-end;
box-sizing: border-box;
padding-left: 16px;
```

### 通过 data 属性显示
```css
/* 菜单项快捷键: data-hotkey 属性 */
.eda-menu_Evt3D .eda-menu-item_g86Ag[data-hotkey]::after {
  content: attr(data-hotkey);
  display: block;
  font-family: "Arial Regular", Arial, serif;
  font-size: 12px;
  position: absolute;
  right: 12px;
  top: 0;
  white-space: nowrap;
}
```

### 顶部栏按钮快捷键
```css
/* 类名: .eda-menu-btn-top-text_QOuH2[data-hotkey]::after */
content: attr(data-hotkey);
display: inline-block;
font-family: "Arial Regular", Arial, serif;
font-size: 14px;
height: 22px;
line-height: 22px;
vertical-align: top;
white-space: nowrap;
```

## KBD 键帽样式

```css
/* 类名: .keyboard-key / #dlgHotkey kbd */
background-color: #f9f9f9;
background-image: linear-gradient(top, #eee, #f9f9f9, #eee);
border: 1px solid #aaa;
border-radius: 2px;
box-shadow: 1px 2px 2px #ddd;
font-family: monospace, Courier;
font-size: 12px;
padding: 1px 3px;
white-space: nowrap;
```

## 提示中的高亮快捷键

```css
/* 类名: .tips_content_HCj6x .highlightBlue_5L-9K */
color: #1890ff;
```

## 右键菜单快捷键

```css
/* 类名: .ctxmenu-item-tips-extend */
text-align: right;
flex: 0 0 30px;
padding-right: 13px;
position: relative;
top: 1px;
```
