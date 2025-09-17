# RV Campsite Snake

A single‑file HTML5 + JavaScript version of Snake themed for a campsite:

- **Head:** small tan RV camper that turns as you steer  
- **Body:** cozy **campfire** segments (logs + flame) added for each 🍷 pickup  
- **Pickups:** red wine glasses  
- **Lose:** shows “KOA is only for winners”  
- **Win:** fill the board to see “Mission Complete!”  
- **Mobile:** on‑screen D‑pad plus keyboard support

## Run locally
Just open `index.html` in any modern browser—no build step required.

## Deploy to GitHub Pages

**Option A — Project site** (recommended)

1. Create a new public repo, e.g. `rv-campsite-snake`.
2. Add these files and push: `index.html`, `favicon.png`, `.nojekyll`, `README.md`.
3. In **Settings → Pages**, set:
   - *Source*: **Deploy from a branch**
   - *Branch*: **main**  / folder **/** (root)
4. Save — your site will be available at  
   `https://<your-username>.github.io/rv-campsite-snake/`

**Option B — User/Org site**

If your repo is named `<username>.github.io`, push the same files to `main` and GitHub serves it at `https://<username>.github.io/`.

## Customize

- Edit colors in the `:root{ ... }` CSS variables.
- Change the grid in JS (`gridSize`, `cell`).
- Speed curve: tweak `baseTickMs`, `minTickMs`, and `speedRampEvery`.
- High score is stored in `localStorage` under `rv_snake_best`.

## License
MIT — do anything with attribution and no warranty.
