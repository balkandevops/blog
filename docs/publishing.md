# Publishing a post

You need: a GitHub account with write access to this repo. No cluster access required.

## Create the file

Add a new `.md` file under `content/posts/`:

```
content/posts/your-post-slug.md
```

The filename becomes the URL: `www.balkandevops.com/posts/your-post-slug/`

## Frontmatter

Every post must start with this block:

```yaml
---
title: "Your Post Title"
date: 2026-06-06
tags: ["kubernetes", "aks", "whatever-fits"]
description: "One sentence shown in the post list and in search results."
---
```

Then write the rest in standard Markdown.

## Publish

Push to `main`. That's it.

GitHub Actions will:
1. Build the site with Hugo
2. Package it into a Docker image and push to GHCR
3. Bump the image tag in the apps repo

ArgoCD picks up the tag change and rolls out the new pod. The post is live in roughly 2 minutes.

## Optional frontmatter fields

```yaml
draft: true          # hides the post from the listing until removed
cover:
  image: "img/cover.png"   # place the file in static/img/
  alt: "description of image"
weight: 1            # pin a post to the top of the list
```

## Rules

- Use lowercase, hyphen-separated filenames (`my-post.md`, not `MyPost.md`)
- `date` must be set or the post won't appear in the listing
- No affiliate links, no sponsored content

## Homepage card fields (optional)

The homepage shows each post as a card. These fields shape the card:

```yaml
stack: [k3s, ArgoCD]          # small tags on the card, defaults to the first 3 tags
cost: "€9.10 / month"         # green cost tag, only if the post has a running cost
pitch: "One line under the title on the featured card."
diagram: "img/my-post/diagram.png"  # card thumbnail, falls back to cover.image
```

Projects live in `data/projects.yaml`. The "currently building" line is `notebook.now` in `config/_default/params.toml`.
