# Video Ad Creator

A Codex skill for planning and editing video ads. It covers narrator auditions, Happy Wan prompts, B-roll, LakiLaki UI animation, music timing, and Premiere Pro edits with alternate hooks.

## Install in Codex

Copy this line into a Codex chat and send it.

```text
$skill-installer Install video-ad-creator from https://github.com/NotLeoTheLion/video-ad-creator/tree/main/video-ad-creator
```

On the next turn, try a prompt like this.

```text
$video-ad-creator Turn my script into three distinct hooks and a shot list. Keep this to planning only. Here is my script…
```

If you prefer a manual install, use **Code → Download ZIP**. Extract the archive and copy the inner `video-ad-creator` folder into `~/.codex/skills/`. Check that `~/.codex/skills/video-ad-creator/SKILL.md` exists.

## Before your first edit

- You can write prompts and plan shots with just the skill. Connect your own ElevenLabs, Higgsfield, Envato or Premiere tools for the features you use. Paid generation may spend credits. No accounts, subscriptions or credentials are included.
- Premiere work uses your original project and expects an existing `2_Footage/B-Rolls` folder and matching bin. Install Mister Horse Animation Composer for the transition presets. The skill leaves video exports to you unless you request one.
- Review the [workflow defaults](video-ad-creator/SKILL.md) before editing. They include moving unused audition samples to the Trash after voice selection, maintaining a single hook per finished version, and naming ad chats automatically. You can override these preferences in your brief.
- The [LakiLaki guide](video-ad-creator/references/lakilaki-ui-motion.md) includes screenshots and motion examples for that brand. Use your own approved references for other clients.
