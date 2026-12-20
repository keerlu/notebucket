---
name: blog-images
description: Compress photos for a blog post and put them in src/content/images/YYYY/MM/. Use when the user adds new images (in the images folder or dumped elsewhere in the repo) and wants them resized/compressed, added to a post, or tidied up afterwards.
---

# Blog images

Post images live in `src/content/images/YYYY/MM/`, where YYYY/MM is the post's
date (from its filename/front matter). They're passthrough-copied and
referenced from posts as `/content/images/YYYY/MM/name.jpg`.

## Compress

The post column is 700px wide (`--max-width` in `src/css/style.css`), so
1600px on the long edge covers 2x screens. Camera photos (~4000×3000,
2–7 MB) come out at roughly 150–600 KB.

Settings (ImageMagick, installed at `/opt/homebrew/bin/magick`):

```
-auto-orient -resize '1600x1600>' -strip -quality 80 -sampling-factor 4:2:0 -interlace JPEG
```

- `'1600x1600>'` keeps aspect ratio, handles portrait, never upscales.
- `-strip` removes EXIF, including phone GPS location. Always keep it.

**Never destroy originals unless the user says they're backed up.**

- Images outside the images folder (e.g. a folder dumped at the repo root):
  write compressed copies to the destination and leave the source alone.
  ```bash
  out=src/content/images/YYYY/MM
  for f in SOURCE/*.jpg; do
    magick "$f" -auto-orient -resize '1600x1600>' -strip -quality 80 \
      -sampling-factor 4:2:0 -interlace JPEG "$out/$(basename "$f")"
  done
  ```
  Check for filename clashes with existing images in `$out` first. Once the
  user confirms a backup, delete the source folder (it's untracked and large,
  so don't let it get committed).
- Images already in the destination and backed up: compress in place with
  `magick mogrify <settings> file.jpg ...`. Only touch the new files; images
  already at 1600px have been done.

Afterwards, report each file's dimensions and size (`magick identify -format "%f %wx%h\n"`).

## Add to a post

One Markdown image per paragraph, with descriptive alt text (not just the
filename):

```markdown
![Canal boats on the Lea](/content/images/2026/12/lea-river.jpg)
```

Check with `npx @11ty/eleventy --quiet`. Posts build to
`_site/notebucket/<slug>/index.html`.

## Remove unused images

Only on request. A file is unused if nothing under `src/` references it:

```bash
d=src/content/images/YYYY/MM
for f in $d/*.jpg; do n=$(basename $f)
  grep -rqF "${d#src}/$n" src --include='*.md' --include='*.njk' || echo "UNUSED $n"
done
```
