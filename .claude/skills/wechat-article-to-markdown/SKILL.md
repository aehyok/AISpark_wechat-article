---
name: wechat-article-to-markdown
description: Fetch WeChat Official Account (微信公众号) articles from mp.weixin.qq.com and convert to Markdown with localized images. 微信文章转 Markdown 工具。
author: jackwener
version: "1.1.0"
tags:
  - wechat
  - 微信
  - 微信文章
  - 公众号
  - mp.weixin.qq.com
  - markdown
  - article
  - converter
---

# WeChat Article to Markdown

Fetch a WeChat Official Account article and convert it to a clean Markdown file with images downloaded locally.

## Quick Start

Run the script in this skill directory (PEP 723 inline dependencies, `uv` resolves them automatically):

```bash
uv run scripts/wechat_article_to_markdown.py "https://mp.weixin.qq.com/s/..."
```

Without `uv`, install dependencies first:

```bash
pip install -r requirements.txt
python scripts/wechat_article_to_markdown.py "https://mp.weixin.qq.com/s/..."
```

Optional: `-o / --output <dir>` to change the output directory (default `<cwd>/output`).

## Output

- `<output>/<article-title>/<article-title>.md`
- `<output>/<article-title>/images/*`

The Markdown file starts with metadata (公众号名、发布时间、原文链接), and all images are rewritten to local relative paths.

## Workflow

1. Run the script with the article URL (quote the URL; the script auto-cleans shell escapes and HTML entities).
2. First run downloads the Camoufox browser runtime — this can take a few minutes.
3. If the script exits with "未能提取到文章标题", a captcha was likely triggered; inspect `<output>/debug.html` and retry.
4. Report the generated `.md` path and image count to the user.

## How It Works

- Camoufox (anti-detection Firefox) loads the page so lazy-loaded content renders.
- BeautifulSoup extracts metadata (`#activity-name`, `#js_name`, `create_time`) and the `#js_content` body.
- WeChat code snippets (`.code-snippet__fix`) are extracted into fenced code blocks.
- markdownify converts HTML to Markdown; images are downloaded concurrently and links rewritten.

## Requirements

- Python 3.8+
- `uv` (recommended) or `pip install -r requirements.txt`
- First run needs network access to fetch the Camoufox browser

## Limitations

- Some code snippets are image/SVG rendered and cannot be recovered as source text.
- Only public `mp.weixin.qq.com/s/...` URLs are supported.
