# Redig

[redig.ai](https://redig.ai) 分为[研究目录](research/index.html)和[公众号文章](articles/index.html)两个栏目。每篇文章是独立的静态 HTML 页面，两个目录分别手工维护。首页默认进入 `/research/`。研究报告使用 `/research/<slug>/`，公众号文章使用 `/articles/<slug>/`。

文章页的 X 和 LinkedIn 按钮分享本站正式网址。复制已有页面时，更新两个分享链接中的路径和 X 的标题，保留标题与网址之间的 `%0A%0A`。标题中的空格、`&`、`#` 等字符需要进行 URL 编码。

## 站点地图

新增、迁移或移除页面时，同步更新 [sitemap.xml](sitemap.xml) 并与目录页一起提交。使用以 `https://redig.ai/` 开头、以斜杠结尾的正式网址。首页会跳转到 `/research/`，只收录跳转目标。草稿、模板和旧路径不收录。

## 备份公众号文章

1. 在 `articles/<slug>/index.html` 保存正文。参照[首篇备份](articles/vibe-coding-million-lines/index.html)的页面结构，共用 [articles/article.css](articles/article.css)。
2. 保留原文标题、段落、强调和引用链接，去掉微信编辑器的内联样式。将配图放到同一目录，用相对路径引用，并在文章页附上微信原文链接。
3. 在[公众号文章目录](articles/index.html)添加对应条目，标题链接指向站内正文。日期优先使用微信发布日期，无法核实时标明收录日期。

## 整理已有研究报告

- **保留原报告的结构和风格。** 沿用原报告的研究问题、章节顺序、比较维度和行文语气。把补充材料放回对应章节，研究目录中的摘要也应准确概括原报告的研究范围。
- **逐项核准关键数据。** 核对日期、金额、币种和统计口径。并购要区分签约与交割、协议价格与财报披露的收购对价；模型指标要说明衡量的是金额、笔数还是比率，并注明数据来自建模、试点还是实际部署。
- **用一手来源补充和纠错。** 优先查阅财报、监管文件、公司公告、技术文档或原始论文，在对应句末或表格行附上直达原文的链接。数字有出入时，说明采用哪份资料及其口径；仍无法核实的数值标明“未核实”。保留原报告链接，注明资料截止日期。

整理示例见[《Visa 与 Mastercard 风控布局研究》](research/visa-mastercard-agentic-payments/index.html)。

## 添加研究文章

以下用 `agentic-risk-review` 作为新文章的示例目录名。发布时换成文章自己的名称，并在后续步骤中使用同一个名称。

### 1. 复制文章模板

在仓库根目录执行以下命令，将[文章模板](templates/article.html)复制到一个新目录。目录名使用小写英文和连字符，对应的网址为 `/research/agentic-risk-review/`。

```sh
mkdir research/agentic-risk-review && cp templates/article.html research/agentic-risk-review/index.html
```

### 2. 填写文章内容

编辑新目录里的 `index.html`，搜索 `{{` 可以找到所有待填位置。

- **标题** 将 `{{文章标题}}` 替换为文章标题，分别用于浏览器标签页、正文主标题和 X 分享链接。
- **分享路径** 将两处 `{{slug}}` 替换为研究文章目录名，例如 `agentic-risk-review`。
- **摘要** 将两处 `{{文章摘要}}` 替换为同一句简介，分别用于页面描述和标题下方的摘要。
- **日期** 填写同一发布日期的三种写法。例如将 `{{YYYY-MM-DD}}` 写为 `2026-12-11`，`{{年月日}}` 写为 `2026年12月11日`，`{{YYYY.MM.DD}}` 写为 `2026.12.11`。
- **标签** 用主题词替换 `{{标签}}`。每个标签占一个 `<li>`，多个标签就复制这一行。英文标签加上 `lang="en"`，中文标签沿用页面语言。
- **正文** 从 `{{正文}}` 开始写，按需增加段落和 `<h2>` 小标题。配图可放在文章目录内，通过相对路径引用。

填好后的日期和标签可直接复制到研究目录。例如：

```html
<div class="article-meta">
  <time datetime="2026-12-11" aria-label="发布日期 2026年12月11日">2026.12.11</time>
  <ul class="tags" aria-label="文章标签">
    <li lang="en">AI Agent</li>
    <li lang="en">Gemini</li>
  </ul>
</div>
```

### 3. 更新研究目录

打开 [research/index.html](research/index.html)，找到 `<ul class="article-list" aria-label="文章">`。复制其中一个包含 `<article class="entry">` 的完整外层 `<li>`，按发布日期从新到旧插入列表。

1. 将新条目的 `<div class="article-meta">` 替换为第 2 步填写的日期和标签。
2. 在 `.entry-content` 的 `<h2>` 中，将链接的 `href` 改为 `/research/agentic-risk-review/`，链接文字改为新文章标题，保留末尾的箭头 `<span class="arrow">`。
3. 将标题下方 `<p>` 的内容改为新文章的一句话摘要。

### 4. 预览并发布

在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，打开 [本地首页](http://127.0.0.1:8000/)。点击新标题进入正文，核对研究目录和文章页的日期、标签，确认图片和“研究目录”返回链接可用。

在 `main` 分支提交研究目录页和新文章目录（含配图），例如：

```sh
git add research/index.html research/agentic-risk-review/
git commit -m "feat: publish agentic risk review"
git push origin main
```

推送后，Vercel 会自动部署。等 GitHub 提交上的 Vercel 检查成功后，打开 [redig.ai](https://redig.ai) 并从首页进入新文章，确认线上版本。
