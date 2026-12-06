# Frame Checklist (Austruss LGS bay)

Single-file HTML tablet app for the Austruss LGS (light gauge steel) bay. It
runs on Samsung tablets in Chrome, installed via Add to Home Screen so it's
full-screen with no address bar. No build step, no framework, no bundler: the
app is `index.html` with its CSS and JS inline, edited in place and served
as-is by GitHub Pages from `main` (root folder) at
**https://austrussappsorg.github.io/frame-ticker/** (confirmed Dec 2026,
after the repo moved from natnewcombe to AustrussAppsORG; tablets installed
from the old address need re-adding from this one, with the Worker URL and
APP_KEY entered again). **`index.html` on `main` is the only source of
truth**; ignore copies from anywhere else.

The operator opens a job, ticks off frames from the FRAMECAD detailer report
as they're built, taps 📄 to see a frame's production drawing, and hits Save
Progress to put a marked-up report back on the Smartsheet row.

Users are production staff, not developers. Explain changes in plain steps,
ask before big decisions, and get approval before creating new files.

## Sibling app: Structural-Checklist

`natnewcombe/Structural-Checklist` (`structural-checklist.html`) is the
structural steel bay's app. The two were built together and share the design
system, the Smartsheet proxy plumbing (the Cloudflare Worker,
`smartsheet-proxy-worker.js`, lives in that repo) and the pinch/pan/swipe
gesture code. **They are separate files on purpose: never merge them.**

Changes are ported between them by reading the other repo's pull requests
directly, e.g. "port Structural-Checklist PR #2". Read that repo's `CLAUDE.md`
too; its hard-won constraints apply here. Port the idea, not the letter: the
structural app counts quantities per page and parses cut length sheets, which
this app doesn't. Don't port:

- hiding `Detailer - Report` attachments (this app works *from* the report);
- structural mark formats (`P102-106`, `B9215(RHS)`, `RHS-…X…X…_BP`), Job
  Info File routing, or the slash marks on cut lists.

The structural app is the newer one; where they differ in shared plumbing,
look there first for the fix.

## Hard-won constraints. Do not rediscover these.

- **Smartsheet sends no CORS headers.** The browser can never call
  `api.smartsheet.com` directly. Everything goes through the Cloudflare Worker,
  which holds the Smartsheet token as a secret. A separate `APP_KEY` guards the
  Worker, so leaking its URL alone doesn't hand out Smartsheet access.
- **Attachment uploads are raw bytes** with exact `Content-Type`,
  `Content-Length` and `Content-Disposition` headers. Not multipart, not JSON,
  not base64. The Worker sets these; don't reshape the body.
- **Attachment downloads go through the Worker's `/download`**, which resolves
  the pre-signed URL and fetches the bytes in the same request. That URL
  expires in 60 seconds and the client must never see it. Don't send an
  Authorization header when fetching a pre-signed URL; it can break it.
- **Re-resolve an attachment's live ID immediately before writing to it.** A
  version bump changes the ID, so one fetched earlier is already stale. See
  `resolveLiveAttachment`.
- **Read cell `value`, not `displayValue`**, except contact-list columns
  (Designer), where `displayValue` is the person's name and `value` their email.
- **Match Smartsheet columns by title, never by hardcoded column ID.**
- **Supabase does send proper CORS headers**, so session logging and issue
  notes go direct from the browser. Only Smartsheet needs the Worker.
- **Never use localStorage as the source of truth for anything that matters.**
  It holds connection details, per-job ticks and the active session only.
  Real state goes to Smartsheet or Supabase.
- Smartsheet's API caps uploads at 30MB (`CONFIG.UPLOAD_CAP_BYTES`).

## Smartsheet specifics

