# Higgsfield and Happy Wan production

Read for Happy Wan prompt writing and revision, plus authorized Higgsfield creation and repair. For prompt-only requests, apply the writing guidance and skip submission and production steps. This is a working guide from observed production, not a frozen API specification. Discover the current connector tools and check their live constraints. For a slash command or named preset, route through the Higgsfield command skill first when available; ordinary media generation does not require inventing a preset workflow.

## 1. Establish the brief and reference roles

Inspect the supplied example before deciding its style. Realistic CG game cutscenes with a HUD are different from expressive family-feature animation, even if both use 3D rendering. Preserve the current project's world, character identity and exact script. Do not carry a previous ad's cast or voice into a new one without support from the request.

Use the connected service first for supported reference links. A Foreplay shared-ad lookup can return no data even when the shared browser page works; say that briefly and use the browser fallback. Inspect actual visuals, not only the ad transcript or thumbnail. Follow canonical links supplied by the connector rather than inventing URL patterns. Describe sampled-frame inspection as sampling, not full playback.

Define the role of each image: identity/style, environment, opening state, later state, UI design, or precise edit target. State what to preserve and what to change. Examples:

- A face/wardrobe reference should not force its school bags into a bathroom.
- An App Store screenshot supplies design language; its avatar, season, marketing headline and composition are not automatically part of the new phone screen.
- A post-scan look is introduced only after the scan/results, not prematurely in the app-unlock shot or scan portrait.
- An inanimate retail foundation in a shopping hook need not inherit the face, cape or monocle of the talking product character.

Use the fewest useful references, not the fewest at all costs. One genuine pre-action frame can anchor a short cause-and-effect shot. Two or three references can establish a long montage's character, store and phone. Do not make a reference for every camera move. Conversely, do not omit a state that is necessary to distinguish a real tap/scroll/pickup from an already-completed result.

## 2. Time clips to existing VO and the actual sequence

When the user supplies a finished VO, locate that file and inspect the named Premiere project/sequence if available. Verify the Premiere connection before editing. Inspect the active project, audio start, in/out, duration, speed, and existing track contents. A later turn may have a different project active; do not place clips into it just because it is open.

Transcribe the provided recording with sentence and word timestamps. Use available transcription tools; a supported media sandbox with ffmpeg/ffprobe and faster-whisper worked in this environment. Save the raw transcript and a readable line-timing plan. Correct known brand spellings from the script and remove clear ASR boundary artifacts in the readable transcript, documenting normalization without altering the audio or inventing new timing.

Use actual spoken starts/ends and the pauses between lines for cut points. Each generation needs a local timeline starting at zero; separately record its intended sequence start and source in/out. Keep the existing VO unchanged unless asked. Account for source trims, speed and sequence offsets before using raw audio times as timeline times.

Inspect duration discrepancies. An observed MP3 was 62.66775s while its Premiere clip ended at 63.8667s. This did not justify stretching the narration or silently rewriting the sequence; plan a suitable ending hold and verify placement. With a 45s maximum, the observed ad fit two generations: 34s through scan, then 30s through the CTA. This is an example, not a mandatory split.

When asked to minimize generations, prefer a small number of coherent timed multi-shot clips. Do not maximize every clip to 45s merely because possible, cut through a line unnecessarily, or overpack action beyond readable pacing. Long generations can take substantially longer than short ones; do not promise a fixed render time.

## 3. Model and media controls

When checked in December 2026, `happy_wan` exposed:

| Control | Observed support; verify live |
| --- | --- |
| Modes | `generate`, `video_edit`, `video_extend` |
| Generation duration | Whole seconds, 2–45 |
| Resolution | 480p, 720p, 1080p |
| Aspect | Includes 9:16 |
| Native audio | `generate_audio` boolean |
| Frame mode | `start_image`, `end_image`; cannot combine with reference media |
| Reference mode | `image_references`, `video_references`, `audio_references` |
| Reference limits | Up to 50 images; up to 10 videos totaling 45s; up to 10 audio clips, each 2–45s |
| Video editing | Exactly one source video; source duration determines edit duration |

