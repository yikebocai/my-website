# Redig 研究目录

[redig.ai](https://redig.ai) 收录关于 AI Agent 和 Agentic Risk 的公开研究。每篇文章是独立的静态 HTML 页面，首页目录在 [index.html](index.html) 中手工维护。

## 添加新文章

以下用 `agentic-risk-review` 作为新文章的示例目录名。发布时换成文章自己的名称，并在后续步骤中使用同一个名称。

### 1. 复制文章模板

在仓库根目录执行以下命令，将[文章模板](templates/article.html)复制到一个新目录。目录名使用小写英文和连字符，对应的网址为 `/articles/agentic-risk-review/`。

```sh
mkdir articles/agentic-risk-review && cp templates/article.html articles/agentic-risk-review/index.html
```

### 2. 填写文章内容

编辑新目录里的 `index.html`，搜索 `{{` 可以找到所有待填位置。

- **标题** 将两处 `{{文章标题}}` 替换为相同标题，分别用于浏览器标签页和文章页的主标题。
- **摘要** 将两处 `{{文章摘要}}` 替换为同一句简介，分别用于页面描述和标题下方的摘要。
- **日期** 填写同一发布日期的三种写法。例如将 `{{YYYY-MM-DD}}` 写为 `2026-12-11`，`{{年月日}}` 写为 `2026年12月11日`，`{{YYYY.MM.DD}}` 写为 `2026.12.11`。
- **标签** 用主题词替换 `{{标签}}`。每个标签占一个 `<li>`，多个标签就复制这一行。英文标签加上 `lang="en"`，中文标签沿用页面语言。
- **正文** 从 `{{正文}}` 开始写，按需增加段落和 `<h2>` 小标题。配图可放在文章目录内，通过相对路径引用。

填好后的日期和标签可直接复制到首页目录。例如：

```html
<div class="article-meta">
  <time datetime="2026-12-11" aria-label="发布日期 2026年12月11日">2026.12.11</time>
  <ul class="tags" aria-label="文章标签">
    <li lang="en">AI Agent</li>
    <li lang="en">Gemini</li>
  </ul>
</div>
```

### 3. 更新首页目录

打开根目录的 [index.html](index.html)，找到 `<ul class="article-list" aria-label="文章">`。复制其中一个包含 `<article class="entry">` 的完整外层 `<li>`，按发布日期从新到旧插入列表。

1. 将新条目的 `<div class="article-meta">` 替换为第 2 步填写的日期和标签。
2. 在 `.entry-content` 的 `<h2>` 中，将链接的 `href` 改为 `./articles/agentic-risk-review/`，链接文字改为新文章标题，保留末尾的箭头 `<span class="arrow">`。
3. 将标题下方 `<p>` 的内容改为新文章的一句话摘要。

### 4. 预览并发布

在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，打开 [本地首页](http://127.0.0.1:8000/)。点击新标题进入正文，核对首页和文章页的日期、标签，确认图片和“文章目录”返回链接可用。

在 `main` 分支提交首页和新文章目录（含配图），例如：

```sh
git add index.html articles/agentic-risk-review/
git commit -m "feat: publish agentic risk review"
git push origin main
```

推送后，Vercel 会自动部署。等 GitHub 提交上的 Vercel 检查成功后，打开 [redig.ai](https://redig.ai) 并从首页进入新文章，确认线上版本。
