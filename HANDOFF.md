# Handoff: Loadout Survivors (dungeon)

Notes for the next Claude Code session that picks up this project. Read this file and `README.md` first. The README describes the game itself: its systems, numbers and every theme. This file covers how the work is done.

Last updated: 2026-12-11, after floors 26–30 (theme 6, Neon Night City) were added.

## Where things are

- **The game** is a single file, `index.html`. It has no build step. Three.js 0.165 loads from cdnjs when the 3D view starts.
- **Branches:**
  - `dungeon-test` is the working branch. It has debug mode and the performance monitor. Do all work here.
  - `dungeon` is the stable branch, without debug. Merge into it **only when the user asks**. See "Merging into dungeon" below.
  - Leave the other branches alone: `main`, `claude/html-game-concept-i5ehy8` (the old 2D game) and anything else.
- **Game page:** https://claude.ai/artifact/LYMgq5fGMU52GQwJV2DTnh. This is the user's artifact, published from the `dungeon-test` build (Version 49 at handoff), so it has debug mode.
  - To update it: copy `index.html` into your scratchpad and publish that file with the Artifact tool, passing this `url`.
  - A new session must `read` the artifact once before it can publish to it.
- **Plan doc:** a Claude Docs doc, container `{"kind":"project","id":"f8b8fc14-95e9-4a80-8322-4c00f5664de2"}`.
  - The **main tab** has the theme plans. Theme 6's table has id `mfyhgeavtm2.16147`; the themes after it come next.
  - The **Notes tab** has a build-log table, id `mfyhgeavtm2.3207`. Add a row for each finished feature right after its header row, `mfyhgeavtm2.3208`.
  - Call the docs `guide` with `topic.index` before the first docs call.
- `reference/stages-2d.html` keeps the old 2D stage art for reference.

## IMPORTANT: the build sources are gone

Up to floor 30, `index.html` was not edited by hand. It was built in the old session's scratchpad. A pipeline (`rebuild.sh` → `apply.py` → `apply_dgonly.py`) joined about 40 part files (`part1_data.js` … `part41_artifacts_neon.js`, `boss*_cases.js`, `i18n_ja.js`) and applied text patches. Around it were:
- a Python map generator (`maps.py`, `maps_neon.py` …);
- the translation tools (`i18n/build.py`, `i18n/rx_ja.js`, `i18n/out-*.json`);
- the music file;
- about 25 Playwright test scripts.

**None of that was committed.** The scratchpad was lost when the container was replaced. Only the built `index.html` is left.

So from now on, **edit `index.html` directly**. Everything is still in it, readable and commented:
- Each former part starts with a `/* ---------- name ---------- */` banner. Run `grep -n "^/\* ---------- " index.html` to get a map of the file.
- The README and the code still mention part file names (for example `part36_classes.js`). Read them as labels for those sections of `index.html`.
- The maps are inline ASCII in `DG_FLOORS`. The map legend is in the comment at the top of the dungeon code.
- The Japanese text is the inline `I18N_JA` dictionary plus `I18N_JA_RX` patterns. Add entries there by hand.

If a future task is big enough, consider committing a small `tools/` folder (test scripts, a map helper), so it is not lost again. Ask the user first: until now they only wanted `index.html`, `README.md` and `reference/` in the repo.

## How the code is put together

- **Wrapper pattern:** later sections extend earlier functions like this:

  ```js
  const _hitEnemyAN0 = hitEnemy;
  hitEnemy = function(e, base, src){ ...; return _hitEnemyAN0(e, base, src); };
  ```

  Every saved original needs a **unique** name; each part used its own suffix (C0, K0, N0, AN0 …). A duplicate `const` breaks the whole script. Function declarations are hoisted.
- **Order matters.** A section can only wrap or read what earlier sections defined. Here is the rough order:
  1. data, logic, 3D and the themes in order;
  2. formulas;
  3. hostility (enemy traits);
  4. candy, then neon;
  5. classes;
  6. keep, upgrades, Forge;
  7. master, artifacts, neon artifacts;
  8. i18n, safety, performance, title.

  The two debug sections are the exception (see below).
- **A new theme** follows the Candy Factory or Neon Night City pattern:
  - data: `ENEMIES`, `SKINS`, the bosses, `DG_STAGE_*`, `DG_FLOORS` entries;
  - map letters: a parser wrapper;
  - per-floor init and tick hooks: `dgObjInit`, `dgObjTick`, `dgCandyTick`, `dgCandyMove`;
  - enemy AI: `DG_AI`;
  - boss attack cases;
  - a 3D look: `D3LOOK`/`D3FLOOR`, textures, `d3Build*`, `d3Things*`, the minimap and overlay;
  - rigs: `RIGS`;
  - music: `SONGS`;
  - master negatives and artifacts: `MASTER_NEG`, `ARTIFACTS`;
  - Japanese text.