For all video prompts and generations, including new projects, short follow-ups, revisions, repairs and extensions, always use **Happy Wan (`happy_wan`) at 720p** unless I explicitly request a different model for that work. Treat this as my explicit model selection even when I omit the model name. Never use `auto`, accept a connector default, or substitute another model such as Happy Wan Prime or Seedance on your own. A reference clip, previous generation or tool recommendation cannot override this choice.

Set the model and resolution explicitly when quoting and submitting. Verify the effective settings before submission. If Happy Wan at 720p is unavailable, unsupported or changed by the provider, stop and ask me before using an alternative. This preference does not authorize generation by itself.

Use vertical 9:16 unless the brief specifies a different aspect ratio.

Generic `image` and `video` roles were normalized by the connector to Happy Wan reference roles. Inspect returned adjustments instead of assuming every backend uses identical names. Use actual confirmed media IDs, not generated filenames or invented UUIDs. First/last-frame mode is not proof of multi-shot reference support.

## 4. Audio and speaker ownership

For every Happy Wan prompt, including revisions and extensions, explicitly state **ABSOLUTELY NO MUSIC** unless the user specifically asks for music in the generated clip. Default to **SFX only**. Specify natural, scene-matched sound effects and exclude background music, scores, beats, jingles and melodic beds. If the user requests speech or silence, honor that request and keep music excluded. Music planned for the final edit does not authorize music in the generated clip.

| Requested output | Setting and prompt |
| --- | --- |
| Completely silent | `generate_audio: false` |
| SFX without narration/music | `generate_audio: true`; specify allowed effects and prohibit voices, dialogue, singing, music and melodic bed |
| Native spoken character scene | Audio enabled; exact dialogue, explicit speaker assignments and appropriate voice references |
| Existing finished VO in editor | Use it to time the video; do not attach/regenerate it unless requested |

"No VO" does not automatically mean silence: preserve requested SFX. Conversely, an audio-enabled flag does not ensure SFX-only output. Direct natural closed-mouth reactions and prohibit lip-sync where no speech is intended. Never read a phone heading or game card aloud.

For recurring character voices, reuse the supplied confirmed voice references and stable descriptions across clips. Treat audition words as identity samples, not dialogue to repeat. A prompt description alone does not guarantee identical voices. Do not infer a new character's gender from a tone adjective.

Separate the off-screen App voice from visible mouths. A visible smiling Dupe wrongly lip-synced the App's savings line. A successful construction moved to a receipt-only close-up with no character faces during that line. Use a phone/receipt/palette insert for App VO when it prevents speaker ambiguity; do not keep zooming on a silent character while assigning another speaker's voice.

Keep three different text layers distinct: subtitles/transcript captions, game-world UI/mission cards, and app/product/CTA text. When the user says no subtitles, remove transcript and bottom scene captions from stills and prompts while preserving separately requested HUD or app UI. A screenshot used for a correction may contain editor-added subtitles; those should not contaminate the generation reference.

## 5. Prompt construction

### Plan the beats first

Identify what changes for the viewer at each beat, such as a discovery, reversal or payoff. Decide the tempo and shot count around those changes. Align action and reactions with the actual edited narration when available. Use clip-local time from zero. When timing is unknown, label estimates and avoid claiming sync. For comedy, let the setup register, make the reversal readable, then hold the reaction. A pause can carry the joke. Vary shot length deliberately.

### Write the prompt

Use natural English unless requested otherwise. For a simple shot, combine subject, setting, action, camera and necessary references in a short paragraph. For multiple shots or complex references, use the following structure. Omit irrelevant fields.

