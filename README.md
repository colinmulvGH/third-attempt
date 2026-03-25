# Ambric Technology Website

This is a publish-ready static website for Ambric Technology.

## Files

- `index.html` is the homepage.
- `about.html`, `contact.html`, `geotechnical.html`, `civil.html`, `surveying.html`, and `environmental.html` are the linked interior pages.
- `assets/styles.css` contains all shared styling.
- `assets/site.js` contains the mobile navigation and footer year script.
- `assets/ambric-logo.png` is the local logo asset used across the site.

## Publish Options

Because this is a static site, it can be published on nearly any host.

### Recommended: GitHub Pages

1. Create a new GitHub repository.
2. Push this folder to the `main` branch.
3. In the GitHub repository, open `Settings > Pages`.
4. Under `Build and deployment`, choose `Deploy from a branch`.
5. Select the `main` branch and the `/(root)` folder.
6. Save the settings and wait for GitHub Pages to publish.

If the repository is named `your-repo-name`, the live URL will typically be:

`https://your-github-username.github.io/your-repo-name/`

### Other Hosts

- Netlify: upload the whole folder or connect a repository.
- Vercel: import the folder or repository as a static site.
- Traditional hosting: upload the full folder contents by FTP or your hosting control panel.

## Local Preview

You can open `index.html` directly in a browser, or run a local static server from this folder.

Example:

```bash
python3 -m http.server 8000
```

Then open:

`http://localhost:8000`

## Before Going Live

- Replace placeholder contact details if needed.
- Review copy for any service wording you want tailored to Ambric Technology's exact positioning.
- If you want a custom domain, point it at your hosting provider after upload.
