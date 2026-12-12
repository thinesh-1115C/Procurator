# Procurator — Master Development Specification
Revision 1.0 | Windows-first, local-first | 12 December 2026

## 1. Product intent and scope
Procurator is a personal productivity, academic, knowledge, project and financial management application. Build the laptop experience first; mobile and cloud synchronization follow later. It is a real application, not a static dashboard or a set of disconnected mockups. Core functionality must work offline, with persistent storage and no mandatory paid service. The user intends to direct AI coding agents and test each working build.

This specification consolidates the initial interface decisions. Requirements described as **proposed** are defaults or technical recommendations, not final user-approved rules. Detailed cross-module behavior, data relationships and automation are intentionally deferred for refinement through real trials. Implement the minimum data integrity required for the current milestone, not a speculative comprehensive automation engine. Earlier visual examples and numerical data are illustrative, not actual user records.

## 2. Non-negotiable design decisions
- Top-level navigation is horizontal at the top, not a permanent left navigation sidebar. Individual pages may have local sidebars, e.g. file folders or note folders.
- Keep the desktop dashboard compact, information-dense, readable and customizable. Do not replace its agreed layout with a generic dashboard template.
- All interface colours must be configurable; allow global, module and widget-level overrides. No fixed palette-only limitation.
- Academic Notes, Textbooks, PYQs, Question Banks and equivalent Study Hub categories are file managers, not writing editors. General Notes is the separate full editor.
- Drag-and-drop upload zones appear only after choosing Upload Files, not permanently on a file-management page. Note canvas object movement is a different interaction and remains supported.
- Study time, problem attempts and syllabus mastery are separate measures. Do not infer mastery from hours spent. Problem Solving tracks attempts, not accuracy, correct or incorrect answers.
- Project status is displayed on individual external project cards and changed inside each project via settings. No status columns or aggregate status counters on the main Projects page. No project-specific Tasks section.
- Money Manager has no Budget or Savings modules.
- No mandatory cloud login, AI dependency or fabricated integration success. Do not put example data into the actual user workspace automatically.

## 3. Recommended implementation stack (proposed)
Electron desktop shell, React + TypeScript, Vite, Electron Forge packaging, CSS custom properties for theme tokens, SQLite for structured records, managed local filesystem for uploaded files. Tiptap/ProseMirror and KaTeX for the rich-text editor and math. PDF.js for PDF viewing, Recharts for analytics, Lucide for icons. Use a small state management library or React state as appropriate, not a second database in the renderer. Select compatible stable package versions at implementation time and commit a lockfile. Prefer free/open-source components; verify licenses and avoid paid-only extensions unless explicitly approved.

Separate renderer UI, typed preload interface, Electron main-process services, persistence/repositories, and shared schemas. Validate input at service boundaries. Use context isolation, sandboxing, nodeIntegration disabled in renderers and narrowly scoped IPC; do not expose arbitrary filesystem, shell, SQL or privileged APIs. Isolate untrusted external content, validate URLs, and never grant embedded websites native capabilities. Store files and database in a persistent user-data directory, not the source tree or install directory. Large files should not be embedded in SQLite or base64 UI state. Use durable transactions, migrations, stable IDs, file metadata, explicit error handling and recoverable deletion. Lazy-load heavy views and document previews.

Reference documentation (technical proposals):
- https://www.electronjs.org/docs/latest/tutorial/security
- https://www.electronjs.org/docs/latest/tutorial/context-isolation
- https://www.electronforge.io/templates/vite-%2B-typescript
- https://www.sqlite.org/backup.html
- https://tiptap.dev/docs/editor/getting-started/overview
- https://tiptap.dev/docs/editor/extensions/nodes/mathematics

## 4. Home / Dashboard
Top header: Procurator branding, personal workspace, search, quick create, notifications, settings/profile; clipboard, sync and history affordances as their features arrive. Avoid overcrowding the header. Initial navigation: Home, Planner, Notes, Academics (Study Hub), Projects, Future Plans, Resources, Progress. Settings is accessible from the header. Other modules accessible from shortcuts or relevant modules.

