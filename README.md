# Gardenview — GitHub Pages + Cloudflare Worker

This is an unofficial fan-made Gardenview site. `index.html` is the homepage, and `worker.js` is a starter AI guestbook backend.

## Publish the site

In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The site URL will be `https://coolboy95579.github.io/gardenview-educational-center/`.

The repository integration used for this setup could not enable Pages automatically. Until Pages is enabled in repository settings, the URL will not serve the site.

## Optional AI replies

`worker.js` has not been deployed or connected to the website. To enable it, deploy it as a Cloudflare Worker, add `OPENAI_API_KEY` as a Worker secret (never commit the key), set `ALLOWED_ORIGIN` to `https://coolboy95579.github.io`, and optionally set `OPENAI_MODEL`. Then wire the Worker URL into the guestbook's browser-side request code. OpenAI API usage is billed separately. The guestbook currently stores comments only in each visitor's browser; comments are not shared across visitors. Add rate limiting and moderation before a public launch.
