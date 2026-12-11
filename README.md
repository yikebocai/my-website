# Redig 研究目录

[redig.ai](https://redig.ai) 收录关于 AI Agent 和 Agentic Risk 的公开研究。每篇文章是独立的静态 HTML 页面，首页目录在 [index.html](index.html) 中手工维护。

## 添加新文章

以下用 `agentic-risk-review` 作为新文章的示例目录名。发布时换成文章自己的名称，并在后续步骤中使用同一个名称。

### 1. 创建文章页

在 `articles/` 下新建目录，把正文保存为 `articles/agentic-risk-review/index.html`。目录名使用小写英文和连字符，对应的网址为 `/articles/agentic-risk-review/`。

可以参考[现有文章的 HTML](articles/ai-agent-semantic-layer/index.html)。如果从它复制，记得替换浏览器标题 `<title>`、正文标题 `<h1>`、摘要、目录和正文。保留共享样式 `/brand.css` 和返回首页目录的链接 `/#articles`。文章专用图片可放在文章目录内，通过相对路径引用。

### 2. 填写发布日期和标签

在文章页的 `<h1>` 前放置以下信息，并把同一段 HTML 用在首页目录条目里。两处需要同步维护。

```html
<div class="article-meta">
  <time datetime="2026-12-11" aria-label="发布日期 2026年12月11日">2026.12.11</time>
  <ul class="tags" aria-label="文章标签">
    <li lang="en">AI Agent</li>
    <li lang="en">Gemini</li>
  </ul>
</div>
```

- **日期**取文章实际发布日期。同步修改 `datetime`（`YYYY-MM-DD`）、页面显示文字（`YYYY.MM.DD`）和供屏幕阅读器朗读的 `aria-label`。
- **标签**按文章主题填写，每个标签占一个 `<li>`。英文标签使用 `lang="en"`，例如 `Gemini`。中文标签可直接写成 `<li>风险评估</li>`。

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
