---
name: video-prompt-engineering
 description: Write, test, and version precise model-neutral video prompts that translate approved shot intent into controllable visual output.
---

# Video Prompt Engineering Skill

## Principle

A prompt is a production specification, not a guarantee. Models differ, and outputs are stochastic. Use prompts with references, storyboards, editing, compositing, and human review. Prompt one shot at a time; assemble a film through deliberate coverage and editing.

## Before prompting

For each shot, know its story purpose, aspect ratio, duration, subject identity, approved visual direction, start/end state, required action, camera, light, and continuity constraints. Keep the approved character/environment description in a reusable bible. Test tool limits and rights terms before production.

## Shot prompt structure

```text
SHOT ID / PURPOSE:
FORMAT: [duration, aspect ratio, frame rate if supported]
SUBJECT: [identity, appearance, clothing, distinguishing details]
ACTION: [one primary action, start → change → end]
SETTING: [place, time, background elements]
STYLE: [original, concrete visual attributes]
COMPOSITION: [shot size, angle, placement, depth]
CAMERA: [locked or one motivated move, direction, speed, focus]
LIGHT / COLOR: [source, direction, contrast, palette]
MOTION: [timing, weight, secondary motion, interaction]
CONTINUITY: [facts that must match the bible and adjacent shots]
AUDIO: [dialogue/music/SFX intent, if tool supports audio]
AVOID: [specific likely failure modes]
```

## Writing rules

- Put the most important subject and action first.
- Use observable language; replace “epic, beautiful, cinematic” with framing, light, material, motion, and mood details.
- Give one dominant action per short shot. Split incompatible actions into separate shots.
- Specify a stable camera or one clear camera move; avoid contradictory instructions.
- State what stays consistent (face, hair, outfit, prop, screen direction, environment).
- Describe a clean start and end pose so shots can be edited.
- Avoid asking a model to render critical small text, logos, exact UI, or complex typography; add these in post using approved assets.
- Do not use prompt length as a substitute for visual references, storyboard, or iteration.

## Example prompt (replace bracketed facts)

```text
SHOT S04, 4 seconds, 16:9. Medium-wide view of [original character from approved reference], wearing [exact outfit], standing on the left third of [approved environment] at dusk. The character notices [object], pauses, then turns their head and shoulders toward it; the expression shifts from calm to curious. A single slow camera push-in, keeping the face in focus and the horizon level. Cool blue ambient light with a warm practical light from frame right; clear silhouette and restrained background detail. Natural secondary motion in hair and clothing only. End on a settled three-quarter pose with the object visible. Preserve the reference character's facial proportions, hair, outfit, and palette. No extra people, identity drift, warped hands, flicker, unmotivated camera shake, added text, or watermark.
```

## Iteration log

For every generation, record shot ID, prompt version, tool/model/version, reference asset IDs, settings/seed when available, date, output filename, selection, and one specific reason for rejection or approval. Change one major variable at a time when diagnosing failure. Keep the best result and its exact recipe; do not overwrite approved assets.

## Troubleshooting

| Failure | First adjustment |
|---|---|
| Character drift | Shorten shot; strengthen reference and identity details; reduce pose/action complexity |
| Motion is chaotic | Specify one action, start/end pose, speed, and camera; remove competing movement |
| Camera wanders | Request locked camera or one explicit move; simplify background motion |
| Hands/props fail | Simplify interaction, make contact visible, use separate close-up or conventional animation |
| Flicker / line instability | Reduce fine detail, test shorter clips, stabilize style/reference, review frame-by-frame |
| Composition misses | State shot size, subject placement, horizon, negative space, and final crop |
| Text/logos mutate | Remove from generation; composite approved vector artwork in post |
| Prompt is ignored | Remove conflicting clauses; rank must-have details; check tool controls and current limits |

## Rights and safety

Use only material you own, have permission to use, or are otherwise entitled to use. Obtain consent for identifiable likenesses and voices where required. Do not ask for unauthorized impersonation, deceptive synthetic endorsements, or imitation of a living creator's distinctive style. Follow the selected platform's terms, disclosure rules, and applicable law.