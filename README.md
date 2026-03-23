# Gemini Image Generation Skill for OpenClaw

通过 OpenClaw Browser Relay 控制 Chrome 浏览器，操作 Google Gemini 生成图片并自动下载发送给用户。

## 功能

- 🎨 自动打开 Gemini 并生成图片
- 📥 自动下载生成的图片到桌面
- 📤 自动发送图片给用户

## 依赖

- OpenClaw
- Chrome 浏览器
- OpenClaw Browser Relay 扩展

## 使用方法

1. 安装 OpenClaw Browser Relay Chrome 扩展
2. 在 Chrome 中打开任意页面
3. 点击扩展图标挂载当前标签页
4. 在 OpenClaw 中说：「用 Gemini 帮我生成一张 xxx 图片」

## 工作流程

```
检查浏览器连接 → 打开 Gemini → 输入提示词 → 等待生成 → 下载图片 → 发送给用户
```

## 安装

将此 skill 复制到 OpenClaw 的 skills 目录：

```
~/.openclaw/workspace/skills/gemini-image/
```

## 许可证

MIT
