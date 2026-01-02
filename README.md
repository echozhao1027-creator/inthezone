# In the Zone - Bird Flock Interactive Experience

一个基于Three.js的交互式鸟群模拟体验。

## 功能特性

- 🐦 动态鸟群模拟（Vortex模式）
- 🖱️ 点击交互驱散鸟群（Disperse模式）
- 🎨 自定义光标与呼吸动画
- 🌌 可自定义天空盒环境

## 技术栈

- Three.js
- WebGL
- ES6 Modules

## 使用方法

1. 直接在浏览器中打开 `index.html`
2. 或使用本地服务器：
   ```bash
   python3 -m http.server 8000
   ```
3. 访问 `http://localhost:8000`

## 交互说明

- **点击屏幕**：触发鸟群驱散模式（持续6秒）
- **不点击**：鸟群自动回到涡流模式
- **按 H 键**：显示/隐藏控制面板

## 部署

本项目已配置为可直接部署到 Vercel、Netlify 或 GitHub Pages。

