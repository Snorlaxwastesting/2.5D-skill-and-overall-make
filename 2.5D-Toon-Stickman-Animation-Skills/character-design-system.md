# Character Design System

## Character bible schema
For each recurring character, define:

| Field | Requirement |
|---|---|
| ID / Name | Stable ID and memorable name |
| Role | Function in the story |
| Silhouette | Head/body/limb outline |
| Head | Shape, scale, skin tone |
| Face | Eye spacing, brows, mouth style |
| Hair | Shape, color, stable details |
| Outfit | Exact top, bottom, shoes, accessories |
| Palette | 3–5 named colors |
| Personality | 2–3 traits |
| Voice | Age impression, pace, energy; no real-person imitation |
| Acting | Default posture, gestures, walk cycle |
| Expression set | Neutral, happy, confused, annoyed, surprised |
| Lock string | Compact exact description reused in every shot |

## Consistency protocol
1. Create a front, 3/4, side, and back reference description before production.
2. Choose one default outfit per episode.
3. Do not change colors or accessories between shots.
4. If the tool supports reference images, attach the same approved character reference to every relevant shot.
5. Avoid describing a character differently in later prompts. Copy the lock string verbatim.
6. For crowds, use background extras with simplified details; do not accidentally create duplicate lead characters.

## Expression vocabulary
Use clear, simple expressions:
- neutral: relaxed brows, small closed mouth
- curious: raised brows, slight head tilt
- confused: one brow raised, small open mouth
- embarrassed: lowered gaze, slight shoulder curl
- annoyed: angled brows, compressed mouth
- delighted: raised brows, broad simple smile

## Character lock template
`C01 [NAME]: oversized smooth [shape] head, [skin tone], [hair], [face features], [exact outfit], [shoes/accessory], thin flexible limbs, [signature posture]. Keep identical proportions, colors, and outfit in every shot.`

## Crowd rules
Keep extras visually secondary. Use a small palette of distinct outfits and avoid placing two characters with nearly identical silhouettes next to each other.
