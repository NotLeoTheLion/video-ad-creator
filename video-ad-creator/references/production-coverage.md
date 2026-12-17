# Full ad coverage and review

Use when producing images and videos for an entire script. These rules improve execution; they do not authorize generation for an analysis-only or prompt-only request.

## Turn actions into visible coverage

List the required action, its starting state, contact/change, ending state, viewpoint, environment/outfit, and dialogue interval. Split actions when the evidence needs different framing or states. Use separate video generations or an explicit multi-image sequence with timed hard cuts; do not rely on a starting still that already skips the action.

Shots do not have to be separate generations. For Happy Wan, group coherent shots into longer timed clips when requested, using a few consistent references and a hard-cut timeline. Read [higgsfield-happy-wan.md](higgsfield-happy-wan.md) for VO timing, audio modes, generation lifecycle and targeted repairs. The A/B requirements below concern Grok, not every video model.

Examples from a makeup ad, to apply only when relevant:

- Wrist comparison: close-up applying a swatch that appears to match the wrist, then a separate angle holding that same shade beside the face to reveal the jaw mismatch. Check the first match as carefully as the later mismatch; a visibly wrong wrist shade defeats the demonstration.
- Foundation sequence: apply orange foundation, show the mismatch, visibly wipe it off with tissue, then apply the gray/pale foundation. Use two or three consistent image states or separate shots. The wipe must remove the existing stripe before the next product appears.
- Rejected lipstick: twist up the lipstick and react, then show the actual release and landing in the established overflowing never-worn pile. A comparison or lowering a hand offscreen is insufficient.
- Calculator: press the final key, turn the screen toward camera with the exact total, then show the character stopping and staring into the lens.
- Transition to solution: push receipts aside with both hands, then retrieve the phone from its established position on the table edge.
- Results: create a live discovery reaction, separately from the still selfie used in the phone UI. Raised eyebrows, mouth opening, and leaning in must be visible when specified.
- Matched shades: show a scroll revealing new content, followed by the foundation, lipstick, and blush swatches arriving with individual pops. Three or four consistent screen states can make this controllable.
- Product trio: use normal retail-size products, supported by a plausible grip. Check relative size against her hand, not only the stated millilitres.
- Match proof: show the foundation application/blending, then a separate view turning toward window light and leaning toward the camera with no visible edge. Do not replace the proof with a finger held near the neck.
- Regret: establish the old-product pile, show her looking at it, then back at the new bottle and giving the requested small head shake.

Keep within-scene wardrobe, lighting, geography and makeup state consistent. Change environments and outfits between independent scenes to give the ad variety. Define a few recognizable looks instead of changing clothes arbitrarily inside one continuous demonstration.

## Grok tests and revisions

For a single image, generate a starting-frame version and a true reference-mode version. Keep the intended action comparable. Preserve both files and record which was selected and why. For multi-image sequences, verify the available UI supports the intended reference binding and cuts; a last-frame interpolation mode is not evidence of hard cuts or multi-shot support.

In the observed Grok composer, an attached image's hover/context menu offers First frame, Intermediate frame, Last frame, Loop, and **Reference — Image guides the video**. Use that image-level choice for the reference test, then verify the role changed. The separate References library tab creates saved character assets and is not required for this test. Reinspect the current UI if it changes.

Watch both outputs at normal playback speed, through the complete action. Use short contact sheets for locating defects, not as a substitute for motion review. Compare action completion, normal timing, face/hand realism, product size, object permanence, eye line, text stability, and scene logic. Revise the prompt or image construction when the action misses. Repeated failures should trigger a simpler or split shot, not endless resubmission.

Keep people at natural speed even during a slow camera push-in. For a simple six-second shot, an action can happen normally in the first one or two seconds and be followed by a believable pause or reaction. Do not ask the model to stretch a quick gesture over the whole clip.

## Edit review

Match each spoken beat to its corresponding evidence. A talking-head return is valid when the script calls for it; an existing neutral speaking shot cannot stand in for a specific silent discovery or regret performance.

Place transitions at meaningful changes in scene or topic. When requested, choose installed Animation Composer/Premiere Composer pans and light leaks that fit the movement and cut length. Use them selectively; keep wipe/apply comparisons, UI actions, and deliberate hard cuts legible. Check safe margins after all animation and push-ins, including the logo near the top.

Record coverage and outstanding defects honestly. Export success, no black frames, and no long silence are technical checks, not proof that the visuals satisfy the brief.
