# Ataraxia

**An iPhone survivor-like by Gamekanya Studio.** Collect elemental orbs, chain them into a sum, and call down air strikes.

🌐 **[Website](https://brand750.github.io/ataraxia-webpage/)** (with a playable "Try a chain" demo) · 📱 App Store: coming soon <!-- TODO: replace with [App Store](https://apps.apple.com/...) --> <!-- · 🎥 TODO: [Gameplay video](https://youtube.com/...) -->

<p>
  <img src="assets/img/shot-title.webp" alt="Title screen" width="24%">
  <img src="assets/img/shot-chain.webp" alt="Chaining orbs" width="24%">
  <img src="assets/img/shot-boss.webp" alt="Boss fight" width="24%">
  <img src="assets/img/shot-meltdown.webp" alt="Meltdown" width="24%">
</p>

The game's source code is private. This repo holds its public website.

### My role
<!-- TODO: 2-3 bullets on what you did, e.g.
- Gameplay programming: orb chaining and strike system
- Built this website, including the "Try a chain" demo
-->

### Team
<!-- TODO: names + roles, e.g. Name (Programming), Name (Art) -->

---

## About this repo

Website for Ataraxia, the iPhone game, served by GitHub Pages. Plain HTML and CSS, no build step.

| Page | Used for |
| --- | --- |
| `index.html` | Home page; the App Store Connect Marketing URL |
| `support.html` | App Store Connect Support URL |
| `privacy.html` | App Store Connect Privacy Policy URL, and the in-game Settings > Data link |
| `404.html` | Shown by GitHub Pages for missing pages |

Publish: repo Settings > Pages > Build and deployment > Deploy from a branch > `main`, folder `/ (root)`.
The site is then at https://brand750.github.io/ataraxia-webpage/

Fonts are self-hosted (no third-party requests): Pixelify Sans and Atkinson Hyperlegible, both SIL Open Font License, licence files in `assets/fonts/`.

To update: text lives in the HTML files; colours and type in `assets/site.css`; the "Try a chain" demo in `assets/chain.js` follows the game's rules (the 5-slot pentagon processor with its Reserve, left-to-right evaluation rounded down, strike tiers at 1, 20 and 82, and the orb-element mixes). Its sprites in `assets/img/sprites/` are copied from the game project (Oreivax idle, tumbleweed, element orbs, strike beam).

Preview locally: `python3 -m http.server 8765`, then open http://localhost:8765/
