# SIMT | Styling Studio

Arabic, RTL fashion styling studio for Gulf menswear.

## Deployment
Serve the project root over HTTPS. No build command or environment variables are required. For Vercel, use the Other framework preset and the project root as the output directory.

## Features
- Responsive product catalogue and outfit studio.
- Product filtering, sorting, favorites, outfit suggestions, and undo.
- Outfit saving and restoration on the current device, and PNG export.
- Live mirror with an independent outfit reference, permission and error states, camera switching, and stream cleanup.

## Project files
- `index.html`: page structure and interface copy.
- `style.css`: layout, responsive styles, and motion.
- `app.js`: product catalogue and interaction logic.
- `assets/`: product imagery and outfit previews.

## Operational notes
The catalogue uses illustrative imagery and indicative prices; there is no checkout or live inventory. Outfit previews do not determine fit or size. Camera mode displays a live preview alongside the selected outfit as a separate reference, not a live clothing overlay. Saved selections stay on the current device. Google Fonts are used with local fallbacks.

Before public deployment, verify catalogue rights and commercial product details, and test camera permission, downloads, and storage on target devices. Camera access requires HTTPS (or localhost). No camera feed is transmitted or stored by the application.

- Clothing changes use a category-aware optical sweep with reduced-motion support.
