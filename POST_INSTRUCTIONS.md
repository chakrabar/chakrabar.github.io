# How to publish a new post

> Repo-only file (excluded from the site build). For conventions and gotchas see [README.md](README.md).

## 1. Sync

```bash
git checkout master && git pull
```

## 2. Create the post file

```
_posts/articles/YYYY-MM-DD-my-post-title.md   ← tech posts  → /articles/my-post-title/
_posts/blog/YYYY-MM-DD-my-post-title.md       ← life/travel → /blog/my-post-title/
```

The date in the filename is required; the slug becomes the URL (permalinks are frozen — don't rename after publishing).

## 3. Front matter

Start as a **draft** (`published: false`). It can live under `_posts/articles/` or `_posts/blog/` — Jekyll skips it until you flip the flag.

```markdown
---
title: "My post title"
date: 2026-11-29
categories: articles
tags: [dotnet, csharp]
published: false             # draft — omit or set true when ready to go live
image:                        # optional header image
  path: /images/posts/misc/cover.jpg
  alt: "caption text"
---

Content here.
```

- `layout`, `comments`, `toc` are auto-applied — don't write them.
- Guest author? Add `author: <id>` from `_data/authors.yml`.
- Updated an old post? Set `last_modified_at: YYYY-MM-DDTHH:MM:SS+05:30` — it shows as "Updated".
- Older unfinished notes also sit in `_posts/unpublished/` and `_posts/wip/` (same `published: false`).

## 4. Writing quick reference

```markdown
> **Note:** highlighted info box
{: .prompt-info }          # also: prompt-tip, prompt-warning, prompt-danger

<figure class="third">     # 3-up image grid ("half" for 2-up)
  <img src="/images/..." alt="...">
  <img src="/images/..." alt="...">
  <figcaption>caption</figcaption>
</figure>
```

⚠️ **Code containing `{{ }}`** (Go templates, oh-my-posh, Angular, etc.): wrap the whole code block in `{% raw %}...{% endraw %}` or the build **will fail**. Blank line before every code fence.

## 5. Preview (optional)

```bash
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"   # once per shell
bundle exec jekyll serve                              # → http://127.0.0.1:4000
```

## 6. Go live

1. Set `published: true` (or delete the `published:` line) in the post front matter.
2. Push:

**You (repo owner):** direct push to `master` is fine.

```bash
git add -A && git commit -m "publish: my post title" && git push
```

Live in ~2 minutes. Watch the **Actions** tab if curious.

**Anyone else:** `master` requires a PR — push a branch and open one:

```bash
git checkout -b post/my-post-title
git add -A && git commit -m "publish: my post title"
git push -u origin post/my-post-title
gh pr create --fill --base master
```

Merge on GitHub (no approvals needed). Same ~2 minute deploy after merge.

> You can push drafts anytime with `published: false` — they won't appear on the site.
