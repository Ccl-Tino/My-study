# 每日英语练习 PWA

一个可添加到手机桌面的英语学习小工具，支持跟读练习、单词卡、语音收藏夹。

## 功能
- 📖 **跟读练习** — 听真人发音，拼写检查
- 🃏 **单词卡** — 翻转卡片，标记掌握情况
- 🎤 **语音收藏夹** — 语音或手动添加常用句子

## 部署到 GitHub Pages（推荐）

1. 新建一个 GitHub 仓库（例如 `english-learning`）
2. 将本文件夹里的所有文件上传到仓库根目录
3. 进入仓库 **Settings → Pages**，Source 选 `main` 分支 `/root`，保存
4. 等约1分钟，访问 `https://你的用户名.github.io/english-learning/`

## 手机添加到桌面

### iPhone（Safari）
1. 用 Safari 打开网址
2. 点底部分享按钮 `⬆`
3. 选"添加到主屏幕"
4. 点"添加"确认

### Android（Chrome）
1. 用 Chrome 打开网址
2. 浏览器会自动弹出"添加到主屏幕"提示
3. 点"添加"即可
4. 或者点右上角菜单 `⋮` → "添加到主屏幕"

## 文件说明
| 文件 | 说明 |
|------|------|
| `index.html` | 主程序 |
| `manifest.json` | PWA 配置（图标、名称、颜色） |
| `sw.js` | Service Worker（支持离线使用） |
| `icon-*.png` | 各尺寸图标 |
| `apple-touch-icon.png` | iPhone 专用图标 |
| `favicon.ico` | 浏览器标签图标 |