Desktop layout reference: four vertical columns and a bottom shortcut strip. Approximate original design coordinates at 1100 × 580: header y0–40, nav y40–82; Quick Access (12,98,168,160), Important Links (12,270,168,190), Current Activity (192,98,200,174), Personal Learning (192,284,200,176), Habit Tracker (404,98,338,174), Projects (404,284,338,176), Event Calendar (754,98,334,146), Reminders (754,256,334,76), Tasks (754,344,334,202). These are proportional reference dimensions, not rigid pixel constraints; resolve overlap and clipping responsively. Preserve relationships at normal laptop resolutions.

- Quick Access: automatically most visited internal pages, four visible, maximum seven stored, vertical scrolling. Proposed ranking by recent visit frequency.
- Important Links: directly below Quick Access; manually saved links, add/edit, independent vertical scroll, external-open affordance. Four visible is proposed.
- Current Activity: current topic/activity name, elapsed time, Pause/Resume and Finish, next activity, settings. Actual active time excludes pauses. Manual start. Optional timer/stopwatch/Pomodoro settings remain proposed.
- Personal Learning: directly below Current Activity; current skills/books, type, current chapter/topic/page, add and scroll; three visible proposed.
- Habit Tracker: week grid Mon–Sun, clickable day completion cells, custom habits. Streaks and stats proposed. Do not substitute a progress widget.
- Projects: below Habit Tracker; three visible project rows proposed, title/stage/status, click into project, add/view all. No Home progress bars for projects.
- Event Calendar: agenda only, grouped by dates containing events, chronological, date/event name visible; click to reveal time/details. No monthly grid in this widget.
- Reminders: between Event Calendar and Tasks, today only, one visible at a time, scroll and edit. Support daily and hourly repeating reminders; active time window configurable.
- Tasks: right-bottom checkbox list, add, scroll, completed strikethrough. Independent of project workspace.
- Exactly eight square shortcuts at bottom, in order: Notes, Tools & Components, Study Hub, Study Log, Progress, Money Manager, Other Skills, Revision & Review. Notes shortcut opens standalone Notes; no editor or note preview on Home.

## 5. Planner
Tabs: Daily Schedule, Weekly Planner, Timetable, Future Schedule.
Daily: chronological schedule, unscheduled activities, time allocation, add/edit/reschedule/delete, start/end/duration, overlap warning, planned versus actual, complete/skip/postpone. Weekly: seven-day view, drag/reschedule, targets, copy days/weeks and unfinished work redistribution proposed. Timetable: recurring templates with days/effective dates, enable/disable, skip single occurrence, modify an occurrence without altering template. Future Schedule: dated work/deadlines/reminders, distinguished from Future Plans (goals).
Unscheduled backlog stores title, priority, estimated duration, optional deadline. Time allocation considers full day including personal routines, scheduled/free time and planned/actual. Add Activity form: title, category (Semester/GATE/Skill/Book/Project/Revision/Personal/Other), optional linked subject/topic/project, date/time/duration, priority, recurrence, deadline, reminder, notes/status. Classify tracked work as Study, Problem Solving or Project; Revision tracked separately. Optional Also add to Tasks and reminder checkboxes. Task-link defaults and whether finishing a session completes a task are provisional; avoid destructive assumptions. A session can finish without the broader task being finished.

## 6. Study Hub
Landing page contains only three equal cards: Semester, GATE, Others, in that order.
### Semester
Eight semester cards, four columns by two rows on desktop. Subject names directly clickable inside each semester card. Current semester display behavior may be adjusted during trials; do not add an unnecessary subject navigation page. Subject workspace contains exactly Notes, Textbooks, PYQs, Question Bank. At top, list only unit headings with independently adjustable 0–100% progress sliders, completion option. Equal-weight aggregate and 5% slider increments proposed. No extra subject tabs for syllabus, study logs or formulae.
### GATE
Subject cards: Engineering Mathematics, Networks, Signals & Systems, Electronic Devices, Analog Circuits, Digital Circuits, Control Systems, Communications, Electromagnetics, General Aptitude (initial labels; validate exact syllabus when supplied). Engineering Mathematics opens main syllabus topics before topic file categories; populate from official syllabus, not guessed content. Example topics: Linear Algebra, Calculus, Differential Equations, Vector Analysis, Complex Analysis, Probability & Statistics. Extend hierarchy to other subjects as appropriate. Six categories: Notes, PYQs, Question Bank, GATE Books, Formulae, My Notes. Notes = reference files; My Notes = personally prepared files, not a built-in editor. Progress by topic. General subject books access proposed.
### Others
Add custom learning item as Course, Skill or Book, with appropriate fields (course topics, skill milestones, book chapters/pages), progress and learning files. Filters by type. Share records with Other Skills eventually; avoid duplicate copies. Course workspace categories proposed: Notes, Textbooks, Question Bank, Formulae, My Notes, Course Materials.
### File manager (all applicable modules)
Local folder navigation, searchable file list, upload, new folder, preview, rename, move, copy, download/export, delete to bin, metadata. Unit folders I–V and Uncategorized where applicable; custom folders supported. Upload Files opens a temporary modal with destination, drag/drop and browse, multi-file support, cancel and upload results. No permanent drop zone. File errors and storage limits must be explicit; preserve original file names safely and prevent traversal/overwrites.

