# Gemini 图片生成 Skill

> 通过 OpenClaw Browser Relay 控制 Chrome 浏览器，操作 Gemini 生成图片并下载发送

## 触发条件

**TRIGGER when**: 用户请求用 Gemini 生成图片、Gemini 生图、用浏览器生图

## 工作流程

### 1. 确认浏览器已挂载

检查 Browser Relay 是否已连接 Chrome 标签页：

```
browser action=snapshot profile=chrome
```

如果失败，提示用户：
> 请先在 Chrome 中打开任意页面，然后点击 OpenClaw Browser Relay 扩展图标（工具栏）挂载当前标签页。

### 2. 打开 Gemini

如果当前不在 Gemini 页面，导航到：

```
browser action=navigate profile=chrome url=https://gemini.google.com/app?hl=zh
```

### 3. 开启图片生成模式

点击「🖼️ 制作图片」按钮或直接在输入框输入提示词（Gemini 会自动识别生图意图）。

**注意**：Gemini 有多种图片风格可选（单色、色块、怀旧卡通、油画等），如果用户指定风格，在提示词中加入风格描述。

### 4. 输入提示词

定位到输入框，输入生图提示词：

```
browser action=act kind=type profile=chrome ref=<输入框ref> text=<提示词>
```

然后点击发送按钮。

### 5. 等待生成完成

生成通常需要 10-30 秒，等待图片出现在对话中。

### 6. 下载图片

**方法 A - 点击下载按钮（推荐）**：

1. 点击生成的图片打开灯箱模式
2. 点击「下载完整尺寸的图片」按钮
3. 等待下载完成（图片会保存到桌面）

**方法 B - 截图（备用）**：

如果下载按钮无响应，使用元素截图：

```
browser action=screenshot profile=chrome ref=<图片元素ref>
```

### 7. 查找并发送图片

下载的图片通常保存在桌面，文件名格式为：

```
Gemini_Generated_Image_<随机ID>.png
```

查找最新下载的图片：

```powershell
Get-ChildItem -Path "C:\Users\<用户名>\Desktop" | Where-Object { $_.Name -like "Gemini_Generated_Image*" } | Sort-Object LastWriteTime -Descending | Select-Object -First 1
```

然后发送给用户：

```
message action=send media=<图片完整路径>
```

## 常见问题

| 问题 | 解决方案 |
|------|---------|
| Browser Relay 未连接 | 提示用户点击扩展图标挂载标签页 |
| 下载按钮一直在转圈 | 使用截图方式获取图片 |
| 图片 URL 有防盗链无法直接下载 | 必须通过浏览器下载或截图 |
| 找不到下载的图片 | 检查桌面和下载文件夹 |

## 示例对话

**用户**：用 Gemini 帮我生成一张新裤子乐队的海报

**助手**：
1. 检查浏览器连接
2. 打开 Gemini
3. 输入：「新裤子乐队演唱会海报，复古朋克风格，鲜艳霓虹色彩，80年代迪斯科氛围，16:9横屏」
4. 等待生成
5. 下载图片
6. 发送给用户

## 注意事项

1. **版权词会被拦截**：即梦 API 会拦截「宝可梦」「皮卡丘」等版权词，但 Gemini 通常不会
2. **风格选择**：Gemini 支持多种预设风格，可在提示词中描述或在界面上选择
3. **下载位置**：Gemini 下载的图片默认保存到桌面
4. **防盗链**：Google 托管的图片 URL 有防盗链，无法通过 curl/Invoke-WebRequest 直接下载

---

_创建日期: 2026-03-23_
