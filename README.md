# Loadout Survivors Dungeon · 6.3astra

6つの地域、通常30階とマスター30階を攻略する、肩越し視点のアクションRPG。弱点を狙い、拾ったブロックでその階の法則を書き換えよう。ボスを倒したら、戦利品を持ち帰るか、さらに深く潜るかを選べます。

A single-file, third-person dungeon crawler. Aim for weak spots, build your own floor rules and decide how much treasure to risk on the way down. Choose from ten classes across six regions, with 30 Normal and 30 Master floors.

## 起動 / Run locally

リポジトリのルートで次のコマンドを実行し、WebGL 2 対応のブラウザで [localhost:3000](http://127.0.0.1:3000/) を開いてください。ビルドや依存パッケージの導入は不要です。

```sh
python3 -m http.server 3000 --bind 127.0.0.1
```

The game, art and [Three.js](https://threejs.org) r165 are bundled in `index.html`. Modern browsers can inflate the engine locally with `DecompressionStream` and import a blob URL. There are CDN fallbacks. Web fonts are optional. Music and effects use Web Audio.

**セーブはブラウザ内に保存されます。** 同じ端末・ブラウザ・URLで遊んでください。ホスト名やポートが変わると別のセーブになります。訓練場では報酬や進行は記録されません。

Progress is stored in local storage for the current browser and origin. Use the same host and port next time. Training doesn't record rewards or progress.

## 最初の冒険 / First run

1. **訓練場**で各キャラの通常攻撃と固有技を試せます。Lv1 と最終進化の Lv5 を切り替えて、ダメージや使い勝手を比べてください。訓練中は Y で再選択できます。
2. **ロードアウト**では1マスが1ポイント。ハンデを入れるとピンクの枠が増えます。アビリティは3つまで。組み合わせによる割引と開始時の能力値を確認してから出発しましょう。負債の試練は予算−2で、持ち帰るコインが60％増えます。
3. **1階の祭壇**では水色のブロックを X で拾い、同じ色の穴を狙って攻撃。橙色も同様に装填すると3秒後に法則が発動します。まずは走り続けて落雷を起こしてみましょう。別のブロックで上書きできます。
4. **現地契約**では天使から Lv3 の能力を借りるか、最大 HP の12％を支払って悪魔の武器を得られます。契約も法則もその階に限り有効です。
5. **戦闘**では弱点を狙って経験値を引き寄せ、敵の攻撃が当たる直前に回避して反撃。エリートとボスには弱点・連撃の締め・固有技・反撃で照準の4マスをためると、2.4秒間ダメージが35％増えます。武器と能力はそれぞれ Lv5 で最終進化し、プレイヤーが Lv5 に達した後も熟練強化を選べます。
6. **青い門で帰還**すると報酬が確定します。赤い門で進むとビルドを引き継ぎ、敵も強くなります。同じ地域で最大5階連続、報酬倍率は ×1 → ×1.5 → ×2.2 → ×3.5 → ×5。倒れたり途中で諦めたりすると、未確定の戦利品や踏破記録を失います。

Try a class in Training at level 1 or 5. In Loadout, take handicaps for more points and combine compatible items for discounts. On B1, carry the blue cube to the altar, aim for the blue socket and fire. Repeat with orange and wait three seconds. Keep moving to call lightning. Swap cubes to change the rule. Pacts and rules last one floor.

Hit weak spots, finish combos and roll just before impact. Four marks break an elite or boss's guard for 2.4 seconds. After the boss, take **blue** to bank your haul or **red** to carry your build deeper into the region. Cash out after up to five floors for up to ×5 rewards. Death or abandonment forfeits all unbanked loot and records.

## 戦闘特性と負債 / Combat traits and debts

残像爆破、過充電スタンス、余剰ダメージ伝播、劇薬フラスコは最初からロードアウトで選べます。過熱機関、避雷針の呪い、暴発反動を装着するとポイントが戻ります。残像爆破と避雷針の呪いを装着順で隣り合わせると、残像に落雷を引き寄せる「残像避雷回路」が有効になります。発動した特性は戦闘HUDで光り、クールダウン中は奥に沈みます。

Afterimage Blast, Overcharge Stance, Damage Cascade, and Cryo Flask are available from the start. Overheated Engine, Lightning Rod Curse, and Volatile Recoil refund loadout points. Equip Afterimage Blast and Lightning Rod Curse next to each other in loadout order to activate Decoy Conductor. Active traits light up in the combat HUD and recede during cooldown.

## 操作 / Controls

| アクション / Action | PC | 標準パッド / Gamepad |
| --- | --- | --- |
| 移動・照準 / Move and aim | WASD・矢印 / Mouse | 左・右スティック / L・R |
| 攻撃・固有技 / Fire and technique | 左長押し・右クリック / J・K | RT・LT |
| 回避 / Roll | Space・Shift | A |
| 拾う・置く・契約 / Interact | X | X |
| アビリティ / Abilities | E・R・C・V | LB・RB・↑・↓ |
| 星降り・回復薬 / Starfall and flask | F・Q | B・Y |
| 道案内・振り向く / Route and quick turn | T・Z | →・← |
| 地図・一時停止 / Map and pause | M・P または Esc | Select・Start |

- H で視点を水平に戻します。強化は1〜4で選択、R で引き直し。LINK は攻撃連動、GUARD は自動防御です。地図で探索済みの場所を選ぶと経路が表示されます。
- **タッチ**は左側をドラッグして移動、右側で視点操作。照準ボタンを押したまま指を動かすと狙いながら攻撃できます。
- **Touch** uses the left side for movement and the right for aim. Drag the fire button to aim while shooting. On PC, H levels the camera, 1–4 select upgrades and R rerolls. LINK abilities follow attacks and GUARD is passive. Choose explored ground on the map to plot a route.

<details>
<summary>地域ごとの仕掛けとボス / Floor mechanics and bosses (spoilers)</summary>

- Floor 5 is a long sealed corridor: iron gates drop in front of you and behind you, and four waves attack in each section. There is no way back.
- Mossy Ruins gimmicks: spider webs slow you (floor 2), cracked floor falls away (floor 3), moss pools poison you (floor 4). Enemy families: Ruin Revenants (melee), Stone-eater Spiders (poison), Ruin Archers (ranged).
- In the Flooded Aqueducts every floor has a job to do before its boss gate unlocks (`objective` in each `DG_FLOORS` entry), its own map shape, its own light and colours (`look`, see `D3FLOOR`), and a signature enemy:
  - Floor 6, Sluice Gate: the Great Canal cuts the floor in two. Turn three sluice valves; each one sets off an ambush and drains part of the canal. Drowned Sailors grab you, Harpooners drag you in, and **Barnacle Cannons** grown into the walls fire bursts and lobbed shells across the crossings.
  - Floor 7, Crab Cisterns: nine raised cisterns in a flooded hall, joined by causeways. Break four **Brood Clutches** that keep hatching crabs while you are near. Ironshell Crabs are armored in front, and **Spinefish** swell up and burst into rings of spines.
  - Floor 8, Lightless Channels: a dark labyrinth. Light all six lanterns. **Lurking Anglers** wait at dead ends with lures that glow like lanterns, then lunge. Bubble Sirens, Electric Eels and Glow Jellyfish fill the channels.
  - Floor 9, Flood Halls: three great halls flood and drain on a cycle. Restart three pumps by staying next to each until it runs while eels and **Tide Wraiths** come out of the water; a running pump drains its hall for good.
  - Floor 10, Bottom of the Great Reservoir: a black lake of walkways and islands, and something enormous swims after anyone in the water (stay on the walkways). Board the Drowned Admiral's wreck and beat him on its deck; the reservoir then drains, the lair gates open, and the Leviathan waits in its pool. **Leviathan Spawn** leap out of the lake at you.
- The Ember Mines are an old dwarven mine over a sea of magma, with tougher enemies (Kobold Miners in swarms, Kobold Sappers with dynamite, Magma Slimes that leave burning ground and split, Ember Bats that swoop, armored Rock Golems with shockwaves, Crystal Golems that burst into shards, blinking Forge Imps), higher floor multipliers and a 2-point loadout budget. Lava (`%`) blocks walking but not shots. Every floor has its own job (`objective`):
  - Floor 11, The Cart Line: escort the ore cart up a long rail line. It only rolls while you stay next to it and no enemy blocks it, and at three stations the kobolds attack it. Runaway carts race down the side tracks (`runaway` in the floor's entry) and hit anything in their way, kobolds included. Boss: Gearjaw on his drill cart.
  - Floor 12, Blasting Galleries: take dynamite from a crate, carry it (slower, and a hit knocks it out of your hands) to one of four rubble seams, and get clear before it blows. Boss: Blastback, the demolition golem.
  - Floor 13, Furnace Halls: a heat meter fills near furnaces and on hot grates; past 100 you burn until you cool off in a trough. Vent three furnaces by staying in their rings while the heat climbs. Boss: the Furnace Heart, which never moves and sweeps the room with turning flame jets.
  - Floor 14, Crystal Refinery: three emitters fire beams along the tile grid, and the beams burn anything crossing them. Walk up to a mirror to flip it between / and \, and bend each beam into its receiver (the puzzles are checked by a solver in the map script). Boss: the Prism Matriarch.
  - Floor 15, Heart of the Forge: the Forge King's two arms are separate enemies, and while either stands he takes 15% damage. Break them and the magma ring in his hall floods. When he falls the forge collapses: the magma follows you up the escape tunnel to the portal.
- The Sky Archipelago is open sky: floating islands at three heights (a height map per floor, `hmap`), plank bridges and airships, with nothing under the edges. Gusts push you but never enemies (an arrow warns you first) and can blow you off the edge: you fall, lose 12% HP and climb back where you last stood (or the nearest solid ground if that spot is gone, with the wind still for a moment). XP left on ground that vanishes flies to you, and a dodge roll carries you over a short gap. Flying enemies cross the gaps. The theme forces Marked and bans Grounded and Heavy Feet. Enemies: Cloud Sprites (puff you around), Sky Pirates (leap across gaps), Pirate Gunners (aimed musket shots), Kite Riders (bombing runs), Deckhands (grappling hooks that drag you over the void), Storm Birds (dives that leave a crackling trail) and Sky Marines (a shield in front).
  - Floor 16, Island Hopping: wind bridges fade in and out on their own clocks; light three beacons. Boss: the Pirate Lookout.
  - Floor 17, Windmill Isles: a steady wind never stops. Climb the stairs to three hilltop windmills; each one you turn swings the wind its way. Boss: the Weathervane.
  - Floor 18, Airship Dock: climb a gangplank to each of three airships, cut its mooring post and get off before it casts off and flies away. Boss: the Dock Master.
  - Floor 19, Thunderhead: islands of cloud, and lightning lands on the beat of the music. Stand by a lightning rod when a bolt lands and the rod takes it instead of you; three bolts charge a rod. Boss: the Thunderhead.
  - Floor 20, The Flagship: escort ships fire broadsides across the deck in lanes; spike the four deck cannons to silence them. Then Admiral Skye, and then the Flagship itself.
- The Candy Factory is a giant sweets factory in pink, mint and chocolate. Its rule: sticky syrup slows you to ×0.55 (and every walking enemy), and sugar cubes (on the map, from popped gumdrops, sometimes from enemies) give a 5 s sugar rush of +40% speed. Volatile Foes is forced and Sluggish banned. Enemies: Gummy Bears (squash, then spring onto you; they split into two cubs), Jelly Cubes (leave sticky jelly, slam), Marshmallows (roll at you, burst into goo), Choco Crocs (under the chocolate they take 75% less damage, then surface and snap), Lollipop Witches (spinning rings of candy), Cookie Soldiers (a shield in front, cookies that bounce off walls), Candy Wasps (dart through you, the sting slows) and Frosting Knights (shield, a lance charge that leaves frosting). The maps use letters only these floors know (`maps_candy.py`; the candy parser in `part27_candy.js` turns them into tiles and flags).
  - Floor 21, Gumdrop Gardens: gumdrop clusters block shortcuts and side rooms. They are fixed enemies that block their tile, so every weapon pops them (auto-aim picks real enemies first). Pop the three giant gumdrops to unseal the gate. Boss: the Gumdrop Golem, whose slam walls you in with new gumdrops.
  - Floor 22, Chocolate River: hot chocolate loops around the middle island; wading is ×0.45 speed and burns 1.5% of your HP every half second. Wafer rafts ride the loop and carry whoever stands on them. Ring three dock bells on the banks. Boss: the Chocolatier.
  - Floor 23, Conveyor Kitchen: belts push everyone (you at 150, enemies at 200 px/s) and end in ovens that burn whatever rides in. Pull the lever by each stopped belt line to send its giant cake into the oven; bake all three. Boss: the Head Baker, who can run every belt backwards.
  - Floor 24, Cotton Candy Clouds: cotton candy islands with heights over a pink sky (you can fall). A bounce pad throws you the way you are walking, over the gap to the first ground beyond (up to 12 tiles); the three sprinkle jars sit on islets only a pad reaches. Boss: Queen Bee-Bonbon.
  - Floor 25, The Wedding Cake: five tiers, each ringed by a frosting rim, with the stairs up on alternating sides. Light the candle on tiers one to four. Then the Sugar Tyrant, and then the Cake itself.
- Neon Night City (`part38_neon.js`, 3D in `part39_neon3d.js`, models in `part40_rigs_neon.js`, maps in `maps_neon.py`) is a city at night: wet streets, neon signs, lit windows. Its stage forces Marked and bans Nearsighted. New enemies: street punks (bat swing), cyber drones (fly, bursts), hologram projectors (they project decoys that cannot hurt you but draw your auto-aim, and pop at a touch), bikers (straight dashes leaving burning rubber), security bots (riot shield in front, three-shot bursts), security turrets (fixed, block their tile, fire volleys while they see you) and cyber ninjas (blink behind you and slash; shuriken from range).
  - Floor 26, Rooftop Run: rooftops at four heights over the street (you can fall). Plank bridges join most roofs; the two antenna roofs are only reached by zip line: step on an anchor (`@`) and you ride the cable to its partner, untouchable on the way. Hack the three antennas (hold 2 s). Boss: the Gang Boss (three bat swings, molotovs, shotgun, a rush, his crew).
  - Floor 27, Night Market: a street grid around four covered halls full of stalls. Vendor kiosks (`&`) sell a random power-up for coins you carry but have not secured (30 coins, +15 each time you buy at the same kiosk): Overclock (+40% damage, 40 s), Stims (+30% speed, 40 s), Medkit (+50% HP) or Nano Shield (blocks 3 hits). Hack three network hubs. Boss: the Fixer (hack beams, hologram copies, data mines, blink bursts, a glitch wave).
  - Floor 28, Highway: eight lanes of traffic across the middle (`def.lanes`). Cars and trucks hit you (22 / 30 before scaling, pushing you out of the lane) and enemies too (55% of their max HP, "ROADKILL"); a red glare runs 1.1 s ahead of each one. Shut the three toll booths (shutting one clears the road for a moment). Boss: the Road King (three jousts leaving fire, a wheelie circle, rush-hour cars across his lot, oil slicks, his gang).
  - Floor 29, Server Tower: server halls, wing rooms and a corridor guarded by ten turrets. Hack three terminals (hold 3 s). Boss: Firewall, an anchored security core with three phases (packet spirals, firewall beams, new turrets from its ports, purge rings, lockdown grids).
  - Floor 30, Megacorp Penthouse: a stepped tower of four office floors ringed by glass walls, each stair on a different side. Unlock the security lock on floors one to four. Then the CEO (laser cane, briefcase bombs, ninja guards, contract rain, a dash), and the Mecha Suit in three phases (missiles, a sweeping gatling, stomps, a rocket punch, a swinging mega laser).
- Height floors are flagged by `D3.hi` (the Sky, floors 24–25 and floors 26 and 30): the height map, cliffs and clouds below come from the Sky's code, with candy materials swapped in.
- From floor 20 on, enemies can carry **traits** of their own, modelled on the L2 Hostility mod (`HTRAITS`): Fiery, Invisible, Protection, Regenerate, Speedy, Tank, Seeker, Gravity, Counter Strike, Adaptive, Reflect, Grenade, Split, Drain, Blinder, Stray, Poisonous, and for elites and bosses Dementor, Teleport, Repelling, Pulling, Undying and Killer Aura. Some normal enemies get one, elites always get one or two, and bosses at least one. In Master mode traits appear on every floor. Their names float over them and sit next to the boss's name.

</details>

## Development

Edit `index.html` directly. To test a change, reload the page, try the class in Training, then play a regular floor and return through the blue exit. Check saved progress after reloading. Changes to combat or rewards should also be checked on a red descent and a failed run.

## Performance

- The 3D engine is loaded on demand. During a pause, map view or upgrade choice the renderer keeps the last frame until the viewport or floor changes. Route finding runs when the player changes tiles or the terrain changes.

- The static level is split into chunks of 10×10 tiles (`d3Instanced`), so the camera and the shadow pass only draw what is near the view, and nothing past the fog is drawn.
- Only five point lights exist: four for the torches nearest the camera (an open portal borrows one) and one on the player. The count never changes during play, so materials are never recompiled mid-run. Shadows use plain PCF filtering.
- Phones skip MSAA.
- Instanced meshes send only the instances in use to the GPU each frame, and a mesh with none in use is skipped (`d3Used`). Every enemy model ever met keeps 220 slots per body part, and all of them used to be re-sent every frame, so the per-frame upload grew with each new floor's enemies (242 KB → 831 KB after nine floors in a test; now 3 KB either way). This was the slowdown that built up over long sessions.
- The menus' backdrop is drawn once and only again when the screen size or the stage behind it changes. Redrawn every frame under the blurred header and footer, it made phones re-blur the screen every frame (about 12 fps headless before, 60 after).
- Screens faster than about 100 Hz (120 Hz phones) are drawn at 60 fps, every other refresh, instead of doing all the work twice as often.
- Less garbage per frame, so fewer garbage-collection pauses: the per-frame lists are cleaned in place (`compact`), character colours are kept per rig and skin, and one animation-state object is reused.
- The minimap only paints newly seen tiles; the whole map is repainted only when tiles change. The enemies' path map (`dgFlow`) reaches 48 tiles around you instead of the whole floor.
- Every material's shader (shadow pass included) is built, and its texture uploaded, while a floor loads (`d3Warm`). Before, lava and water built theirs the first time they came into view, which froze phones for a moment and made the music skip (most noticeable on floor 13).
- The ground layer (warning circles, pools, rings) is a canvas re-uploaded every frame, so it is kept at 768 px (512 on phones). Magma slimes only leave trails near you, lava glows once per 2×2 block, and when Auto has already lowered the resolution, big glows shrink too.
- Settings → Graphics cycles through three modes. **Auto** (default) lowers the resolution while the game runs under about 48 fps and raises it again once there is room (`d3AutoRes`). Every change resizes the drawing buffer, which freezes the game for 50–100 ms, so it never changes in the middle of play: a step down (8–20% per side, never below 60%) is decided after 1.5 s under 48 fps and applied at the next pause (level-up cards, pause menu) or floor load. Only when the game is really struggling (6 s under 30 fps with no pause) does it change on the spot, in one bigger step (up to 30%). A step up (×1.15) is also only tried at a pause or floor load, after 6 s at 54 fps or better; one that does not hold goes back down and is not tried again on that floor. **Sharp** always draws at full resolution. **Fast** always draws at 70% resolution without shadows.
- A resize reallocates the drawing buffer once (`setDrawingBufferSize`; `setPixelRatio` then `setSize` did it twice) and not at all when the size is unchanged, which phones' sliding browser bars used to trigger.

## Sound

All sound effects and music are synthesized in the browser with the Web Audio API (no audio files). The music is hand-written: each song in `SONGS` lists its chords bar by bar, its melodies as note:length pairs and its drum grooves, and plays an intro and then a form like A A+ B B+ A~ A+ (`+` adds an arpeggio, a harmony line and busier drums, `~` is a breather). Everything runs through a small mixer with reverb and a tempo-synced echo. There are songs for the title, the base, each theme, the floor bosses of each theme, and a finale for the theme bosses on floors 5, 10, 15 and 20. The Sky Archipelago's song runs at 120 bpm, so floor 19's lightning lands on its beat. Pausing or a level-up muffles the music. Volumes for master, music and sound effects are in Settings (title screen, the gear button, or the pause menu) and are saved in the browser.

## Translation

The game is written in English and translated where text reaches the screen, so the game code itself never changes with the language:

- DOM text, tooltips, labels and placeholders go through a MutationObserver; canvas text (banners, floating text, names over heads, boss attack names) through `fillText` / `strokeText`.
- `tr()` looks a string up in `I18N_JA`: first exactly, then with its numbers replaced by `{0}`, `{1}` … (so "Max HP −25%" and "Max HP −40%" share one entry), then as an ALL-CAPS version of an entry, then through the patterns in `I18N_JA_RX` for text with a name inside ("Overcome Fragile", "Moss Sentinel awakens"), then part by part around " · ". Text that is already Japanese is left alone. Results are cached.
- The dictionary (about 1,550 entries) was built by running the game with an empty dictionary in a collector mode (`I18N_COLLECT`, which records every string that reaches the screen) through every hub screen, all 20 floors, their bosses, elites, level-ups, pauses, deaths and clears, plus a sweep of every banner, toast and floating text in the code. Proper names come from one glossary so they read the same everywhere.
- New text needs a Japanese entry, or it shows in English. Run the collector to find what is missing.

## Adding content

All content lives in the data tables at the top of the script in `index.html`:

- `ITEMS`: abilities, positive traits and negative traits (cost, rarity, text)
- `COMBOS`: item pairs with cost changes and effects
- `ENEMIES` (behaviour stats) and `SKINS` (how enemies and bosses look; a skin's `ai` gives an enemy its own attack, and a boss's `patterns` list its attack cycle)
- `CHARACTERS`, `WEAPONS`
- `ICONS`: line icons as SVG paths, used in the menus and on the canvas
- `SONGS` (the music), `SFX` (sound effects)
- `STAGES`, `TILES`, `PROPS` and `DRAW` are left from the 2D mode; they now only draw the base menu's background and the title's fallback when 3D is not available
- Dungeon: `DG_FLOORS` (each floor's ASCII map, boss, enemy packs, objective and first-clear rewards: coins, items and characters; the map legend is in the comment at the top of the dungeon code), `DG_THEMES`, `DG_STAGES` (one loadout budget per theme), `DG_PACKS`, `DG_RELICS`, `DG_AI` (the aqueduct enemies' attacks), `DG_SKILLS` (the skill tree), `D3FLOOR` (per-floor looks), and `RIGS` (the blocky 3D models, one list of boxes per enemy or hero)

A new item's numbers go in `ITEMS`: `lv(L)` returns its stats at level L, and `show` lists which stats the level-up cards display. Its behavior goes in `recalcStats()` (stat traits), `useAbility()` (active abilities), or the trait hooks at the end of the items section (`traitsTick` runs every frame; `hitEnemy`, `killEnemy`, `hurtPlayer` and `dgRoll` are wrapped there).