## 7. Projects
Main page grid of project cards, no status grouping/counters or main progress bars. Exactly five statuses: Completed, On Hold, In Progress, Yet to Start, Dropped. Default Yet to Start proposed. Status read-only on each card, editable only in individual project's settings; Dropped does not delete records. Individual project workspace: title, settings gear and exactly seven sections:
1. Project Plan — objective, requirements, stages/milestones, reorder, checkboxes.
2. Files & Documents — code, drawings, reports, PDFs and images.
3. Tools & Components — equipment/software required, inventory association.
4. Important Links — GitHub, documentation, tutorials.
5. Project Log — work, experiments, results, dates.
6. Expenses — project purchases and costs.
7. Ideas & Problems — improvements, issues, proposed solutions.
No internal Tasks section. Project activities can be scheduled through the central Planner/Tasks. Overall project progress slider not finalized.

## 8. Future Plans
Cards: 10-Year Vision, 3-Year Plan, 1-Year Plan, 3-Month Plan, 1-Month Plan, Custom Plan. Editable date ranges, objectives, milestone checklist, optional priority/link/description and progress. Manual conversion of milestones into daily activities proposed; no unapproved automatic tasks.

## 9. Tools & Components
Six categories: Electronic Components, Development Boards, Sensors & Modules, Physical Tools, Software Tools, Expenses. Search and Add Item. Inventory quantity, availability, type, storage, price; quantity increment/decrement. Detail sections: Datasheets, Specifications, Important Links, Linked Projects, Purchase History, Images & Files. Software includes purpose, installed/version, website/docs and optional license. Expenses: add item/category/date/quantity/unit rate, auto total; total spent, items, history and breakdown. Receipt upload proposed. A purchase recorded in multiple views must not double-count money; eventual project and finance associations use shared references. Deleting or consuming inventory must not erase valid historical purchases.

## 10. Money Manager
Dashboard: Available Balance, Monthly Income, Monthly Expenses; recent transactions, expense breakdown, month selection. Exactly five areas: Accounts, Transactions, Borrowed & Lent, Subscriptions, Analytics. No Budget or Savings. Manual records only, no automatic bank access. Income/Expense/Transfer; amount, account/category/date/description; transfers between owned accounts are not income/expense. Accounts include cash/bank/wallet/custom, opening and current balances. Borrowed & Lent: person, amount, partial repayments, pending amount, due date/history. Subscriptions: recurrence, renewal date, amount, reminders. Analytics: date-filtered income/expense and category distributions. Currency INR proposed default. Single transaction identity for shared component/project expense views when connected.

## 11. Study Log
Landing contains three cards: Study, Problem Solving, Projects. Each displays total duration; Problem Solving additionally shows attempted questions. Study and Problem Solving hierarchy Semester/GATE/Others → subject → topic. Study records conceptual learning, date, duration, optional summary/difficulty/next topic. Problem Solving records date, topic, duration, questions attempted ONLY; do not add correct/incorrect/accuracy. Projects retrieves project names and records duration/date/work description/last activity. Manual session entry and optional automatic time tracking. Pauses excluded. Editing/deletion/export proposed. Revision time tracked separately in analytics. A session shown in multiple modules still counts once.

## 12. Revision & Review
Landing: Revision and Review.
Revision: Semester/GATE/Others hierarchy; today/overdue/upcoming, topic first studied, revision number, date, time, optional linked materials/recall rating, complete. Default offsets after first study: 15, 30, 37, 44, 51, 58 days. Default eligible days Friday, Saturday, Sunday. All seven days independently toggleable, including removal of defaults. Compact gear pop-up, day circles, editable numeric interval chips with add/remove, reminders; advanced collapsed, adaptive scheduling optional and off by default. Proposed shift to next enabled day, preserve completed history; if none enabled, flag schedule paused rather than looping. Exact collision/missed session rules to test.
Review: Daily, Weekly, Monthly, Quarterly, Yearly, History. Automatically derive available summaries of planned/actual time, tasks, habits, questions, projects, academic progress and goals; optional reflections on successes, obstacles, next improvements. Do not fabricate missing metrics.

