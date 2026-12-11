# 龙小亦的 Hugo 博客

使用 [Hugo](https://gohugo.io/) 和 [Hugo Bear Blog](https://github.com/janraasch/hugo-bearblog)，构建后是普通 HTML、CSS 和静态资源，可以直接部署到 GitHub Pages，无需后端服务或 Node.js。

## 本地使用

项目已验证的 Hugo 版本：**0.172.0**（标准版即可，无需 Extended）。当前机器已安装到 `~/.local/bin/hugo`。

```bash
cd /home/longxiaoyi/code/local_project/hugo-blog
hugo server --bind :: --port 4000 --baseURL http://localhost:4000/ --appendPort=false
```

本机访问 `http://localhost:4000/`；其他设备可以通过 `http://[这台机器的IPv6地址]:4000/` 访问。IPv6 的方括号需要保留。

生成用于部署的静态文件：

```bash
hugo --gc --minify
```

产物在 `public/`，正式构建前请将 `hugo.toml` 中的 `baseURL` 改为实际网址。GitHub Actions 会自动使用 Pages 设置中的地址覆盖它，兼容用户主页和仓库子目录地址。

## 发布到 GitHub Pages

仓库内已提供 `.github/workflows/pages.yml`，会在推送到 `main` 时构建并发布，也可以手动运行。线上仓库使用 `main` 作为默认分支保存 Hugo 源码，`old-version` 分支保留迁移前的旧版本。

1. 把 **hugo-blog 目录里的内容**作为一个 GitHub 仓库的根目录提交。
2. 在 GitHub 仓库的 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**。
3. 推送代码或运行工作流，等待部署完成。

工作流固定 Hugo 0.172.0，下载时校验 SHA-256，然后构建并通过官方 Pages Actions 发布。主题源码已包含在 `themes/hugo-bearblog` 中，不需要 Git 子模块或额外的 npm 安装。

站点使用 `longxiaoyi.com.cn`，域名由 `hugo.toml` 和 `static/CNAME` 配置。

## 写文章与调整页面

- `content/blog/`：文章，原文章仓库的 22 篇加上从旧线上站点恢复的 3 篇，共 25 篇。今后直接修改这里的 Markdown，不再依赖原 `blog-content` 仓库。
- `content/about.md`、`friend.md`、`timeline.md`：关于、友链与站点历史。
- `hugo.toml`：站点信息、导航、评论服务配置。
- `layouts/index.html`：首页日期与标题列表。
- `static/css/custom.css`：霞鹜文楷、字号、间距和手机布局。
- `layouts/partials/custom_body.html`：Waline 评论，仅在文章页加载。关闭评论可设置 `params.waline.enabled = false`。

创建文章：

```bash
hugo new content blog/新文章.md
```

新文章默认是草稿，发布时将 `draft` 改为 `false`；本地预览草稿可使用 `hugo server -D`。

## 迁移说明

- 原来的 Hexo 项目保留在相邻的 `hexo-blog-stellar` 目录。
- 原文章仓库的 22 篇文章保留标题、分类、标签和日期；无时区的日期按北京时间（UTC+08:00）处理。另从旧站静态页面恢复 3 篇文章，共 25 篇。
- 原来本地构建的 22 个文章路径保留；线上旧站的 25 个文章地址也全部保留，其中 22 个通过 Hugo aliases 跳转到对应文章，恢复的 3 篇沿用原网址。含冒号的旧文章地址使用 Hugo 的转义写法保留。
- Hexo `codeblock` 转为 Markdown 代码围栏；Stellar 提示框转为简单的 Hugo `notice` 短代码；图片转为 `figure`。
- 原标签页和折叠分组转为按顺序排列的小标题与正文；Blobcat 表情转为通用微笑表情。
- 字体继续使用原站的 **LXGW WenKai Screen（霞鹜文楷屏幕阅读版）**，通过 CDN 加载；Waline 也依赖外部服务。其余页面为静态文件。
- 原文章中的外部图片地址未改动，其可用性取决于原图床，带过期签名的地址需要另行更新。

主题来源：`janraasch/hugo-bearblog`，提交 `9538d3418914b2a834e0a93c588a26590d6b9ffa`，保留上游 MIT 许可证。项目定制均放在根目录的 `layouts/`、`static/`，不修改主题源码。
