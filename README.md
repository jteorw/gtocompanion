# Felt GTO Companion

A phone-first poker companion for live home games: tap your cards and each player's action, and it gives GTO-based advice.

- Preflop: simplified 100bb cash solver charts with mixed frequencies at range edges, seat-by-seat action entry (limps, raises, 3-bets, squeezes, straddles).
- Flop: range-vs-range principles (range advantage, nut advantage, minimum defence frequency).
- Turn and river: a live CFR+ solver that runs in your browser (river exact for the ranges and bet sizes used; turn approximate).

Everything is one self-contained `index.html`, with no server and no build step. Settings are saved in your browser.

## Publish with GitHub Pages
1. Create a new public repository on GitHub.
2. Upload `index.html`, `.nojekyll` and this `README.md` (Add file → Upload files → Commit).
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. After a minute your link is `https://<your-username>.github.io/<repo-name>/`.

Tip: on your phone, open the link and use "Add to Home Screen" so it opens like an app.

A study and play aid, not a full solver. Advice is only as good as the ranges it starts from.
