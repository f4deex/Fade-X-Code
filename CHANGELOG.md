# Changelog

## 7.1.0
- **Crew badges.** Every built-in role has its own armoured badge in its colour with a mark for its job: a speech
  mark for Light Yagami, a scope for Nighteye, a compass needle for Erwin Smith, crossed blades for Sora, a hammer
  for Rimuru and a magnifier for Lawliet. Your own roles show their initials in the same badge.
- **Your own pictures.** In *Roles*, **Choose picture…** sets any role's picture (PNG, JPEG, GIF or WebP, up to
  2 MB); it shows on the role's cards and in the team panel. **Use the badge** goes back.

## 7.0.0
- **New look.** A graphite base instead of pure black, so side panels and borders never vanish, with IBM Plex
  Sans and Plex Mono built in. Every agent card carries its initials in the role's colour.
- **Run strip.** The top of a task shows the steps, the milestones, one bar per review round (passed, failed,
  deferred), tokens, time spent and any briefs waiting.
- **Milestones.** Big plans are built and reviewed one milestone at a time.
- **Parallel parts.** A large brief can be split into parts built at the same time on different accounts, then
  merged; Rimuru builds the shared base first and resolves anything two parts both changed.
- **Stall switch.** Two rounds with no fewer failures move the build to another tool at the highest effort.
- **Undo this round.** A checkpoint is taken before every round, even without git.
- **Resume.** A run stopped by closing the app picks up from the round it reached. One team per project at a time.
- **Queue and keep improving.** Several briefs run one after another; optionally the team keeps improving
  after the work passes, until there's nothing worth changing.
- **Project memory.** `PROJECT.md` and `COMMANDS.md` are written after a run so the next task starts informed.
- **Time budget, task size** and **effort per role** (research, plan and review default to high).
- **Windows notifications** when a task finishes, a note when an agent is silent for 10 minutes, and
  **Settings → Send diagnostics** for bug reports (API keys removed).

## 6.3.1
- **You're never asked after the first talk.** Light asks for API keys, licences and the like up front. Anything you
  don't have is built ready for it (a setting or environment variable, a clear message in the app while it's
  missing, tested with stand-ins), reviewers don't fail the work for it, and the final message plus
  `.team/NEEDS-YOU.md` list what to plug in. The pause added in 6.3.0 is gone.

## 6.3.0
- **Failures get a diagnosis before the next try.** When review fails or the builder is blocked, Nighteye reproduces
  each failure, finds the root cause and the best fix (remembering what was already tried), Erwin checks it and
  writes the fix plan, and only then does Rimuru build again.
- **Things only you can provide pause the run once** (API keys, accounts, licences, servers, certificates,
  administrator rights). Light lists exactly what's needed; reply and the team carries on from the next round.
  Light also asks for these during the first talk.
- **Reviewers really test:** they may build, run every test suite and create test data; with Edit or Full access
  they may install and run the app too. The team panel shows each role's own access.
- **The debate converges:** from round 3 only real blockers are raised, without growing the scope.

## 6.2.2
- Fixed: 6.2.0 and 6.2.1 closed straight away, without a message, on PCs with tasks from older versions.
- A problem at start-up now shows a message instead of closing silently, and a stuck copy of the app is detected.

## 6.2.1
- Checks this repository for updates by itself; no setting needed on each PC.

## 6.2.0
- **Claude Code** runs in its streaming mode: each task keeps its Claude session, permission requests appear as
  Allow / Deny in the app, and every tool call is a step.
- **Gemini CLI** runs in its streaming mode: sessions per task and steps.
- **Small jobs skip the team:** Light sends small, clear changes straight to Rimuru, checked by one Lawliet.
- Steps show live while an agent works; click an edit to see its diff.
- Type while a one-account chat works to add to what it's doing.
- Attached pictures reach Codex as images.
- When every account is out of its limit, the team waits for the first reset and carries on by itself.
- Claude's exact reset time is used for its usage limit; Codex's live limits show on the Usage page.
- Reviewers can run tests (caches no longer count as changes).
- Light remembers more of long conversations.
- API keys are stored encrypted (Windows DPAPI).
- AI tools start through Node.js directly instead of npm's `.cmd` launchers.
- Fixed: tasks could be damaged when several agents finished at once.
- Fixed: long team runs were slow to open (logs now live in their own files).

## 6.1.0
- **Codex** runs through `codex app-server`, like the Codex app: one session per task, approvals in the app,
  and every command and edit as a step.

## 6.0.0
- New team: **Light Yagami** talks with you first and gathers every detail; then **Nighteye**, **Erwin Smith**,
  **Sora**, **Rimuru** and **Lawliet** work on their own until the work passes review.
- Questions get one reply from Light instead of a whole team run.
- *Keep going until done:* no round limits; when the build is blocked, Erwin decides instead of repeating.
- The brief is kept per run and can't be replaced by a follow-up message.

## Earlier
- Native Windows window, managed tool installs, Code mode, Usage page, model and effort controls, in-app updates.
