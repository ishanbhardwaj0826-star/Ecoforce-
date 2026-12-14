# DEVELOPMENT_PROGRESS.md

## Completed (this session, v4)
- Inspected uploaded project (js/data.js, world.js, boss.js, game.js): five levels, 5-heart system, 5 abilities, NPCs, hidden rewards, achievements were already present and left unchanged.
- js/extra.js (new, loaded last): character skins (5, cosmetic, saved in S.skin), Training Academy (5 steps, S.tut/S.ac saved, +100 XP once), per-level step guide + briefing screen, service worker registration. It wraps globals (update, draw, hud, act, press, pause, startLevel) and overrides SC.menu.
- PWA: manifest.webmanifest, sw.js (network-first, cache fallback), icons/icon-192.png, icon-512.png, meta tags in index.html.
- index.html: PWA meta, EXIT TRAINING button (#ax), FIRE/SHIELD touch buttons (#tf, #tv, shown only in the academy), extra.js script tag.
- style.css: academy/skin/touch polish appended at the end.
- Tested with jsdom (58 checks passed): menu, skins + save, academy (touch D-pad + all 5 steps + save), all 5 levels (briefing, HUD step text, every objective completable, boss intro, 5 hearts, one hit = one heart, invulnerability, defeat screen, Retry, boss defeat -> victory), no JS errors.

## Files modified
index.html, style.css (appended), js/extra.js (new), manifest.webmanifest (new), sw.js (new), icons/ (new), README.md, DEVELOPMENT_PROGRESS.md.
js/data.js, world.js, boss.js, game.js are unchanged.

## Known issues / not done
- Not tested on real phones/tablets (touch feel, portrait layout, safe areas). Touch is still a D-pad, no analog joystick.
- Service worker and install prompt not tested in a real browser; needs HTTPS.
- Boss health/difficulty (5200-7800 HP, from the uploaded project) was NOT re-tuned this session: my test bot only verified bosses can be defeated, not how long a human fight takes.
- Skins are only drawn on the player character (no preview image on the skin cards; colour swatches only).
- Step guide asks the player to talk to the NPC (a step); boss defeat history from earlier saves counts as done.
- No background music.

## Exact next steps
1. Deploy to GitHub Pages / Netlify and test on a real Android phone and an iPhone: controls, portrait/landscape, install to home screen, offline.
2. Playtest all five boss fights with real players; adjust hp in js/data.js (LV[].hp) and ability damage in js/boss.js if fights feel too long.
3. Consider an analog joystick and a skin preview on the skin screen.
4. Bump CACHE name in sw.js (`ecoforce-v4`) whenever files change.

## Testing still required
Real-device touch, PWA install/offline, visual and audio checks, long-session performance on low-end phones.
