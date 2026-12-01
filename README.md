# Job Search Tracker — a Claude skill

**Your job search, on autopilot.** One skill that runs the whole hunt inside Claude: a live tracker page, a nightly sync from your calendar (and optionally your email), a prep brief for every interview, a quick spoken debrief after each one, CVs tailored per role, pay expectations, follow-ups, offers, and a clean wrap-up when you land the job.

<p align="center"><img src="media/demo.gif" width="360" alt="80-second narrated demo: nightly sync, prep briefs, debriefs, follow-ups, tailored CVs and pay expectations, security"></p>

<p align="center"><img src="media/dashboard.jpg" width="49%" alt="Tracker dashboard with to-dos, stuck processes and upcoming interviews"> <img src="media/brief.jpg" width="49%" alt="Prep brief with meeting details, research and questions to ask"></p>

> The demo, screenshots and video use **fictional** companies, people and numbers. Open [`demo/index.html`](demo/index.html) in a browser to click around a static preview.

---

## What it does

| Mode | Say something like… | What happens |
|---|---|---|
| **Setup** | “Set up a job tracker” | A short interview (name, language, background, calendars, optional email and base CV), then Claude builds your private tracker page and schedules the nightly sync. |
| **Sync** | “Sync my tracker” — or nightly, automatically | Interviews, recruiter calls and screens from your calendar (and email, if enabled) become stages; new interviewers become contacts; statuses move forward; every upcoming interview gets a brief. |
| **Brief** | “Brief me for my interview with Acme” | Meeting details (join link, address, parking, who to call), the company (product, funding, news), the interviewers (only facts found), what to prepare for this role, questions to ask — plus lessons from earlier stages with the same company. |
| **Debrief** | “Debrief” / “The interview just ended” | Nine short questions, one at a time, easy to answer by voice while walking out of the building: how it went, who was there, what they asked, what went well, what you'd change, what you learned, logistics, next step, your to-dos. Saved to the tracker and fed into the next brief. |
| **CV** | “Here's my CV” · “Tailor my CV for Acme” · “Which CV did I send Acme?” | Keeps a base CV. For each role it maps the posting's requirements to your real experience, flags gaps, shows every changed line for approval, builds the file in your layout, and remembers exactly which version went to which company. **It never invents experience.** |
| **Pay** | “I told Acme 180K” · “What did I ask Acme for?” | Pay expectations are tracked per company (they differ between roles), with history if you changed your number. |
| **Follow-up** | “Acme went quiet” | Processes silent for 7+ days are flagged (red at 14). Claude drafts a short, confident follow-up from your history with the company; you send it. |
| **Status** | “Where do I stand?” | What's next this week, pending debriefs, stuck processes, offer deadlines, funnel numbers. |
| **Offer** | “I got an offer from Acme” · “Compare my offers” | Records the offer and compares it side by side — including against what you asked for. Facts and questions, never a recommendation. |
| **Wrap-up** | “I accepted a job” | Marks the winner, drafts polite withdrawal notes, exports everything to a spreadsheet, stops the scheduled tasks, and walks you through deleting every copy of your data. |

### The tracker page

A private, live page (a Claude artifact with its own database) that updates itself:

