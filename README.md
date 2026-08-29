# HP Gas Affidavit & Declaration Forms

This repository provides a **GitHub Pages entry URL** for the HP Gas Affidavit & Declaration Forms application.

The actual application is currently hosted as a Google Apps Script web app:

`https://script.google.com/macros/s/AKfycbz6Ysy5Zyyj0hKJY4b-Q9gdrhJ9k7sagWqjyQMX_dy9DodKURpZKacJ-8e0sKAGfX9G1w/exec`

GitHub Pages redirects visitors from your GitHub Pages URL to the Google Apps Script application.

## Files

- `index.html` — GitHub Pages landing/redirect page
- `README.md` — setup instructions

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings** in the repository.
4. Open **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select:
   - Branch: `main`
   - Folder: `/ (root)`
7. Click **Save**.

After GitHub publishes the site, the URL will normally be:

`https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/`

Opening that URL will redirect to the Google Apps Script application.

## Important

GitHub Pages is a static hosting service. It cannot directly execute Google Apps Script (`Code.gs`) on GitHub.

This setup therefore uses GitHub Pages as the public-facing URL while the application itself continues running on Google Apps Script.

## Optional custom domain

You can also attach your own domain to the GitHub Pages repository from:

**Repository → Settings → Pages → Custom domain**

The custom domain will then redirect visitors to the Apps Script application through this `index.html`.
