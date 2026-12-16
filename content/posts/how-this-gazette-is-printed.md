---
title: "本报是如何印刷的"
date: 2026-12-14
tags: ["建站", "Hugo"]
status: open
---

这份小报由 Hugo 排版、GitHub 免费印刷与派送。写一篇新文章，只需要在 `content/posts/` 里放一个 Markdown 文件，然后推送到 GitHub。

<!--more-->

## 写新文章

在终端里运行：

```bash
hugo new content posts/my-new-case.md
```

打开新文件，把 `draft: true` 改成 `draft: false`，写完推送即可。

## 文章开头的小开关

```yaml
tags: ["线索一", "线索二"]   # 会出现在“线索板”上
status: closed              # 盖章：closed / open / cold / solved
case: 42                    # 可选：手动指定案卷编号
```

## 插入图片

把文章做成一个文件夹，图片和 `index.md` 放在一起，然后在文章里写：

```markdown
![图片描述](photo.jpg "照片下方的图注")
```

《西葫芦失踪案》里的证物照片就是这样放进去的。

---

装扮方法请看仓库里的 `README.md`。
