# Happy Wan examples and production lessons

For every Happy Wan prompt, including revisions and extensions, explicitly state **ABSOLUTELY NO MUSIC** unless the user specifically asks for music in the generated clip. Default to **SFX only**. Specify natural, scene-matched sound effects and exclude background music, scores, beats, jingles and melodic beds. If the user requests speech or silence, honor that request and keep music excluded. Music planned for the final edit does not authorize music in the generated clip.

Read this file alongside the production guide. Apply only the patterns relevant to the current request. These are patterns from the LakiLaki projects, not mandatory characters, styles, durations, brand claims or scene counts for other ads. Use the live connector schema and the user's current script.

## Talking makeup: group a complete exchange

Several adjacent rows form one scene:

| Group | Visible progression | Speaker/camera lesson |
| --- | --- | --- |
| Price parade | Proud $110 foundation, then $42 blush and $38 lipstick react | One exchange; push toward each speaking character rather than wasting long pauses on separate clips |
| Scan/rejection | Drawer opens, phone scans, App finds undertone/season, rejection, Foundation reacts | App is off-screen; cut/push to the phone or scan evidence, then to Foundation for his own line |
| Dupe takeover | Drawer opens → drugstore bag drops from above and lands → $14 Dupe pops out → enters the drawer → App confirms → $9/$8 dupes appear and others react | First reference should not skip the bag's arrival; do not stage a hand as growing from inside the drawer |
| Proof/savings | Hand makes the actual side-by-side swatches → isolated receipt reveals totals | Dupe owns his line; App owns the savings line. Frame receipt without character mouths during App VO |
| Goodbye/CTA | Old products move into supported donation box → Dupe waves from drawer → drawer closes → phone CTA | Establish where the box is and how products reach it. Push toward the visible speaker, then end with phone UI |

Maintain confirmed recurring voices, including the proud slow British male Foundation and calm female App. Use the user's supplied Dupe/Blush/Lipstick samples; do not infer a substitute voice from character shape or a tone adjective. Audition sentences are not new script lines.

Do not universalize the animated characters: shopping-hook retail packaging was intentionally inanimate. A hand-only chest POV was requested for one shopping hook; another hook explicitly needed a woman's face applying foundation. The current shot overrides an earlier shot-specific restriction.

## Retail comparison: protect object permanence

Example six-second structure, adaptable to the VO:

```text
Image1 establishes hands, two full-size products, shelf and lighting.
0–1.5: hold/tilt the expensive bottle and cheap tube, prices visible.
1.5–2.7: lower both onto the SAME shelf; bases contact, fingers release.
2.7–4.2: hard cut closer; left hand raises phone, result appears.
4.2–5.3: right hand grips and lifts ONLY the cheaper tube.
5.3–6: hold phone/result beside selected tube; expensive bottle stays supported.
Natural speed, no slow motion. No narration or captions when not requested.
```

A later image putting the expensive bottle on another shelf caused a duplicate at the cut. Reducing the references to the coherent opening and directing one fixed shelf placement repaired it. For a genuinely different hook scene, change viewpoint and store layout/setting instead of returning to the same image composition with a different crop.

## Game-style mother: two long generations to an existing VO

The reference was realistic game-like CG with palm-city sunsets, persistent HUD, mission cards and inventory rewards. It was not the earlier expressive talking-makeup world. The cast was a woman in her mid-50s with a stable mature face and chestnut/silver wavy hair.

Before scan: deliberately clashing cobalt blazer, lime blouse, hot-pink trousers, icy purple eyeshadow and fuchsia lips. Keep those colors through the app unlock and scan, including the live face view on the phone. After results: moss/olive, oatmeal and camel clothes with bronze eyes, peach blush and terracotta lips. Preserve age, hair identity and complexion; do not disguise the color change as de-aging or improved exposure.

An existing VO was transcribed and aligned rather than generated again. Its roughly 63-second timeline used two accepted Happy Wan 720p generations:

| Generation | Local timeline | Coverage |
| --- | --- | --- |
| 34s first part | 0–12 | School run → meeting → soccer sideline → exhausted couch |
| First part continued | 12–27.4 | Store mission → overwhelmed aisle → inspect lipstick → checkout → wrong shade/drawer |
| First part ending | 27.4–34 | App unlock → phone scan → face macro |
| 30s second part | 0–7.15 | Undertone wheel → Soft Autumn palette → four matched cosmetics |
| Second part continued | 7.15–18.7 | Stats → phone hair/outfit previews → exactly two products → short receipt |
| Second part ending | 18.7–30 | Suitable lipstick/mirror → dinner friends → billboard → phone CTA/hold |

