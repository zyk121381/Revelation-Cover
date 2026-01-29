<div align="right">
  <a title="English" href="README_EN.md"><img src="https://img.shields.io/badge/-English-A31F34?style=for-the-badge" alt="English" /></a>
  <a title="简体中文" href="README.md"><img src="https://img.shields.io/badge/-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-545759?style=for-the-badge" alt="简体中文"></a>
</div>
<div align="center">

# Revelation Cover

**A Simple and Beautiful Blog Cover Generator**

![React](https://img.shields.io/badge/React-19.2.4-61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-5.8.2-3178C6) ![License](https://img.shields.io/badge/license-MIT-green) ![Version](https://img.shields.io/github/v/release/zyk121381/Revelation-Cover)

</div>

---

## ✨ Project Overview

Revelation Cover is a blog cover generator built with React + TypeScript + Vite. It helps creators quickly produce professional and beautiful cover images. With support for multiple preset templates, custom font uploads, and rich style adjustments, generated images can be directly used for blogs, social media, and other scenarios.
![Example](./assets/example.png)

## 🎯 Features

### 🎨 Template Library

- **6 Exquisite Preset Templates**: Default Blue, Minimalist White, Hacker Style, Retro Style, Festival Red, Psychedelic Purple
- One-click switch to quickly apply different styles

### ✏️ Text Settings

- **Custom Title**: Support any text content
- **Font Selection**: 4 built-in Chinese fonts (Default Sans, Happy Font, Serif, Mono)
- **Custom Font Upload**: Support .ttf, .otf, .woff, .woff2 formats
- **Style Adjustment**: Font size (20-300px), color, gap spacing (even characters support split)
- **Watermark/Developer Settings**: Customize watermark content and style

### 🖼️ Icon/Image Settings

- **Image Upload**: Support uploading custom icons or images
- **Shape Selection**: Circle, rounded, square styles
- **Size Adjustment**: Icon size, rotation angle, vertical offset, opacity
- **Icon Background**: Background size, color, opacity
- **Shadow Effects**: Shadow size, X/Y offset, shadow color

### 🌅 Background Settings

- **Background Color**: Support HEX, RGB and other formats
- **Background Image**: Support uploading custom background image
- **Background Blur**: 0-50px blur adjustment

### 🎲 Other Features

- **Random Color**: One-click generate random color scheme
- **Real-time Preview**: WYSIWYG editing experience
- **HD Export**: Export 1000x500 px high-quality PNG images
- **Pure Frontend**: No server required, all operations done locally in browser

## 🚀 Quick Start

I have built the production version, download it locally or upload it to a server to start using it.

## 📖 User Guide

### Basic Flow

1. **Select Template**: Choose your favorite preset template in the right control panel
2. **Edit Content**: Modify the main title, watermark and other text content
3. **Upload Images**: Click upload button to add icons and background images
4. **Adjust Styles**: Use sliders and color pickers to adjust various parameters
5. **Save Image**: Click the "Save Image" button to download the generated cover

### Title Split Feature

When the title character count is even, the system will automatically split the title into two parts from the middle. You can control the distance between the two parts through the "Gap Spacing" parameter. This is very useful for symmetric design.

### Custom Fonts

1. Click the "Upload Font" button below "Font Selection"
2. Select a local font file (supports .ttf, .otf, .woff, .woff2)
3. The font will automatically load and be added to the font list, while automatically switching to the new font

## 🛠️ Tech Stack

- **React 19.2.4** - UI Framework
- **TypeScript 5.8.2** - Type Safety
- **Vite 6.2.0** - Build Tool
- **Tailwind CSS** - Styling Framework
- **html-to-image** - Image Generation
- **Lucide React** - Icon Library

## 📁 Project Structure

```
Revelation-Cover/
├── App.tsx              # Main application component
├── index.tsx            # Entry file
├── index.html           # HTML template
├── types.ts             # TypeScript type definitions
├── vite.config.ts       # Vite configuration
├── tsconfig.json        # TypeScript configuration
├── components/          # Components directory
│   ├── ControlPanel.tsx # Control panel component
│   ├── PreviewCanvas.tsx # Preview canvas component
│   └── UI.tsx           # UI components (sliders, color pickers, etc.)
└── package.json         # Project dependencies
```

## 🤝 Contributing

Issues and Pull Requests are welcome!

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the [MIT](LICENSE) License.

## 👨‍💻 Author

**Revelation** - [Personal Blog](https://www.valerianblog.link)

## ⭐ Star History

If this project helps you, please give it a Star ⭐️

---

<div align="center">

Made with ❤️ by Revelation

</div>