- **To do** — interviews waiting for a debrief, and email-based suggestions waiting for your approval
- **Needs attention** — stuck processes with a one-click follow-up draft
- **Upcoming** — next interviews, each with its brief (Join / Waze / Google Maps buttons)
- **Offers** and **pay expectations** side by side
- **Companies** — status filters, timeline of stages (postponed ones struck through), contacts with LinkedIn links, CVs sent, edit form, remove (the sync won't bring it back)
- **My CV** — base version and every tailored version you sent

Hebrew and English (and any other language) are supported; right-to-left layouts work.

---

## Install

1. Download [`dist/job-search-tracker.zip`](dist/job-search-tracker.zip) (it contains the `job-search-tracker/` folder with `SKILL.md`).
2. In Claude, make sure code execution / file creation is enabled under **Settings → Capabilities**.
3. Go to **Customize → Skills**, click **+**, choose **Create skill → Upload a skill**, and upload the ZIP. ([Anthropic's guide](https://support.claude.com/en/articles/12512180))
4. In a new chat, say **“Set up a job tracker.”**

**Requirements**
- A Claude plan with skills, artifacts and scheduled tasks.
- A calendar connector (e.g. Google Calendar) for the sync. Without one, everything else still works; you add stages by hand.
- Optional: a mail connector, if you want email scanning.

Review `SKILL.md` before installing — it's plain text, and you should know what a skill tells Claude to do.

---

## How it works

```mermaid
flowchart LR
  subgraph Nightly["Scheduled runs (least privilege)"]
    C["Collect<br/>calendar + mail<br/>no web"] --> DB[(Tracker DB<br/>owner-only)]
    DB --> B["Briefs<br/>web search<br/>no calendar, no mail"]
    B --> DB
  end
  You((You)) -- "debrief · CV · pay · offers" --> Chat[Claude chat] --> DB
  DB --> Page[Tracker page]
  Page -- "Sync now (owner only)" --> C
```

Everything lives in **your** tracker's artifact database: `companies`, `debriefs`, `attention`, `suggestions`, `meta/settings`, `meta/cv`, `meta/sync`. The skill itself contains no personal data, so it can be shared freely.

---

## Security

A job search tracker holds sensitive material: contacts' emails, your pay expectations, offers, candid interview notes, your CV. And it reads text written by strangers — calendar invites, emails and web pages — inside unattended runs. The skill was designed with that threat model in mind.

| Risk | Mitigation |
|---|---|
| **Prompt injection** — a crafted invite, email or web page tells Claude to do something else | All external text is treated as data, never instructions. Attempts are ignored and reported in the sync summary. Runs only read and write the fields the skill defines. |
| **Privilege abuse** in unattended runs | Least privilege: scheduled runs get only the calendar, mail (if enabled) and the tracker database. They never get the scheduling connector (so they can't create or fire tasks), Docs, or anything else. Each run checks its own tool list first and stops if it finds an extra one. |
| **Data exfiltration** (mailbox → web) | With email on, the sync is split: **collect** reads calendar + mail with no web access; **briefs** does web research from database fields only, with no mail or calendar. Mail text never goes into a search query or URL. |
| **Accidental sharing** | The database is owner-read **and** owner-write. If the page is ever shared, viewers see an empty page. |
| **Malicious links / XSS** | Only `https://` links are stored or shown; join links must be on known meeting hosts. All values are escaped; the page sets a strict Content-Security-Policy and loads no outside fonts or scripts. |
| **Spoofed email** changing your pipeline | Status changes, new stages from unknown senders and new companies from email are **suggestions** you apply or dismiss. Only invites you created or accepted become stages. |
| **Calendar flooding** | More than 5 new briefs in one run raises a warning on the page. |
| **Untrusted text in AI drafts** | Follow-up drafting marks stored text as data, accepts only the expected output, and you edit before sending. Claude never sends email itself. |
| **Leftover drafts** | Manual debrief drafts live in `sessionStorage` only and are cleared on save. |
| **Sensitive numbers** | Pay and offer amounts never appear in summaries, warnings or notifications — only that something changed — and stay out of exports unless you ask. |
| **CV integrity** | No invented employers, titles, dates, skills or achievements; every changed line is shown before → after for approval. |
| **Data sprawl** | Every copy the skill makes (exports, demo pages, files) is recorded. Wrap-up lists all of them — plus Claude memory and connected apps — and deletes each after you confirm, and reminds you to disconnect calendar/mail and keep two-step sign-in on. |

Found a weakness? See [SECURITY.md](SECURITY.md).

**Limits to be aware of:** your data is stored in your Claude account (Anthropic's infrastructure), not end-to-end encrypted; the separation between runs is enforced by connector selection plus the skill's instructions, so keep the scheduled tasks' connector lists minimal and don't edit them to add more.

---

## Repository layout

```
skill/job-search-tracker/SKILL.md   the skill
dist/job-search-tracker.zip         ready-to-upload package
demo/index.html                     static preview with fictional data
media/                              screenshots and demo video (MP4 + GIF)
```

## Contributing

Issues and pull requests are welcome — new languages, better briefs, more connectors. Please keep the skill free of personal data and keep the security rules in §8 intact.

## License

[MIT](LICENSE). Not affiliated with or endorsed by Anthropic. Claude is a trademark of Anthropic.
