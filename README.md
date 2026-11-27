# 草稿推送 DraftPush

> AI Skill 写完内容，一键同步到小红书、公众号、抖音草稿箱

轻量 Chrome 扩展，连接终端 AI Skill 和内容平台草稿箱。Skill 写完内容后自动出现在插件面板中，勾选目标平台，一键同步。支持失败自动重试和定时发布。

**注意：小红书和抖音同步建议使用 Chrome 浏览器。** Dia 浏览器的内置内容拦截器可能阻止图片 CDN 上传，即使关闭单站点拦截仍可能有问题。公众号同步通过 API 完成，不受浏览器限制。

## 快速开始

### 1. 安装扩展

Chrome 打开 `chrome://extensions`，开启开发者模式，点「加载已解压的扩展程序」，选择 `extension/` 目录。

### 2. 安装 Native Host

```bash
# macOS
cd installer && bash install-mac.sh

# Linux
cd installer && bash install-linux.sh

# Windows
cd installer && install-windows.bat
```

安装脚本会：
- 复制 host 程序到系统目录
- 注册 Native Messaging Host
- 创建默认目录 `~/.draftpush/outbox/待同步/` 和 `已同步/`

### 3. 测试

在 `~/.draftpush/outbox/待同步/` 下创建测试内容：

```bash
mkdir -p ~/.draftpush/outbox/待同步/2026-06-23-测试笔记
cat > ~/.draftpush/outbox/待同步/2026-06-23-测试笔记/content.json << 'EOF'
{
  "title": "测试笔记",
  "body": "这是一篇测试笔记\n\n正文内容在这里。",
  "tags": ["测试", "草稿推送"],
  "platforms": ["xiaohongshu"],
  "source_skill": "manual-test",
  "status": "pending"
}
EOF
```

点击浏览器右上角草稿推送图标，应该能看到这篇内容。

## 平台支持

| 平台 | 方式 | 状态 |
|------|------|------|
| 小红书 | DOM 自动化（浏览器登录） | ✅ 已实现 |
| 微信公众号 | API 接口（AppID + AppSecret） | ✅ 已实现 |
| 抖音 | DOM 自动化（浏览器登录） | ✅ 已实现 |

### 小红书

通过 Chrome 创作者页面 DOM 自动化完成。需要先在 Chrome 中登录小红书创作者中心。

### 微信公众号

通过官方 API 完成，无需浏览器操作。在设置页配置 AppID 和 AppSecret，并在公众号后台将你的 IP 加入白名单。

### 抖音

通过 Chrome 创作者页面 DOM 自动化完成。需要先在 Chrome 中登录抖音创作者中心。

## 功能特性

- **一键同步** — 勾选平台，点击同步
- **内容预览** — 点击标题预览格式化后的内容
- **失败重试** — 同步失败自动重试 2 次，间隔递增
- **定时发布** — 设置未来时间，到点自动同步
- **桌面通知** — 同步成功/失败桌面提醒
- **多格式支持** — content.json / meta.json + .md / frontmatter .md

## 隐私与数据存储

- **本地存储**：草稿内容、同步历史（上限 100 条）和定时发布项保存在浏览器 `chrome.storage.local`；待同步文件位于本地 `~/.draftpush/outbox/` 目录，扩展不带自有云端数据库。
- **远程选择器**：平台页面 DOM 选择器配置从 GitHub Gist 拉取并在本地缓存 1 小时，用于页面结构变化后更新匹配规则；该配置不包含草稿正文。
- **平台请求**：小红书、抖音的填写操作在已登录的创作者页面会话内由内容脚本完成；Native Host 仅调用微信官方 API（获取 access_token、上传图片素材、创建草稿）。AppID / AppSecret 与其他本地配置保存在 `~/.draftpush/config.json`，不经过其他远端服务。
- **权限用途**：`cookies` 权限用于识别平台登录会话；后台脚本中未见分析遥测上报代码，扩展不收集浏览历史。

## 排障

| 现象 | 处理建议 |
|------|----------|
| 提示未登录 / 页面无法填写 | 在 Chrome 创作者中心先登录小红书或抖音；扩展依赖浏览器已有会话的 cookies，退出登录后需重新登录。 |
| Dia 浏览器图片上传失败 | Dia 内置内容拦截器可能阻断图片 CDN 上传；小红书、抖音同步建议改用 Chrome。公众号走 API，不受浏览器影响。 |
| 封面图未带上 | Host 仅在 outbox 目录存在可读图片时上传封面；缺少图片时草稿仍会创建，但不带封面素材。检查封面文件路径与格式（png / jpg / jpeg / gif / webp）。 |
| 同步失败后的行为 | 失败自动重试 2 次、间隔递增；同步历史保留上限 100 条；错误信息随同步结果返回，可在结果记录中查看。 |
| 公众号 token 或草稿创建失败 | 确认 AppID、AppSecret 已保存到本地配置；公众号后台已将本机出口 IP 加入白名单；接口返回的 `errmsg` 记录在同步日志中。 |

## 对接 Skill

Skill 写完内容后，输出到监听目录即可。支持三种格式：

**格式 1：content.json**
```
待同步/{日期-标题}/
├── content.json
└── cover.png
```

**格式 2：meta.json + .md**
```
待同步/{日期-标题}/
├── xhs-meta.json
├── content.md
└── cover.png
```

**格式 3：带 frontmatter 的 .md**
```
待同步/{日期-标题}/
├── content.md    (含 YAML frontmatter)
└── cover.png
```

content.json 格式见 `shared/content-schema.json`。

## 项目结构

```
draftpush/
├── extension/              <- Chrome 扩展
│   ├── manifest.json
│   ├── popup/              <- 面板 UI（内容列表、预览、定时）
│   ├── background/         <- Service Worker（同步调度、重试、定时）
│   ├── content-scripts/    <- 页面注入脚本
│   │   ├── xiaohongshu.js  <- 小红书编辑器操作
│   │   └── douyin.js       <- 抖音编辑器操作
│   └── options/            <- 设置页
├── native-host/            <- Native Messaging Host（文件读取 + 公众号 API）
├── installer/              <- 安装脚本（macOS / Linux / Windows）
├── shared/                 <- 内容格式规范
├── CONTRIBUTING.md         <- 添加新平台指南
└── README.md
```

## 添加新平台

参见 [CONTRIBUTING.md](CONTRIBUTING.md)，包含完整的 adapter 开发指南和代码模板。

## 开发状态

- [x] Phase 1: Chrome 扩展 + Native Host + 小红书 + 公众号
- [x] Phase 2: 抖音 adapter + 内容预览 + 格式转换
- [x] Phase 3: Adapter 注册机制 + 开发文档
- [x] Phase 4: 失败重试 + 定时发布 + 通知 + 跨平台安装
- [ ] 下一步: Chrome Web Store 上架 + 更多平台

## License

[MIT](LICENSE)
