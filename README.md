# StudyTools - AI工具箱

一个集成多种编程学习工具的静态网页应用，提供快速查阅和学习的便捷入口。

## 项目简介

StudyTools 是一个纯前端的 HTML 项目，旨在为开发者提供一站式的编程知识速查和学习工具集合。通过直观的图标导航界面，用户可以快速访问各种技术文档和实用工具。

## 功能特性

### 核心导航
- 精美的图标网格布局
- 响应式设计，支持移动端
- 流畅的交互动画效果
- 深色渐变主题，视觉舒适

### 学习工具集

| 工具名称 | 描述 |
|---------|------|
| **HTML** | HTML 知识点速查手册 |
| **HTML速览** | HTML 快速参考指南 |
| **CSS** | CSS 知识点速查手册 |
| **CSS速览** | CSS 快速参考指南 |
| **JavaScript** | JavaScript 知识点速查手册 |
| **JS速览** | JavaScript 快速参考指南 |
| **Icons** | 图标资源工具 |
| **Python** | Python 知识点速查手册 |
| **Node.js** | Node.js 相关工具 |
| **ComfyUI** | ComfyUI 工具 |
| **WordCloud** | 智能词云生成器 |
| **jQuery** | jQuery jQuery 工具 |
| **HTTP** | HTTP 协议工具 |
| **AJAX** | AJAX 异步请求工具 |
| **Bootstrap** | Bootstrap 框架工具 |

## 项目结构

```
StudyTools/
└── study_tools/
    ├── index.html          # 主导航页面
    ├── HTML.html           # HTML 速查手册
    ├── claude-html.html    # HTML 速览
    ├── CSS.html            # CSS 速查手册
    ├── css_claude.html     # CSS 速览
    ├── JS.html             # JavaScript 速查手册
    ├── js_deepseek.html    # JS 速览
    ├── Icons.html          # 图标工具
    ├── Python.html         # Python 速查手册
    ├── Node.html           # Node.js 工具
    ├── ComfyUI.html        # ComfyUI 工具
    ├── WordCloud.html      # 词云生成器
    ├── jquery.html         # jQuery 工具
    ├── http.html           # HTTP 工具
    ├── ajax.html           # AJAX 工具
    └── bootstrap.html      # Bootstrap 工具
```

## 技术栈

- **纯 HTML/CSS/JavaScript** - 无需构建工具
- **响应式设计** - 使用 CSS Grid 和 Flexbox
- **现代 CSS** - CSS 变量、渐变、动画
- **外部依赖** - 部分工具使用 CDN 资源（如 TailwindCSS、WordCloud2.js）

## 快速开始

### 本地运行

1. 克隆或下载项目
2. 使用任意静态服务器打开 `study_tools/index.html`

#### 方法一：直接打开
```bash
open study_tools/index.html
```

#### 方法二：使用 Python HTTP 服务器
```bash
cd study_tools
python -m http.server 8000
# 访问 http://localhost:8000
```

#### 方法三：使用 Node.js HTTP 服务器
```bash
cd study_tools
npx http-server
# 访问显示的本地地址
```

## 使用说明

1. 打开 [index.html](study_tools/index.html) 进入主界面
2. 点击任意工具图标即可跳转到对应的学习工具页面
3. 各工具页面包含详细的知识点和代码示例
4. 使用浏览器导航栏可在不同工具间切换

## 扩展开发

### 添加新工具

在 [index.html](study_tools/index.html) 的 `apps` 数组中添加新工具配置：

```javascript
const apps = [
    // 现有工具...
    { 
        name: '新工具名称', 
        icon: '图标emoji', 
        href: '新工具文件名.html', 
        colorClass: 'icon-自定义颜色类' 
    },
];
```

### 自定义颜色

在 [index.html](study_tools/index.html) 的 CSS 部分添加新的颜色类：

```css
.icon-自定义颜色类 { 
    background: linear-gradient(135deg, #颜色1 0%, #颜色2 100%); 
    color: #文字颜色; 
}
```

## 浏览器兼容性

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- 移动端浏览器

## 特色功能

### 智能词云生成器
- 支持自定义文本输入
- 实时生成词云
- 多种配色方案
- 响应式画布

### 知识速查手册
- 结构化知识点分类
- 代码示例高亮
- 快速导航锚点
- 深色主题护眼设计

## 许可证

本项目为学习工具集合，仅供个人学习和参考使用。

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目。

## 更新日志

### v1.0.0
- 初始版本发布
- 包含 15 个学习工具
- 响应式设计支持
