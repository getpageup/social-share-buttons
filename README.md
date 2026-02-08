# Social Share Buttons – 轻量级 WordPress 社交分享按钮插件

[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![WordPress Plugin](https://img.shields.io/badge/wordpress-plugin-brightgreen)](https://wordpress.org/)
[![Version](https://img.shields.io/badge/version-1.0.0-orange)]()

> 一款专为 WordPress 打造的轻量、可配置、开发者友好的社交分享按钮插件，支持国内外主流平台（含微信二维码），零侵入、高性能。

![social-share-buttons-1](screenshots/social-share-buttons-1.jpg)

---

## 🌐 官方网站 & 下载

- **官网主页**：[https://www.getpageup.com/](https://www.getpageup.com/)
- **插件详情页**：[https://www.getpageup.com/plugins/social-share-buttons/](https://www.getpageup.com/plugins/social-share-buttons/)

---

## ✨ 核心特性

### 🔧 高度可配置
- **一键启用/关闭**：无需卸载，随时开关不影响站点其他功能。
- **精准控制显示位置**：
  - 支持所有公开文章类型（`post`、`page`、自定义 Post Type 如 `product`、`case` 等）
  - 可按需勾选仅在特定类型页面显示
- **分类级控制（仅限文章）**：
  - 仅在指定分类下显示分享按钮（如：技术类文章显示，隐私政策不显示）

### 🌍 多平台支持
内置以下社交平台图标与分享逻辑：
- 微信（生成二维码）
- 微博（Weibo）
- QQ / QZone
- 腾讯微博
- 豆瓣
- Facebook
- Twitter
- LinkedIn
- Google+
- 点点网

> 后台自由勾选所需平台。未选择时默认全部显示。

### ⚡ 轻量 & 高性能
- **仅在单篇文章页加载 CSS/JS**
- **未启用或条件不满足时完全不加载资源**
- **通过 `the_content` 钩子自动插入，零主题修改**
- 兼容 Gutenberg 与经典编辑器
- 对首页、列表页无任何性能影响，适合 SEO 优化站点

### 👨‍💻 开发者友好
- 使用标准 WordPress API 开发，结构清晰
- 提供函数 `ssb_render_share()`，可在模板中手动调用
- 代码简洁，易于二次开发或扩展（如添加短代码、统计、自定义样式等）

---

## 🎯 适用场景

- 中文博客 / 技术博客
- 外贸独立站（内容营销）
- 企业官网（新闻/资讯模块）
- 追求轻量、干净、可控的开发者

如果你：
- 不需要复杂的数据统计
- 不想引入第三方云服务（如 AddThis、ShareThis）
- 希望插件“只做该做的事”

那么 **Social Share Buttons** 正是你需要的解决方案。

---

## 📦 安装方式

1. 下载插件 ZIP 文件（[从官网获取](https://www.getpageup.com/plugins/social-share-buttons/)）
2. 登录 WordPress 后台 → **插件 → 安装插件 → 上传插件**
3. 激活后，进入 **设置 → 社交分享按钮** 进行配置

> 插件激活后默认启用并显示所有平台。建议根据实际需求调整显示类型与平台。

![social-share-buttons-2](screenshots/social-share-buttons-2.jpg)

---

## 💡 设计理念

> “把『该有的』做好，把『不必要的』拿掉。”

我们拒绝臃肿，专注核心功能：**轻量、可靠、可控**。

---

## 📬 支持与反馈

- **官网支持**：[https://www.getpageup.com/contact/](https://www.getpageup.com/contact/)
- **联系作者**：
  - 微信：`cen_sky`
  - QQ：`1503504400`
  - 邮箱：`1503504400@qq.com`

欢迎提交 Issue 或 Pull Request！

---

## 📄 许可证

本插件基于 [GNU General Public License v3.0 (GPL-3.0)](https://www.gnu.org/licenses/gpl-3.0.html) 开源发布。

---

> © 2026 [GetPageUp](https://www.getpageup.com/) — 专注提供优质的 WordPress 中文资源与建站解决方案。