- **Boss attacks** are `case` blocks in the boss pattern switch. Case names must be unique across **all** bosses; `crew` and `stomp` once clashed. Inside a case these exist:
  - variables `b, sk, p, A (A.t, A.k), dt, dmg, aim, hold, done`;
  - helpers `addCircle, addBeam, addWave, addPool, dgLob, dgShards, dgLater, bossRush, dgSpawn`;
  - `G.hazards` tele/cone.
- **Balance numbers** at handoff:
  - Player stats are (sum of flats) × (product of multipliers). Cooldown and damage-taken multipliers are floored at 0.01.
  - Damage taken is `max(1, (hit × 1.02^(floor−1) − armor) × (Master ? 2 : 1) × dmgTaken)`.
  - Distance from the start scales enemies from ×0.8 near it up to ×4 HP and ×2 damage (`DG_DIST`).
  - Floor HP grows through `DG_HP_GROW`, which doubles it (about ×6.8 on floor 25, ×8.5 on floor 30). Bosses from floor 11 have ×2.5 HP.

## Debug mode and merging into dungeon

- In a `dungeon-test` build, Settings → Debug mode switches to a separate save (`ls-debug` and `SAVE_KEY + '-debug'` in localStorage). In it everything is unlocked and coins and master stars never run out.
- The debug code is two blocks in `index.html`:
  1. `/* ---------- debug mode (dungeon-test builds only ...` up to the line before `/* ---------- theme 2: the Flooded Aqueducts`. It must stay that early, so later parts see the debug save.
  2. `/* ---------- debug mode, second half ...` to the end of the script. This includes the performance monitor (GPU upload KB/frame, rig count).
- Elsewhere `DEBUG_MODE` is only read behind `typeof DEBUG_MODE !== 'undefined'`, so the game works without both blocks.

To merge into `dungeon` (only when the user asks):

```sh
git checkout dungeon && git reset --hard origin/dungeon
git merge --no-ff dungeon-test
# delete the two debug blocks from index.html, then check it still parses and runs
git commit -am "Rebuild on dungeon without debug mode"
git push -u origin dungeon
git checkout dungeon-test
```

Afterwards, republish the `dungeon-test` build to the game page, so debug mode stays on the page.

## Testing

Chromium and Playwright are preinstalled in the cloud container. The old tests drove the game through its globals: `G` (the run), `save`, `DG_FLOORS`, `TDEMO_RUN`, `hitEnemy`, `killEnemy` and so on. They:
- started a floor;
- teleported the player;
- forced boss patterns;
- logged `pageerror`/console errors;
- took screenshots.

They are lost; write new ones in the scratchpad as needed. At minimum, after every change:
- load the page headless and check there are no page errors;
- run any floor or boss you touched until its objective completes and every pattern has fired.

Long-session tests: the monitor's "GPU upload KB/frame" should stay a few KB. It was 831 KB before the `d3Used` fix.

## Commits and the user

- Commit messages end with:

  ```
  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: <this session's URL>
  ```

  Use the attribution line the session gives you. Put no model names anywhere else, and make no pull requests unless asked.
- Push with `git push -u origin dungeon-test`. A stop hook wants a clean tree, so commit when work is done.
- Update `README.md` for every gameplay change. It is the full reference for the game.
- The user writes Japanese or mixed Japanese and English, and wants replies in English:
  - start with a natural-English rephrase of their message and a short correction of their English (for Japanese input: "nothing to correct");
  - end with an English tip;
  - no preamble, no Markdown tables, metric units;
  - push back when they are wrong;
  - when a request is really ambiguous, ask (AskUserQuestion) before building.
- Everything in the game needs Japanese text as well.

## Open items

- **Slowdown:** after the `d3Used` and menu-backdrop fixes (Version 47+), the user was asked to report whether long sessions still get heavy, with a screenshot of the performance monitor. No reply yet.
- **Next content:** the themes after Neon Night City (floors 31+), per the plan doc's main tab. Forge stars ★8–★10 open at floors 35, 40 and 45, and they wait on those floors existing.
- **Merge:** `dungeon` is at the eight-classes merge (`ab0d5f3`). Neon Night City and the slowdown fixes are only on `dungeon-test` until the user asks to merge.
