# KM Sports Arena — Website

A single-page website for **KM Sports Arena**, a multi-sport coaching center in Sankarapuram, Tamil Nadu, offering on-demand training in Cricket, Football, Baseball, Tennis, Table Tennis and Badminton for all ages.

## Files
- `index.html` — the full website (HTML/CSS/JS, no build step needed)
- `assets/flyer.png` — the grand-opening promotional flyer (also embedded on the page)
- `assets/favicon.png`, `assets/favicon-32.png` — site icon

## How to publish with GitHub Pages
1. Create a new GitHub repository (e.g. `km-sports-arena`).
2. Upload `index.html` and the `assets/` folder to the root of the repository (keep the folder structure as-is).
3. Go to **Settings → Pages** in your repository.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. GitHub will give you a live URL, usually:
   `https://<your-username>.github.io/km-sports-arena/`
   It can take a minute or two to go live after the first save.

## Editing content later
- All text (fees, timings, sports info) lives directly in `index.html` — search for the section you want (e.g. `id="fees"`) and edit the text between the tags.
- To change the flyer image, replace `assets/flyer.png` with a new file of the same name, or update the `src`/`href` paths in the "Flyer" section of `index.html`.
- Fee amounts, timings and the sport list in this version are placeholders based on common local pricing — double-check and adjust them to match what you actually plan to charge before publishing.