## 13. Progress & Analytics
Date range Today/Week/Month/Year/All time/Custom. Six summary metrics: Productive time, Study time, Problem solving time, Project work, Revision time, Execution rate (definition to be validated). Daily stacked activity chart, time allocation chart, subject-wise performance table Study/Practice/Total/Qs/Progress, filters All/Semester/GATE/Others, habits week grid, performance summary. Six drill-down categories Academics, Problem Solving, Projects, Skills & Books, Habits & Tasks, Future Plans. Additional period comparison, annual productivity heatmap, widget customization proposed. Analytics read from authoritative records, not independent editable totals. Explicit metric definitions and empty states; don't show fake data. Project status statistics permitted here, not on main Projects page. No problem-solving accuracy.

## 14. Other Skills
Categories: Technical Skills, Languages, Business & Entrepreneurship, Cognitive Skills, Humanities, Creative Skills, Interpersonal Skills, Books, Add Category. Custom categories and add skill. Skill cards show current topic, time and progress. Skill roadmap with editable topics and 0–100% progress sliders. Proposed six sections Notes, Books, Resources, Practice, My Notes, Learning History. File categories remain file managers. Book workspace: current/total pages, reading progress, time, Book Files, My Notes, Reading History, Important Links. Proposed statuses Yet to Start, Reading, On Hold, Completed. Show in Personal Learning option. Eventually share learning records with Study Hub Others, Study Log, Revision and Progress.

## 15. General Notes (standalone advanced editor)
Main page: folder sidebar, All Notes/Pinned/Recent, user folders/subfolders, search, trash, new note/folder, grid/list, pin, autosave. Note editor is separate from academic file storage. **Normal continuous typing like Word/Google Docs is the default**; optional independent text boxes and embeds are additions, not mandatory blocks.
- Rich text, headings, paragraphs, checklists, lists, tables, code, equations, images, links, attachments. Note checklists do not automatically become global tasks.
- Optional text boxes, movable/resizable objects and expandable canvas. Wrapping modes Inline, Wrap Text and Free Positioning. Drag objects directly; resize with mouse handles, no separate size-settings panel. Proportional corners for images/videos, side adjustment where supported. Selection handles hidden on deselect. Proposed alignment guides, snapping, grid, zoom, grouping, layer controls, locking and multi-select. Store positions, dimensions, layout mode and content.
- Long boxes: Expanded, Compact with internal scroll, Collapsed to title/preview; preserve content and allow dragging in all modes.
- URL detection: Link, Bookmark or Embed. Supported YouTube player, image, PDF, Drive preview (subject to permission), GitHub preview, ordinary site bookmark. Unavailable/restricted embeds fall back to safe links. Open original, fullscreen where allowed, replace, copy link, convert, remove. Do not bypass provider restrictions or execute untrusted scripts with native access.
- Intelligent Paste: recognize HTML, Markdown, LaTeX and plaintext; render supported equations locally; repair recognizable syntax only, preserve mathematical meaning and original content for recovery. Never silently alter formulas or pretend to verify correctness. Paste into normal editor by default; optional paste into a box; editable math source/preview. Ambiguous notation may need manual review. AI repair is optional later.
- Link other notes by search; inline links/cards/preview; backlinks and knowledge graph proposed. Box gear includes Open as Separate Note: create child note when first requested, retain single shared content with parent backlink and bidirectional updates. Nested children possible; avoid recursive embed loops. Child can use full editor. Do not create a child for every box automatically.
- Smart export: PDF preserves layout, selectable text/math where possible and clickable previews linking to original pages; no live video/site promised in PDF. HTML may preserve supported live embeds. DOCX/PPTX best-effort editable layouts; PNG/JPG snapshot without clickable links; SVG, Markdown, TXT and native .procurator proposed. Original canvas default, printable A4/A3/Letter pages, selection export, theme choice, quality, no watermark default, preserve links. Options for collapsed/expanded and linked note inclusion. Test representative notes for layout, links and math; report format limitations, not fake fidelity.