1. **Overview.** Give the duration and format when known, visual medium, central event and tone in one sentence.
2. **Reference mapping.** Assign each asset a job and scope. Specify which details carry over, which change, and when each appears. In Higgsfield, use the actual @ mentions assigned to uploaded assets. Mark draft placeholders clearly when assets are pending.
3. **Overall setup.** Establish character positions, relationships, clothing, prop ownership, screen direction, light source and visual style. Set audio and allowed on-screen text once. With external narration, keep visible mouths silent unless the script assigns dialogue.
4. **Timed shots.** Cover the entire requested duration with contiguous intervals. Specify the transition, opening composition, physical action, observable reaction, camera path and final visible state. Add local sound or UI cues when required. For continuous takes describe phases of one movement without introducing cuts.
5. **Constraints.** Keep exclusions short and specific to likely failures. Resolve contradictory instructions before delivery.

### Direct the shot

- **Acting.** Translate emotion into a trigger, change of gaze, facial or body movement and settled pose. Give listeners their own reactions. Let a gesture finish before introducing another one.
- **Camera and continuity.** Specify shot size, viewpoint, subject, travel direction, destination and stopping cue. Choose a locked frame when action needs to remain readable. Preserve the line of action across cuts. Match opposing eyelines and carry hand positions, object contact and movement direction through the cut.
- **Realism.** Describe details visible at the chosen scale. Use subtle expression and natural skin in close-ups, clothing and gesture in medium shots, posture and spatial relationships in wides. Say where light comes from and what it illuminates. Avoid piling on pore, wrinkle and sharpness cues.
- **Composition references.** Identify each person's screen side, scale, depth and overlap. Separate layout from identity and wardrobe when different assets supply them.
- **Video references.** Name the source time range, destination shot and the exact attribute to borrow, such as camera path, performance or edit rhythm. Keep source and output timestamps distinct. Avoid prescribing a competing camera move.
- **Storyboard grids.** When supplied, specify panel order and map panels to shots or keyframes. Direct the movement between panels, cuts, timing and sound. Keep the final image full-frame unless a grid is part of the output.

Before returning the prompt, check that every requested action and outcome is visible, the time ranges add up, each reference has a clear role, and the camera can see the critical contact or reaction. Preserve exact dialogue, CTA and speaker assignments. Apply the current brief over illustrative defaults.

Sources for these patterns include the [Alibaba HappyWan prompt guide](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-prompt-guide) and [Higgsfield Wan instructions](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-wan). The workflow above adapts them for ad production.

Favor purposeful native camera work. Push in when a visible character speaks, show reaction close-ups, track a product pickup, reveal an erupting drawer with a pullback, and finish phone CTAs with a readable close-up/hold. Do not replace intentional camera direction with a static tableau or a post-production zoom when native motion is requested. Keep actors at natural speed even while the camera moves slowly.

Write causal verbs and physical end states: grip → lift; place base on shelf → release; lower both products → retrieve phone; open drawer → bag lands → Dupe emerges. Keep one phone and exactly the required products. Across a hard cut the camera can change without rearranging shelves. Say where unselected objects remain.

Avoid contradictory references. A cheap-foundation choice generation duplicated the premium bottle when the prompt placed it on a lower glass shelf but the ending image placed it on an upper shelf. Using a single opening reference and one fixed shelf layout resolved that failure. More references are useful only when consistent.

See [happy-wan-examples.md](happy-wan-examples.md) for scene grouping and reusable patterns. Do not import Grok's two-test workflow or six-second default into Wan automatically.

## 6. Upload, quote, submit and wait

Use current tool schemas and source restrictions. The attachment upload helper is for supported user attachments, not remote-sandbox paths. For existing local assets, use a documented local upload path or returned presigned-upload instructions only when supported. For sandbox-created outputs, obtain a slot **before** the producing command; create the file and PUT it from that same command. Upload where the bytes reside, without relaying media bytes as base64/text or using an unneeded website upload UI. Confirm only after the PUT succeeds with HTTP 200. Retain confirmed IDs/URLs; do not expose signed upload URLs in user-facing logs.

