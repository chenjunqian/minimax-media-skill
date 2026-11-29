# Prompt templates

## Images (H3-Image / image-01)

Structure: **subject + details + scene/composition + lighting + style/material + aspect**

```
An orange cat napping on a wooden windowsill, fur rimmed by warm afternoon light,
blurred indoor plants in the background, film grain, shallow depth of field,
35mm look, 4:3 frame
```

Common variants:

| Goal | Wording |
|---|---|
| Product shot | `white background, centered product, soft studio light, no shadow, ultra-detailed, 1:1` |
| Poster | `minimal composition, lots of negative space, headline area top-right, muted palette, 9:16` |
| Character sheet | `full body, front view, neutral expression, plain grey background, photoreal, soft light` |
| Architecture / scene | `wide angle, morning haze, cool tones, long exposure, cinematic, 21:9` |
| Texture / material | `macro close-up, rough clay texture, side lighting, crisp highlights` |

Tips:

- Set size via `--ratio` / `--area` instead of writing "4K" into the prompt.
- For consistency, pass references with `--image` and refer to them in the prompt as
  `the subject in Picture 1`, `keep the palette of Picture 2`.
- Reproducible: `--model image-01 --seed 12345`.
- Cheap exploration: `--model image-01` (CNY 0.025/image) to test composition, then
  `MiniMax-H3-Image --area 2K` for the final render.

## Video (H3 / Hailuo)

Structure: **subject + action + environment + lighting + camera + style**; state what
happens over time in one sentence.

```
A female captain stands alone in front of a huge observation window as the last fleet
jumps away, blinding flash, the bridge shakes violently, wide shot pushing into a medium
close-up, cold blue with orange highlights, cinematic
```

With image-to-video (`--image`), describe only the **change**:

```
She slowly turns her head toward the camera and smiles, hair moving in the wind,
background bokeh drifting slightly
```

Consistency with references (`--ref-image` / `--ref-video` / `--ref-audio`):

```
Keep the face and outfit from the reference image and the walking rhythm from the
reference video; have the character run through a rainy street with a tracking shot
```

Legacy Hailuo camera commands (just put them in the prompt):

| Command | Meaning |
|---|---|
| `[Push in]` | dolly in |
| `[Pull out]` | dolly out |
| `[Truck left]` / `[Truck right]` | lateral move |
| `[Pedestal up]` / `[Pedestal down]` | crane up / down |
| `[Orbit]` | orbit around subject |
| `[Static shot]` | locked-off camera |

## Budget combinations

| Goal | Command |
|---|---|
| Validate a prompt | `--model MiniMax-H3-Lite --resolution 480P --duration 4` ~ CNY 0.64 |
| Social vertical clip | `--model MiniMax-H3-Highspeed --resolution 768P --duration 5 --ratio 9:16` ~ CNY 2.00 |
| Final render | `--model MiniMax-H3 --resolution 2K --duration 10` ~ CNY 8.00 |
| Precise camera move, legacy | `--model MiniMax-Hailuo-2.3 --duration 6` CNY 2.00 |

Run with `--dry-run` whenever the cost is unclear.
