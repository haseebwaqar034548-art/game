# Haseeb Games Developer

A static website project prepared for GitHub Pages.

## Files
- `index.html` — website structure
- `style.css` — website styling
- `script.js` — website functionality
- `assets/images/` — put cover images here
- `assets/games/` — put browser game files here

## Run on your computer
Open this folder in VS Code. For the easiest local preview, install the **Live Server** extension, right-click `index.html`, and choose **Open with Live Server**.

## Publish with GitHub Pages
1. Create a new GitHub repository, for example `haseeb-games-developer`.
2. Upload the contents of this folder (not the outer ZIP file) to the repository root.
3. Make sure `index.html`, `style.css`, and `script.js` are visible at the top level of the repository.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait for GitHub Pages to finish publishing. Open the URL shown in Settings → Pages.

## Important notes about the current demo
- The upload form saves files in the current browser's IndexedDB. It does not upload files to GitHub or a shared online database.
- Items uploaded in one browser/device will not automatically appear for visitors or on another device.
- To publish a game for everyone, add its game files to `assets/games/` and its cover image to `assets/images/`, then update the website's game data/code to link to those files.
- The admin dashboard is a local demo, not a secure online admin system. Do not use it to store private or sensitive information.
- GitHub Pages hosts static files only. A real multi-user upload/admin system requires a backend and database.
