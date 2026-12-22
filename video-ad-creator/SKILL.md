---
name: video-ad-creator
description: Write and revise Happy Wan (HappyWan) video prompts, including prompt-only follow-ups. Create and revise video ads, ElevenLabs narrator samples and voiceovers, natural UGC images, animated B-roll, app walkthroughs, LakiLaki UI and motion design, hooks, Envato music searches, beat-drop timing for alternate hooks, Premiere edits, Animation Composer transitions, editable captions, end cards, animation prompts and authorized Higgsfield videos including Happy Wan. Complete only the requested production stage; analysis or prompt requests do not authorize media generation.
---

# Video Ad Creator

For all video prompts and generations, including new projects, short follow-ups, revisions, repairs and extensions, always use **Happy Wan (`happy_wan`) at 720p** unless I explicitly request a different model for that work. Treat this as my explicit model selection even when I omit the model name. Never use `auto`, accept a connector default, or substitute another model such as Happy Wan Prime or Seedance on your own. A reference clip, previous generation or tool recommendation cannot override this choice.

Set the model and resolution explicitly when quoting and submitting. Verify the effective settings before submission. If Happy Wan at 720p is unavailable, unsupported or changed by the provider, stop and ask me before using an alternative. This preference does not authorize generation by itself.

Support the user's ad workflow one requested stage at a time. The brief and references guide creative direction. Only the user's explicit model request overrides the video model selection above. Understand Lithuanian visual directions and write generation prompts in English unless requested otherwise. Preserve supplied English dialogue and CTA wording unless asked to rewrite them.

For **LakiLaki** app screens, scans, results, wardrobe demos, motion design, UI sound or end cards, read [LakiLaki UI and motion design](references/lakilaki-ui-motion.md) before planning, prompting, creating or revising the shot. Use the relevant App Store screenshots and approved motion examples linked there, including for short follow-ups. Keep these defaults specific to LakiLaki.

## Choose the narrator at the start of each new ad

- When a new ad needs narration, check whether the user has already chosen a voice for this ad. Otherwise, use the read-only ElevenLabs lookup below and offer a shortlist of distinct voices suited to the brief. Include names, a brief description of each delivery and existing preview links when available.
- Ask the user to choose and **wait for their selection before generating the voiceover**. Never automatically pick Bella, the first catalog result or a previous ad’s narrator, even if the plugin recommends choosing automatically. A script, tone description or request to produce the ad does not select a voice.
- Generate audition samples only when requested. After samples, wait for the user’s choice before recording the full script. Reuse the chosen voice for this ad’s hooks, body and revisions unless the user changes it. If the voice becomes unavailable, ask before substituting.
- Once the user picks a narrator, automatically remove the other voices’ unused audition samples from this ad’s audition round without asking again. Keep the chosen sample, any requested alternatives, full takes, edits and original user files. Leave ElevenLabs voices and library assets intact.
- Match the audition files by exact path and check all project sequences for use. Skip any sample whose ownership or usage is uncertain. Remove verified unused items from Premiere’s B-Rolls bin, save the project, then move their files and any local audition copies created for delivery to the Trash. Verify cleanup and report any pending items.

## Envato music and hook timing

