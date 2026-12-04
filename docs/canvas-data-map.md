# Where agenda data lives in Canvas

Scanned 2026-09-25 against `ltuedu.instructure.com`, courses 613 (Z7005E Programvaruteknik) and
614 (Z0025E Computer Networks), with a student token. Counts are from that scan.

## Hierarchy

```
Course (613 / 614)
├─ Syllabus tab                      prose, no dates
├─ Front page / "Schema" page        the ONLY place with session times (lectures, workshops, lab slots)
├─ Modules            613: 8   614: 13
│   ├─ SubHeader      grouping label only ("Lectures", "Module Quiz", "Lab 3 - PTSkills 6 - 7")
│   ├─ Page           lecture pages, instructions, overviews
│   ├─ Discussion     self-paced lecture videos and Q&A (613: 41, 614: 13), never dated
│   ├─ Assignment     613: 11, 614: 16  <- the only objects that carry due dates
│   └─ ExternalUrl    Zoom rooms, the Google Docs lab signup sheet
├─ Announcements      614: 2 ("Welcome to Week N", carries that week's plan). 613: none
├─ Files              613: 261, 614: blocked (403)
└─ Calendar events    NONE in either course (confirmed 0 via /calendar_events)
```

## What carries a date

| Kind | Where | Count | Notes |
|---|---|---|---|
| Lab and portfolio deadlines | Assignment `due_at` | 613: 8, 614: 6 | `online_upload` |
| Quizzes and midterms | Assignment `due_at`, `external_tool` | 614: 10 | 8 module quizzes all close 2 Dec, 2 midterms |
| Ungraded practice quizzes | Assignment, no `due_at` | 613: 3 | pattern quizzes 3.6.1 to 3.6.3 |
| Weekly plan changes | Announcement `posted_at` | 614 only | e.g. "week 2 is self-paced, no lectures" |
| Lecture / workshop / lab session times | Page prose | - | 613 "Schema" page; 614 announcements and lecture pages |
| Module release | Module `unlock_at` | 614 only | all set to mid-September, so not a real schedule |

**The gap:** no session times are machine-readable. Canvas holds no calendar events for either course,
so the timetable can only be read by a human from the Schema page and announcements. Deadlines, by
contrast, are fully machine-readable.

## How things link together

- **One call spans both courses:** `GET /planner/items?start_date=&end_date=` returns assignments and
  announcements from every enrolled course in one date-sorted list, each with `context_name`,
  `html_url`, `plannable_type` and points. 26 items for this term. This is the single feed a merged
  view should be built on.
- **Module item to content:** each module item has `type`, `content_id` and two links: `html_url`
  (the item inside its module, keeps the surrounding context) and `url` (the API object). An
  assignment's `id` equals the `content_id` of its module item, which is how a deadline is tied back
  to the material around it.
- **SubHeaders give a deadline its neighbours:** in 614 Module 9, each `Lab N - ...` subheader is
  followed by that lab's submit assignment, so the subheader names what the deadline is about.
- **Numbering is the real cross-reference:** `module.section.item` (`9.4`, `3.5.4`, `1.8`). Lab
  instructions `9.1` and signup sheet `9.2` belong to submissions `9.4` to `9.10`. Sorting by this
  number reconstructs the intended order inside a course.
- **Completion state:** 614 module items carry `completion_requirement` (`must_view`, `must_submit`)
  with a per-student `completed` flag, so Canvas already knows which material you have opened.
- **The Schema page links out:** 74 links, mostly to `/courses/613/modules/<id>`, so each week in the
  prose schedule points at the module it covers. No tables, only lists, so parsing it is text work.

## Consequences for this project

1. Deadlines should be generated from Canvas, never typed. They are complete and exact there.
2. Session times must stay hand-written in `ltu-study-tracker.html`, because Canvas has none.
3. A merged cross-course view is one `planner/items` call plus the module context looked up per
   assignment.
4. 614 announcements are worth surfacing: they change the week's plan.

## Rescan 2026-09-25: calendar feeds and the work inside nested pages

### Calendar feeds add nothing
- The personal iCal feed (`/users/self/profile` → `calendar.ics`) holds 24 events: 22 assignment
  deadlines from the two courses and 2 unrelated. No lectures, workshops or lab sessions.
- `GET /calendar_events` for the user context and for both courses: 0 events. `type=assignment`
  gives the same 27 deadlines the assignments endpoint gives.
