# blog.maxwellansel.com

Source for the blog. Edit a markdown file, commit, and Netlify rebuilds the live
site in about 30 seconds. Nothing to install, nothing to upload.

## Writing a new post

Create a file in `_posts/` named `YYYY-MM-DD-some-title.md`. The date in the
filename is what orders the posts, so it is not optional.

```
---
layout: post
title: "Interface: A Face Tracking Robot"
subtitle: "2026"
description: "One line that shows up on the homepage and in link previews."
---

Your text starts here. Plain markdown.

## A section heading

More text.
```

That's the whole format. `subtitle` and `description` can be left out.

**To write from your phone or any computer:** open the repo on github.com, go to
`_posts/`, click the pencil icon to edit a file or "Add file" to make a new one,
then commit. That's it — no terminal, no local setup.

## Images

Put the file in `assets/` and reference it:

```
![Schematic](/assets/schematic.png)
*Schematic*
```

The italic line right after an image becomes a caption.

## Video

Don't commit video files — `.gitignore` blocks them on purpose. GitHub rejects
anything over 100MB and binaries bloat a repo permanently, because every version
is kept forever. Upload to YouTube and embed:

```
<iframe width="100%" height="400" src="https://www.youtube.com/embed/VIDEO_ID"
        frameborder="0" allowfullscreen></iframe>
```

## Running it locally (optional)

Only needed if you want to preview before pushing. Requires Ruby.

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000

## Files

| Path | What it is |
|------|-----------|
| `_config.yml` | Site title, description, URL |
| `_layouts/default.html` | The shell — header, footer, all the CSS |
| `_layouts/post.html` | Wrapper for a single post |
| `index.html` | The homepage list of posts |
| `_posts/` | One markdown file per post |
| `assets/` | Images |
| `netlify.toml` | Tells Netlify how to build |

All styling lives in `_layouts/default.html` in one `<style>` block, matching
maxwellansel.com — same black, same Impact headers, same bordered links.
