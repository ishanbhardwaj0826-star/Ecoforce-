# ECOFORCE — Rise of the Earth Guardians (v3: five levels)

HTML + CSS + vanilla JavaScript, Canvas gameplay. No server, login, database, paid asset or API. Works on free GitHub Pages.

## Files
| File | What it does |
|---|---|
| `index.html` | Page, canvas, HUD, touch controls |
| `style.css` | Responsive layout, hearts, ability bar, menus |
| `js/data.js` | Level definitions, boss health, quiz questions, world layouts |
| `js/world.js` | Drawing of the 5 environments, collectables, NPCs, player |
| `js/boss.js` | Boss artwork, 5 player abilities, boss attacks, hearts, defeat / retry / victory |
| `js/game.js` | Menus, settings, saving, sound, HUD, input, main loop |
| `js/extra.js` | v4 additions: character skins, Training Academy, step-by-step guide, service-worker registration |
| `manifest.webmanifest`, `sw.js`, `icons/` | PWA support (install to home screen, offline play) |
| `assets/` | Empty on purpose (graphics and sound are generated in code) |

Keep the folder structure as it is (`js/` must sit next to `index.html`).

## Run locally
Unzip, then double-click `index.html`. (Do not run it from inside the zip.)

## Publish on GitHub Pages
1. Create a free public repository and upload everything inside this folder, including the `js` folder. `index.html` must be at the top level.
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. After about a minute the game is live at `https://<username>.github.io/<repo>/`. Open that link on a phone to play there.

## The five levels
1. **Land Pollution** – open city, 32 pieces of waste, boss: The Waste Beast.
2. **Air Pollution** – smog city, 4 trees + 3 sources (factory, cars, fire; 3 timed questions each), boss: The Smog Lord.
3. **Water Pollution** – polluted river (you can wade, slower): 12 floating items, 4 oil spills, 3 leaking pipes, 2 sewage/runoff outlets, boss: The Toxic Titan.
4. **Deforestation** – burnt forest: 12 stumps to replant, 3 fires, 6 seed packs, 2 logging sources, boss: The Timber King.
5. **Plastic Pollution** – plastic-covered beach: 24 plastic items, 3 recycling bins, 2 sources (storm drain, beach cafe), boss: The Plastic Overlord.

All levels are unlocked. Each has a talking NPC, a hidden golden leaf (+50 XP), restoration animations and achievement pop-ups. XP per item is saved, so collected items never give XP twice.

## Controls
| Action | Keyboard | Touch |
|---|---|---|
| Move | WASD / arrows | D-pad |
| Collect / interact / talk | E | ACT |
| Basic shot (hold) | Space | BASIC SHOT |
| Power blast | F | POWER BLAST |
| Area pulse | R | AREA PULSE |
| Special (level themed) | Q | special button |
| Shield | V | SHIELD |
| Pause | Esc | ⏸ |

On phones, landscape gives the biggest picture.

## Boss fights
Press ⚔ BOSS any time → READY → FIGHT. You have **five hearts**; each hit costs exactly one, then you are invulnerable for 1.2 s. A heart pickup drops when the boss falls below half health.

| Ability | Damage (× basic) | Cooldown | Unlocks at |
|---|---|---|---|
| Basic shot | 1× | 0.28 s | start |
| Power blast | 5× | 6 s | start |
| Shield (3 s) | blocks hits | 14 s | 40 XP |
| Area pulse (wide, also clears shots) | 3× | 10 s | 70 XP |
| Special (stuns boss 1.5 s) | 8× | 12 s | 100 XP |

Basic damage: Level 1 = 50 · Level 2 = 60 + XP/3 (capped at +40) · Levels 3–5 = 50 + XP/20 (capped at +20).
Boss health: 5200 / 7800 / 7600 / 7200 / 7400. Every attack shows a red warning with its name first.

Defeat screen: **Retry** (restarts the same fight: 5 hearts, full boss health, cooldowns and timer reset), Return to Level, Main Menu.
Victory screen: LEVEL COMPLETED, XP earned (+150 first win, +30 repeats), restoration %, Play Again, Next Level, Level Selection.

## Saving
XP, collected items, bonuses, defeated bosses, achievements and settings are saved in the browser. The game always opens on the main menu. Use Settings → Reset all progress to start over.

## Known limitations
No background music; sound effects are simple generated tones. Progress inside a boss fight is not saved. Portrait phones work but the picture is small.


## v4 additions
- **Training Academy** (main menu): 5 practical steps - move, collect, plant, shoot a dummy, dodge falling shots with the shield. Works with keyboard and touch (ACT / FIRE / SHIELD buttons). Finishing gives +100 XP once; progress is saved. Exit any time with Esc or the EXIT button.
- **Character skins** (main menu): Earth Guardian, Ocean Ranger, Forest Scout, Solar Hero, Night Owl. Cosmetic only; the choice is saved.
- **Step-by-step missions**: every level opens with a briefing listing its steps, and the HUD shows the current step with a counter.
- **PWA**: manifest + service worker + icons. On a phone, open the hosted HTTPS link and use "Add to Home screen" / "Install app". It then also works offline after the first visit.

## Free HTTPS hosting
PWA install and the service worker need HTTPS (or localhost). All of these are free and static:
1. **GitHub Pages**: upload the folder contents to a public repo, Settings -> Pages -> Deploy from branch (`main`, `/ (root)`). HTTPS is automatic.
2. **Netlify Drop**: go to app.netlify.com/drop and drag the unzipped folder in. You get an https link.
3. **Cloudflare Pages**: create a Pages project, upload the folder (direct upload).
No live URL exists yet: you must deploy it yourself.

## Testing note
Automated tests ran in a simulated browser (jsdom, with a stub canvas). They do NOT cover real phones, real touch gestures, real service-worker installation, visual appearance or sound. Please test on a real phone after deploying.
