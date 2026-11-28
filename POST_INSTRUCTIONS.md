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

```markdown
---
title: "My post title"
date: 2026-11-29
categories: articles
tags: [dotnet, csharp]
image:                        # optional header image
  path: /images/posts/misc/cover.jpg
  alt: "caption text"
---

Content here.
```

- `layout`, `comments`, `toc` are auto-applied — don't write them.
- Draft? Add `published: false` (stays out of the build; see `_posts/unpublished`, `_posts/wip`).
- Guest author? Add `author: <id>` from `_data/authors.yml`.
- Updated an old post? Set `last_modified_at: YYYY-MM-DDTHH:MM:SS+05:30` — it shows as "Updated".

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

## 6. Publish

`master` is protected (changes must come via PR — even your own). Easiest flow:

```bash
git checkout -b post/my-post-title
git add -A && git commit -m "new post: my post title"
git push -u origin post/my-post-title
# then open the compare link git prints, or:
gh pr create --fill --base master
```

Merge the PR on GitHub (no approvals needed, one click). Live in ~2 minutes after merge — watch the **Actions** tab if curious.

> No `gh` CLI? After `git push`, GitHub shows a "Compare & pull request" button on the repo page. Or edit directly on github.com in the browser — it auto-creates the branch+PR for you.