## 16. Resources
Categories: Websites, Courses, YouTube, Books & Documents, Research Papers, GitHub Repositories, Online Tools, Custom Collections. Add custom category, search, rename/reorder proposed. Category list/grid, title/icon/URL/description/tags, pin, external open. Add resource with URL/name/category and optional description; Also display in Important Links. Fetch metadata only where supported; fall back to manual entry. Shared resource links to Notes/Projects/Study Hub/Skills are eventual; avoid duplicate resource records. Resources ≠ Tools inventory ≠ academic files ≠ General Notes.

## 17. Settings & Personalization
12 cards: General, Appearance, Dashboard, Planner & Activity, Notifications, Notes & Editor, Storage & Sync, AI & Integrations, Privacy & Security, Data Management, Keyboard Shortcuts, About Procurator. General profile, locale/time format, startup page, autosave. Dashboard widgets/shortcuts customizable; preserve agreed default arrangement. Module-specific settings accessible locally and centrally. Proposed privacy lock, optional note lock, active devices and data export. Never implement cosmetic password protection and present it as encryption.
### Appearance — complete colour customization
Global → module → widget override inheritance. Set every relevant background, panel, header, nav, sidebar, title/text/link, icon, border, button and hover/pressed state, input, focus/selection, calendar, habits, categories, status, chart series, notes canvas/boxes/equations/grid/handles, scrollbar, modal, overlay and notification colour. Presets optional, not a restriction. Custom themes create/duplicate/name/save/import/export, per-colour reset, full reset, contrast warning, light/dark/system, font and density proposed.
Use the reference-style **hexagonal spectrum arrangement of round colour balls** (not rectangular palette or conventional slider-only picker). Standard spectrum ~169 swatches plus 16 grayscale separately underneath (185 standard, within original 100–200 range). Dedicated vibrant/neon palette of ~20 extra swatches; if treating 200 as strict total, adjust later with user. Named colours for every swatch, hover name/HEX, selected name and RGB, search by name, optional labels, favourites/recent, custom HEX/RGB/HSL/opacity, new/current preview and Apply/Cancel. Eyedropper where supported. Preserve full colour customization independent of preset palette. Actual names should match hue and shade; no incorrect generated name mapping. No need for true 3D cube. User's latest reference supersedes previous rectangular grid.

## 18. Global functions
### Universal Search
Header search or Ctrl+K; filters by notes, subjects, files, tasks, projects, skills, goals, resources, inventory; recent searches, exact/fuzzy match, local indexing and supported document text. Open exact destination. Index only authorized local content, exclude deleted items, indicate indexing progress and unsupported files.
### Quick Create
Header +; 12 proposed types Task, Activity, Note, Reminder, Event, Project, Expense, Resource, Study Log, Component, Skill/Book, Revision. Opens same validated module form with optional context and return to previous page; customizable order/visibility. Not a separate store. Keyboard shortcut provisional.
### Notification Centre
Header bell; All/Unread/Snoozed, read all, expand, dismiss, snooze (10/30/60 min proposed). In-app bottom-right and OS notifications where available, type-specific actions, sound, duration, lead time, categories, quiet hours. Dismiss/read does not complete underlying work. Recurring reminders independent from current snooze. When app is closed, behavior depends on OS scheduling/background implementation; don't promise until tested.
### Global Clipboard
Internal history, typed text/math/table/code/images/files/links/boxes/record references, pins, search/filter, paste compatible content and retain references where useful. Proposed 100 items/30 days; pinned excluded from cleanup. External clipboard capture and cross-device sync off by default. Sensitive data excluded where identifiable. Intelligent Paste shared with Notes. No global surveillance by default.
### Global Undo/Redo
Ctrl+Z/Y; note editor prioritizes local edit history. Reversible record changes, quick undo notice, change history and recoverable related edits. Proposed 100 operations/30 days. External/irreversible actions not falsely reversible. Historical conflict handling refined in trials. Preserve data consistency over arbitrary undo.
### Recycle Bin
Central search/filter, individual/bulk restore and delete, original location, no silent overwrite, recover folder hierarchy. Proposed retention 30 days and configurable auto-clear; notify before expiry if enabled. Permanent manual delete always requires explicit confirmation. Deleted records excluded from active search and analytics; valid references restored when possible. Backup retention independent of bin deletion.
### Backup & Restore
Full, data-only, settings-only and selective backups; manual local backup first. File format proposed .procurator archive with manifest, schema version, checksums, database snapshot and files. Use consistent DB backup mechanism, not blind copying an open SQLite database. Verify archives and restore in a temporary location before replacing workspace. Create recovery backup before restore. Local/external destinations, encrypted backups with secure key/password handling, scheduled and incremental, merge/individual restore and cloud destinations proposed later. Local-only backup does not protect from drive failure.
### Offline & Synchronization
Core functions offline. Future cloud sync opt-in, automatic/manual/local-only, device-specific downloaded/cloud/local-only files, selective modules, pending changes, retry, conflict resolution (preserve both if unsafe). Do not build cloud infrastructure before local trial. External web content and cloud AI may require internet.
### AI Integration & MCP
Future compatible external clients, custom API and local AI. Read/create/edit/delete permission scopes per module; default deny until connected, financial/settings inaccessible unless granted. Explicit approval for significant changes, record action history, revoke/disconnect. Keep MCP/API behind secure services; no unrestricted SQL, file or shell access. No assumptions about ChatGPT plan compatibility or provider charges. Test current provider capabilities before implementation. No AI required for core features.

