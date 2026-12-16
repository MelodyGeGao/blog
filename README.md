# The Zucchini Sleuth · 英伦侦探风格博客

用 [Hugo](https://gohugo.io) 搭的静态博客。模板是专门为这个博客写的，**不依赖任何外部主题**，所以不会出现主题升级把你的装扮弄坏的情况。

## 日常：写文章

```bash
hugo new content posts/case-name.md   # 新建一篇
hugo server                           # 本地预览：打开 http://localhost:1313
```

写完把文件开头的 `draft: true` 改成 `false`（或者删掉这一行），然后 `git push`，几分钟后网站自动更新。

文章开头可以加这些开关：

```yaml
tags: ["线索一", "线索二"]   # 出现在“线索板”页面
status: closed              # 盖章：closed 结案 / open 调查中 / cold 悬案 / solved 已破
case: 42                    # 手动指定案卷编号（不写就按发布顺序自动编号）
```

`<!--more-->` 上面的内容会作为首页和列表里的摘要。

## 装扮指南：想改什么，去哪里改

| 想改的东西 | 去哪里 |
|---|---|
| 博客名、副标题、署名、页脚格言、报头小字 | `hugo.toml` 的 `[params]` |
| 顶部菜单 | `hugo.toml` 的 `[menus]` |
| 配色、字体、字号 | `assets/css/main.css` 最上面的 `:root` 变量 |
| 夜间“煤气灯”配色 | `assets/css/main.css` 的 `html.night` |
| **任何其他样式花样** | `assets/css/custom.css`（推荐！里面有例子） |
| 报头结构（放大镜、日期栏） | `layouts/_partials/masthead.html` |
| 页脚 | `layouts/_partials/footer.html` |
| 首页布局 | `layouts/home.html` |
| 文章页布局 | `layouts/single.html` |
| 列表里的卡片 | `layouts/_partials/case-card.html` |
| 印章文字 | `layouts/_partials/stamp-text.html` |
| 网站小图标 | `static/images/favicon.svg` |
| 图片、背景图 | 放进 `static/images/`，用 `/images/文件名` 引用 |

改坏了也不怕：`git checkout 文件名` 就能恢复。

## 发布（只需做一次）

1. 在 GitHub 仓库页面打开 **Settings → Pages**，把 **Source** 选成 **GitHub Actions**。
2. 推送到 `main` 分支，`.github/workflows/hugo.yml` 会自动构建和发布。
3. 网址一般是 `https://你的用户名.github.io/仓库名/`；仓库名如果叫 `你的用户名.github.io`，网址就是 `https://你的用户名.github.io/`。
4. 把 `hugo.toml` 里的 `baseURL` 改成你的网址（发布时 Actions 会自动设置，这一项主要用于本地预览）。

## 本地安装 Hugo

- macOS：`brew install hugo`
- Windows：`winget install Hugo.Hugo`
- 其他：<https://gohugo.io/installation/>
