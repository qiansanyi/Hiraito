# Hiraito · 个人主页

平瀬維的个人站点：**Hugo + Stack 主题 + GitHub Pages**。
纯静态，不需要服务器、数据库或后台。

- 站点地址：<https://qiansanyi.github.io/Hiraito/>（已上线）
- GitHub 仓库：`qiansanyi/Hiraito`（`main` 分支通过 GitHub Actions 自动构建）

## 现在的样子

- 首页：欢迎语 + 卡片文章列表 + 搜索 / 最近更新 / 归档 / 分类 / 标签
- 作品索引 `/works/`：按**类型 / 状态 / 平台**筛选，按最后更新或标题排序
- 作品页：标题/封面、Details 信息卡、Developer、Notes、Download 折叠模块；Overview / Spoiler 版式另存，供后续文章复用
- 页面：关于、搜索、归档、RSS
- 支持亮 / 暗色模式，手机自适应
- 作者：平瀬維；首页签名：Time waits for no one.
- 侧栏社交：GitHub、邮箱；关于页另有 RSS

> 《野猫》v0.4 的选项攻略 / 推荐路线 / 全收集三册、中英共六本 PDF 已放在 `static/downloads/` 并写入下载区；英文版作者保留 Hiraito，中文版作者平瀬 維。

> `Being a DIK 中文本地化项目` 目前是 `draft: true`，暂未上线；做好后再取消 draft。

## 外观与版式

