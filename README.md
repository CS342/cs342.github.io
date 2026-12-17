# CS 342 / MED 253: Building for Digital Health — course website

The public website for the Stanford Biodesign Digital Health course **CS 342 / MED 253: Building for
Digital Health**. It replaces the Notion course site: it explains the course, supports enrolled
students (syllabus, sessions, materials), and routes student applicants and project sponsors to the
right application form.

The site is a static [Astro](https://astro.build) build deployed to GitHub Pages. There is no server,
database, account system or form backend: applications are Google Forms or email, and course systems (Canvas
and so on) are linked.

> **Status: live.** `content/site.yaml` has `launchStatus: live`. Set it back to `review` to show a
> preview banner on every page and ask search engines not to index the site.

## Pages

| Page | Route |
| --- | --- |
| Home | `/` |
| Syllabus: *Course information* tab | `/syllabus/` |
| Syllabus: *Schedule* tab (list and calendar) | `/syllabus/?tab=schedule`, `/syllabus/?tab=schedule&view=calendar` |
| Old schedule links (forward to the Schedule tab) | `/sessions/`, `/sessions/?view=calendar` |
| Session detail | `/sessions/week-1/` … `/sessions/week-10/` |
| Faculty & Team | `/faculty/` |
| Past Projects | `/projects/` |
| Apply as a Student | `/apply/` |
| Propose a Project | `/sponsors/` |
| Academic Sponsors | `/sponsors/academic/` |
| Industry Sponsors | `/sponsors/industry/` |

## Run it locally

Requires Node.js 22.23 or newer.

```bash
npm install
```

```bash
npm run dev
```

The dev server prints its address (`http://localhost:4321/`).

```bash
npm test
```

`npm test` builds the site and runs the copy check. `npm run check:links` checks every internal link
and anchor and requests each external link once.

## Editing content

All content lives in `content/`. Layout lives in `src/`. To change a date, a person, a room, an
application status or a form link, edit one content file; every page that shows that fact updates.
Files are validated when the site builds, so a typo stops the build with a message that names the
file and the field instead of publishing a broken page.

| To change… | Edit |
| --- | --- |
| Quarter dates, meeting time, time zone, room, units, Canvas link, contacts | `content/offerings/winter-2027/offering.yaml` |
| A session's title, summary, agenda, speakers, materials, deliverables, status | `content/offerings/winter-2027/sessions.yaml` |
| Faculty and team (names, roles, titles, bios, photos, profile links) | `content/offerings/winter-2027/people.yaml` |
| Application status, form links, opening, closing and decision dates | `content/offerings/winter-2027/applications.yaml` |
| Syllabus sections and policies | `content/offerings/winter-2027/syllabus.yaml` |
| "How the course works", student application page, sponsor pages | `content/offerings/winter-2027/pages.yaml` |
| What a project proposal must include (shown on all three sponsor pages) | `content/offerings/winter-2027/pages.yaml` → `proposal` |
| Introduction, Goals of the Course, Topics Covered (preserved wording) | `content/offerings/winter-2027/course-copy.json` |
| Past Projects page (projects from earlier offerings, images in `public/images/projects/`) | `content/projects.yaml` |
| Review banner, footer affiliations, address, earlier offerings | `content/site.yaml` |

Each file starts with a comment that explains its fields.

**Workflow:** edit → preview (`npm run dev`) → course-team review of anything substantive → merge to
`main`, which publishes automatically.

### Status markers

Most records carry a `status`:

- `confirmed` — approved for this offering (green marker).
- `draft` — proposed, or carried forward from 2025–26 and not yet approved (amber marker).
- `pending` — not yet known; the page says "to be announced" (hollow marker).

A syllabus or page section that leaves out `status` and `statusNote` shows no marker. Use that for
copy the course team has approved for this offering.

Sessions keep the date status (`dateStatus`) apart from the content status (`contentStatus`), and
both are separate from the time-based state (upcoming / in session / completed), which the site works
out from the clock.

### Applications

Each of the three routes (student, academic, industry) has its own record in `applications.yaml` with
a status, a form link or a submission email address, opening and closing times, an optional decision
date (`notifyBy`) and a contact.

| Status | What visitors see |
| --- | --- |
| `not-announced` | "Details forthcoming"; no button |
| `opening-soon` | The opening date; no button |
| `open` | The deadline (when `closesAt` is set) and a button to the form, or an "Email your proposal" link when the route sets `submitEmail` |
| `closed` | The closed message; no button |

Two safeguards are built in: a route marked `open` with neither a `formUrl` nor a `submitEmail` is
shown as "details forthcoming", and an open route switches to closed by itself once `closesAt` has
passed. Use the form's **published respondent link**, never the editing link or the response sheet.

The student route is open with a Google Form. Admission codes are offered on a rolling basis, and
applications are due December 20, 2026 at 11:59 pm Pacific (`closesAt`; extended from December 10 on
2026-12-12). Its `headline` replaces
"Applications are open" at the top of the panel. The button is the link to the form; a `process`
sentence can also link to it with `{form}`.

`process` is one sentence or a list of sentences, each shown on its own line under the button.
`{deadline}` in a sentence is the route's own closing date and time. A route that states the
deadline this way does not also get the Deadline box above the button, so the student panel reads
"Admission codes will be offered on a rolling basis…" followed by "Applications are due …". Closing
the route on the site does not close the Google Form; close the form itself as well.

The academic and industry routes take proposals by email (`submitEmail`). To move a route to a form
later, add its `formUrl`; the form then replaces the email link. Their `closesAt` and `notifyBy`
dates are available in page text as `{deadline:academic}` and `{notifyBy:academic}` (likewise
`industry`), so a date is typed once.

### Dates and time-based states

Dates are stored once, as dates, in the course time zone (`America/Los_Angeles`). "Next session",
"In session now", "Completed" and the open/closed switch are re-evaluated in the visitor's browser on
every page load, so the site stays correct between deployments.

To see the site as it will look at another moment, add `?preview-date=` to any address:

```
/sessions/?preview-date=2027-02-03T16:00-08:00
```

A banner shows that a preview is active, and the date is carried along as you navigate.

### Preserved course copy

Three sections on Home are the course team's own wording and are published **exactly as written**:
the introduction beginning "As our world…", *Goals of the Course*, and *Topics Covered*. They are
stored in `course-copy.json` (text, emphasis, links, order) and rendered without any typographic
substitution. `npm run verify:copy` compares the built page with that file block by block and fails
on any difference; the deploy workflow runs it on every publish.

The text was captured from the Notion syllabus on 2026-11-12. The course team has edited *Topics
Covered* since then (see [Copy changes applied](#copy-changes-applied)), so `course-copy.json`, not
Notion, is now the reference. Re-running `scripts/snapshot-course-copy.mjs` would overwrite those
edits.

Do not edit `course-copy.json` to fix wording on your own. Record the suggestion (see below), get
course-team approval, then change the file and add the change to the list.

### Starting the next offering

Copy `content/offerings/winter-2027/` to a new folder (for example `winter-2028/`), update its files,
and set `currentOffering` in `content/site.yaml`. The previous year's content stays in the repository
under its own folder. Add the outgoing site to `archive` in `site.yaml` if it remains online.

The 2019–2022 sites are kept as static files in `public/2019/` … `public/2022/` and are copied
unchanged into the build, so they stay at `https://cs342.github.io/2019/` and so on. The old short
links `/enroll`, `/partner` and `/rfp` redirect to the matching pages (see `redirects` in
`astro.config.mjs`).

## Deployment

`.github/workflows/deploy.yml` builds and publishes on every push to `main`. In the repository's
**Settings → Pages**, set **Source** to **GitHub Actions** (once).

The workflow reads the site address from the Pages settings, so the same build serves
`https://cs342.github.io/` today and a custom domain later. To move to
`cs342.stanford.edu`, add the custom domain in Settings → Pages once domain ownership and DNS are
confirmed; no code change is needed.

## Design

The visual system follows the Stanford Biodesign Digital Health keynote deck and is written up in
[`DESIGN.md`](DESIGN.md), in the format used by
[awesome-design-md](https://github.com/voltagent/awesome-design-md). Read it before adding a page or
component.

## Before launch

The structure and components are complete. The items below are content decisions that the
specification leaves with the course team; each is shown on the site as draft or "to be announced"
until it is settled.

| Decision | Where it goes |
| --- | --- |
| Units, grading options, workload | `offering.yaml` → `units`; `syllabus.yaml` |
| **Grading model.** The Notion syllabus (10/10/30/20/30: attendance, participation, assignments, midterm, final) and the introductory lecture (10/15/30/45: attendance, participation, midterm, final) disagree. Neither is published; the syllabus says "to be announced". Approve one and add it. | `syllabus.yaml` → `assessment` |
| Project, team, assignment and handoff details | `syllabus.yaml` |
| Project coaches and teaching assistants; biographies, if wanted | `people.yaml`, `public/images/people/` |
| Session topics, guests, preparation, materials, deadlines | `sessions.yaml` |
| Academic proposals (open, by email, due December 16, 2026): eligible institutions | `applications.yaml` → `academic`; `pages.yaml` → `academic` |
| Industry proposals (open, by email, due December 16, 2026): agreement process | `applications.yaml` → `industry`; `pages.yaml` → `industry` |
| Office hours | `syllabus.yaml` → `contact` |
| Canvas link for Winter 2027 | `offering.yaml` → `canvasUrl` |
| Branding, institutional footer wording, domain | `site.yaml`; `public/images/` |
| Go live | `site.yaml` → `launchStatus: live` |

Deliberately **not** carried over from the 2025–26 pages: hosting-cost estimates, open/closed-source
provisions, the 2025–26 room, Zoom link and Canvas course, and the single legacy proposal form.

On 2026-11-17 the course team approved the Apply and sponsor page copy and six syllabus sections,
so those no longer carry status markers or "not yet published" notices.

On 2026-11-18 the course team set the classroom, CCSR 4205 (`offering.yaml` → `room`). The room
name links to the building on the Stanford campus map on Home and on every session page.

On 2026-12-14 the course team moved the classroom to STLC 115. The room name now links to the room's
Stanford 25Live details page.

On 2026-12-17 the course team removed the status markers and "not yet published" notices from the
weekly format, projects and deliverables sections of the syllabus, and the notice under Assessment.
Eligibility still says "to be confirmed" and Assessment still says "to be announced".

Before opening any application: publish the form, test a submission and its confirmation message with
test data, confirm who owns the responses, then set the route to `open`.

### Copy changes applied

Requested by the course team on 2026-11-14, all in *Topics Covered*:

- Opening paragraph: removed "This year marks a transformative shift: for the first time," so the
  second sentence begins "You'll learn to prototype…".
- "GitHub Copilot, Cursor, and Claude Code" → "GitHub Copilot, Codex, and Claude Code".
- "SpeziVibe" links to <https://spezivibe.com/>.
- *Why This Matters Now*: "By mastering vibe coding for digital health," → "At the end of this
  course,"; "real users" → "users"; "deploy solutions that make a difference" → "deploy clinical
  solutions".
- Removed the closing line "Let's build the future of medicine, one vibe at a time."
- Removed the section *Instant Preview and Cross-Platform Deployment* (heading and three
  paragraphs).

Requested by the course team on 2026-11-16, all in *Topics Covered*:

- Opening paragraph: "where we're pioneering the future of digital health development through vibe
  coding" → "where we combine the principles of the Biodesign process, digital health, and clinical
  informatics in an exciting hands-on course".
- *The Vibe Coding Revolution*: removed the first sentence ("Digital health innovation shouldn't
  take months - it should take hours.") and the last ("This isn't about replacing traditional
  software engineering - it's about amplifying your ability to innovate.").
- The SpeziVibe paragraph now begins "In addition to native mobile app development,".
- "Paths offer opportunity to integrate with open-source EHR systems (MedPlum) or Google Cloud…" →
  "Students will learn how to integrate with open-source EHR software and Stanford’s Google Cloud
  Platform to support HIPAA-compliant design."

Requested by the course team on 2026-11-17:

- *Why This Matters Now*: "regulatory standards healthcare demands" → "regulatory standards required
  in healthcare".
- *Goals of the Course*, third goal: "accelarate" → "accelerate".

### Suggested copy changes (not applied)

Apart from the changes above, the preserved sections are published as written in Notion. These are
suggestions for the course team, recorded here rather than applied:

- *Goals of the Course*, third goal: the item has no closing period, unlike the other two.
- *Topics Covered*: "SpeziVibe, our new cross-platform built for AI-assisted development" appears to
  be missing a noun after "cross-platform" (framework? template?).
- The heading *Goals of the Course* is bold in the source and *Topics Covered* is not; both are
  preserved as found.

### After launch (optional in the specification)

Calendar download (.ics), a syllabus PDF, a project showcase, prior-year archive pages, and search.

## Project layout

```
content/                 everything an editor changes
  site.yaml
  offerings/winter-2027/
src/
  lib/                   content loading and validation, dates, time-based states
  components/            bands, page header, tags, panels, session list and calendar
  layouts/Base.astro     page shell, metadata, header and footer
  pages/                 one file per route
  scripts/live.ts        re-evaluates time-based states in the browser
  styles/global.css      design tokens and components
scripts/                 copy check, link check, Notion snapshot
public/                  images, favicon
DESIGN.md                the design system
```

## Sources

- Specification: "CS 342 / MED 253: Building for Digital Health — Website content outline and
  implementation specification, Winter 2027".
- Course copy and legacy policies: the
  [2025–26 Notion syllabus](https://stanfordbdhg.notion.site/CS342-MED253-Building-for-Digital-Health-ea1a66dfc9b44c90b6908de0d083d4e1).
- Sponsor principles: the 2025–26 request for proposals and partner pages.
- Visual language: Stanford Biodesign Digital Health keynote deck, March 2025.
