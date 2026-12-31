# Gardenview — GitHub Pages + Cloudflare Worker

This is an unofficial fan-made Gardenview site. `index.html` is the GitHub Pages homepage; `worker.js` is the optional AI guestbook backend.

## Publish the site

The repository is public. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub Pages will publish at `https://coolboy95579.github.io/gardenview-educational-center/`.

## Optional AI replies

GitHub Pages is static. To enable AI replies, deploy `worker.js` as a Cloudflare Worker. Add `OPENAI_API_KEY` as a Worker secret (never put it in this repository), set `ALLOWED_ORIGIN` to `https://coolboy95579.github.io`, and optionally set `OPENAI_MODEL`. Then set `AI_REPLY_ENDPOINT` in `index.html` to your Worker URL. OpenAI API usage is billed separately. The current guestbook is browser-local and comments are not shared across visitors. Add rate limiting and moderation before a public launch.