## 19. Implementation milestones and acceptance gates (proposed)
M0 — Foundation: installable Windows shell, top navigation and routes for all 14 modules, accurate Home layout, theme tokens and persistent custom colour picker, SQLite/file storage migration foundation, typed IPC, empty states and development-only sample fixtures. Verify restart persistence, desktop sizing, keyboard focus, offline launch, and production build. Clearly label unimplemented pages; no fake buttons.
M1 — Functional daily workflow: Planner, central Tasks, Current Activity, reminders/events and Habit Tracker. Test schedule creation/edit, pause/resume/finish, task completion, recurrence, restart and offline. Keep task/session completion distinct until user validates linking rules.
M2 — Academic workflows: Study Hub including hierarchy/file upload, progress sliders, Study Log, Revision & Review, Progress basics. Test upload modal, persistence, file preview, time totals, question attempts and editable revision days/intervals.
M3 — Personal/project management: Projects, Tools & Components, Money Manager, Future Plans, Other Skills, Resources. Test CRUD, statuses, inventory and transaction correctness, links, book progress; refine practical shared references, no duplication.
M4 — General Notes: normal editor, paste/math, local links, then canvas/boxes, embeds, child notes, exports. Test rich text and math round-trip, direct drag/resize, save/reopen, collapsed content, linked note consistency, clickable PDF export. Time-box complex features as separate tested milestones; disclose partial export fidelity.
M5 — Global tools: search, quick create, notifications, clipboard, undo/recycle, safe backup/restore, polish. Add essential safety and backup capabilities earlier wherever real data is created. Test real recovery in temporary workspace, not only UI.
M6 — Trial and refinement: use real daily workflows, collect defects, usability and integration requests; stabilize data model migrations and module relationships. No unapproved broad redesign. Package release build and verify on Windows. Cloud/mobile/MCP remain optional future milestones.

## 20. Trial checklist and unresolved decisions
- Dashboard fits typical laptop window, preserves hierarchy; no overlapping/clipped text or unusable controls. Every visible enabled control performs a meaningful action.
- App data survives restart, offline work, and update; local file uploads are accessible; destructive operations have safe recovery.
- No study time or expenses counted twice; mastery manually changed. Validate task/session completion semantics and all shared record automation during trial.
- Verify default revision offsets, eligible-day shifting, conflicts and recurrence across date/time changes.
- Test all custom theme overrides and contrast, palette names, apply/reset and persistence. Standard vs total colour count distinction noted above.
- Test advanced note layout/reflow, embed restrictions, export fidelity, undo scope and keyboard shortcuts. Do not claim every format is pixel-identical.
- Determine realistic file limits, storage locations, backup encryption, sync/provider and integration compatibility during implementation.
- Exact official semester/GATE syllabus content must be supplied or verified separately; no fabricated unit/topic list treated as official.
- Performance target: remain responsive on a typical 16 GB Windows laptop; benchmark real RAM/CPU and large file operations, rather than claiming a fixed resource figure before tests.
- Keep a changelog, decision log, test report and list of known limitations. Document what is implemented versus planned.

End of initial specification. All module connections not explicitly settled are subject to iterative testing and user decisions. No application implementation is implied by this document.