These time ranges came from that recording. Do not reuse them for another narration without timing it. Three references anchored the first part's character/street, aisle and phone; two anchored the second part's after look and car/phone CTA. Wan generated intermediate scenes, camera moves, reactions and reward graphics.

The audio setting was enabled for SFX but the prompt explicitly prohibited narration, speech, singing, music and melodic bed. The already-recorded VO stayed separate in Premiere. No bottom subtitles or scene captions were requested; mission cards, inventory stats, HUD and app UI remained. For a new shopping trip, a brief game-state reset explained the budget counter before showing the new remaining balance; do not imply an unexplained cash refund in a literal story.

For virtual try-on, specify that hair/outfit changes occur only inside the aligned on-phone portrait. The real person's face, hair, sleeve and clothing stay fixed during the interaction. Finger taps must hit controls, and preview changes must follow the taps.

## Four-second CTA typo repair

The accepted long clip had "Unlcck" on the phone in its final four seconds. The successful scope was:

1. Isolate that CTA from the original video, retaining its camera push and native SFX.
2. Edit the actual phone close-up reference to read **Unlock your colors**, preserving line breaks and layout; remove editor-added screenshot subtitles.
3. Happy Wan `video_edit` with one four-second source video plus the corrected image. Explicitly preserve the mature woman, hand, HUD, house, car, camera and button. Correct the heading in every visible frame, not only the last.
4. Inspect the result's letterforms. Normalize the small native duration discrepancy to an exact four-second export; keep original/edit/export separately.

Reusable repair instruction:

```text
Edit only the phone headline in this source video. First line: "Unlock your".
Second line: "colors". Unlock is U-N-L-O-C-K, with a round lowercase o after l.
Match the corrected reference. Keep typography and perspective stable in every
visible frame. Preserve camera motion, actor, connected hand, HUD and other UI.
No subtitles, dialogue, narration or music; SFX only. Do not read the text aloud.
```

Do not regenerate the accepted 30-second ad to fix four seconds. Conversely, if the user requests a whole-scene repair, do not deliver only a short insert as if it fulfills that request.

## Four-second lipstick-eruption hook

A single first-frame reference was useful because it showed the required unopened state: wrong-shade lipstick held in front, drawer closed and clearly visible behind/right, no eruption yet. Remove inherited work tote/backpack from the bathroom reference.

```text
0–0.65: woman skeptically studies wrong lipstick, camera pushes slightly.
0.65–1.1: two brief screen shakes, eyes widen.
1.1–1.4: attached drawer visibly slides open on rails.
1.4–3.1: hundreds of retail lipsticks burst UP from its cavity in curved arcs;
          colored sparkles emphasize fireworks, camera pulls back to reveal scale.
3.1–4: lipsticks rain/bounce; shocked reaction, original lipstick still held.
SFX: impact, wooden clack, whoosh, nonmusical pops, light clatters.
No VO, dialogue, music, subtitles or printed hook line.
```

Actual generated action timing still needs review: numbers in a prompt are guidance, not proof of execution. Establish the causal order and source of the burst. Intentional absurd abundance is part of this hook; lipsticks appearing through a countertop or the woman's body would be a geometry failure. Real-world props and cabinet remain physically grounded even while the brief permits a fireworks-like cosmetic eruption.

## Comedy hook with a physical reversal

Illustrative six-second draft. Replace the reference placeholders with actual asset mentions and retime to the edited VO.

```text
Overview
Six-second vertical 9:16 office comedy filmed like candid phone footage. Karen expects an easy win at arm-wrestling. Helen surprises her.

References
@Image1 supplies Karen’s identity and outfit. @Image2 supplies Helen’s identity and outfit. @Image3 supplies only the table layout and framing.

Overall setup
Karen sits screen left and Helen screen right, facing each other across a break-room table. Both are 62. Soft window light falls across both faces. Their right elbows stay planted, right hands clasped. External narration, silent reactions, no captions.

Shot 1 (0–2s)
Eye-level medium two-shot. Their clasped hands hover upright at center. Karen leans forward with a confident half-smile. Helen watches their hands.

Shot 2 (2–4s)
Cut closer from the same side of the table, both elbows visible. Helen turns the contest in one decisive movement. Follow their joined hands down toward Karen’s side until the back of Karen’s right hand touches the tabletop. Stop there.

Shot 3 (4–6s)
Cut back to the original two-shot. Their joined hands stay down. Karen’s smile drops. She looks from her hand up to Helen on screen right. Helen meets her gaze with a tiny smile. Hold the reaction.
```

For a camera reference, a possible instruction is “In output shot 2 (2–4s), borrow only the downward camera tilt from @Video1 (7–9s).” Replace the written camera move if it conflicts. For a three-panel board, map the panels left to right to the three shots and specify the hand movement between the upright and pinned poses.
