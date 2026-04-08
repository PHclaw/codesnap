# CodeSnap - 代码截图美化工具

将代码片段转换为精美的分享图片，适合技术博主、公众号作者、开发者社交分享。

## ✨ 功能特性

- 🎨 多种主题风格（Dracula、Monokai、GitHub、One Dark 等）
- 🔍 自动语言检测与语法高亮
- 📐 自定义背景、字体大小、行号显示
- 🖼️ 导出 PNG/SVG 格式
- 📱 多种尺寸预设（Twitter、微信、Instagram）
- ⚡ 纯前端实现，数据不上传服务器
- 🎯 快捷键支持，粘贴即用

## 🚀 快速开始

### 在线使用
访问 https://codesnap.yourdomain.com 直接使用

### 本地运行
```bash
# 安装依赖
npm install

# 开发模式
npm run dev

# 构建
npm run build
```

### Docker 部署
```bash
docker-compose up -d
```

## 📖 使用指南

1. **粘贴代码**：Ctrl+V 或点击输入框粘贴
2. **选择主题**：点击主题卡片切换配色
3. **调整设置**：字体大小、行号、背景色等
4. **导出图片**：点击"下载"按钮保存

## 🎨 主题列表

| 主题 | 风格 | 适用场景 |
|-----|-----|---------|
| Dracula | 暗色高对比 | 夜间模式分享 |
| Monokai | 经典暗色 | 代码展示 |
| GitHub Light | 浅色简洁 | 文档教程 |
| One Dark | 柔和暗色 | 博客文章 |
| Nord | 冰蓝暗色 | 个人风格 |
| Ayu Mirrors | 现代暗色 | 高端展示 |

## 💰 定价

| 版本 | 价格 | 功能 |
|-----|-----|-----|
| Free | ¥0 | 基础主题、PNG 导出 |
| Pro | ¥9.9/月 | 全部主题、SVG 导出、自定义背景、去水印 |

## 🛠️ 技术栈

- **框架**：React 18 + Vite + TypeScript
- **语法高亮**：Shiki（VSCode 同款引擎）
- **截图导出**：html2canvas
- **样式**：TailwindCSS
- **部署**：Vercel / Docker

## 📝 开发计划

- [ ] 支持更多语言
- [ ] 自定义主题编辑器
- [ ] Ray.so 风格圆形窗口
- [ ] Carbon.now.sh 风格布局
- [ ] 批量导出
- [ ] 快捷模板系统

## 📄 许可证

MIT License
