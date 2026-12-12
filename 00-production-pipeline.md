# Production Pipeline & Studio Operating Guide

Use this guide to move a project through clear approval gates. Scale the process to the budget and risk: a 15-second social spot does not need a feature-film bureaucracy, but it still needs a brief, a locked story, and a final QC pass.

## 1. Stage gates

| Stage | Work | Gate / evidence to proceed |
|---|---|---|
| Development | Brief, research, concept, audience, feasibility | Approved brief and a clear single-sentence promise |
| Story | Treatment, script, dialogue, ending | Script approved for intended duration and audience |
| Pre-production | Designs, style frames, boards, shot list, animatic, tests | Style and animatic approved; technical risk tested |
| Production | Asset creation, generation, animation, rendering | Shots meet creative intent and continuity requirements |
| Post | Picture edit, sound, titles, grade, captions | Picture lock or change-control approval; audio mix approved |
| Delivery | QC, versioning, exports, archive | Technical, legal, accessibility, and stakeholder checks pass |

Do not treat a gate as ceremonial. If the story is not working in the animatic, improve it before final-quality generation or rendering.

## 2. Core roles

One person may cover multiple roles. Assign a named owner even on a small project.

- **Producer / project owner:** scope, schedule, budget, approvals, releases, delivery.
- **Director / creative lead:** story intent, performance, visual language, final creative calls.
- **Writer:** premise, structure, dialogue, narration, revisions.
- **Art / design lead:** style frames, characters, environments, color, asset bible.
- **Storyboard / layout artist:** staging, shot clarity, screen direction, animatic.
- **CG / animation lead:** 3D pipeline, rigs, movement, lighting, rendering, compositing.
- **Anime animation lead:** model sheets, layouts, key animation, in-betweens, effects, compositing.
- **Prompt / AI operator:** tool tests, prompt versions, generation records, selection and continuity.
- **Editor:** pacing, transitions, picture lock, titles, versioning.
- **Sound lead:** dialogue, effects, music, mix, loudness and delivery specs.
- **QC / rights owner:** technical checks, accessibility, licensing, consent, disclosures.

## 3. Approval and change control

For each deliverable, record: owner, reviewer, version, date, status (`draft`, `review`, `approved`, `superseded`), and a short decision note. Capture feedback as actionable changes tied to timecode, frame, scene, or asset. Resolve contradictory notes through the named creative lead, not by accumulating incompatible instructions.

After script or picture lock, changes that alter story, duration, assets, or delivery specs require an impact check: schedule, cost, continuity, rights, and downstream versions. Keep approved versions; never overwrite the only approved file.

## 4. File names and versioning

Use lowercase ASCII, hyphens or underscores consistently, and explicit versions:

```text
project_scene-shot_asset_description_v003.ext
example: aurora_s02_sh014_character-turn_v003.mp4
```

Record the tool/model and relevant settings for generated assets in a sidecar note or production log. Do not rely on filenames alone for critical metadata. Use a separate approved folder or status field so drafts cannot be mistaken for finals.

## 5. Risk-first testing

Before committing to the full pipeline, create a small proof for the highest-risk element: character identity across cuts, hand/object interaction, complex camera move, anime line stability, lip sync, typography, render time, or audio generation. Evaluate on the intended delivery device and aspect ratio. If the test fails, simplify the shot, change technique, or revise schedule before scaling up.

## 6. Daily production review

Review work in context, not as isolated attractive frames. Ask:

1. Does it communicate the intended beat on first viewing?
2. Does it match approved design, action, screen direction, and tone?
3. Is motion readable and physically/stylistically intentional?
4. Are there artifacts, flicker, identity drift, or legal/brand risks?
5. What is the smallest change that will bring it to approval?

Record decisions, not just opinions. A useful note says “hold on the reaction 12 frames longer so the realization reads,” not “make it more cinematic.”