- The job list has three buttons (`JOB_LISTS`), all over the Work Order sheet
  `8417646009601924`, only rows whose Work Order Type is `FRAMECAD`:
  - **Scheduled** (default): `FRAMECAD - Work Orders Schedule`, ID
    `7888733526249348` (`CONFIG.REPORT_ID`), minus rows marked Complete, in
    the report's own row order.
  - **Not completed** / **Completed**: the **Work Order sheet itself**
    (`CONFIG.WORK_ORDER_SHEET_ID`), split on Complete, newest work order
    first. The bay asked for the sheet, not the `FRAMECAD - Work Orders`
    report. The sheet is ~2,000 rows by 148 columns, so `getSheetData` looks
    the needed columns up by title (`JOB_COLUMNS`) and downloads only those.
    Fetched once for both buttons. Jobs moved to the Work Order Archive sheet
    don't show.
  Reports and sheets come a page at a time; both fetchers keep going until
  `totalRowCount`. A sheet's cells use `columnId`, a report's
  `virtualColumnId`, and sheet rows don't carry `sheetId`. Job search matches work order number and zone/project only
  (the bay's choice), every word in any order.
- Columns read, by title: Primary, Work Order Type, Project & Zone Number,
  Complete, Scheduled Start Date, Scheduled End Date, Work Record URL,
  F_Profile (the leading number is shown as the gauge chip), Designer,
  Scheduled Machine (a picklist: Red 90, Blue 90, Green 90, Green 150, Red 150,
  Red 75, Green 75; shown as a chip with a dot in the machine's colour on the
  job card and in the open job's header, "No machine" when blank). It's in
  both the sheet and the Schedule report. As of Nov 2026 it was blank on
  every open FRAMECAD job, so expect "No machine" until scheduling fills it.
- Attachments: PDFs only, minus the app's own `IN PROGRESS:` uploads and
  `CONFIG.EXCLUDED_ATTACHMENT_RE`: Smartsheet's generated `Cover Page…`,
  `Pack Label…` and `Mapping for Work Order Weld Label.pdf`, which must
  **never** be offered, pack lists (to be used later) and Pack Helper sheets
  (the Frame Pack Sorter's input). With those gone a typical row is just
  report + drawings, or the report alone.
- `guessJobFiles` tells them apart by what the names say: a report says
  "Report" or "Detailer" (`CONFIG.REPORT_NAME_RE`), drawings say "Drawing",
  "Production" or carry a 2xx register number (`24400-LGS-3-200`; the
  report's own is 6xx) (`CONFIG.DRAWINGS_NAME_RE`). A name counts only if it
  says one and not the other, and only if one file says it; with just two
  files, naming one settles the other (`75 Trusses_C0S.pdf` beside
  `22095-LGS-44-220 … Trusses.pdf`). When both are settled the job opens
  straight away; otherwise the operator picks. Checked against 16 real jobs
  (Nov 2026), all right. The old rule ("starts with a number and an
  underscore") matched W-14457's `75_Roof Panels_Drawings.pdf`, listed first,
  and opened the drawings as the report.

## Supabase

Project is shared with the structural app; tables are separate.

| Table | Used by |
|---|---|
| `session_log`, `frame_issues` | This app. |
| `session_activity` | This app: Start Job / Save Progress events for the live "In progress" token. |
| `ss_session_log`, `ss_issues` | Structural app. Leave alone. |
| `sessions` | Austruss Frame Pack Sorter's saved pack plans. **Read only here**; never write it. Its RLS (the sorter's own) lets the public key update and delete too. |

**Pack order** (`getPackPlan`, `packOrder`): when the Pack Sorter has a plan
for the job, a Report order / Pack order toggle shows above the frame list
(report order is the default; the choice is remembered per tablet in
`fc_list_order`). The plan is the newest `sessions` row whose `job_wo` is the
work order, or, since some saves have no work order (W-14394), whose
`job_num` / `job_title` / `job_sub` equal the report header's job number,
title and section. `content.packs` is in pack order, each a `base` plus
`layers[].frames[]`, listed base first (the bay's choice). A pack's `skipped`
is the sorter's working list, not part of the pack; ignore it. The list
runs (the bay's choice, as the sorter's own page puts welds and oversized
before the packs): **Weld frames** first, every frame the report marks WELD
(`(WELD)`, `- WELD`) or in the sorter's `weld` list, including welds the
sorter put in a pack (the row says "Pack 10 · Base" and the pack's picture
still draws it); then **Not in a pack** (`unpacked` / `oversized`); then the
packs; then report frames missing from the plan, "Not in the pack plan". Names match on the frame name the report parser
keeps (spacing and case in the sorter's names drift). Pack numbers stay the
sorter's own. Its source is `AustrussAppsORG/Frame-Pack-Sorter`, and the
site that lists saved plans is `AustrussAppsORG/Pack-Helper-Database`.

Under each pack heading `sorterPackPictures` draws the pack **the way the
Pack Sorter's website does** (the bay asked for the same pictures): its Top
view and End view (`sorterTopView` / `sorterEndView`), ported close to line
for line from the sorter's `renderVis2D` / `renderVis3D`, same sizes and
colours, on its `#f5f5f3` background. Side by side when there's room,
stacked on a tablet held upright (side by side at that width the names are
unreadable). Our only additions: ticked frames get a dark green outline and
a ✓ in both views (a stacked band or a multi-frame end-view bar only once all
its frames are done), and frames in the plan but not the report are faded.
`packOrder` keeps the sorter's own saved pack as `src` and maps each of its
frame entries to a report key in `keyOf`. The sorter's interactive 3D view
(three.js, WebGL) isn't ported. If Erich changes his drawings, port the
change from `AustrussAppsORG/Frame-Pack-Sorter` the same way.

RLS restricts the anon (publishable) key to select and insert. The publishable
key is hardcoded in the HTML by design; that's what it's for. The Worker's
`APP_KEY` is **not** in the repo and must never be committed: it's entered on
the tablet's Settings screen and lives in localStorage.

**Issue notes to Teams.** Saving an issue (`frame_issues`) then posts it to
the bay's Teams **group chat** through the Worker's `POST /teams`, tagging the
job's designer for real (`postIssueToTeams` / `sendIssue`). Teams only makes
a tag from its own @ picker or from a mention entity carrying the person's
email; the old shared text's "@Kenny Au" never tagged anyone. The Designer
column is a contact, so `designerEmail` is its `value` and `designer` its
`displayValue`. The Worker turns `{ title, lines, mention:{name,email} }` into
an Adaptive Card with an `msteams.entities` mention and posts it to the chat's
Workflow link, held as the Worker secret `TEAMS_ISSUES_WEBHOOK` (never in this
public repo: anyone with the link can post). If the post fails (route missing,
secret not set, offline), the app falls back to the old share sheet / copy,
so an issue always gets out. The Worker code lives in Structural-Checklist.

localStorage keys are prefixed `fc_` here and `ssc_` in the structural app, so
both can be installed on one tablet without collision.

## How the bay's files work

Facts from the bay, not visible in the code:

- A job is one **detailer report** ("Plan Material Summary", FRAMECAD
  Detailer) plus, usually, one **production drawings** PDF.
- **Some jobs have no drawings.** Studs, bridging and other plain sticks come
  as a report only. The app must work with just a report, and 📄 should only
  show on frames that have a drawing.
- **`N101-1`, `N101-2` … are copies.** One drawing (`Mark as N101`) covers
  several identical frames, and the report lists each copy with a `-1`, `-2`
  suffix. Sometimes a single frame carries `-1` anyway. Nested labels like
  `GI100-2 (GI100-1 (WELD))` are the same idea.
- **Split frames:** `N504.A` / `N504.B` (26018) and `NB2047-A` / `-B` / `-C`
  (24477) are parts of one frame, all built from the one drawing (`N504`,
  `NB2047`). Both can combine: `HN146-1-C` (Zone 16 trusses) is drawing
  `HN146`. `findDrawingPage` does this matching (exact match first, then
  everything from the first `-` or `.` dropped); 📄 only shows on frames it
  finds a page for.
- **Report-only jobs** open with no drawings: the Drawings tab is hidden, and
  when the row has other PDFs the drawings picker offers "No drawings for this
  job (report only)".
- Pack lists (e.g. `24477-LGS-C1-621 … Pack lists`) will be used later; the
  app ignores them for now.
- **Identical frames can share a name.** A bridging report (W-13859, `89 - LS
  BRIDGING - Report.pdf`) lists `CA1007` eight times. Ticks are stored by
  `f.key`, not `f.name`: a name listed once is its own key, repeats become
  `CA1007 #1` … `#8` and show "1 of 8". Issue notes stay keyed by name.

## PDF parsing

Uses pdf.js 3.11.174 (loaded from cdnjs) to read the text layer, and pdf-lib
1.17.1 to write the marked-up report.

- Coordinates are **raw** `transform[4]/[5]` (PDF space, y increases upward),
  not viewport coordinates. `getPageRows` groups items by exactly rounded y.
  The structural app learned to cluster rows with a tolerance and to work in
  viewport coordinates; see its `getPageItems` before changing this.
- **Some reports are drawn sideways.** `90 Gable Frames.pdf` is a portrait
  report placed on a landscape page: `page.rotate` is 0 (so viewport
  coordinates wouldn't help) but every text item is turned to run down the
  page. `getPageRows` detects that from the items' direction and maps them
  back to the portrait layout, and flags the frames `turned` so
  `annotateDetailerPdf` draws its band and OK sideways to match.
- `extractDetailerReport` matches each row against one regex (`rowRe`). The
  frame name may carry notes: `(...)` suffixes (`BE3000 (WELD) (CHECK)`), a
  bracket holding a bracket (`GI204-2 (GI204-1 (WELD))`, W-14423), or a
  spaced dash (`GI6001 - WELD`, `LB6005 - Check Drawing`, W-13661). The full
  text is kept as `label`, the stripped name as `name`, which is what ticks are
  stored under so a suffix changing between revisions keeps its tick. A name
  can hold a space (`6m STUDS1`, W-10905); the name is matched lazily so notes
  still split off first. The report's own `Frame Count :` line lets the tests
  check nothing was dropped; a report with several sections (89 - TRUSSES
  then 89 - BEAMS, W-11103) has a count per section, and they're summed.
- A **Project Material Summary** page (one row per category: Truss, Internal
  Wall, Miscellaneous …) can come before the frames (W-14436). Its rows are
  not frames and are skipped.
- A bracket written **straight onto** the name, no space (`N113(A)`,
  `N113(Infill)`, W-14394), is a split part, not a note: it stays in `name`
  (so each part is its own frame) and `findDrawingPage` maps it to drawing
  `N113`. Brackets after that, spaced or not (`N118(B)(Check Drawing)`), are
  notes as above.
- Drawing identity is a **strategy list, first match wins**
  (`extractDrawingNumberFromTokens`). Add to it; don't rewrite the existing
  entries, each is tuned to a real export:
  1. `extractDrawingNumber_PhoneAnchor`: FRAMECAD Detailer panels/beams, the
     number sits next to the office phone number (`02 4860 14xx`), either side.
  2. `extractDrawingNumber_MarkAs`: FRAMECAD Structure, `Mark as N237`.
  3. `extractDrawingNumber_MarkAsDashed`: FRAMECAD Structure with a dashed
     mark, `Mark as RF-1` (26272) or `Mark as P2-G100` (23094).
  4. `extractDrawingNumber_TitleStrip`: 2026 Detailer title block (25403),
     the mark is the only mark-shaped text in the strip down the right-hand
     edge (x > 85% of the page width).
  5. `extractDrawingNumber_LargestMark`: 2026 Detailer title block (23314,
     24400, 24477-C3), the page's own mark printed big (19pt) bottom left,
     neighbours' marks small. Only answers when it's 25% bigger than the next
     mark, because on 25403 a neighbour outsizes the strip's mark and a wrong
     📄 page is worse than none.
- `findDrawingPage` also takes a `P<n>-` phase prefix on the drawing
  (`P2-G100` for report frame `G100-1`, W-11103).
- `extractTags` reads WELD ALL/PART/STP/SHS, GUSSET, STP, SHS, DOUBLE SCREW
  and GIRDER off each drawing page.

## Save Progress

An inline listener on `#btnSaveProgress`. It marks up only the report
(`annotateDetailerPdf`: green band + OK on each ticked row) and uploads it as a
**new version of the original report attachment**, same name, never a fresh
duplicate. (It used to upload a separate `IN PROGRESS: <num> - <NAME>.pdf`;
those older uploads stay hidden by `IN_PROGRESS_ATTACHMENT_RE`.) If Start Job
was pressed, it then writes one `session_log` row with the frames ticked since
then and their metres, and clears the session. Ported from
Structural-Checklist PR #2.

**Live status.** Start Job writes one `session_activity` row (`event:
'start'`, the session's start time) so every tablet's job list can show an
**In progress** token; a logged save writes the matching `'end'` (same work
order + `session_start`). That table is insert-only like the others, so a
session is open while its start has no end (`openSessionsFrom`), and starts
older than `ACTIVE_SESSION_HOURS` (12) are ignored in case a tablet never
saves. This tablet's own open session always counts, even if its start didn't
reach Supabase. Next to it the card says **Started** once the job has a saved
session, an open one, or Smartsheet's Complete is past Not Started (Save
Progress without Start Job logs no session); otherwise **Not started**; and
**Complete** when Smartsheet's Complete says so. The card shows no other
Smartsheet status badge: the bay found Partially Complete unnecessary. Start
Job writes nothing else: no `session_log` row until the save.

**Never work from the app's own markup**, or each save stacks new marks on old
ones. So opening a job always goes back to a clean report version
(`loadWorkingDetailer`):

- App saves always come from the Worker token's Smartsheet account
  (`/users/me`); designers upload revisions from their own logins. That's how
  `pickWorkingVersion` tells the two apart in the version history
  (`/sheets/{id}/attachments/{id}/versions`, via the Worker's `/api`
  passthrough, so the Worker needs no extra route).
- Each markup carries PDF keywords: `austruss-fc-markup fc-source:<id>
  [fc-skip:<id>]`, naming the clean version it was drawn from and any newer
  revision the bay chose not to switch to. The tag is deliberately different
  from the structural app's `austruss-ssc-markup`. `cleanOf` follows the note
  as a safety net whenever the history can't be trusted.
- A designer version newer than the last save gets a NEW REVISION badge in the
  "Which file is the detailer report?" picker, and opening the report asks:
  keep working on the version you started, or switch. Ticks are kept by frame
  key (see identical frames above), so they carry over either way.
- Drawings are never written by the app, so they always open at their latest
  version.

## Known gaps

Measured by the tests against `samples/`; each is pinned so a fix is a
deliberate change to the test.

- **Drawings with no text layer** (`150 Bulkhead Frames Z1 - Production
  Drawing.pdf`, flattened) can't be identified by any rule. The bay accepts
  that as long as they can be viewed: the pages show as "Pg N" and their
  frames get no 📄. The tests report this as expected. The structural app
  shows a hint on such pages; not ported (the bay didn't ask for it).
- Drawings printed through **pdfFactory Pro** come out with no text
  (W-14394, W-14457, W-11998, W-13848), same as above. The fix is for the
  detailers to export straight from FRAMECAD; nothing to do in the app.
- When the operator picks the report and exactly one other PDF is left, that
  PDF is taken as the drawings without asking.
- Pack order: the sorter can split a frame the report lists once
  (`LB6038-A` / `LB6038-B` against report `LB6038`, W-13661); that frame
  shows under "Not in the pack plan".
- Uploads show as authored by whoever owns the Worker's token, not the operator.
- If whoever owns the Worker's Smartsheet token also uploads reports from that
  same login, the app will take those uploads for its own saves and skip them
  as working versions. Designers must upload from their own accounts.

## Testing

Run both before and after any change. They take seconds.

```bash
npm install                      # pdfjs-dist@3.11.174, pdf-lib@1.17.1, jsdom
node test/parsers.mjs            # real parsers against every job in samples/
node test/parsers.mjs 26018      # only jobs with a file name containing "26018"
node test/parsers.mjs --annotate # also write marked-up reports to test/out/
node test/ui.mjs                 # boots the app in jsdom and clicks through it
```

`test/parsers.mjs` pulls the parser functions straight out of `index.html`
rather than reimplementing them, so it can't drift from the app. It splits the
inline script at the `APP STATE` banner comment: everything above is DOM-free
logic. **If you rename that banner, update the marker in the harness.** It
checks each report against its own Frame Count, each drawings page for a
number, and each frame for a drawing its 📄 button can reach. The `SAMPLES`
table at its top says which file is a report, which is drawings, and which go
together; every PDF in `samples/` must be in it.

`test/ui.mjs` runs the app's real inline JS in jsdom with pdf.js, pdf-lib and
fetch stubbed, and asserts on wiring: element ids, listeners, what gets
uploaded and logged. It exposes internals via an `Object.assign(window, {...})`
list; if you rename an exported name, update that list too. `GAP` lines pin
known-wrong behaviour; when you fix one, turn it into a normal check.

**`samples/` is the most valuable thing in this repo.** Real production PDFs
from the bay, including ones that misparse. Adding a file there (and to the
`SAMPLES` table) is how a new layout gets supported without silently breaking
the layouts that already work. Never delete from it. The repo is public, so
check with the bay before adding a file.

## Testing on a tablet before merging

Every change goes on a branch with a pull request; never push to `main`. To try
a branch on the real tablet setup:

`https://raw.githack.com/AustrussAppsORG/frame-ticker/<branch>/index.html`

Saves from there are real Smartsheet and Supabase writes, so use a test job.
localStorage is per address, so the Worker URL and APP_KEY need entering once
on that address.

## Conventions

- One file, CSS and JS inline. Don't extract to separate files, don't
  introduce a build step, don't add a framework.
- Comments explain **why**, especially where the code looks odd but is
  deliberate (the pinch anchoring, the rAF batching, raw vs viewport
  coordinates). Keep them when editing nearby code.
- Touch targets are large. This is used in a workshop, sometimes with gloves.
- Times are always on a 12-hour clock (`clockTime`, "1:24 pm"), whatever the
  tablet's own setting; the bay asked for it. Each session card shows Time
  spent, Start Job to Save Progress (breaks included: the app only knows the
  two times).
- The design system is the Austruss palette already in the `:root` block.
  Orange `#F26B22`, charcoal `#262524`. Don't restyle.
- Commit before any large edit so there's a clean diff to review and revert to.
