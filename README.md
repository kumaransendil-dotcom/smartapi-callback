# SmartAPI Redirect Callback

This is a tiny static page you can host as your **Redirect URL** for Angel One SmartAPI.
It simply displays any query parameters that come back (e.g. `code` and `state`).

## How to deploy on GitHub Pages

1. Create a new public repository named `smartapi-callback`.
2. Add this `index.html` at the repository root (you can upload or commit it).
3. Go to **Settings → Pages**.
4. Under "Build and deployment", choose **Deploy from a branch** → `main` and `/ (root)`.
5. Save. After a minute, your site will be available at:
   - `https://YOUR_GITHUB_USERNAME.github.io/smartapi-callback/`

Use that URL as the **Redirect URL** in SmartAPI.

## How to test

Open the page and add a sample query string like:
```
https://YOUR_GITHUB_USERNAME.github.io/smartapi-callback/?code=abc123&state=myState
```
You should see `code` and `state` populate.

> For the current password + TOTP session flow in Python, this page is usually just a placeholder to satisfy the HTTPS redirect requirement.
