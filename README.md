# 山河同心 · 家国记忆

一个无需构建工具的中文爱国主题静态宣传网站。页面围绕家国情怀、共同记忆与日常行动展开，适配桌面和移动设备。

## 项目文件

- `index.html`：页面结构与文案
- `styles.css`：全部页面样式及响应式布局
- `script.js`：移动导航、年份更新和滚动显现效果

JavaScript 和 CSS 均独立存放，不内嵌在 HTML 中。

## 本地预览

可直接用浏览器打开 `index.html`。也可以在项目目录启动一个简单的静态服务器：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 自定义

- 修改 `index.html` 中的标题、文案和时间节点。
- 在 `styles.css` 顶部调整颜色变量、字体和布局。
- 在 `script.js` 中修改导航交互或页面动效。

页面使用设备的系统默认字体，不会请求 Google Fonts 或其他外部字体资源。页面主体不依赖外部图片或 JavaScript 库。
