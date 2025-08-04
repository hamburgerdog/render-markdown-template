# Markdown Template

一个纯静态的 Markdown 渲染模板，无需服务器，直接在浏览器中打开即可展示 Markdown 格式的文档。

## ✨ 特性

- 🚀 **纯静态** - 无需服务器，直接在浏览器中打开 HTML 文件
- 🌓 **深色/浅色主题** - 支持主题切换，自动记住用户偏好
- 📋 **目录导航** - 自动生成文档目录，支持多级标题
- 📱 **响应式设计** - 适配桌面和移动设备
- 🎨 **现代 UI** - 简洁美观的界面设计
- 🔧 **易于定制** - 简单的文件结构，方便修改和扩展

## 📁 项目结构

```
markdown-template/
├── index.html          # 主页面文件
├── index.js            # JavaScript 逻辑
├── index.css           # 样式文件
├── assets/             # 静态资源
│   ├── grid.svg        # 背景网格
│   ├── sun.svg         # 浅色主题图标
│   ├── moon.svg        # 深色主题图标
│   └── jetbrains-mono_5.0.9_latin-wght-italic.woff2  # 字体文件
└── script/             # 第三方库
    ├── markdown-it.min.js
    ├── markdown-it-toc.min.js
    ├── markdown-it-named-headings.min.js
    └── kebabcase.min.js
```

## 🚀 快速开始

1. **下载项目**
   ```bash
   git clone <repository-url>
   cd markdown-template
   ```

2. **编辑内容**
   - 打开 `index.html` 文件
   - 找到 `<div id="markdown">` 标签
   - 在标签内编写你的 Markdown 内容

3. **预览效果**
   - 直接在浏览器中打开 `index.html` 文件
   - 或者使用本地服务器：
     ```bash
     # 使用 Python
     python -m http.server 8000
     
     # 使用 Node.js
     npx serve .
     ```

## 📝 使用方法

### 编写 Markdown 内容

在 `index.html` 文件中找到以下部分：

```html
<div id="markdown" style="display: none;">
  # 你的标题
  
  [[toc]]
  
  ## 章节标题
  
  你的内容...
</div>
```

### 支持的 Markdown 语法

- **标题**: `# ## ### #### ##### ######`
- **列表**: 有序列表和无序列表
- **强调**: *斜体* **加粗** ~~删除~~
- **代码**: `行内代码` 和代码块
- **链接**: [链接文本](URL)
- **图片**: ![alt文本](图片URL)
- **引用**: > 引用内容
- **表格**: 标准 Markdown 表格语法

### 目录生成

使用 `[[toc]]` 标签可以自动生成文档目录，支持 1-3 级标题。

## 🎨 自定义样式

### 修改主题颜色

在 `index.css` 文件中修改 CSS 变量：

```css
:root {
  --background-color: #fff;        /* 背景色 */
  --text-color: #163b66;          /* 文字颜色 */
  --highlight: #163b6620;         /* 高亮色 */
}

:root.dark {
  --background-color: #000;       /* 深色模式背景 */
  --text-color: #fff;             /* 深色模式文字 */
  --highlight: #6666667f;         /* 深色模式高亮 */
}
```

### 修改布局

- **内容宽度**: 修改 `#slot` 的 `max-width` 属性
- **侧边栏宽度**: 修改 `:root` 中的 `--tab-width` 变量
- **字体**: 替换 `assets` 目录中的字体文件

## 🔧 技术栈

- **Markdown 解析**: [markdown-it](https://github.com/markdown-it/markdown-it)
- **目录生成**: markdown-it-toc
- **标题锚点**: markdown-it-named-headings
- **字体**: JetBrains Mono Variable

## 📱 浏览器支持

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 🙏 致谢

- [markdown-it](https://github.com/markdown-it/markdown-it) - Markdown 解析器
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/) - 编程字体 