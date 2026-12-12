---
name: audio-visual-sync
 description: Time dialogue, Foley, sound effects, music, and animation to picture with clear frame-accurate intent.
---

# Audio–Visual Synchronization Skill

## Mission

Make sound and movement feel like one intentional performance. Synchronize important contact, gesture, speech, and musical events while preserving natural timing, weight, and emotional space. Perfectly mechanical alignment is not always believable; sync should serve perception and story.

## Sync workflow

1. Lock the working frame rate, sample rate, timecode format, and picture version. Never assume a project setting.
2. Create a sync map from storyboard/animatic or approved picture. Mark key poses, contacts, impacts, dialogue, breaths, and music beats.
3. Identify the perceptual sync point for each event: first contact, maximum impact, release, consonant, or gesture accent.
4. Align the sound transient or syllable with that point; preserve approach and decay that communicate weight and material.
5. Review at normal speed and frame-by-frame around critical moments. Audio waveforms and visual events may not share the same frame precision.
6. Check sync after edits, retiming, frame-rate changes, or conform. Recalculate rather than dragging by eye.
7. Review the final encoded export, not just the timeline.

## Frame/time reference

For constant frame rate, approximate frame index from time as `frame = time_in_seconds × frames_per_second`, with project timecode conventions and frame numbering handled by the editing system. Use the actual project rate, including fractional rates where applicable. Do not mix drop-frame and non-drop-frame timecode assumptions. Sample-accurate audio sync is finer than frame accuracy; use the DAW/NLE timebase and slate/markers for precise alignment.

## Sync map template

| Shot / timecode | Visual action / key pose | Audio event | Intended sync point | Lead / lag by design | Track / asset | Notes |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

## Animation-to-sound details

- **Footsteps:** sync contact to weight-bearing foot, vary timing and texture with surface, pace, and character weight; avoid a generic metronomic loop.
- **Impacts:** align the attack to perceived contact; shape pre-impact anticipation and tail to convey force, material, and space.
- **Object handling:** add subtle contact and release cues; keep hand/object contact visually plausible.
- **Cloth and secondary motion:** place micro-sounds on meaningful movement, not on every pixel change.
- **Dialogue / lip sync:** align phonemes and mouth shapes with the actual approved voice recording; check consonants, plosives, breaths, and emotional expression. Do not use a generic “talking” loop.
- **Music and cuts:** use beats, accents, or phrase boundaries when they support the edit; do not force every cut onto a beat.
- **Camera motion:** use whooshes only when the move, speed, or perspective justifies them.

## Intentional offset and transitions

Pre-lap dialogue or ambience to lead into a new scene; let sound tails continue after a cut when continuity or emotion benefits. Use an intentional offset for perspective, weight, or subjective perception, and document it in the sync map. Never “fix” a stylized offset without checking the director's intent.

## Sync troubleshooting

- Confirm correct picture version, frame rate, timecode, and audio sample rate.
- Check for encoder delay, variable-frame-rate media, proxy/conform shifts, and sample-rate conversion.
- Use visible claps, slate, waveform transients, or synchronization markers where available.
- Check for drift at the beginning, middle, and end of long recordings.
- After retiming, speed changes, or edits, recheck dialogue, impacts, and musical landmarks.
- Listen on speakers/headphones and view the final export; compensate only for verified offset, not monitoring latency.

## Final pass

- [ ] Dialogue and mouth shapes feel matched and emotionally connected.
- [ ] Major contacts, footsteps, and impacts read at intended playback size.
- [ ] Sound tails do not create accidental overlaps, clicks, or cutoffs.
- [ ] Music accents support but do not dictate every movement or edit.
- [ ] No drift or sync change appears in the final encoded file.
