# Campus Quest v1 test report

**Build tested**  
`index_v1.html` · SHA-256 `5eac6ad391517b40dcbceb94c6619a6aa5793e7ad09692479529cc7c496916c5`

Codex drove the frozen file with Playwright in Chromium 151.0.7922.34. The main verification ran offline with a 1280 × 800 desktop viewport. The mobile check used Chromium touch emulation. Inputs were sent through browser controls, and game state was read to confirm outcomes. These are development checks. Peer playtests are pending.

| Check | Expected | Observed |
| --- | --- | --- |
| Offline launch, title and credits | Start is available and credits show attribution. | Title and credits opened offline. Credits displayed “Made with AI: ChatGPT/Codex.” |
| Desktop movement and exploration | WASD and arrow keys move the avatar across areas. | Right arrow moved the avatar. WASD moved through Founders Walk, Library Grove, Innovation Quad and Summit Court. |
| Wrong, correct and repeat study | Wrong answer adds no charges, correct answer adds two, and a cleared lantern cannot be farmed. | The wrong Stack question choice gave feedback and zero charges. Stack gave two. Reopening that lantern left the balance at two. |
| Combat and pickups | Normal attack deals 14. Two charged hits can defeat the first 42 HP guardian. Collecting its drop advances the count. | Ink Wisp dropped from 62 to 48 HP on an uncharged hit. Two charged hits depleted Mossling's 42 HP and both charges. Walking over guardian drops incremented the counter to three. |
| Health tonic | Restore up to 35 HP without exceeding 100. | The first tonic raised health from 92 to 100. |
| Victory | Three crystals unlock the final fight, and defeating the final boss shows victory. | All three crystals were collected. The Hollow Archivist was defeated and the “Campus restored” screen appeared. The player finished with 8 HP on that run. |
| Restart from victory | Show a restart prompt and reset the run on the same page. | Restart confirmation appeared. Start fresh restored 100 HP, zero crystals and the original Mossling health. The browser recorded one navigation. |
| Loss and retry | Zero HP opens game over. A retry restores full health. | Standing within Mossling's reach without attacking reached 0 HP and displayed “Your light faded.” Restart restored 100 HP. |
| Portrait touch controls | At 390 × 844, movement holds and releases, Study opens a question, and Attack swings the blade. | No horizontal scrolling. A simulated touch held the arrow, advanced the player, and stopped on release. A tap opened Study, selecting Stack granted two charges, and tapping Attack triggered the swing. |
| Browser runtime errors | No uncaught JavaScript errors during the verification. | No page errors observed in desktop or emulated mobile runs. |

## Strengths observed

- The path, following camera, original pixel sprites and color-coded pickups made the player and nearby points of interest visible in the opening screenshot.
- Study rewards changed combat immediately. The first guardian fell in two charged hits, saving one hit over base damage alone.
- A complete keyboard run reached victory, and the separate loss run verified that players can restart from either outcome.

## Weaknesses and limits

- A touch player must answer an open question to return to the game. The visible dismissal hint only names the keyboard Escape key.
- The HUD shows the crystal total and area name. It gives no bearing for out-of-view guardians or lanterns, so the player must search beyond the main path.
- Mobile checks used emulation. Physical mobile hardware, other browser engines, and a live GitHub Pages deployment are pending verification.

## Evidence

`evidence/v1_gameplay.png`, `evidence/v1_title.png`, `evidence/v1_mobile.png`, and `evidence/v1_victory.png` are actual Chromium screenshots. `evidence/v1_gameplay.mp4` is an actual browser recording showing the opening, two study questions, combat, a health tonic, and the first two crystal pickups. No peer feedback or revision cycles are recorded.
