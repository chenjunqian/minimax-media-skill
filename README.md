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

### Installer script (recommended)

```bash
git clone https://github.com/chenjunqian/minimax-media-skill.git
cd minimax-media-skill
./install.sh                                   # every agent detected on this machine
./install.sh --agent claude-code --agent pi    # only these agents
./install.sh --all                             # every supported agent
./install.sh --project                         # project scope (./.agents/skills, .claude/skills, ...)
./install.sh --copy                            # copy files instead of symlinking
./install.sh --list                            # show agents, paths, detection status
./install.sh --uninstall                       # remove again
```

Supported agents and their user-wide skill directories:

| Agent | Directory |
|---|---|
| Claude Code | `~/.claude/skills/` |
| pi | `~/.pi/agent/skills/` |
| Codex, Cline, Zed | `~/.agents/skills/` |
| Cursor | `~/.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| GitHub Copilot | `~/.copilot/skills/` |
| Amp | `~/.config/agents/skills/` |
| Windsurf | `~/.codeium/windsurf/skills/` |
| Qwen Code | `~/.qwen/skills/` |
| Crush | `~/.config/crush/skills/` |
| Goose | `~/.config/goose/skills/` |
| Droid | `~/.factory/skills/` |
| Kiro CLI | `~/.kiro/skills/` |
| Kilo Code | `~/.kilo/skills/` |
| MiniMax Code | `~/.minimax/skills/` |

The default mode is a **symlink**, so `git pull` in this repo updates every host at once.
When the installer runs without a local checkout, it clones the repo to
`${XDG_DATA_HOME:-~/.local/share}/minimax-media-skill` and links that:

```bash
curl -fsSL https://raw.githubusercontent.com/chenjunqian/minimax-media-skill/main/install.sh \
  | bash -s -- --all        # or: bash -s -- --agent claude-code
```

Use `--copy` if you want each host to keep an independent copy (e.g. to commit it into a
project repo). `--uninstall` only deletes paths created by the installer, or anything with
`--force`.

After installing, restart the agent (pi: `/reload`) and check that it lists the
`minimax-media` skill.

### Manual install

**pi**

```bash
mkdir -p ~/.pi/agent/skills
ln -s "$PWD" ~/.pi/agent/skills/minimax-media     # or use .agents/skills/ inside a project
# restart pi or run /reload, then /skill:minimax-media
```

**Claude Code, Codex, Cursor and other Agent Skills hosts**

```bash
ln -s "$PWD" ~/.claude/skills/minimax-media
```

**Plain terminal**

```bash
export MINIMAX_API_KEY="sk-api-..."   # platform.minimax.cn > API Keys > Create new secret key
python3 scripts/mmx_image.py "An orange cat napping on a sunny windowsill" -o cat.png
python3 scripts/mmx_video.py "Sunset over the sea, slow push in" -o sunset.mp4
```

## Configure the API key

The scripts read two environment variables and nothing else:

| Variable | Required | Default | Notes |
|---|---|---|---|
| `MINIMAX_API_KEY` | yes | - | pay-as-you-go key (`sk-api-...`) from the China site |
| `MINIMAX_API_BASE` | no | `https://api.minimax.cn` | set to `https://api.minimax.io` for the global site (USD pricing, separate balance) |

Get a key: platform.minimax.cn > 接口密钥 / API Keys > Create new secret key. An M Plan
subscription key (`sk-cp-...`) will not share quota with pay-as-you-go billing, so use an
`sk-api-` key.

Pick one of these ways to provide it:

**1. Shell profile (persists across sessions)**

```bash
# ~/.zshrc or ~/.bashrc
# keep it out of the tracked dotfiles if they are public; a separate local file works too
export MINIMAX_API_KEY="sk-api-..."
# export MINIMAX_API_BASE="https://api.minimax.cn"
```

If you keep secrets in an untracked file (e.g. `~/.zshrc.local`), make sure it is sourced:

```bash
grep -q 'zshrc.local' ~/.zshrc || echo '[ -f ~/.zshrc.local ] && source ~/.zshrc.local' >> ~/.zshrc
```

Verify in a fresh shell:

```bash
test -n "$MINIMAX_API_KEY" && echo "key loaded: ${MINIMAX_API_KEY:0:7}..."
```

**2. Current session only**

```bash
export MINIMAX_API_KEY="sk-api-..."
```

**3. Per-project, auto-loaded (direnv)**

```bash
# .envrc (git-ignored)
export MINIMAX_API_KEY="sk-api-..."
# then: direnv allow
```

**4. CI / cron / one-off command**

```bash
MINIMAX_API_KEY="$MINIMAX_API_KEY" python3 scripts/mmx_image.py "PROMPT" -o out.png
# GitHub Actions: set the key as a repository secret and pass it as
#   env: MINIMAX_API_KEY: ${{ secrets.MINIMAX_API_KEY }}
```

> Never commit the key. `.env`, `.envrc`, and `*.local` style files should stay out of git;
> this repo's `.gitignore` already covers generated images and videos.

Sanity checks (neither one spends money):

```bash
# prints the exact request body + estimate, no key and no network call
python3 scripts/mmx_image.py "test" -o /tmp/t.png --dry-run

# invalid key -> expect "login fail ... (HTTP 401)" and exit code 3, which proves
# that DNS, TLS and the auth path to api.minimax.cn all work
MINIMAX_API_KEY=sk-api-invalid python3 scripts/mmx_image.py "test" -o /tmp/t.png; echo "exit=$?"
```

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
├── install.sh                   # installer for Claude Code, pi, Codex, Cursor, ...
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