- When asked to find music for an ad, search Envato Elements through the Envato MCP server by default. Match the brief, pace and voiceover. Offer a short list with Envato item links and a recommended pick. A search alone does not authorize licensing, downloading or timeline placement.
- For every ad with alternate hooks, choose a beat drop in the selected track and start the main body exactly on that drop. Give each hook its own music clip. Trim backwards from the same source drop by each hook’s actual edited duration. All hooks end at the drop, even when their lengths differ. Never restart every hook at source zero or run one continuous music clip across the alternatives.
- Continue the music from the drop through the end of the body, mixed under the voiceover. Verify that each hook flows straight into the body without a gap, overlap or repeated beat. Recalculate the source starts whenever hook lengths change.
- For music searches and edits, see [Music across alternate hooks](references/premiere-workflow.md#music-across-alternate-hooks).

## Video ad chat titles

- As soon as the video is identifiable from the brief or project, automatically rename the current chat with `set_thread_title`. Use `<video ID> – <short title or angle>`, for example `Lukas246 – UPGRADE`. Omit sequence version suffixes such as V1, V2 and V3 so all versions of the same ad share one title.
- If the ID is unknown, use the short title or angle alone and add the ID when confirmed. Never invent an ID. Update the title if the chat moves to a different video. Respect any title the user explicitly chooses. Leave other chats and project files unchanged.

## Original Premiere project and sequence

- Always edit the original sequence in the original Premiere project in place. Never create a separate project, use Save As, or make a temporary or backup project unless the user explicitly requests a separate project. Never create, duplicate or switch to another sequence unless the user explicitly requests that sequence change. Permission for a new sequence does not authorize a new project.
- Verify the original project path and sequence ID before editing and after any reconnect. During assembly, keep alternate hooks as separate clips until versioning. These rules also apply during troubleshooting. If the original target cannot be identified or edited, report the blocker instead of creating a copy. Verify the edits there, save in place and leave the original sequence open.
- When the user requests V2, V3 or other sequence versions, always place them in the existing `1_Project` bin inside the original Premiere project. Follow the original sequence naming pattern, changing the version number. Check for existing versions before creating any and verify their bin paths.
- For hook versions, keep exactly one opening per finished sequence followed immediately by the same full body. V1 keeps only the first hook in timeline order, V2 only the second, V3 only the third, and so on. Verify the alternate hooks are in their own requested versions before removing them from V1. Remove unused hook picture, text, voiceover, effects and music together, close the gaps across all tracks, and check sync and the music drop at every hook-to-body cut. Preserve unrelated edits.

## Project files and Premiere bins

- For every video ad project, always save new project assets directly in the project's existing `2_Footage/B-Rolls` folder on disk and import every Premiere-compatible asset from that location into the matching `2_Footage > B-Rolls` bin in Premiere. This includes footage, stills, character references, voiceovers, music, SFX, overlays, UI graphics, animations and revisions, even for a single-file follow-up. Keep related non-importable files such as prompt notes alongside the media on disk.
- Confirm the target project and match its existing folder and bin spelling and capitalization. Keep the structure flat. Do not create extra folders or bins. Use distinct filenames for revised media assets and preserve the original media. Reuse an existing import of the exact file when possible.
- Verify each saved path and the corresponding Premiere item's media path and bin, then save the project. If the correct project or destination is unavailable, report what remains pending. Importing assets does not by itself authorize timeline placement, rendering or export.

## Premiere transitions and review

- Use the installed Mister Horse Animation Composer (Premiere Composer) for scene transitions. Always use **Pan Top** when cutting from a person to the app UI or from the app UI back to a person, including close-ups where the phone screen is the focus.
- Always add a fitting Mister Horse transition from each hook into the main body in every finished version, including V1. Compare the last hook shot with the first body shot and choose the effect for their motion, framing and mood. Use **Pan Top** for person ↔ app UI cuts. Otherwise choose a fitting pan, Flash Blur or Light Leak. Align the transition with the picture cut and music drop when present. Leave transition sound off unless requested.
- Place every scene transition **above all other visual layers** for its full duration, including footage, overlays, app UI, graphics, hook text, captions and subtitles. Keep the transition layers in their original order. Recheck the stacking order after adding or editing any layer.
- Always show **exactly one line of subtitles at a time**. Never wrap or stack subtitle lines. Split longer sentences into consecutive cues at natural phrase breaks, preserving every spoken word and syncing each cue to the voiceover. Check the Program Monitor for automatic wrapping and safe margins.
- For other scene changes, favor **pans**, **Flash Blur** or **Light Leaks**. Use them selectively. Keep clean cuts within continuous demonstrations and between alternate hooks. Preserve voiceover timing and existing audio.
- **No video renders or exports unless the user explicitly requests them.** This includes temporary review videos, test ranges, preview renders, final exports and Media Encoder jobs. Check the timeline and Program Monitor in Premiere, save the project and leave the sequence open for the user to review. A request to edit, finish or check a sequence does not authorize an export.

## Requested stage

- **Analysis:** assess clarity, continuity, pacing, and missing actions. Do not automatically rewrite the script, create a long storyboard, or generate assets.
- **Images or edits:** create the requested stills with an available image-generation/editing tool. Two images means two separate usable files unless a combined layout is requested.
- **B-roll concepts:** describe concrete visible subjects, actions, settings, and viewpoints. Generate only when asked.
- **Grok prompt:** return a concise, paste-ready English prompt, normally in one code block. Do not generate media merely because the prompt describes it.
- **App mockup or end card:** create the requested visual with exact supplied text and usable composition. Distinguish illustrative UI from an actual product screenshot.
- **Video generation or repair:** when requested, create the specified clip through the selected model, preserve its audio and reference requirements, and follow the job to completion. A request to fix four seconds does not authorize remaking the whole ad.

Use context and attachments to resolve short follow-ups such as "and for this" or "here too." Ask only if an ambiguity materially blocks execution. Do not add approval rounds for routine authorized edits.

When producing a sequence, establish the main character and necessary visual anchors, then work in coherent narrative scenes. Several script rows can belong in one scene or one multi-shot generation. Let the requested stage, actual VO timing, model capability and user approval checkpoints determine the grouping; do not generate one clip per table row automatically. If the user asks to approve every generated clip, show each completed clip and stop before generating the next. Otherwise do not invent approval rounds.

For a full ad production, first map every visible verb and reaction in the brief to a shot or image state. A related shot is not a substitute for the specified action. Read [references/production-coverage.md](references/production-coverage.md) for coverage, Grok testing, and review criteria.

## ElevenLabs plugin access

- For narrator searches, voice samples and voiceovers, use the installed ElevenLabs plugin (`elevenlabs@elevenlabs`, MCP server `elevenlabs`) and its `elevenlabs:creative-studio` skill first. Search the available tools for `creative_list_voices` and `creative_generate_speech` by name. Use a read-only voice lookup to check access. Do not switch to the website, another provider or a personal API key unless explicitly requested.
- If the tools are hidden or the initial lookup fails, check the local plugin and try the same MCP server through `codex app-server` with `mcpServer/tool/call` and `creative_list_voices`. A missing tool in one chat, an unknown auth status or an unset API key does not establish that the plugin is missing or disconnected.
- Report only the failure the checks establish. Request reconnection only for a confirmed authentication problem. Never generate speech to test connectivity or repeat a paid generation to check its status.

When direct tools are unavailable, check `codex mcp list` and the enabled `elevenlabs@elevenlabs` entry in Codex settings. The following fallback uses the same signed-in plugin and was verified with a voice lookup.

1. Start `codex app-server` over stdio. Send newline-delimited JSON-RPC requests with unique IDs. Match responses by ID and ignore unrelated notifications. Call `initialize` with `{"clientInfo":{"name":"voice_plugin_check","version":"1.0"},"capabilities":{"experimentalApi":true}}`, then `thread/start` with `{"ephemeral":true}`. Use `result.thread.id` for MCP calls. No model turn is needed.
2. Call `mcpServer/tool/call` with `{"threadId":"<returned ID>","server":"elevenlabs","tool":"creative_list_voices","arguments":{"context":"Check narrator voice availability"}}`. Check JSON-RPC errors, `result.isError` and returned content. A valid catalog response confirms access even if a particular voice is absent. Distinguish tool visibility, network failures, authentication, missing voices and unsupported models. Close the temporary session when finished.
3. For authorized narration, use the working plugin route, the voice ID matching the user’s selection for this ad, and the live `creative_generate_speech` schema. Follow the user's model rule below even if the plugin suggests another default. If a job is pending, reuse its IDs with `creative_get_flow_run_status`. Resolve an uncertain submission before retrying.

For ElevenLabs speech generation, always use Eleven v4 (`eleven_v4`) unless the user explicitly requests another model. If v4 is unavailable, ask before using a substitute. Verify the returned model when available. For LakiLaki narration, use `luckylucky` in the speech input and retain **LakiLaki** in written copy, captions and graphics.

## Talking-head ads and B-roll

For realistic people, comparison hooks, multi-panel shots, product walkthroughs or a request to make footage feel more alive, read [B-roll direction and examples](references/ugc-broll.md). For edits to a live timeline, HeyGen sync, versioned hooks, badges or subtitles, read [Premiere workflow](references/premiere-workflow.md). Use both for an end-to-end talking-head edit.

- Map visuals to the trimmed voiceover. Reserve “Pasako į kamerą” and “Kalba į kamerą” for direct address unless the brief adds an overlay or cutaway. Treat an explicitly directed gesture or reaction as part of the performance.
- Design each cutaway around what changes on camera. Give people distinct actions, expressions and viewpoints. Keep the product or result legible. Use real subject motion for action beats and restrained camera movement for intentionally still photos.
- For casual hooks, make the photos look like separate moments from a phone camera roll. Check for cloned poses, repeated backgrounds, artificial skin color and tight crops. Compose for the final panel shape, zoom and text together.
- Prefer the real interface for product demonstrations. Separate footage of someone using a phone from a direct screen walkthrough. Preserve the requested style and verify the source of each screen.
- Keep project-specific choices local. Preserve approved hooks, voice takes, existing edits and user-made changes when revising another part of an ad.

## Images for animation

- Use the built-in image generation/editing tool when available. Inspect local references before editing, identify each reference's role, and preserve the established medium. Follow the available image-generation skill/tool instructions; do not silently switch to a CLI or paid image API.
- Generate separate usable images when separate assets are requested. Save selected images and their prompts into the project, rather than leaving project assets only in the generated-image cache or temporary clipboard locations.
- Use a small set of strong anchors for identity, setting, important states and exact UI. Happy Wan can invent intermediate action and camera angles; it does not need a still for every moment. Add states when an interaction genuinely requires them, not by default.
- References must agree on geometry and object placement. An ending reference that moves a bottle to another shelf can cause duplication or teleportation. Correct the conflicting reference or remove it and direct the action in the prompt.
- Remove unwanted captions from source references when practical. Reference clothing, bags and background objects can leak into new scenes: explicitly retain or remove them for the current context. A request for a completely different scene calls for a new setting/composition, not just another crop.

## Natural images and continuity

- Default to vertical 9:16, natural iPhone-photo appearance, realistic skin and age, ordinary lighting, believable anatomy, and lived-in settings. Use other requested formats for source assets, such as 4:5 selfies or square UI cards. Avoid default glamour retouching, cinematic grading, extreme bokeh, artificial skin textures, and staged product-display poses.
- Natural can still be attractive and stylish. Use believable modern styling; follow the brief's casting and degree of polish, whether an ordinary woman, a model, or an exaggerated makeover.
- For an iPhone-video feel, prefer an ordinary lived-in setup, slightly uneven available light, modest optical softness and natural compressed video detail. Avoid over-sharpened skin, etched or crackled pore patterns, exaggerated fabric detail, perfect showroom styling and polished promotional lighting. Preserve age and identity without replacing excessive texture with a beauty filter.
- Choose the angle for the action: a candid eye-level three-quarter view often suits shopping or trying on clothes. Do not force every shot into the same straight-on, full-body framing.
- Distinguish an arm's-length selfie (phone is the camera), a mirror selfie (phone visible in reflection), an observer shot, a photo taken by someone else, and the woman's eye-level POV. A request for the selfie itself does not mean showing her holding a phone.
- A woman's chest-mounted POV means looking outward from chest height and seeing her connected hands/forearms; it does not mean photographing her chest. Show a face or reflection only when the current shot requires it.
- Preserve identity, age, coloring, distinguishing features, and any unchanged hair, recognizable garments, and props across connected scenes, selfies, and app portraits. In shopping/try-on sequences, the purchased garment should remain recognizable.
- A "different woman" means a genuinely new identity, not just new clothes or hair. Preserve that new identity within the requested sequence. A past casting request for a particular age or ethnicity is not a universal rule.
- Vary supporting characters, silhouettes, fabrics, patterns, accessories, clothing categories, expressions, poses, camera angles, and indoor/outdoor locations. Avoid repeatedly using jackets, jeans, plain tees, and beige knitwear. Consider dresses, skirts, shirts, coordinated sets, and prints appropriate to the brief.
- Across most independent scenes in an ad, vary the main character's environment and outfit as well as the angle. Preserve identity. Keep wardrobe, geography, products, lighting, and makeup state continuous within connected actions and controlled comparisons; wardrobe continuity does not require one outfit for the entire ad.
- For controlled outfit comparisons, keep exposure, complexion, makeup, and expression comparable. Show the clothing difference rather than making one version artificially dull, unhappy, or badly fitted. Emotional changes are appropriate when explicitly part of the story.
- For beauty demonstrations, distinguish applying a product from merely holding it. Make foundation mismatches and unsuitable looks clear but credible unless exaggeration is requested. Preserve unrelated makeup and facial features; each intended transformation should be visibly different enough to communicate its purpose.
- Preserve the project's established style. Handmade animation and cartoons should retain their world, materials, and anatomy rather than becoming photorealistic; a skeleton should not acquire human eyes.

## Scene logic

- Maintain room geography across connected angles: doors, mirrors, furniture, racks, props, and people's positions must agree. Change the background appropriately with viewpoint; an eye-POV shot should show what she sees, not simply reuse the background behind her.
- Create genuine pre-action and post-action frames: phone still in pocket before retrieval, door closed before opening, original hair before a haircut. Provide enough images and time for all requested actions instead of starting after an action is already complete.
- Make hand positions, contact, object proportions, gravity, and fabric movement believable. Props must not teleport, disappear, duplicate, or float. Specify movement direction and where an action ends when these matter.
- Track hand ownership and support across cuts: set products down with base contact and finger release before retrieving a phone; keep the unselected product on the same supported shelf. A hand holding a phone must enter from a plausible position outside a drawer, not emerge from the drawer interior.
- Name causal order explicitly: drawer opens → bag drops from above and lands → character pops out; or closed drawer → screen shake → drawer slides open → lipsticks erupt from its cavity. Intentional magical inventory graphics can float when the brief calls for them; ordinary props still obey the scene's physics.
- Check product scale against the hand and body. A foundation bottle, lipstick, and blush must look like ordinary full-size retail products, not miniatures. Give useful physical dimensions when scale is fragile, then inspect the actual result.
- Direct gaze toward the intended phone, tutorial, garment, or reflection. Reflections must match the woman's pose, hair, hands, phone, and timing.

## Framing and edits

- Leave comfortable space above hair; keep faces, text, and CTA buttons away from likely overlay regions. As a starting composition guide, allow roughly 15–20% headroom and keep the CTA button's bottom around 75% of image height or higher. These are working defaults, not guaranteed platform specifications; use supplied safety templates when available.
- Inspect the actual output. Margin instructions in a prompt are not proof that the image obeyed them. Avoid both cropped heads and unnecessary tiny subjects.
- Check the entire logo and headline as well as the CTA against ad safe margins. Without a supplied template, use conservative working margins: critical content below roughly 15% of frame height, above the bottom 25%, and inset from side overlays. Inspect after animation and any push-in too; do not claim these are a platform's official specifications.
- Deliver separate photos, start/end frames, hair icons, palettes, and overlays when requested. Keep repeated icons consistently sized and aligned. Do not add an unwanted collage or extra text.
- Preserve everything outside the requested edit. Name intended changes and key invariants; use the relevant image reference instead of silently recasting.
- **Outer-canvas transparency:** remove the surrounding canvas and requested headings, retaining complete rectangular photo panels, their internal backgrounds, and opaque scale cells.
- **Subject cutout:** remove the background behind the person only when requested. Preserve hair edges and actual alpha transparency; do not paint a checkerboard.
- **Greenscreen:** use a uniform opaque chroma-green backdrop without room details or green spill. This is distinct from transparency.
- Leave any area reserved for a future talking head genuinely empty. Do not add a presenter, silhouette, placeholder label, or decorative object there.

## Higgsfield and Happy Wan

For every Happy Wan prompt, including revisions and extensions, explicitly state **ABSOLUTELY NO MUSIC** unless the user specifically asks for music in the generated clip. Default to **SFX only**. Specify natural, scene-matched sound effects and exclude background music, scores, beats, jingles and melodic beds. If the user requests speech or silence, honor that request and keep music excluded. Music planned for the final edit does not authorize music in the generated clip.

Before writing or revising any Happy Wan prompt, read [the production guide](references/higgsfield-happy-wan.md) and [the examples](references/happy-wan-examples.md). Apply section 5 and the relevant examples to drafts, individual shots, prompt-only requests, edits, repairs, extensions and short follow-ups. Reuse both readings within the same chat unless the files change. For other Higgsfield production work, consult the production guide.

Use the edited VO when available. Return a paste-ready prompt for prompt-only work. Writing a prompt never triggers an upload, quote or generation on its own.

- Apply the Happy Wan 720p rule above. Keep vertical 9:16 unless the brief specifies a different aspect ratio.
- Choose duration from the real narration and action. Happy Wan supported whole-second 2–45s clips when checked; verify its live schema before relying on these limits. Use longer timed multi-shot generations when the user wants fewer generations, rather than imposing the Grok six-second default on Wan.
- Use purposeful native camera action: push in on a visible speaker, reveal the relevant prop, track a pickup, or move into a readable phone screen. An off-screen App voice should stay off-screen; visible characters must not lip-sync it.
- Distinguish silent video (`generate_audio: false`) from SFX-only video (`generate_audio: true` with explicit no speech/music instructions). An existing VO in Premiere is a timing source, not a reason to synthesize or attach another voice to the Wan generation.
- When the user requests no subtitles, omit bottom captions and transcript text from stills and video prompts. Retain only separately requested HUD, mission cards, product labels, app UI and CTA text.
- For a small typo or defective ending, isolate that interval and use native video editing with a corrected reference when supported. Preserve the accepted camera move and surrounding sequence. A digital zoom/replacement is not a substitute for a requested native Higgsfield repair.
- Follow submitted jobs through completion, preserve job IDs across interruptions, and finish pending work when the user adds another task unless they cancel it. Display results according to the live tools; avoid duplicate widgets except for a requested approval preview or a distinct final export.

## Grok animation prompts

Default to **6 seconds** when duration is unspecified. Reference attachments exactly as `@image 1`, `@image 2`, etc., using the order in the user's current message, not an old filename order. Do not invent uploaded assets or claim a model supports particular multi-reference controls.

Always explicitly include "Natural speed, no slow motion." in every Grok prompt, including prompts for subtle gestures or UI animation.

For every authorized single-image Grok video, make both tests: (A) image as the starting frame and (B) image as a reference, using the actual corresponding UI modes. Inspect both videos and select the better result against the brief, action speed, anatomy, scale, identity, and context. A differently worded starting-frame prompt is not a reference-mode test. If a necessary mode is unavailable, report that limitation instead of claiming both tests were completed.

Review actual motion at normal playback speed; the phrase in the prompt is not evidence that motion is natural. Time short gestures explicitly, allowing a natural pause after completion rather than stretching one action across six seconds. When a material action fails, adjust the prompt, image state, shot breakdown, or mode and regenerate. Make a focused repair and review it; if it still fails, change the shot construction before spending repeated generations on the same approach. Save which tests were made, the selection, and any unresolved defect.

Describe a few simple believable actions. Include appropriate blinking, breathing, small head movements, weight shifts, and hand actions so people do not become frozen bodies with only moving lips or fingers. Specify the intended action, direction, contact point, and outcome without inventing unrelated gestures or spinning. Allow enough time for the actions. Specify cut times when needed; intervals must total the requested duration. Follow explicitly requested durations, including shorter assets or longer sequences.

A slow, gentle camera push-in is preferred in most scenes where it improves the ad. Human gestures must still play at natural speed. Combine it with believable handheld movement when appropriate, and retain enough room for hands, products, readable UI, and safe margins. Keep a stable angle where a controlled comparison or interaction needs it.

- For requested outfit cuts, name each reference and cut time. Use hard cuts with instant outfit changes, preventing morphing, dissolves, or animated wardrobe transformations.
- When the brief explicitly requests a continuous morph, describe that transformation instead of imposing hard cuts. Preserve the face and identity while changing the intended hair, outfit, or makeup.
- Keep UI, text, values, swatches, and layout fixed by default. For decorative UI animation, use restrained fades, tiny movement, or a single pulse, preserving readability and final positions. For requested interactions, animate the specified tap, scroll, or slider behavior instead.
- For color/grayscale pairs, synchronize each woman's movements across the two versions and retain their respective color treatments.
- For photo-to-monochrome actions, only the intended photo region changes; hands, surrounding scene, and UI retain their colors.
- Preserve identity, garment patterns, lighting, and framing. Include only relevant constraints, not an exhaustive generic negative list.
- Keep motion inside the requested elements. Printed portraits and phone photos remain still unless explicitly animated; do not animate their faces merely because the camera or hands move.
- Use a natural closed-mouth selfie for a result portrait, not a frame of the talking head speaking. Preserve it as a still photo during UI animation. Give a separate live reaction shot when the script calls for raised eyebrows, an open mouth, or leaning in.

For spoken sequences, preserve exact dialogue, speaker assignments, supplied voice references, and requested pronunciation. Allow time for natural delivery. Do not add dialogue or subtitles to B-roll unless requested or part of the brief. Add music to Happy Wan footage only when the user explicitly requests it in that footage.

See [references/prompt-examples.md](references/prompt-examples.md) only when an example would help with a tap, hard cut, or interface animation.

## App screens and end cards

Use supplied UI screenshots for design language and character references for identity. Preserve exact copy, palette counts, and selected states. Do not present invented results or controls as a verified scan or official capability. Where relevant, identify the deliverable as a mockup; do not add a disclaimer inside artwork unless requested.

For requested UI interactions, fingers must touch the actual control and the result must follow the tap. Scrolling should reveal new content. A before/after slider reveals aligned image layers; it must not navigate to a different face, move the underlying photos, or multiply screens. Define starting, intermediate, and final states as needed.

For a UI sequence with scrolling and several arriving results, provide distinct screen states when they materially constrain the interaction, with consistent phone, hands, layout, and portrait. For capable multi-reference models, a few anchors plus explicit action guidance may suffice. Animate the actual scroll and specified cards or swatches appearing; a static results page with a glow does not cover those actions.

Keep CTA hierarchy simple, supporting text readable, and the button recognizable and comfortably above bottom overlays. Keep the headline safely inside the frame too. Preserve exact punctuation and capitalization. Favor a brief hold and subtle animation over moving the CTA toward an edge.

For an earlier LakiLaki store or testimonial campaign, see [campaign continuity](references/lakilaki-campaign.md) for its cast and edit history. Use the current brief and the [UI and motion guide](references/lakilaki-ui-motion.md) for new LakiLaki product visuals. Keep past characters, offers and analysis results local to their campaigns.

## Verify and deliver

Check the requested stage and asset count, identity, garments, hair, natural pose/angle, text, reference order, timing, crop, safety margins, and background treatment. Verify scene geography, reflections, props, intended interactions, and visible differences between looks. Check visible UI values and swatch counts; inspect alpha when feasible for transparency.

Make a focused correction if an output visibly misses a material requirement. Avoid unrequested variants or endless retries; state specific remaining limitations if correction fails.

Before timeline placement, compare each image and video against the action coverage map and context, not just visual attractiveness. Watch the selected motion, including contact, wiping, release/landing, eye contact, reaction, product scale, and UI behavior. A sampled still or successful file decode cannot verify those actions or natural playback speed. After a Premiere edit, check timing, safe margins and transitions in the live sequence. Report any limits on playback verification. Follow the Premiere transitions and review rules above.

Follow the project folder and Premiere bin rules above. Keep prompt text when useful or required by the image tool. For Premiere edits, identify the saved sequence and summarize the changes. Link files only when requested as deliverables. For prompt-only requests, return the prompt without a production essay. Do not promise pixel-perfect identity, text, or synchronization from generation alone.
