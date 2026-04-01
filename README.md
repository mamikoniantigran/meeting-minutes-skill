# Meeting Minutes Skill for Claude Code

A structured workflow that turns your verbal meeting recap into professional meeting minutes with traffic-light initiative tracking, per-participant task assignments, and PDF export.

## Features

- **Traffic light initiative tracking** — visual 🟢🟡🔴 status for every project initiative
- **Per-participant task sections** — each person gets their own task table
- **Sequential task numbering** — cross-referenced across the entire document
- **Meeting continuity** — reads previous minutes for context and open items
- **PDF export** — professional A4 documents via Chrome headless
- **Iterative review** — shows draft, asks for changes before finalizing

## Sample Output

![Sample meeting minutes PDF](assets/screenshot.png)

<details>
<summary>Click to see the full example in text</summary>

### Initiative Status
| # | | Initiative | Comment | Materials |
|---|---|---|---|---|
| 1 | 🟢 | Landing page redesign | v2 approved, dev starts next week | [Figma mockup](#) |
| 2 | 🟡 | API integration | Waiting for partner credentials | [API docs](#) |
| 3 | 🔴 | User research | No progress, need to hire researcher | — |

### Tasks — Alex
| # | Topic | Task |
|---|---|---|
| 1 | Landing page | Send final copy to dev team by Mar 20 |
| 2 | API integration | Follow up with partner on credentials |

### Tasks — Sarah
| # | Topic | Task |
|---|---|---|
| 3 | User research | Draft job description for researcher by Mar 18 |
| 4 | Landing page | Review mobile mockups |

</details>

See [`examples/sample-output.md`](examples/sample-output.md) for a complete example.

## Quick Start

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- Google Chrome (for PDF generation)
- Python 3 with selenium: `pip install selenium`

### Installation

1. Copy `SKILL.md` to your Claude Code skills directory:
   ```bash
   cp SKILL.md /path/to/your/project/
   ```

2. Reference it in your project's `CLAUDE.md`:
   ```markdown
   ## Skills
   - meeting-minutes: structured meeting minutes with traffic-light tracking
     - Triggers: "meeting minutes", "record the meeting", "create minutes"
   ```

3. Start using it:
   ```
   > meeting minutes for today's project sync
   ```

## How It Works

The skill follows an 8-step workflow:

1. **Context** — identify the project, find previous minutes
2. **Collect** — gather date, participants, topics, decisions, tasks (one question at a time)
3. **Traffic Light** — assign 🟢🟡🔴 status to each initiative (always confirmed by user)
4. **Structure** — format everything into a standardized template
5. **Review** — show the draft, incorporate feedback
6. **PDF** — generate a professional PDF via Chrome headless
7. **Save** — store PDF and optionally Markdown in the project folder
8. **Post-process** — optionally create tasks in your tracker or schedule the next meeting

## Customization

- **Custom format**: if your project has its own minutes template, the skill will use it
- **Section names**: "Updates", "Discussion", "Agenda" — adapts to your context
- **PDF styling**: modify the HTML/CSS in Step 6 of SKILL.md to match your brand
- **Language**: the template is in English but works with any language — just respond in your preferred language

## About

Built by [Tigran Mamikonian](https://github.com/mamikoniantigran) — an AI practitioner who builds productivity tools with Claude Code.

Part of a growing collection of Claude Code skills for real-world workflows.

## License

[MIT](LICENSE)