Estimate the fully prepared request before generation. Inspect media roles, adjustments and missing input errors. If the quote supplies `quote_ref`, submit that exact reference instead of reconstructing different parameters. Current limits, pricing, free/unlimited choices and required approvals belong to the live tools; do not hardcode old credit estimates or invent permission requirements.

Save the returned job ID, model, full prompt, reference roles/IDs, quote and target timeline interval immediately to the project. In-memory orchestration state can disappear after inactivity. A transport timeout can leave submission uncertain: investigate the existing job rather than automatically duplicating it.

Follow the job to a terminal state with `jobs_wait`, respecting its poll interval and timeout limit. Keep individual waits short enough for user steering. An in-progress result is not failure or a reason to submit again. When a new request arrives, preserve and finish earlier pending jobs unless canceled; pause the local polling loop if needed, not the external generation itself.

Ordinary generation tools display auto-updating results. Do not add duplicate displays to refresh them. Use a separate individual preview when the user explicitly requests approval of that clip. Use the supported combined display for a requested set, and `show_result` for a verified distinct final export. Do not pass a job ID where an owned media ID is required.

## 7. Targeted repair and exact duration

When asked to fix a whole scene in Higgsfield, repair the whole specified scene natively; a receipt-only excerpt or external composite does not fulfill that request. When asked to fix only a four-second CTA, isolate just those four seconds and preserve the rest of the accepted ad.

For a screen typo:

- Create a corrected still from the actual defective close-up, changing only the heading and removing unwanted screenshot subtitles. Preserve phone, hand, HUD and layout.
- Use the isolated video as the one `video_edit` source plus that image reference. Name exact text, line breaks, font/layout invariants, and every-frame persistence. For "Unlock", specifying U-N-L-O-C-K and the round lowercase o helped distinguish it from "Unlcck".
- Ask to preserve the existing camera motion and SFX and prohibit speaking the text. Inspect legible medium frames as well as the final close-up; a correct still does not prove a correct video.
- Make one focused repair. If it still fails, report the specific defect or change the shot construction within the user's authorized scope instead of spending repeatedly on the same approach. Respect an explicit approval checkpoint before another candidate generation.

Probe actual duration, fps, frame count, dimensions and audio. Nominal four-second outputs were observed at 4.041s and 3.875s. For an exact 4.000s request, trim a surplus frame or, if only a few frames short, extend the ending hold with an appropriate audio tail. Preserve motion speed; disclose a meaningful timing adjustment. Do not stretch an entire scene or freeze a long missing action to satisfy the duration field.

Keep the native source, corrected reference, export and metadata separately. A tiny duration normalization is different from substituting a digital text patch for a requested native repair.

## 8. Review, approval and handoff

Inspect required actions, physical support/release, identity, makeup/outfit phase, props, reflections, camera movement, count of selected products, exact CTA letters and HUD continuity. Inspect the output, not merely the prompt. Game inventory items may intentionally float; a retail bottle may not.

Watch complete normal-speed motion when the available tools support it. Contact sheets and scene samples locate issues but do not prove full playback quality. An automated Whisper/VAD check can report no recognized speech; it does not establish that the soundtrack contains no music. State the actual review performed and any material remaining limitation.

For user approval after each generation: show the completed candidate, provide a usable video, then stop before the next generation/assembly requiring that approval. A compliment plus "do the other part" approves the previous candidate. Do not demand redundant confirmation. Keep concurrent separately requested deliverables visible when they finish.

Save selected images/videos, prompts, raw/normalized transcript, local/sequence timings, completion review and approval state non-destructively in the user's project/footage location. Mirror useful working copies in the workspace; do not leave the only deliverable in a transient sandbox or generated-image cache. Deliver concise links with model/resolution/duration, and identify any material defect without claiming unperformed checks.
