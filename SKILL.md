---
name: meeting-minutes
description: |
  Generate structured meeting minutes with traffic-light initiative tracking,
  per-participant task assignments, and PDF export.
  A universal skill for any project meeting.
  TRIGGERS: "meeting minutes", "record the meeting", "create minutes", "meeting notes", "meeting protocol"
---

# Meeting Minutes

Generate structured meeting minutes with a mandatory traffic-light initiative tracker, per-participant tasks, and PDF export.

## When to Use

- After a project meeting — capture decisions and action items
- User recaps a meeting verbally and asks you to formalize it
- Need to update initiative statuses across a project

## Workflow

### Step 1. Identify Project and Context

1. Which project does this meeting belong to?
2. Are there previous minutes? → Read the latest for context (initiatives, open tasks)
3. Check if a `meeting_minutes/` folder exists in the project directory. If not — create it

### Step 2. Collect Meeting Information

Ask the user (one question at a time):

1. **Meeting date** (if not today)
2. **Invited participants** — who was on the invite list? (names and abbreviations, e.g. JD, AS, MK)
3. **Actual attendees** — who actually showed up? (note any absences)
4. **Main topics** — what was discussed? (user speaks freely, you structure it)
5. **Decisions** — what was decided on each topic?
6. **Action items** — who does what, by when?

**Rule**: Do not infer or merge similar points. If the user mentioned two separate decisions — record both.

### Step 3. Initiative Status (Traffic Light)

Mandatory section at the top of every set of minutes.

1. Take the initiative list from the previous minutes (if any)
2. Add new initiatives discussed in the meeting
3. Ask the user: **what is the status of each initiative?**
   - 🟢 On Track — progress is being made, everything on schedule
   - 🟡 Needs Attention — in progress, but delays or uncertainty exist
   - 🔴 Stalled — no progress, blocked
4. Never assign statuses yourself — always confirm with the user
5. **Reference materials** — add links to documents, websites, or presentations in the "Materials" column. Duplicate the same links in the discussion body for the relevant topic

### Step 4. Structure the Minutes

Document format:

```
# Meeting Minutes #{number} — {Project Name}

Date: {date} | Invited: {all invited} | Attended: {actual attendees}

## Initiative Status
| # | | Initiative | Comment | Materials |
|---|---|---|---|---|
| 1 | 🟢 | ... | ... | ... |
| 2 | 🟡 | ... | ... | ... |
| 3 | 🔴 | ... | ... | ... |

## Updates / Discussion
| # | Topic | Discussion / Decision | Owner |
|---|---|---|---|

## Tasks — {Participant 1}
| # | Topic | Task |
|---|---|---|

## Tasks — {Participant 2}
| # | Topic | Task |
|---|---|---|

(repeat for each participant)

## Shared Tasks (all participants)
...

## Next Meeting
Date, time, location
```

**Task numbering** — sequential across the entire document (1, 2, 3... across all sections).

### Step 5. Review and Approve

1. Output the full minutes text in chat
2. Ask: "Anything to change?"
3. Apply edits as needed

### Step 6. PDF Generation

Generate a professional PDF using Chrome headless (Selenium).

**Prerequisites**: Python 3, `selenium` package (`pip install selenium`), Google Chrome installed.

```python
import base64, os
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

def html_to_pdf(html_path, pdf_path):
    options = Options()
    options.add_argument('--headless=new')
    options.add_argument('--disable-gpu')
    options.add_argument('--no-sandbox')

    driver = webdriver.Chrome(options=options)
    driver.get(f'file://{os.path.abspath(html_path)}')

    result = driver.execute_cdp_cmd('Page.printToPDF', {
        'printBackground': True,
        'preferCSSPageSize': True,
        'displayHeaderFooter': True,
        'headerTemplate': '<span></span>',
        'footerTemplate': '''
        <div style="width:100%; text-align:center; font-size:7pt;
                    font-family:Arial,sans-serif; color:#888;">
          <span class="pageNumber"></span> / <span class="totalPages"></span>
        </div>''',
        'marginTop': 0,
        'marginBottom': 0.4,
        'marginLeft': 0,
        'marginRight': 0,
    })

    with open(pdf_path, 'wb') as f:
        f.write(base64.b64decode(result['data']))

    driver.quit()
```

**PDF styling guidelines**:
- Page size: A4
- Font: Arial or system sans-serif
- Table headers: dark background (`#34495e`), white text
- Traffic light: emoji 🟢🟡🔴 in the first column
- Important blocks (shared tasks, next meeting): highlight with a yellow left border
- Sequential page numbering in footer

### Step 7. Save

1. **PDF** → `{project}/meeting_minutes/{filename}.pdf`
2. **Filename**: `meeting_minutes_{N}_{project}_{YYYY-MM-DD}.pdf`
   - Example: `meeting_minutes_3_acme_2026-03-15.pdf`
3. (Optional) **Markdown** → same directory, same name with `.md`

### Step 8. Post-Processing

Ask the user:
1. "Create tasks from the minutes in your task tracker?" → if yes, create action items
2. "Create a calendar event for the next meeting?" → if yes, schedule it

## Adapting to a Project

- If the project has its own **minutes format** defined — use that instead
- If no custom format exists — use the standard format from Step 4
- Section names can be adapted: "Updates", "Discussion", "Agenda" — fit the context

## Data Sources

- Previous minutes: `{project}/meeting_minutes/`
- Project-specific format: project documentation or config
- Task tracker: for creating action items after the meeting

## Output

- PDF minutes → `{project}/meeting_minutes/`
- (Optional) Action items → task tracker
- (Optional) Calendar event → next meeting

## Rules

- **Traffic light is mandatory** — first section after the header, never skip it
- **Statuses come from the user** — never assign them yourself, always ask
- **Sequential numbering** of tasks across the entire document
- **Initiative numbering** — each initiative gets a sequential number (1, 2, 3...)
- **Do not infer content** — only record what the user explicitly stated
- **Completeness check** before generating: did all topics from the user's recap make it into the minutes?
- **Links in two places**: every reference link goes both in the traffic light "Materials" column AND in the discussion body for the relevant topic
