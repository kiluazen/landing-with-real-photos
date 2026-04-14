# Landing Page with Real Photos

A clean landing page template where every image is a real Unsplash stock photo — not a placeholder.

## The problem

AI coding tools (Claude Code, Cursor, Bolt, Lovable) build great websites but fill them with `via.placeholder.com` gray boxes. This template fixes that.

## Quick start

```bash
# 1. Clone
git clone https://github.com/kiluazen/landing-with-real-photos.git
cd landing-with-real-photos

# 2. Install tteg
uv tool install tteg

# 3. Fill every image with a real Unsplash photo
tteg batch manifest.json

# 4. Open
open index.html
```

Every image in the template is now a real, high-quality stock photo. Zero API keys. Zero registration.

## How it works

[tteg](https://github.com/kiluazen/tteg) searches Unsplash and saves photos locally. The `manifest.json` maps each image slot to a search query:

```json
{
  "images": [
    {"query": "modern startup office", "path": "./images/hero.jpg", "orientation": "landscape"},
    {"query": "team collaboration", "path": "./images/team.jpg"}
  ]
}
```

Edit the queries to match your product. Run `tteg batch manifest.json` again. Done.

## Use with Claude Code

The included `CLAUDE.md` tells Claude Code to use tteg for images. When you ask Claude to modify the page, it will automatically search and save real photos instead of inserting placeholder URLs.

## Customize

- Edit `manifest.json` to change the image queries
- Edit `index.html` to change the layout and copy
- Run `tteg batch manifest.json` to refresh all images

## License

MIT
