# V3.0 Review: Conflicts, Gaps, and Working Decisions

Reviewed on 22 December 2026. All 33 supplied files were read, including `SKILL.md`, both quality checklists, all playbooks, examples, and templates. The source package under `2.5D-Toon-Stickman-Animation-Skills/` is copied unchanged. The proposals below are not applied to the source files yet.

## How I will operate

The creator's current brief takes priority over a supporting file. When the package disagrees with itself, I will use the working decisions below.

1. Improve the premise without changing its core appeal.
2. Write five distinct hooks, score them, select the strongest, and explain why.
3. Write the shortest complete story that lands. Use natural Taglish for dialogue.
4. Board every shot with framing, camera, expression, body acting, timing, action, sound, and continuity.
5. Produce reference locks, an image prompt, a video prompt, voice direction, sound plan, and editing notes for each needed shot.
6. Audit every beat, remove weak material, and stop soon after the payoff.
7. Use real audience data after publishing. Never promise views or virality.

Before episode 1, lock a working series title, 2–3 core characters with reference sheets, and 1–2 reusable locations with clean plates. `Oddora`, `Glitchlight`, `KANTO QUEST`, Kiko, Ate May, and Ben remain optional examples unless the creator approves them as canon.

## Conflicts found

| Area | What the files say | Working decision |
|---|---|---|
| Runtime bands | `SKILL.md`: MICRO 10–20 s, SHORT 20–60 s, MID 1–3 min, LONG 3–10+ min. `story-formats.md`: short 15–90 s, long 3–15+ min. `README.md` and the launch brief: start with 20–45 s. | Launch SHORT target is 20–45 s. MICRO is under 20 s; SHORT is 20–60 s; MID is 1–3 min; LONG is 3–10+ min, extended only when the story earns it. A complete 18-second story stays short. Never pad to 45 s. |
| Hook timing | The launch brief requires a hook in the first 1–2 s. `story-formats.md` uses 0–3 s. `SKILL.md` and `storyboard-generator.md` use 0–2 s. | Start the hook image or action at frame 0 and complete the hook by 2 s. |
| Timing tables | `SKILL.md` gives 23–38 s for payoff inside a "30–45 s" guide. That range only fits a roughly 40–45 s video. | Treat fixed ranges as examples for a 40–45 s short. Scale setup, escalation, payoff, and optional tag to the actual runtime. |
| Quality verdict | `quality-control-checklist.md` returns `PASS`, `PASS WITH FIXES`, or `REGENERATE`. `playbooks/quality-control-checklist.md` returns `PASS`, `PASS WITH FIXES`, or `REWORK`. | Use the playbook checklist as the story-and-package gate. Use the root checklist for per-clip generation review, where `REGENERATE` fits. |
| Genre and setting | `visual-style-guide.md` calls the style "Filipino Everyday Comedy" and lists "specific Filipino urban details" as a Do. `SKILL.md` supports comedy, mystery, adventure, and emotional stories, with comedy only as the default flavor. | Keep the 2.5D toon-stickman character treatment and controlled-depth environments fixed. Filipino settings and everyday comedy are the default flavor when they fit; they are not mandatory for every genre. |
| When to write five hooks | `SKILL.md` requires five hooks when asked for a complete short. The launch brief requires them whenever a story idea is given. | Any new story brief handled as a SHORT or full package gets the full workflow, including five hooks and a selection reason. An `IDEAS` request returns concept options only. |
| Image and video prompt coverage | The package lists visual generation prompts, but the shot template is mainly a video prompt. `ai-video-prompt-generator.md` gives still images only one short paragraph. | For each shot, provide a still start-frame prompt and a video prompt. Also provide reference-sheet prompts for the cast and a clean plate for each location. |
| Voice, SFX, and editing fields | The launch brief requires voice directions, SFX, and editing instructions. The short-package template has edit notes, but no dedicated per-shot voice or SFX fields. | Each shot block includes a voice/performance note, dialogue timing, SFX cue, ambience, and caption text. The edit plan covers cut rhythm, reaction holds, audio layering, caption placement, and export. |

## Gaps and small improvements

1. Add a copy-ready image prompt template and short reference-sheet templates for character turns and location clean plates. The workflow asks for reference prompts, but no complete template exists.
2. Add voice, SFX, ambience, caption, and edit-handoff fields to the shot template so the required production package cannot omit them.
3. Keep one runtime table as the source of truth and refer other files to it. Align the timing examples to actual runtimes.
4. Merge the two checklists, or state clearly that one is the story gate and the other is the clip gate.
5. Rename the style label or add a scope note so "Filipino Everyday Comedy" does not limit mystery, adventure, or emotional stories.
6. Add a one-page series-setup sheet that records the approved title, cast, locations, palette, and lock strings. This is the first asset for channel consistency.
7. Fix the small stray leading space in the Taglish particle list (` kasi`). This is cosmetic.

## Proposed source edits, not yet applied

- Align the duration bands and hook timing across `SKILL.md`, `story-formats.md`, and `storyboard-generator.md`.
- Broaden the visual style label and mark Filipino urban detail as setting-dependent.
- Add `templates/image-prompt-template.md`.
- Add voice/SFX/caption fields to the shot template.
- Cross-reference or merge the duplicate checklists.

These changes are small and keep the system simple. Apply them only after the creator approves, so the source copy stays exact for now.
