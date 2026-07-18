# Revolution Portrait Gallery (Unit 2)

A self-contained click-to-explore people wall for 8th-grade U.S. History. Students tap
each of the fourteen TEKS-named Revolution figures to wake up their portrait and open a
card (role / a quote flipped into plain words / a surprise fact). An ungraded "Who Am I?"
toggle turns the same portraits into a 10-round clue game, hardest clue first.

**Pattern B — Standalone App** per the U.S. History *Common Build Standards*:
single HTML file, images in `assets/`, no server, no login, no storage. Union Blue palette.

## Files
```
index.html                  the whole app (inline CSS + JS)
assets/hero.webp             header banner — gallery wall, one frame glowing
assets/washington.webp       George Washington
assets/jefferson.webp        Thomas Jefferson
assets/franklin.webp         Benjamin Franklin
assets/john-adams.webp       John Adams
assets/abigail-adams.webp    Abigail Adams
assets/samuel-adams.webp     Samuel Adams
assets/warren.webp           Mercy Otis Warren
assets/henry.webp            Patrick Henry
assets/paine.webp            Thomas Paine
assets/attucks.webp          Crispus Attucks
assets/cheswell.webp         Wentworth Cheswell
assets/armistead.webp        James Armistead
assets/lafayette.webp        Marquis de Lafayette
assets/george3.webp          King George III
```
All portraits: 2K WebP (1792×2400, 3:4), each well under 250 KB. Descriptive `alt` text
on every image.

## TEKS
8.4B · 8.20A · 8.22B · 8.23E

## Run locally
Open `index.html` directly, **or** serve the folder (needed if a browser blocks images
on `file://`):
```
npx http-server -c-1 .      # or any static server, then visit the printed URL
```

## Deploy — GitHub Pages
1. Create a repo named **`us-revolution-portrait-gallery`** (lowercase, hyphenated).
2. Commit `index.html` and the `assets/` folder to `main`.
3. Settings → Pages → **Deploy from a branch** → `main` / root → Save.
4. Your URL: `https://<user>.github.io/us-revolution-portrait-gallery/`.

## Embed — Wix
Add → Embed Code → **Embed a Site** → paste the HTTPS Pages URL. Size ~1000 × 760–800.
Keep it on a U.S. History page. Test at phone width (the grid holds 2 columns at 360px).
Push to GitHub to update; hard-refresh clears the cache.

## Notes for future editors
- **All content lives in the `PEOPLE` array** near the top of the `<script>`: `role`,
  an optional `quote` (`{original, plain, attributed}` — `attributed:true` prints
  "(as the story goes)"), `surprise`, and `clues` (an array of exactly 3, **hardest
  first**). Six people have no quote in the historical record (Samuel Adams, Mercy Otis
  Warren, Crispus Attucks, Wentworth Cheswell, James Armistead, Lafayette) — their cards
  simply skip the quote-flip section.
- **Wake-up state:** CSS-only — hover/focus/tap lifts the frame, brightens the portrait,
  and adds a steel-blue glow ring (`.frame:hover .frame-inner`, etc.), no JS needed for it.
- **Quote-flip:** the signature interaction. `.qf-btn` toggles a `.flipped` class that
  3D-rotates a `.qf-card` (`rotateY(180deg)`) between the period-type original (front)
  and the plain-words translation (back). Pure CSS transform + one class toggle.
- **Money moment:** fires once, automatically, the instant `state.met.size` hits 14 —
  a full-screen overlay with the "Fourteen people. One revolution…" line. `moneyShown`
  guards it from re-firing if a student somehow re-triggers completion.
- **Who Am I? mode:** `enterChallenge()`/`exitChallenge()` swap `state.mode` between
  `'gallery'` and `'challenge'`; the *same* portrait buttons route to `openCard()` or
  `handleGuess()` depending on mode (`onFrameClick`). Each run shuffles all 14 people and
  takes the first 10 (`shuffledIds().slice(0,10)`) — a plain uniform shuffle, which is
  exactly how Cheswell/Warren/Armistead end up at equal frequency with the famous four
  (the 8.23E point) without any special-casing. Wrong guesses flash the tapped frame
  crimson and reveal the next, easier clue; three wrong guesses reveals the answer and
  counts as "not named." Scoring (`c1`/`c2`/`c3`/`missed`) is feedback-only — nothing is
  recorded anywhere (Pattern B, no storage).
- No `localStorage`/`sessionStorage` anywhere — `state.met` is an in-memory `Set`, and
  each Who Am I? `run` object is discarded on exit/replay.
- **No ambient audio.** As with the companion apps, this session's Higgsfield audio tool
  is text-to-speech only; music/SFX models are restricted to the internal game pipeline.
- **Sensitivity (honored in copy, do not remove):** Armistead's card names his enslavement
  plainly and centers his skill as a double agent, with freedom coming only later, by
  petition. Attucks's death is stated plainly, not dramatized. Cheswell and Warren are
  framed as leaders, full stop — no "surprising for a…" language. King George III reads as
  a stubborn ruler, not a cartoon villain.

## Art credit
Fifteen images generated with the Higgsfield MCP (`nano_banana_pro`), art direction:
*semi-realistic painterly 18th-century portrait, dignified, museum lighting, cool
undertones, accurate dress, no text* — Attucks, Cheswell, Armistead, and Warren were
generated with the same portrait gravity and prompt care as Washington. The model
rendered its own ornate gallery frames directly into each portrait, so the gallery grid
does not add a second CSS frame on top — only a hover glow ring.

*Made for 8th Grade U.S. History · Union Blue · Unit 2 The Revolutionary War.*
