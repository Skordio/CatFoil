# CatFoil — Project Context

Last updated: 2026-11-03. Lean running context: current state + big standing decisions only.
The full chronological history — implementation logs, superseded decisions, verification
transcripts, investigations — lives in `PROJECT-HISTORY.md`.
When something becomes a past event rather than current state, move it there and keep this short.

**These notes are committed and the repo is PUBLIC.** They travel between Steven's machines
via git (that is the point — the old uncommitted `*.local.md` scheme was retired 2026-11-03
because it pinned the notes to one machine). Never write LAN addresses, hostnames, personal
paths, credentials, or anything else private into them. Plan files (implementation plans,
design docs written before coding) are committed too, as `docs/plans/<TOPIC>-PLAN.md`;
reference an active plan from the open items below.

## What CatFoil is

A Windows tray utility that locks the keyboard (so a cat on the desk can't type) while leaving the
mouse alive. WinForms on .NET 8 (`net8.0-windows`), no external NuGet dependencies, shipped as both
a portable single EXE and an installer. Repo is public on GitHub (`Skordio/CatFoil`). (Renamed from
"KeyboardLocker" early on.)

The committed `ARCHITECTURE.md` is the accurate, maintained map of every window/menu/feature and the
locking engine — read it rather than duplicating it here.

## Big standing decisions

### CatFoil is free — tip jar, not licensing (2026-07-15, user-decided)

Completely free: no paid tier, no license keys, no trial, no time limit on lock sessions. A voluntary
tip jar / "buy me a coffee" on the **main lock screen** replaces the old paid plan. Support is an
invitation on the screen the user is already looking at while CatFoil works for them — never a gate.
The honor system stays the philosophy, but "you *could* strip the check" became "there is no check."

Licensing + the 30-minute trial were **removed from the code 2026-07-17** (commit `9c8b370`). The
**tip jar itself is not built yet** — that removal was purely subtractive.

**Platform: Ko-fi** (decided 2026-07-17). Lemon Squeezy is retired — it was only needed as a VAT
merchant of record for a *paid* product, and a tip has no such burden. Need Steven's Ko-fi page URL
before wiring the link.

**Still undecided — ask Steven, do not assume:**
1. **Placement + wording** on the lock screen — must not nag or undercut the deliberately calm
   locked-screen design (commit a8f0916).
2. Whether a tip link also lives in Settings / the welcome tour, or only on the lock screen.

### Settings restructure — the 0.4 plan (2026-07-24, user-decided)

The settings menu is being rebuilt to absorb two coming features: **much richer icon
customization + multiple overlay badges on screen at once**, and **uploading your own sounds**.
The old single dialog (fixed 512×636, every control at hardcoded pixel bounds) was out of room.

**Key framing: multiple icons is a data-model change, not a layout change.** The model is two
singletons (`OverlayNormal`/`OverlayFullscreen`) + one global `OverlayPosition`, and
`TrayAppContext` holds exactly one `OverlayForm`. Settle that before growing the menu, or the
menu gets built twice. Hence this order:

1. **Shell + page split, existing settings only** — pure move. ✅ **DONE** (`0e329c1`).
2. **`OverlayItem` model + migration + `TrayAppContext` multi-overlay** — still one overlay in
   the UI. ✅ **DONE** (`001c264`).
3. **Overlays page**: list/cards, add/duplicate/remove, per-overlay editor as a sub-page,
   plus the richer icon customization. ✅ **DONE** (`6f247df`…`fa9ee86`, five commits).
4. **Sounds page** + custom audio. ✅ **DONE** (`e2867c9`).
5. Fold in Statistics (kills `StatsForm` as a separate window), About/tip jar.
   ← **NEXT**
6. **Collapse the two per-state overlay configs into one appearance + a `ShowIn`
   dropdown.** ✅ **DONE** (`a0dde0b`). Not part of the original
   0.4 plan — Steven asked for it after using the step-3 editor. `OverlayItem.Normal`/
   `Fullscreen` are now legacy, read once by `CollapseStates()` and nulled;
   `OverlayStateSettings` renamed to `OverlayAppearance` and its `Visible` demoted to
   legacy. See `ARCHITECTURE.md` §5.1 for the four collapse rules — the lossy one is
   *fullscreen-only keeps the **fullscreen** look*, because that is what was on screen.
   **One-way again**: 0.4.0 reading a collapsed file finds no `Normal` and shows a
   default badge. Matters because 0.4.0 installers are already out there.

**Decided, do not re-litigate:**
- **Immediate-apply** — no Save/Apply/Cancel anywhere in settings. (Also ended a pre-existing
  lie: elevated-startup and the overlay dialog already ignored Cancel.)
- **MCI (winmm interop) for MP3**, not WAV-only `SoundPlayer` — keeps the zero-NuGet rule and
  gives volume control, at the cost of some P/Invoke.
- **Sidebar nav over `TabControl`** — tabs die past ~6 and can't express the per-overlay sub-page.

**Steps 2–4 as built:** `ARCHITECTURE.md` §2.2/§2.3/§2.5/§5.1–5.3 is the maintained
description of the model, migration, stores, and pages; per-commit implementation logs are
in `PROJECT-HISTORY.md`. Non-obvious keepers: `EnsureOverlays()` is the one migration
entry point (idempotent, repairs hand-edited files incl. duplicate `Id`s); legacy icon
files are never moved (stored paths keep resolving; only new imports get `icons\{id}-…`);
`SyncOverlays()` is the single path an overlay edit takes to the screen.

**Decisions taken during step 3 (do not re-litigate):**
- **Remove is disabled at one overlay** — `EnsureOverlays()` guarantees non-empty, so deleting
  the last one would instantly reappear as a new default badge.
- **Orphan sweep on settings-window close**, not on remove — gives a within-session undo.
- **Gallery = Windows symbol font, tinted**, not bundled artwork (repo has one placeholder image).
- The blocked-key **ring keeps its own opacity slider** and is composited outside the fade.
- (The step-3 "one state editor at a time, chosen by a selector" decision was superseded by
  the state collapse `a0dde0b` — there is only one appearance now.)

### Distribution: two formats every release

A **portable** single-file EXE **and** an **installer**, both built from one publish so they're
byte-for-byte identical (`scripts/build-release.ps1` is the per-release command). The **installer**
is the Microsoft-Store artifact; the portable is GitHub-Releases-only. CatFoil would be a **free**
Store listing. All mutable state lives in `%APPDATA%\CatFoil`, so the two formats share settings and
switching/upgrading keeps everything.

### Install mode is the user's choice

The installer shows a "Select Install Mode" dialog: **per-user** (default, no UAC,
`%LOCALAPPDATA%\Programs\CatFoil`) or **all-users** (UAC, `C:\Program Files\CatFoil`). Silent
installs take the per-user path.

## Current state

- Branches: **`main` @ `87e564b`, pushed** — 2026-08-11: ten fixes from the
  0.5.0→0.6.0 `/code-review` landed as ten commits (`49fc6c7`…`87e564b`), each
  pushed as it went (Steven's instruction). Fixed: lock-cue truncated by
  EndVisit's `CloseAll` when locking from settings (reorder in `SetLocked`);
  **behavior change — closing with "Hide to tray on close" OFF now quits
  CatFoil** via `MainForm.ExitRequested` → `ExitApp` (it used to dispose the
  only window while the tray lived on → `ObjectDisposedException` everywhere;
  flag for Steven's veto); locked restore always lands on the lock screen
  (`ShowMainWindow` leaves settings while locked); settings view stays on
  screen when it grows (`KeepOnScreen`); gallery-bitmap disposal in
  `OverlayEditorPage`; hotkey capture-change dedup (Locking page's Deactivate
  hook churned RegisterHotKey on every Alt+Tab) + `UnlockCombo` above the
  capture guard; `SyncOverlays` gated on an `_appliedOverlayState` snapshot
  (appearance by reference, deliberately); elevated-boot stale-flag self-heal
  (startup + AdvancedPage — heals item 6a below by itself now); picker filters
  derived from the stores' lists (`PickerFilter`); ARCHITECTURE.md staleness
  (Startup block is now §5.4, Audio §5.5; version; sound checklist) + README
  settings bullet. `probe-review-round2.ps1` covers close-exit/on-screen/bitmap
  (probe gotcha: PowerShell swallows a disposed Bitmap's getter exception —
  detect disposal via reflection `GetProperty('Width').GetValue`). Review
  detail: the review agent died mid-verification on a session restart; findings
  were reconstructed from its transcript. Unfixed-by-choice: SoundStore keeps
  undecodable imports (its doc comment concedes it), the `FileStore` extraction
  (bigger refactor), small dead-code items (`NotifyChanged`, `IsInstalled`,
  `BodyHeight`), `SettingsViewMinimum` vs small screens (hand-check).
  Builds clean (0/0), **21 probes green**, working tree clean. NOTE (Steven's
  main desktop): SSH to GitHub failed 2026-07-24 (`Permission denied (publickey)`); push via
  `git push https://github.com/Skordio/CatFoil.git <branch>` using gh's HTTPS auth.
- **Version is `0.6.0`** (Steven called the one-window change bump-worthy;
  `CatFoil.csproj` `<Version>` + `<FileVersion>` — the single source of truth;
  `scripts/_common.ps1` reads it and every artifact filename, the ISCC
  `/DMyAppVersion`, and the About page all derive from it). The `dist\` 0.5.0
  artifacts predate the last three commits — rebuild before distributing
  anything. **Still ships as a pre-release** — keep `--prerelease` on
  `gh release create` (tags are bare: `0.2`, `0.3`).
- **One window (0.6.0, 2026-08-04):** settings is a `SettingsShell` UserControl
  hosted INSIDE `MainForm` (`SettingsForm` deleted); persistent return strip;
  Escape = back/leave; closing always resets to the main view; locking never
  resizes and snaps out of settings; per-view sizes persist
  (`Settings.MainWindowSize`/`SettingsWindowSize`, recorded on drag-end).
  `ARCHITECTURE.md` §2.1/§2.2 is the maintained description; immediate-apply via
  `src/SettingsSession.cs` unchanged.
- **Overlays are a list, not a singleton** (step 2, `001c264`): `Settings.Overlays` +
  `src/IconStore.cs`, one `OverlayForm` per item reconciled by `TrayAppContext.SyncOverlays()`;
  full add/duplicate/remove/edit UI since step 3.
- **Sound feedback** (merged from `feature/sound-feedback` 2026-07-19): opt-in, default-off lock/
  unlock + throttled blocked-key cues via Windows system sounds; "Sounds" group in Settings
  (form grew 548→636). Review findings fixed on merge (throttle-tick seed, system-sounds tooltip).
- **Lock statistics** (merged from `feature/lock-stats` 2026-07-19): sessions / locked time /
  blocked keys in settings.json, "Statistics…" tray dialog with live-ticking time. Stats are
  checkpointed by the 60s watchdog while locked. `Settings.Save()` is now atomic
  (temp + rename) as part of the same work.
- **Hook diagnostic log** (merged from `feature/block-more-shortcuts` 2026-07-19): off in every
  normal launch; enable only via `run-with-hook-log.ps1` in the repo root (sets `CATFOIL_HOOK_LOG`
  for that one process — Steven's decision: never default-on, since pass-through lines log every
  key typed while unlocked). Logs to `%APPDATA%\CatFoil\hook-diagnostic.log`, rotates at ~1 MB.
- **Uninstaller cleanup** (`268f9b9`, 2026-07-24): `[UninstallRun]` runs
  `CatFoil.exe --uninstall-cleanup` before file removal, deleting the HKCU `Run` value +
  elevated scheduled task **only when they point at the invoking EXE** (a portable copy's
  registrations survive). **E2E-tested for real 2026-07-27** on Steven's live install,
  state fully restored after (full transcript in `PROJECT-HISTORY.md`): everything
  cleans up correctly and `%APPDATA%` is untouched — **except the task delete fails**
  (elevated-registered `RunLevel=HighestAvailable` task SD needs elevation to delete;
  the iss comment claiming otherwise is wrong). Second finding: truly silent install is
  `/VERYSILENT /CURRENTUSER`; `/VERYSILENT` alone pops the install-mode dialog. Both are
  open item 6 — release blocker for 0.4.
- Default hotkey **Alt+G** (only affects fresh settings.json). (The multi-key chord
  option was pulled from the UI 2026-08-02; engine dormant, stored data kept.)
- Releases: `0.2` + `0.3` pre-releases on GitHub; `0.3` has both formats attached. (`0.2`'s asset
  predates the licensing removal, so it still has the old cap.)

## Open / next steps

0. **Two live bugs reported + fixed 2026-07-27** (`3eebcb8`, pushed): the badge losing
   topmost to later-raised fullscreen apps (MPC-HC), and the unlock hotkey jamming after
   long locks (stale tracked modifier from a missed key-up — secure desktop / dropped
   hook). Fixed test-first, 0 regressions, `ARCHITECTURE.md` §2.5/§4 updated. Full
   diagnoses in `PROJECT-HISTORY.md`. **Only Steven's hand-test remains** (item 3).

1. **One window: settings inside the main CatFoil window — ✅ DONE 2026-08-04**
   (`5c14437` + `0ef29bb`, version 0.6.0; the plan is folded into `PROJECT-HISTORY.md`).
   Extra decisions folded in from the 8/3–8/4 conversation: no lock-time resize
   (one main-view size, default 700×440), per-view sizes persisted to
   settings.json, Escape-key-only semantics (the X keeps hide-to-tray), lock
   snaps back to the main view. **Hand-test list for Steven** (after he builds +
   installs): open settings from tray and from the button; resize each view,
   restart, sizes stick; Escape on page vs sub-page; Alt+G while in settings →
   main view, same size; close from settings → reopen shows main view;
   Statistics… tray item lands on the page ticking; elevation toggle round-trip
   restores the settings view on the right page.

2. **Settings restructure step 5, remaining half** — About + tip jar. Needs
   Steven's Ko-fi URL and the placement/wording call. (Statistics fold-in shipped
   in 0.5.0; the one-window change is in, so this now lands on the AboutPage
   inside the main window.)
2. **Welcome redesign + tour** — proposed 2026-07-25, **not built**. Shape is in
   `PROJECT-HISTORY.md`; the artifact has the mockups. **Live bug found while
   proposing: `WelcomeForm`'s title contains a 🐱 emoji that GDI+ renders as a tofu box**
   — worth fixing whether or not the redesign happens.
3. **Hand-test what probes can't reach.** Steven launched 0.4 on 2026-07-25 and it ran
   well, but still unexercised: a *second* badge on the real desktop, dragging each badge
   so positions persist independently, the blocked-key flash at real size, custom audio
   actually playing through MCI on his machine, and `CollectGarbage` against real
   `icons\` / `sounds\` folders. **New from the 2026-07-27 fixes:** (a) lock with an
   Always/OnlyFullscreen overlay, fullscreen MPC-HC → badge should climb back on top
   within ~1 s, no re-lock needed; (b) lock, press Ctrl+Alt+Del, Esc back — pre-fix this
   jammed the hotkey (stale Ctrl/Alt "down"), post-fix the next watchdog tick (≤60 s)
   clears it and Alt+G unlocks again.
4. **Tip jar** — placement/wording undecided (see the philosophy decision above); also still
   need Steven's Ko-fi page URL. Lands in step 5 alongside the About page.
5. Replace the placeholder cat icon with real artwork. (Matters more now that the icon
   gallery sits beside it in the editor.)
6. **Uninstall-cleanup fixes — DONE and E2E-PASSED 2026-08-02** (merged in 0.5.0;
   full E2E transcript in `PROJECT-HISTORY.md`). Both the repaired task and a
   freshly-created one deleted fine unelevated. **Two small leftovers on Steven's
   main desktop:** (a) the E2E's final restore didn't stick — the elevated logon task is
   currently GONE; Steven needs to re-tick "Start automatically at logon, elevated"
   once; (b) the three inert orphan probe tasks from the 2026-08-01 diagnostics still
   need an elevated `schtasks /Delete` — exact commands in that machine's `~/CHANGES.md`.

7. **Per-device blocking** — parked as GitHub issue **#1** (2026-11-03): mice, keyboards,
   touch/pen, driver-level disable. Spike lives on `prototype/mouse-device-block`
   (kept, linked from the issue). `feature/settings-restructure` deleted local + remote
   the same day (fully merged).

(Completed items — watchdog liveness fix, uninstaller cleanup, branch backlog, atomic
`Settings.Save()` — all have dated entries in `PROJECT-HISTORY.md`.)

## Key gotchas (non-obvious, easy to reintroduce)

- **Two Task Scheduler calls fail *after* wrecking the task**, leaving one that the
  unelevated creator can neither update nor delete: passing an SDDL to `RegisterTask`
  (refused unless the resulting DACL still grants the caller write), and stamping a
  **protected** DACL (`D:P`, inheritance blocked — refused after the inherited ACEs are
  already stripped). Hence create-then-stamp, and `TrySetTaskSddl` rejects `D:P` outright.
  Cost three orphaned tasks to discover.
- **An elevated-created task's CREATOR OWNER ACE resolves to Administrators, not the
  user** — that one line is the entire uninstall bug. Unelevated, the same ACE reads
  `(A;ID;FA;;;<user sid>)` and everything deletes fine, which is why no unelevated probe
  can reproduce it.
- **Never use `GetAsyncKeyState` to detect a *held* key the hook swallows** — swallowed
  key-downs never update Windows' key state. The hook tracks L/R Ctrl/Alt/Shift itself
  (`TrackModifier`). The one safe direction is the reverse: it never reports a *released*
  key as down, which is what `ResyncModifiers` relies on to clear stale flags — and even
  that needs the 5 s quiet-period guard, or it would clear a genuinely held swallowed
  modifier mid-combo.
- **Overlay tooltip must be shown manually** (`_tip.Show(...)` on MouseHover) — automatic
  `SetToolTip` tracking instantly dismisses tips on never-activated windows.
- **Countdown text on the layered overlay needs GDI+ `DrawString`** — GDI `TextRenderer` doesn't
  write alpha on a layered surface, so text drawn with it is invisible.
- **Win+G / Game Bar can't be blocked** from a user-mode hook (dispatched off the hook path), like
  Ctrl+Alt+Del and Win+L. Investigation in `PROJECT-HISTORY.md`.
- **WinForms/SettingsShell probes need STA `pwsh` 7** — Windows PowerShell 5.1 can't load the .NET 8
  assembly and the probe silently false-passes with a null form. A child control's
  `Visible` getter reports EFFECTIVE visibility — false whenever the form is
  hidden — so assert view state via the `_inSettings` field across a hide.
- **Screenshot a probed window with `PrintWindow` (`PW_RENDERFULLCONTENT`, flag 2), not
  `Graphics.CopyFromScreen`** — CopyFromScreen grabs whatever is in front and silently captures the
  wrong window. Build the P/Invoke with `Add-Type -MemberDefinition` (a `-TypeDefinition` C# helper
  touching `Graphics` fails on `System.Private.Windows.GdiPlus` under pwsh 7 / .NET 10).
- **`Register-ObjectEvent` can't observe .NET events in a synchronous probe** — it queues the
  handler for the PowerShell event loop, so it never fires unless you pump. Use
  `type.GetEvent(name).AddEventHandler($obj, [Action]{...})`, which fires inline.
- **`Environment.GetFolderPath(ApplicationData)` ignores `$env:APPDATA`** (it uses the shell API),
  so a probe *cannot* be redirected away from the real `%APPDATA%\CatFoil\settings.json`. Any test
  that lets `Settings.Save()` run will overwrite Steven's live settings. Test the settings model
  by feeding JSON strings straight to `JsonSerializer` + `EnsureOverlays()` instead — no file
  touched, and legacy-shaped input can be handed in directly.
- **PowerShell auto-unwraps `Nullable<T>`** — a probe asserting on `Point? Position` must use
  `$item.Position.X`, not `.Value.X` (which silently yields `$null` and false-fails).
- **Per-layer alpha ≠ per-image alpha.** Fading each element as it is painted leaves overlaps
  more opaque than edges (two layers at 20% → 36%, three → 49%). Anything "make this
  translucent" must render opaque into a layer and fade the layer once.
- **`new Font("Some Font", 12)` does NOT throw when the family is missing** — GDI+ silently
  substitutes and renders tofu. Probe with `new FontFamily(name)` in a try/catch, which does throw.
- **Hand-written field-copy lists rot silently.** `OverlayStateSettings.Clone()` is
  `MemberwiseClone()` on purpose; a missed field shows the new value in settings while the
  badge renders the old one, with no error. Don't reintroduce an initializer listing fields.
- **A page that rebuilds itself from a control's own `Click` disposes that control mid-event** —
  route the rebuild through `BeginInvoke` so the event unwinds first (`OverlaysPage.RebuildLater`).
- **Reflection from PowerShell needs `.PSObject.BaseObject` on every reference-type argument** —
  a plain cast into an `object[]` still hands reflection a `PSObject` and it throws. Also never
  name that array `$args`: it is a PowerShell automatic.
- **`Control.Dispose()` inside `foreach (Control c in panel.Controls)` skips half of them.**
  Dispose removes the control from the collection being enumerated and the enumerator is
  index-based — 5 children in, 2 still parented after. Always iterate backwards by index.
- **`Leave` does not fire when the whole *form* loses activation.** Anything that arms state
  on `Enter` and disarms on `Leave` (the hotkey capture hold) strands it on Alt+Tab. Hook the
  form's `Deactivate`/`Activated` as well.
- **Automatic overlay placement centres on the badge's size**, so `ApplyAppearance` must run
  before `ApplySavedPosition` — and the cascade step scales with the badge, because a fixed
  step only clears a badge no taller than itself.
- **MCI holds a cue's file open after playing.** `AudioPlayer.CloseAll()` must run before
  `SoundStore.CollectGarbage`, or a replaced sound is unsweepable for the process lifetime.
- **`SettingsSaved` fires on *every* `Session.Apply`, not per disk write** — so it lands on each
  checkbox tick. It now runs `SyncOverlays()`, and `OverlayForm.ApplyAppearance` re-reads custom
  icons **from disk** each time. Harmless at that granularity, but step 3's per-overlay editor
  must not route a size-slider `Scroll` through it, or dragging the slider does a file read +
  bitmap alloc per tick.

## Dev environment

- Main desktop: Windows 11; .NET SDK 10.0.301. No NuGet sources out of the box — added nuget.org globally (if
  restore fails NU1100, check `dotnet nuget list source`).
- Build/run: `dotnet build`, `dotnet run`. App closes to tray — exit via the tray menu.
- **Never lock the keyboard during automated testing.** Steven's own CatFoil often runs elevated and
  holds the single-instance mutex, so a dev launch signals it and exits — free the slot to launch-test.
- User: Steven (GitHub `Skordio`). Commits co-authored with Claude; commit/push only when asked.