- 版式参考 [一落归谦](https://luoqian29.github.io/)；手机和电脑分别适配。
- 字体：DM Sans（正文）、Lexend（标题）、JetBrains Mono（代码），文件在 `static/fonts/`；另附文源圆体可选字体。
- 图标：Tabler Icons（内联 SVG）。
- 版式样式：`assets/scss/hiraito-theme.scss`；单页返回按钮与隐藏左侧栏：`layouts/single.html`；页脚统计：`layouts/_partials/footer/footer.html`。
- 电脑首页保留左侧栏与右侧栏；手机首页资料区居中，菜单为汉堡浮层；文章页在手机和电脑上都隐藏左侧栏，并显示返回按钮。
- 文章和卡片日期区显示「发布时间 + 最后更新时间（含时分）」；作品徽章只保留状态、版本与平台。
- 作品页正文参考一落归谦的《野猫》页：Overview / Spoiler、Details、Developer、Notes 与 Download；未加入 Preview / Help。
- 顶部灵动岛播放器默认显示，可在菜单里开关；样式与展开控制参考一落归谦。

## 目录

```text
个人主页/
├── hugo.toml              # 站点配置（站名、头像、社交链接、日期、音乐播放器）
├── content/
│   ├── post/              # 文章 / 作品页，一个目录一篇
│   │   ├── changelog/
│   │   ├── wildcats/
│   │   └── being-a-dik/
│   └── page/              # 关于、搜索、归档、作品索引
├── layouts/
│   ├── home.html          # 首页（欢迎语）
│   ├── single.html        # 文章页（返回按钮，隐藏左侧栏）
│   ├── page/works.html    # 作品索引页（筛选/排序）
│   ├── _partials/
│   │   ├── footer/footer.html      # 统计页脚
│   │   ├── footer/custom.html      # 站内交互脚本（下载、灵动岛）
│   │   ├── music-island.html       # 灵动岛播放器
│   │   ├── sidebar/left.html       # 左侧菜单（含「主页」「灵动岛」）
│   │   └── widget/taxonomy.html    # 分类 / 标签计数
│   └── _shortcodes/downloads.html # 统一下载区
├── assets/scss/
│   ├── custom.scss        # 作品索引 / 下载区等自定义样式
│   └── hiraito-theme.scss # 一落归谦版式移植
├── i18n/zh.toml           # 中文文案覆盖（深色模式等）
├── static/fonts/          # DM Sans / Lexend / JetBrains Mono / 文源圆体
├── static/music/          # 灵动岛音乐与封面
├── assets/img/avatar.png  # 头像（由原图中心裁剪为 600×600）
├── static/favicon.png     # 站点图标
├── themes/hugo-theme-stack # 主题（已内置，不需要联网拉取）
├── snippets/              # 暂存的版式片段（如《野猫》Overview / Details）
├── .github/workflows/     # 推送到 GitHub 后自动构建发布
└── public/                # 构建产物（本地预览用，已 gitignore）
```

## 本地预览

需要 Hugo extended 和 Dart Sass。本机已经放在：

```bash
export PATH="/root/workspace/.tools/hugo:/root/workspace/.tools/dart-sass/dart-sass:$PATH"
```

**注意**：`/sdcard` 是 FUSE 文件系统，Hugo 在项目目录里加锁会报
`failed to acquire a build lock: function not implemented`。
所以本地构建要先把项目复制到本地盘（例如 `/root/workspace/.tmp/site_build`），再执行：

```bash
hugo server -D --baseURL http://localhost:1313/
```

构建静态文件：

```bash
hugo --gc --minify
```

站点部署在项目子路径 `/Hiraito/`，站内链接会自动带上这个前缀。预览本地构建产物时，可以把 `public/` 挂到 `/Hiraito/` 路径下，或临时用上面的 `--baseURL`。

## 改内容

### 改站名 / 头像 / 简介 / 社交链接

都在 `hugo.toml`：

```toml
baseURL = "https://qiansanyi.github.io/Hiraito/"
title = "Hiraito"
copyright = "平瀬維"

[params.sidebar]
    subtitle = "Time waits for no one."
    avatar = "img/avatar.png"       # 头像（放在 assets/img/）

[[menu.social]]
    identifier = "github"
    name = "GitHub"
    url = "https://github.com/qiansanyi"
    [menu.social.params]
        icon = "brand-github"
        newTab = true
```

首页欢迎语要改的话，在 `layouts/home.html` 里改那几个 `<span>`。

### 新增一篇作品 / 文章

在 `content/post/` 下新建目录，比如 `content/post/my-guide/`，里面放：

```text
content/post/my-guide/
├── index.md
└── cover.png     # 可选，文章封面；建议 1600×630，主体内容放中间
```

`index.md` 的头部：

```yaml
---
title: "作品名"
description: "一句话简介"
date: 2026-12-27T12:00:00+08:00
lastmod: 2026-12-27T12:00:00+08:00
slug: "my-guide"
image: "cover.png"
categories: ["攻略"]
tags: ["标签1", "标签2"]

# 下面这些让它进入「作品索引」
work: true
worktype: "攻略"        # 攻略 / 汉化 / 研究
status: "进行中"         # 连载中 / 进行中 / 已完结 / 停更
version: "v1.0"
platforms: ["Windows"]  # Windows / Android / 通用

# 下载数据，见下一节
downloads: []
---

正文……
```

> 如果只是公告或随笔，不写 `work: true`，就不会出现在作品索引里。

### 下载数据

作品页正文里的「下载」一节用 `{{< downloads >}}` 即可，数据写在 front matter 的 `downloads`：

```yaml
downloads:
  - tab: "中文"
    tabIcon: "book"
    lang: "zh"
    modules:
      - title: "选项攻略"
        icon: "list-check"
        file: "选项.pdf"
        size: "3.0 MB"
        url: "/downloads/选项.pdf"
      - title: "推荐路线"
        icon: "route"
        file: "推荐路线.pdf"
        size: "4.0 MB"
        url: "/downloads/推荐路线.pdf"
```

- 一组标签对应一个语言版本；`lang: "zh"` 用中文标签（文件 / 大小 / 下载），`lang: "en"` 用英文标签（File / Size / Download），英文面板内不出现中文。
- 下载区只显示 `modules`；每个模块是可展开的卡片，默认收齐，点开后才显示文件名、大小和下载按钮。`icon` 取 `assets/icons/` 中的图标名，`tag` 默认为 `PDF`。
- 页面不再显示主下载、版本、更新日期、SHA-256、备注和标签；没有 `url` 时按钮显示「链接待补」或「Download」，`downloads` 为空时整段显示「下载尚未开放」。
- 站内文件可放到 `static/downloads/`，`url` 写 `/downloads/文件名`（Hugo 会带上 `/Hiraito/` 前缀）。

### 灵动岛播放器

`hugo.toml` 里的 `[params.music]` 控制曲目：

```toml
[params.music]
  title = "Sexy and Chill"
  artist = "HIgherground Music"
  cover = "/music/sexy-and-chill.jpg"
  src = "/music/sexy-and-chill.mp3"
```

- 音频和封面放在 `static/music/`；本地路径会自动加上 `/Hiraito/` 前缀。
- 菜单里的「灵动岛」开关和播放进度记忆存在浏览器本地；默认显示。
- 菜单「主页」来自 `content/_index.md` 的 `menu.main`，放在作品索引上方；「灵动岛」位于侧栏模板 `layouts/_partials/sidebar/left.html`。

## 部署到 GitHub Pages

1. 仓库已确认：`qiansanyi/Hiraito`；`hugo.toml` 里的 `baseURL` 已设为
   `https://qiansanyi.github.io/Hiraito/`。
2. 在仓库 **Settings → Pages → Build and deployment → Source** 选 **GitHub Actions**。
3. 把项目文件推送到仓库的 `main` 分支（`themes/` 要一起提交，`public/` 会被 `.gitignore` 忽略）。
4. 推送后 GitHub Actions 会自动构建并发布，见 `.github/workflows/hugo.yml`。

不需要自己跑构建。GitHub Actions 上用的是干净的 Linux 环境，不会有 `/sdcard` 的锁问题。

## 注意

- GitHub Pages 不允许成人内容与盗版分发；放在公开仓库前请自行评估风险。
- 本站内容是个人制作，**不是官方内容**；不打包游戏本体、原画与版权字体。灵动岛背景音乐目前使用用户提供的占位文件，正式公开前请确认使用权。
- Stack 主题采用 GPL-3.0，已保留主题署名。
- 待补内容：Being a DIK 的下载文件/链接；评论当前关闭。
