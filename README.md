# ClawAI Soul Builder

## Project Overview

ClawAI Soul Builder is a configuration tool designed for the OpenClaw AI assistant framework, allowing users to create personalized AI digital souls by injecting celebrity thinking patterns.

## Core Features

- **Celebrity Soul Library**: Provides thinking patterns from celebrities like Einstein, Marie Kondo, Tim Ferriss, and more
- **OpenClaw Integration**: Generates OpenClaw Skill plugins and API keys
- **Visual Interface**: Intuitive card layout showcasing celebrity thinking patterns
- **Local Deployment Support**: Supports local preview and deployment

## Technical Features

- **Frontend**: React + TypeScript + Vite + Tailwind CSS
- **Backend**: Express Server
- **Static File Service**: Vite public directory static file service
- **Component Architecture**: Modular component design, easy to expand
- **Responsive Design**: Adapts to different screen sizes

## Project Structure

```
clawAISoulbuilder/
├── components/         # React 组件
├── contexts/          # React 上下文
├── data/              # 数据文件
├── db/                # 数据库相关
├── localization/      # 国际化文件
├── middleware/        # 中间件
├── models/            # 数据模型
├── pages/             # 页面组件
├── public/            # 静态资源
│   └── pictury/       # 图片资源
├── services/          # 服务
├── styles/            # 样式文件
├── templates/         # 模板文件
├── utils/             # 工具函数
├── App.tsx            # 主应用组件
├── main.tsx           # 应用入口
├── server.ts          # Express 服务器
├── package.json       # 项目配置
└── vite.config.ts     # Vite 配置
```

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```

### 预览生产版本

```bash
npm run preview
```

## 使用方法

1. **选择名人思维模式**：从名人数字灵魂库中选择一个名人
2. **注入灵魂**：点击卡片一键注入名人思维模式
3. **生成配置**：系统会生成对应的 OpenClaw 配置
4. **下载插件**：生成 API 密钥并下载 Skill 插件
5. **部署使用**：将插件安装到本地 OpenClaw 并开始使用

## 名人数字灵魂库

- **阿尔伯特·爱因斯坦**：深度思考流派
- **钱学森**：系统工程流派
- **埃隆·马斯克**：第一性原理流派
- **杰夫·贝索斯**：API 契约流派
- **吴恩达**：Agentic 迭代流派
- **史蒂夫·乔布斯**：极简体验流派
- **近藤麻理惠**：数字断舍离流派
- **蒂姆·费里斯**：自动化黑客流派

## 技术栈

- **前端**：React 18, TypeScript, Vite, Tailwind CSS, Lucide React
- **后端**：Express
- **构建工具**：Vite
- **包管理**：npm

## 贡献指南

欢迎提交 Issue 和 Pull Request 来改进这个项目。

## 许可证

MIT License
