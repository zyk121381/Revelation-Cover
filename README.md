<div align="right">
  <a title="English" href="README_EN.md"><img src="https://img.shields.io/badge/-English-545759?style=for-the-badge" alt="English"></a>
  <a title="简体中文" href="README.md"><img src="https://img.shields.io/badge/-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-A31F34?style=for-the-badge" alt="简体中文"></a>
</div>
<div align="center">

# Revelation Cover

**简易美观的博客文章封面生成器**

![React](https://img.shields.io/badge/React-19.2.4-61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-5.8.2-3178C6) ![License](https://img.shields.io/badge/license-MIT-green) ![Version](https://img.shields.io/github/v/release/zyk121381/Revelation-Cover)

</div>

---

## ✨ 项目简介

Revelation Cover 是一个基于 React + TypeScript + Vite 开发的博客文章封面生成器，帮助创作者快速制作出专业、美观的封面图片。支持多种预设模板、自定义字体上传、丰富的样式调节，生成的图片可直接用于博客、社交媒体等场景。
![示例](./assets/example.png)

## 🎯 功能特性

### 🎨 模板库

- **6种精美预设模板**：默认蓝、简约白、黑客风、复古风、节日红、迷幻紫
- 一键切换，快速应用不同风格

### ✏️ 文字设置

- **自定义主标题**：支持任意文字内容
- **字体选择**：内置4种中文字体（默认黑体、快乐体、宋体、代码体）
- **自定义字体上传**：支持 .ttf、.otf、.woff、.woff2 格式
- **样式调节**：字体大小（20-300px）、颜色、中间间距（偶数字符支持拆分）
- **水印/开发者设置**：自定义水印内容及样式

### 🖼️ 图标/图片设置

- **图片上传**：支持上传自定义图标或图片
- **形状选择**：圆形、圆角、方形三种样式
- **尺寸调节**：图标大小、旋转角度、垂直偏移、透明度
- **图标背景**：背景大小、颜色、透明度
- **阴影效果**：阴影大小、X/Y偏移、阴影颜色

### 🌅 背景设置

- **背景颜色**：支持 HEX、RGB 等格式
- **背景图片**：支持上传自定义背景图
- **背景模糊**：0-50px 模糊度调节

### 🎲 其他功能

- **随机配色**：一键生成随机配色方案
- **实时预览**：所见即所得的编辑体验
- **高清导出**：导出 1000x500 px 高清 PNG 图片
- **纯前端实现**：无需服务器，所有操作在浏览器本地完成

## 🚀 快速开始

我已经构建了生产版本，直接下载到本地或上传至服务器即可开始享用。

## 📖 使用指南

### 基本流程

1. **选择模板**：在右侧控制面板选择喜欢的预设模板
2. **编辑内容**：修改主标题、水印等文字内容
3. **上传图片**：点击上传按钮添加图标和背景图
4. **调整样式**：使用滑块和颜色选择器调整各项参数
5. **保存图片**：点击「保存图片」按钮下载生成的封面

### 标题拆分功能

当标题字符数为偶数时，系统会自动将标题从中间拆分成两部分，通过「中间间距」参数可以控制两部分之间的距离。这对于对称设计非常有用。

### 自定义字体

1. 点击「字体选择」下方的「上传字体」按钮
2. 选择本地的字体文件（支持 .ttf、.otf、.woff、.woff2）
3. 字体将自动加载并添加到字体列表中，同时自动切换到新字体

## 🛠️ 技术栈

- **React 19.2.4** - UI 框架
- **TypeScript 5.8.2** - 类型安全
- **Vite 6.2.0** - 构建工具
- **Tailwind CSS** - 样式框架
- **html-to-image** - 图片生成
- **Lucide React** - 图标库

## 📁 项目结构

```
Revelation-Cover/
├── App.tsx              # 主应用组件
├── index.tsx            # 入口文件
├── index.html           # HTML 模板
├── types.ts             # TypeScript 类型定义
├── vite.config.ts       # Vite 配置
├── tsconfig.json        # TypeScript 配置
├── components/          # 组件目录
│   ├── ControlPanel.tsx # 控制面板组件
│   ├── PreviewCanvas.tsx # 预览画布组件
│   └── UI.tsx           # UI 组件（滑块、颜色选择器等）
└── package.json         # 项目依赖
```

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

## 📄 许可证

本项目采用 [MIT](LICENSE) 许可证。

## 👨‍💻 作者

**Revelation** - [个人博客](https://www.valerianblog.link)

## ⭐ Star History

如果这个项目对你有帮助，请给它一个 Star ⭐️

---

<div align="center">

Made with ❤️ by Revelation

</div>