- So the feed is exactly the assignments list in another format. The timetable exists only in prose.
- `npm run check` (and `npm run calendar` alone) now repeats the `type=event` query for both courses
  and the user context, and lists any event it finds, since an event there would be a session the
  prose does not mention. Events are printed, never stored in the inventory.

### Where the prose timetable is, and how parseable it is
- **613 "Schema" page:** 42 dated list items. Sessions read `HH:MM - HH:MM: Del X.Y – Föreläsning N
  i Zoom (link)`, deadlines read `Vecka W D/M (HH:MM) - [Grupp] X.Y Laboration N`. The `Del X.Y`
  reference is the module item number, so each session can be tied to its page. Some sessions carry
  preparation: `(att ha tittat på innan: Modul 2.3)`.
- **614 Homepage:** session dates and times in prose (17 Sept 14:30, 28 Sept 09:00, ...), plus the
  weekly announcements ("week 2 is self-paced, no lectures").

### The buried work, by course
Each module item has `html_url`, so every entry below can be linked directly.

**613 Z7005E** (no completion rules, Canvas does not track what you have done)
- Module 0, workplace wellbeing: 55 items, 11 workbook exercises ("Do Exercise N in your
  workbook"), about 25 short videos, 30 discussion prompts. Course says "when you have time".
- 18 Zoom lecture pages (`X.Y Zoom 🖥️ (Föreläsning N)`): recording plus slides (PPTX and PDF).
- 6 workshops with instructions to read before the session (Workshop 1: 282 words, Workshop 2: 677
  words and 6 files, Workshop 6: 565 words).
- Self-paced Software architecture block (3.4 to 3.6, 4.2): 24 pages of 200 to 660 words, one video
  each, 2 exercise pages with solution pages, 3 ungraded pattern quizzes, 5 reflection discussions.
- Labs: 350 to 1,400 words each. Lab 1 states "Tidsåtgång: ~8 timmar". No other estimates.

**614 Z0025E** (every item has a completion rule, so the API reports done or not, for the token's owner)
- Per module, 8 times: overview page (~1,000 words) → 1 or 2 lecture pages (2,000 to 3,000 words,
  1 to 4 videos, 50 to 110 embedded knowledge-check questions each) → 1 self-paced lecture as a
  discussion that requires a post (`must_contribute`) → module quiz → end page.
- Pre-knowledge: 7 polls, `[2min]` each, `must_contribute`.
- Labs: each has three activities (lab sheet from attached files, report upload, Zoom presentation),
  5 to 10 attached files each, 350 to 950 words of instructions.
- Midterms: instructions page plus study guide references.

### Completion tracking
614 rules per item: `must_view`, `must_mark_done`, `must_contribute`, `must_submit`, each with a
`completed` flag for the calling user. Read via `/courses/614/modules?include[]=items`. 613 has none.
This state belongs to the token's owner only, so a shared page cannot show it for other viewers.

## Relations: from any page to the assessment it counts for (2026-09-30)

The question: standing on an exam or hand-in, reach every page it tests; standing on a page,
reach every assessment it counts for. What the data gave before this scan, and what was added.

| Relation | Source | From Canvas? | Walkable on the map? |
|---|---|---|---|
| course > module > heading > item | modules and SubHeaders | yes | yes |
| deadline > its module item | `assignmentId` on the item | yes | yes |
| session > the page it teaches | `ref` in `plan.mjs` | no | yes |
| session < pages to watch first | `prep` in `plan.mjs` (Workshops 3 and 4 only) | no | yes, dashed |
| task > the deadline it feeds | `TASK_FOR` | no | yes |
| **assessment < the material it tests** | rule plus `NEEDS_LP2`, added now | partly | yes, dotted red |
| session `also` pages, study week > items | `plan.mjs` | no | no, detail text only |

Before: every edge pointed from an event to one page. Nothing pointed from an assessment to what
it tests. Midterm 1 reached exactly one node; "covers modules 1 to 4" lived in a `why` string.
The Z7005E home exam (assignment 3024, "6.2 Hemtentamen") sits in no Canvas module at all
(`moduleItemUrl: null`), so it had no node and could reach nothing.

### What page bodies can and cannot give
Fetched read-only on 2026-09-30 to see whether links inside pages could produce edges for free:
- 614 pages link almost only to the Q&A forum (discussion 3985). The Midterm instruction pages
  state coverage in prose: "Reviewed the Module 1–4 Study Guides", "Module 5–8". End-of-module
  pages carry "Next Module" and a key-concept list, no links.
- The 613 Schema page is the one rich linker: 7 module, 26 page, 19 assignment links, plus
  "att ha tittat på innan" (watch before). All of it is already transcribed into `plan.mjs`.
So body links are not a source. The sync tool still discards bodies after counting words.

### The rule, and where it is
`needsOf` in `src/template.html`. For a dated assessment: the other items under its own heading;
when it sits alone under its heading (every 614 quiz has its own "Module Quiz" SubHeader), the
items before it in the module, minus those under a heading that holds another assessment (Lab 3's
subnet page 9.7 is not Lab 4's). Then the `needs` refs from the plan. Hand-ins, exams and links
are never material. That rule alone gets all 8 module quizzes, 613 Labs 1 to 4 (their sections),
Lab 5 (5.1) and 614 Lab 3 (9.7) right. Hand-written on top (`NEEDS_LP2`): midterm ranges, Lab 3's
IP lectures 4.2 and 4.3, the home exam's videos 5.3 and 5.4 (the Schema: "innan du börjar med
tentan"). What else the home exam and the oral tests is not stated in Canvas; unverified.

An assignment in no module becomes a synthetic item in `canvas-sync.mjs`: placed in the module
whose items share its top number (6.2 goes to Modul 6), id `a<assignmentId>`, `unlisted: true`,
no `moduleItemUrl` on the assignment. Only the refs apply to it, never the rule, since its
position among the items is by number, not by the teacher's hand.

Not done, on purpose: MUST does not travel along `needs` (the oral exam would make all of Z7005E
MUST); ungraded practice quizzes (no due date) get no rule; weeks are not nodes.

### Fixed on the way
A folded page's ring tie fell back to the course centre: `buildForceGraph` read `parent`, which the
layout walk only sets on nodes it visited. `visibleHost` now finds the deepest open ancestor by
path, so a deadline inside a closed module ties to that module, and a selected event whose page
is folded walks its chain from the module.

## Map layout notes (2026-09-30)

Measured in the Map tab with everything shown (282 inner nodes, 71 events), after a full settle,
counting crossings among tree edges and visible event ties:

| Force setting | Crossings | Mean item-to-module distance |
|---|---|---|
| strong radial layering (modules inside, items at the edge) | 1169 | 193 px |
| tight layering | 901 | 143 px |
| gentle layering, stiff short springs (in use) | 850 | 126 px |
| no layering | 789 | 125 px |

Radial layering does not cut crossings: they are mostly Z7005E lines crossing Z0025E lines,
because the two courses run in parallel and interleave around the ring. What would cut them: the
course filter, or one radial band per course. Also measured: event-to-page alignment went from
126° mean (worse than random) to 23° once the ring pills stopped repelling the material and the
event springs were strengthened; layering then held it at 19°.

## Deep scan 2026-10-02

Per-course catalogues of every dated, booked or "do this before" thing, and the Canvas completion
signals: `docs/scan/z7005e.md`, `docs/scan/z0025e.md`, `docs/scan/completion.md`. Scripts in
`tools/scan/`. The glossary for the hosted app design is `CONTEXT.md`.

## Course 622, Z0026E Computer and Network Security (scanned 2026-11-23)

Read with `node tools/scan/dump-course.mjs 622 <dir>`, student token, read-only. Canvas names it
"Lp3 V27", but the first lecture is on 23 Nov 2026 and the last lab on 5 Feb 2027, so the page lists
it in both LP2 and LP3 (`docs/maintaining.md`, Adding a study period).

- **Sessions:** the Homepage's "Important dates" table (front page), a real HTML table:
  Date | Time | Activity | Location. It names every lecture by number and title, so no session is
  `expected`. Lecture 4 is marked "Self-paced" with no time. Lectures in the Lecture Zoom room, lab
  presentations in a separate Lab Zoom room (the session's `zoom` in the plan).
- **Quizzes are classic Canvas quizzes:** module items of type `Quiz` whose `content_id` is the quiz
  id. The assignment carries `quiz_id`, which is how the sync ties the two. `GET /courses/622/quizzes`
  answers 404 for a student. Module 4 has two quizzes under one heading, both numbered 4.4 and both
  titled "Module 4 Quiz 1: ..."; the Homepage calls the four quizzes Quiz 1 to 4.
- **Repeat listings:** every lab sits in its subject module and again in "Module 5: Labs"; every
  quiz again in "Module 6: Quizzes". The sync keeps the first listing only and drops a module left
  empty, so Module 6 is not in the inventory.
- **Undated assignments in no module:** placeholders (`Assignment "title"`, numbered 1.8, 1.13,
  3.6) and gradebook columns ("ALL LABS DONE", "Quiz Total"). They stay in the assignment list but
  are not placed into the module tree.
- **Shared numbers:** 1.1 is both "Module 1 Overview" and "Lecture 1"; refs name Lecture 1 by title.
- **Completion:** every item has a rule (`must_view`, `must_submit`), like 614.
- **Groups:** ten Canvas groups "Lab Groups 1" to "Lab Groups 10", empty on the day of the scan.
  Files and group categories answer 403.
- **Lab sign-up sheet:** a Google Doc (module item 20558). Headings read
  `1. Lab 1 (Cryptography - Symmetric Key Crypto) 2026-12-14; 13.00-15.00`, slots read
  `16 - 30 minutes` with no clock time, six 15-minute slots per session from 13:00. The app's
  reader (`app/src/lib/signup-sheet.ts`) takes both this layout and Z0025E's.
- **Grade limits disagree by one point:** the Syllabus gives 100 to 120 quiz points for a 5, the
  "Assessments and examination" page 101 to 120 (and 80 to 100 for a 4). Not tied to a date, so
  it is in the course's rules rather than in `DISAGREEMENTS`.

## Course 633, Z0027E Programvaruprojekt (scanned 2026-12-04)

Read with `node tools/scan/dump-course.mjs 633 <dir>`, student token, read-only. Canvas names it
"Lp3 V27", but it runs from 4 Dec 2026 to 19 Feb 2027, so the page lists it in both LP2 and LP3.
LP3 was widened for it: from 4 Jan (the log due on 8 Jan) to 21 Feb (the final seminar).

- **A project course:** no lectures, no quizzes, no exam, graded U or G. Four modules, nine pages
  in all, written on 3 Dec. Nothing is numbered, so refs name the pages by title (`"#Slutseminarium"`).
- **Sessions:** only two have a time, both in the "Kursen på en skärm" table of the front page
  ("Start här"): the course start on 8 Dec, 10:15 to 11:45, and the final seminar on 19 Feb, 13:00
  to 16:00, in one Zoom room. The weekly supervisor meeting is mandatory but each group books its
  own, so Canvas has no time for it: it is a rule, a rhythm line and a task, not a session.
- **Assignments:** nine, all group hand-ins, pass or fail, 0 points: "Önskelista" (10 Dec, a text
  entry ranking the six projects) and "Aktivitetslogg 1" to "8" (Fridays 23:59, 11 Dec to 12 Feb,
  none on 25 Dec or 1 Jan). Each log locks on the Monday after, 23:59: that is the late hand-in.
- **Not in Canvas as assignments:** the three group submissions the syllabus asks for (review,
  planning, result). They go to the supervisor, in the form and at the time the supervisor decides.
- **Dates without an assignment:** groups formed by 9 Dec 23:59; projects assigned by 11 Dec (an
  aim, not a promise). Both are tasks in the plan.
- **Still empty on the day of the scan:** the six projects (titles, descriptions), the supervisors
  and their addresses, and the table of which group has which project, all on the page
  "Projektgrupper". The order of the groups at the final seminar "comes later". Scan again after
  the course start on 8 Dec and after 11 Dec.
- **Groups:** six Canvas groups "Project Groups 1" to "6" (the pages call them "Project group 1-6"),
  4 to 5 members each; the syllabus allows 3 to 5. Group categories answer 403.
- **Files:** the activity log template as `aktivitetslogg-mall.docx` (file 42379, a module item) and
  `.pdf` (42380, linked from "Projektarbete: översikt"). The files list is open to students here.
- **Completion:** no item has a completion rule, unlike 614 and 622.
- **Teacher:** Ulf Bodin, course coordinator and examiner ("Lärare och hjälp"). No calendar events,
  no discussions, an empty syllabus body, one announcement (3 Dec).
