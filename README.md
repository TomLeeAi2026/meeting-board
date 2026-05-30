# Meeting Board

A Claude Code skill that turns raw conference materials — photos of slides, meeting notes, scattered documents — into a structured intelligence board.

You attend a conference, snap photos of every slide, jot quick notes, and come home with a camera roll you'll never review. **Meeting Board** fixes that. One command, and your raw materials become an organized board of knowledge, opportunities, and next steps.

## What it does

**Input:** A folder of photos + optional meeting notes (Feishu/Lark, local files, or pasted text)

**Output:** A structured markdown document:

| Section | What's in it |
|---------|-------------|
| **Knowledge Map** | Key topics organized by speaker/theme, with frameworks, data, and comparisons extracted from slides |
| **Opportunities** | Prioritized list of things worth acting on, with time windows |
| **Action Paths** | Concrete step-by-step roadmaps with checklists and key questions |
| **Action Checklist** | Time-boxed to-dos: this week / this month / ongoing |

## Features

- Converts Apple Live Photos (HEIC) to static JPEG automatically
- Compresses photos to ~200KB to minimize token cost
- Reads slide content via vision — handles rotated, angled, blurry conference photos
- Fetches Feishu/Lark meeting notes via [`lark-cli`](https://github.com/larksuite/cli)
- Supports focus areas — topics you care about get deeper treatment
- Language-aware — outputs in whatever language you describe the meeting in

## Installation

### Global (available everywhere)

```bash
mkdir -p ~/.claude/skills
curl -o ~/.claude/skills/meeting-board.md \
  https://raw.githubusercontent.com/lijiabo0/meeting-board/main/.claude/skills/meeting-board.md
```

### Per-project

```bash
mkdir -p .claude/skills
curl -o .claude/skills/meeting-board.md \
  https://raw.githubusercontent.com/lijiabo0/meeting-board/main/.claude/skills/meeting-board.md
```

### Via npx (if available)

```bash
npx skills add lijiabo0/meeting-board -g -y
```

## Usage

In Claude Code:

```
/meeting-board
```

or shorthand:

```
/mb
```

Then provide your materials:

```
Photos: ~/Desktop/web3-conf-0530/
Notes: https://xxx.feishu.cn/docx/ZIU9dQWDFoI7flx6BflclfYInJb
Output: ~/Documents/notes/inbox/
Focus: 1) gold quantitative trading  2) perp DEX arbitrage
```

All parameters are prompted interactively if not provided upfront.

## How it works

```
   Photos (HEIC/JPG/PNG)         Meeting Notes
          │                          │
          ▼                          ▼
   ┌──────────────┐          ┌──────────────┐
   │ Convert HEIC │          │ Fetch Feishu │
   │ Compress     │          │ or read file │
   │ ≤1200px wide │          │              │
   └──────┬───────┘          └──────┬───────┘
          │                          │
          ▼                          ▼
   ┌──────────────┐          ┌──────────────┐
   │ Read photos  │          │ Parse text   │
   │ via vision   │──merge──▶│ content      │
   └──────────────┘          └──────┬───────┘
                                    │
                                    ▼
                          ┌──────────────────┐
                          │  Synthesize into │
                          │  Meeting Board   │
                          └────────┬─────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
             Knowledge Map   Opportunities   Action Paths
                                                  │
                                                  ▼
                                           Action Checklist
```

## Prerequisites

| Tool | Required | Notes |
|------|----------|-------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | Yes | CLI, Desktop, or IDE extension |
| `sips` | macOS only | Built-in, used for HEIC→JPEG conversion |
| `imagemagick` | Linux only | Alternative to `sips` — `brew install imagemagick` or `apt install imagemagick` |
| [`lark-cli`](https://github.com/larksuite/cli) | Optional | Only needed if fetching Feishu/Lark meeting notes |

## Example output

See [`example/0530-agent-trading-conference.md`](example/0530-agent-trading-conference.md) for a real output from a Web3 trading conference in Hangzhou.

## License

MIT
