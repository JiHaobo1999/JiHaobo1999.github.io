# Hexo 博客操作指南

基于 Hexo 8.x + Butterfly 5.x，托管于 GitHub Pages，GitHub Actions 自动部署。

## 环境准备

```bash
# 安装依赖（首次使用）
npm install
```

## 写一篇新文章

```bash
# 1. 创建文章
npx hexo new "文章标题"

# 2. 用编辑器打开 source/_posts/<日期>-<标题>.md 进行编辑
```

### 文章 front-matter 参考

```markdown
---
title: 文章标题
date: 2026-05-04
tags:
  - 标签1
  - 标签2
categories:
  - 分类名
description: 文章摘要
cover: /img/cover.jpg       # 可选
series: 系列名                # 可选
---
正文内容...
```

## 文章中引用图片

### 方式一：统一放到 source/img/（推荐）

将图片放在 `source/img/` 目录下，文章中引用：

```markdown
![](/img/example.png)
```

优点：所有文章的图片集中管理，路径简单统一。

### 方式二：文章资源文件夹

在 `_config.yml` 中启用：

```yaml
post_asset_folder: true
```

之后每次 `npx hexo new` 会同时创建一个同名文件夹存放该文章的图片，引用方式：

```markdown
{% asset_img example.png "图片描述" %}
```

优点：图片和文章一一对应，适合图片多的长文。

### 方式三：外部图床

直接把图片上传到图床（如 GitHub、SM.MS、阿里云 OSS），文章中引用 URL：

```markdown
![](https://example.com/image.png)
```

优点：不占仓库空间，加载速度取决于 CDN。

---

### 文章封面图

在 front-matter 中设置 `cover`，Butterfly 主题会自动在首页卡片和文章顶部展示：

```markdown
---
title: 文章标题
cover: /img/cover.jpg
---
```

- 支持本地路径 `/img/xxx.jpg` 和外部 URL
- 建议封面图尺寸 16:9，宽度 800-1200px
- 不设置则使用主题默认背景

---

| 方式 | 适合场景 | 引用语法 |
|------|---------|---------|
| `source/img/` | 通用配图、头像、封面 | `![](/img/xxx.png)` |
| 资源文件夹 | 截图多、每篇文章配图独立 | `{% asset_img xxx.png %}` |
| 外部图床 | 大图、不想占仓库空间 | `![](https://...)` |

## 本地预览

```bash
npx hexo server
# 浏览器打开 http://localhost:4000
# Ctrl+C 停止
```

## 发布到线上

```bash
git add .
git commit -m "new post: 文章标题"
git push
# 等待 1-2 分钟，GitHub Actions 自动部署
# 访问 https://jiHaobo1999.github.io
```

## 常用命令

| 命令 | 作用 |
|------|------|
| `npx hexo new "标题"` | 创建新文章 |
| `npx hexo server` | 启动本地预览 |
| `npx hexo generate` | 生成静态文件 |
| `npx hexo clean` | 清除缓存和构建文件 |

## 目录结构

```
├── _config.yml               # 站点配置
├── _config.butterfly.yml      # 主题配置
├── source/
│   ├── _posts/               # 📝 文章 (.md)
│   ├── about/index.md        # 关于页
│   ├── links/index.md        # 友链页
│   ├── categories/index.md   # 分类页
│   ├── tags/index.md         # 标签页
│   └── img/                  # 图片资源
├── scaffolds/                # 文章模板
├── .github/workflows/        # 自动部署
└── public/                   # 构建产物（不提交）
```

## 注意事项

- **不要直接在 GitHub 网页上编辑文件**，在本地编辑后 push
- 文章文件名和路径中的中文在 PowerShell 下可能显示乱码，建议在 bash 终端执行 git 命令
- 每次 push 后等 Actions 变绿再刷新线上页面
