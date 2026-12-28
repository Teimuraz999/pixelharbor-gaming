# PixelHarbor Gaming Website (v2)

A 6-page HTML + CSS gaming studio and platform website designed for GitHub Pages and kept well under 2 MB.

## What's Updated in v2
- Fluid `min(1280px, 94vw)` container and `auto-fit` CSS grids so layouts stay balanced at low browser zoom levels (below 75%) without giant empty side margins.
- **Team page (`team.html`)**: Expanded to 9 members (3 original + 6 new) with custom portrait artwork in `assets/avatar-*.svg`.
- **Games page (`games.html`)**: Expanded to 10 games (4 original + 6 new) with dedicated artwork in `assets/*.svg`.
- **About Us page (`about.html`)**: Expanded platform model and studio/community commitments copy.
- **Careers page (`careers.html`)**: Expanded to 8 open positions (4 original + 4 new).


## Team portrait update
- Replaced the nine silhouette avatar placeholders on `team.html` with photographic headshots loaded from the Unsplash image CDN.
- Updated the Team page to use rectangular, cropped portrait cards inspired by the supplied corporate leadership reference.
- Portraits are linked remotely rather than bundled, keeping the downloadable project lightweight. An internet connection is required to display them.


## Updated Games Media
Removed the 10 local game `.jpg` files from `assets/` and updated `games.html` to reference external video-game screenshot URLs on Wikimedia Commons.

Added a 10th team member (Kenji Watanabe) to `team.html` using an external Unsplash portrait URL.

Removed one game (`Grid Breakers`) from `games.html` so the catalog displays 9 games.
