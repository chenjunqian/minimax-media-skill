# MiniMax media generation skill (China site, pay-as-you-go)

An Agent Skill that generates images and videos through MiniMax's Open Platform
(`platform.minimax.cn`) **pay-as-you-go REST API**.

- No M Plan / Token Plan subscription: top up the balance and pay per call
- No `mmx-cli` install: plain `python3`, standard library only
- Built-in cost estimation, async task polling, automatic download
- Covers the new flagship `MiniMax-H3` / `H3-Image` as well as legacy `Hailuo` / `image-01`

## Why not the official `mmx-cli` skill

The official CLI's README says "Requires a MiniMax Token Plan", and its skill defaults to
`MiniMax-M3.1-Flash`, which indeed needs M Plan or MiniMax Code. The CLI does support
pay-as-you-go keys internally (`sk-api-...`), but for **occasional image/video jobs**
calling the REST API directly is simpler:

- one less global npm dependency and one less abstraction layer
- parameters, models, and prices are all visible in one place; API errors surface verbatim
- cost stays under control (the scripts price every job first)

Note that MiniMax currently states the H3 flagship/extended video models are **only**
available through the pay-as-you-go API, so an M Plan would not even cover them.

## Install

### pi

```bash
mkdir -p ~/.pi/agent/skills
ln -s "$PWD" ~/.pi/agent/skills/minimax-media     # or use .agents/skills/ inside a project
# restart pi or run /reload, then /skill:minimax-media
```

### Claude Code / other Agent Skills hosts

```bash
ln -s "$PWD" ~/.claude/skills/minimax-media
```

### Plain terminal

```bash
export MINIMAX_API_KEY="sk-api-..."   # platform.minimax.cn > API Keys > Create new secret key
python3 scripts/mmx_image.py "An orange cat napping on a sunny windowsill" -o cat.png
python3 scripts/mmx_video.py "Sunset over the sea, slow push in" -o sunset.mp4
```

Optional: `export MINIMAX_API_BASE=https://api.minimax.io` to use the global site (USD pricing).

## Usage

```bash
# Images: default H3-Image / 1K / 1 image
python3 scripts/mmx_image.py "PROMPT" -o out.png [--ratio 16:9] [--area 1K|2K|4K] [-n 4]
python3 scripts/mmx_image.py "Replace the cat in Picture 1 with the dog in Picture 2" \
  -o out.png --image a.jpg --image b.png
python3 scripts/mmx_image.py "Minimal poster" -o out.png --model image-01          # CNY 0.025 each

# Video: default H3 / 768P / 5s / 16:9 / with audio
python3 scripts/mmx_video.py "PROMPT" -o out.mp4 [--model ...] [--resolution ...] [--duration ...]
python3 scripts/mmx_video.py "Make the person turn and smile" -o out.mp4 --image portrait.jpg
python3 scripts/mmx_video.py --status 424010985738629
python3 scripts/mmx_video.py --resume 424010985738629 -o out.mp4

# Dry run: inspect parameters and price without spending anything
python3 scripts/mmx_image.py "PROMPT" -o out.png --dry-run
python3 scripts/mmx_video.py "PROMPT" -o out.mp4 --dry-run
```

`--dry-run` prints the exact request body plus a CNY estimate and needs no API key.

## Price cheat sheet (CNY, pay-as-you-go)

Images:

| Model | Price | Notes |
|---|---|---|
| `image-01` | CNY 0.025/image | legacy, text-to-image only, cheapest |
| `MiniMax-H3-Image` | ~CNY 0.143 (1K) | text-to-image + editing |
| `MiniMax-H3-Image-Highspeed` | ~CNY 0.232 (1K) | faster |

Video (H3 bills per output second):

| Model | 480P | 768P | 2K |
|---|---|---|---|
| `MiniMax-H3` | - | CNY 0.50/s | CNY 0.80/s |
| `MiniMax-H3-Highspeed` | CNY 0.26/s | CNY 0.40/s | - |
| `MiniMax-H3-Lite` | CNY 0.16/s | CNY 0.26/s | - |
| `MiniMax-H3-Max` | CNY 0.33/s | CNY 0.50/s | - |

Legacy Hailuo bills per whole clip: `Hailuo-2.3` 768P/6s CNY 2.00, 1080P/6s CNY 3.50;
`Hailuo-02` 512P/6s CNY 0.60; `Hailuo-2.3-Fast` 768P/6s CNY 1.35.

Full tables and examples: [`references/pricing.md`](references/pricing.md).

## Layout

```
minimax-media-skill/
├── SKILL.md                     # agent-facing instructions
├── README.md
├── LICENSE
├── references/
│   ├── image.md                 # image parameters and responses
│   ├── video.md                 # H3 V2 / Hailuo V1 parameters and limits
│   ├── pricing.md               # official price tables
│   └── troubleshooting.md       # error codes and diagnostics
├── examples/prompts.md          # prompt and camera-command templates
└── scripts/
    ├── mmx_common.py            # HTTP, auth, data URIs, price estimation
    ├── mmx_image.py             # image generation / editing
    └── mmx_video.py             # video generation (poll / status / resume)
```

## Self-check

```bash
python3 -m py_compile scripts/*.py

# With a fake key the request path should fail at auth: expect
# "ERROR: login fail ... (HTTP 401)" and exit code 3
MINIMAX_API_KEY=sk-api-invalid python3 scripts/mmx_image.py "t" -o /tmp/t.png; echo "exit=$?"
```

## Known limitations

- Images and video only; no TTS, voice cloning, or music (the music API was closed to new
  users on 2026-08-20).
- Batch images use `-n`; there is no concurrent request scheduler. Video runs one task at a time.
- The price tables are hardcoded snapshots; refresh them in `scripts/mmx_common.py` and
  `references/pricing.md` when MiniMax changes prices.

## License

MIT. The initial version of `scripts/` was informed by
[MiniMax-AI/skills](https://github.com/MiniMax-AI/skills) `frontend-dev/scripts/minimax_{image,video}.py`
(MIT); it has been rewritten as a dependency-free implementation with V2/H3 support added.
