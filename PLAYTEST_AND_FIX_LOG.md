# Campus Quest playtest and fix log

Chase reviewed v1 and approved the start of revisions. The three cycles below use developer browser tests. Peer observations are still pending.

## Peer playtests

Give both testers this link and the same task. [Play frozen v1](https://cvoelker32.github.io/campus-quest-trials-of-knowledge/index_v1.html)

> Start the game, find a study lantern, answer a question, beat one enemy, and pick up its crystal. Say out loud if you get stuck. Then tell me one thing that worked and one thing you would change.

During each session, record the device, browser and controls, what the tester completed, and whether they needed help. If there is time, ask them to try the same task in the [revised build](https://cvoelker32.github.io/campus-quest-trials-of-knowledge/) and describe what they notice.

| Detail | Tester A | Tester B |
| --- | --- | --- |
| Initials and date | Pending | Pending |
| Device, browser and input | Pending | Pending |
| Tasks completed and help needed | Pending | Pending |
| First point of confusion, if any | Pending | Pending |
| What worked, in the tester's words | Pending | Pending |
| What they would change, in their words | Pending | Pending |
| Optional revised-build observation or evidence filename | Pending | Pending |

## Three documented improvement cycles

| Build | Before and reason for change | Fix | Retest and actual result | Evidence |
| --- | --- | --- | --- | --- |
| 1.1 | In a 390 × 844 emulated touch browser, the v1 quiz displayed an Escape hint but gave touch users no way to leave without answering. | Added a Return to campus button. | From a touch-opened quiz, tapped Return to campus and verified gameplay resumed with zero charges and no completed lantern. Reopened it, answered Stack, and verified two charges. | [Before](evidence/cycle1_before.png) · [After](evidence/cycle1_after.png) |
| 1.2 | At desktop spawn, the HUD showed the crystal count without a bearing for the first guardian. | Added a direction and target name in the HUD. It advances from guardian to crystal to the next guardian, then to the boss. | The HUD opened on “↑ Ahead · Mossling.” After defeating Mossling it pointed to the dropped crystal, then switched to Ink Wisp immediately after pickup. | [Before](evidence/cycle2_before.png) · [After](evidence/cycle2_after.png) |
| 1.3 | In 667 × 375 touch emulation, the gameplay page was 391 px tall and could scroll vertically. | Added a compact landscape touch layout that fits the playfield, HUD and touch controls within the viewport. | At the same size, page height equaled viewport height at 375 px, the bottom of the touch controls was at 361 px, and no horizontal scrolling was required. | [Before](evidence/cycle3_before.png) · [After](evidence/cycle3_after.png) |

Evidence was captured in Chromium 151 using actual game pages. Each pair was captured immediately before and after its own change. Physical phone checks and the two peer sessions are pending.
