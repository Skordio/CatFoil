# CatFoil — Project History

Chronological archive of decisions, reversals, implementation logs, and investigations,
moved out of `AGENTS.md` to keep that file lean. This is the blow-by-blow record;
`AGENTS.md` holds only current state + big standing decisions. Nothing here is
load-bearing for day-to-day work — it's the "how we got here" trail. (Until 2026-11-03 both
files were uncommitted `*.local.md` notes, local to one machine.)

---

## Monetization plan — DEAD, removed from the code 2026-07-17

The original paid plan, since fully reversed (CatFoil is free — see `AGENTS.md`):

- **Free tier**: fully functional, but each lock session auto-unlocked after **30 minutes**
  (per session, unlimited sessions — Steven explicitly chose per-session over lifetime/per-day).
  Warning + countdown started at 2 minutes remaining; at zero it auto-unlocked and showed a buy prompt.
- **Paid**: one-time license key (~$2) sold via **Lemon Squeezy** (chosen over Gumroad —
  merchant of record, handles VAT). Activation = one online call to the LS license API,
  then trusted offline forever from settings.json.
- **Honor system by design**: source is public; anyone could clone and strip the check.
  No tamper-proofing, no revalidation.
- **Future (never built)**: Microsoft Store via MSIX packaging with a `StoreLicenseProvider`
  (StoreContext in-app purchase) behind the `ILicenseProvider` abstraction.

## Licensing + trial removal — IMPLEMENTED 2026-07-17 (commit `9c8b370`)

The licensing + trial rip-out landed; built clean (0/0). What went:
- **Deleted `src/Licensing/`** wholesale (`ILicenseProvider.cs`, `LemonSqueezyProvider.cs`).
  No csproj edit needed — it's SDK-style and globs `.cs`.
- **`TrayAppContext`**: `_license`, `_trialTimer`, `_trialSecondsLeft`, `_trialWarningShown`,
  `TrialWarningSeconds`, `TrialDurationSeconds` (+ `CATFOIL_TRIAL_SECONDS`), `TrialTick`,
  `_timedClampedByTrial` all gone. `SetLocked` lost its `expired` param (existed only for
  trial expiry). `LockFor` collapsed to 4 lines — the licensed/clamp fork and `trialCap` math
  are gone, which killed the trial-cap bypass bug outright.
- **`MainForm`**: `_buyLink`, `ShowTrialCountdown`, `ShowTrialExpired`, `OpenBuyPage` gone (the
  last used a *fully-qualified* `Licensing.LemonSqueezyProvider.BuyUrl`, no `using` — grep for
  the `using` alone missed it). `using System.Diagnostics;` went with it. `ShowLockCountdown`
  survives (timed lock), minus its `_buyLink` line.
- **`SettingsForm`**: License group + the 4 controls + `OnActivateClicked` + `RefreshLicenseStatus`
  gone. Ctor is now `SettingsForm(Settings)` — 1 arg. Layout re-flowed: the License group's 138px
  slot at y=408 was filled by moving Auto-lock 550→408 and the button row 650→508; `ClientSize`
  512×690 → 512×548.
- **`Settings`**: `LicenseKey`/`LicenseInstanceId`/`LicenseSignature` gone. Existing settings.json
  keeps those keys harmlessly (System.Text.Json ignores unknown props on read) — no migration.
- **`WelcomeForm`**: the "Free version" 30-min section gone.
- **Docs**: README `## License keys` → `## Free`; ARCHITECTURE §5 Licensing deleted, §6-9 renumbered
  to §5-8; comment-only "license" mentions fixed in `installer/CatFoil.iss` + `scripts/reset-first-run.ps1`.
- **Local-only deletions**: `scripts/build-family.ps1`, `LEMON-SQUEEZY-SETUP.md`, `dist-family/`
  (both bypassed EXEs), stale `code_review.json`, and their carve-outs in `.git/info/exclude`.
  The family bypass build is retired — the public build IS the unlocked build now.

Verified: `dotnet build` 0/0; repo-wide grep for license/trial/lemon/IsLicensed/BuyUrl returns
only the 2 intentional "CatFoil is free" prose lines; SettingsForm probed via reflection on an STA
`pwsh` 7 runspace → 512×548, no License group, groups at 12-256 / 266-398 / 408-496, buttons
508-538, no overlap. Launch verified (dev build runs from `bin\Debug`, responding).

## Perf/resource fixes — 2026-07-17 (commit `a68c85c`)

From a separate, resource-focused review (output was the untracked `code_review.json`). Fixed:
- Overlay layered-window re-composited every second while locked → now renders only on a real
  change (verified via reflection: countdown still updates, badge doesn't freeze).
- `Startup.RunSchtasks` stopped redirecting-but-never-draining stdout/stderr (pipe-buffer deadlock).
- `SettingsForm` queries the elevated-task state off the UI thread in `OnLoad` instead of blocking
  the ctor on a schtasks spawn (verified live: checkbox starts false, settles to true).
- Idle poll runs only while auto-lock is on.
- GDI/font/ToolTip/Icon leaks across MainForm/WelcomeForm/OverlaySettingsForm/SettingsForm/OverlayForm.
- Per-paint allocations hoisted in PreviewBox + OverlayRenderer.

**Left on purpose**: review #4 (task enable/disable on save — measured ~50ms, not the 10s the
review assumed, so a non-issue once the #3 deadlock is gone); #8 (60s watchdog re-arm cadence —
really the correctness concern that the watchdog skips reinstalling the hook *while locked*; wants
a liveness check, deserves its own change). These remain open — see `AGENTS.md`.

**Docs pass** (README + ARCHITECTURE, committed `8372562`): fixed README's stale Ctrl+Alt+L default
→ Alt+G; corrected the blocked-key flash (main-window flash gone — only the overlay badge blinks);
added timed-lock + auto-lock to the feature list; tightened ARCHITECTURE's overlay-poll description
for the render-on-change fix and de-referenced `src/HookLog.cs` (only on `feature/block-more-shortcuts`).

## Earlier implemented work (chronological, all shipped) — with gotchas

- **Restructure** (commit c55f572): split the single Program.cs into `src/`.
- **Stuck-modifier fix** (commit d7a81fd): the hook was swallowing key-UP events while locked, so
  modifiers held at lock time (the hotkey's Ctrl+Alt) stayed "down" in Windows' key state after
  unlock. Fix: while locked only key-DOWNs are swallowed; key-ups always pass through.
- **Hotkey-unlock regression + fix**: the key-up fix broke unlock-while-locked. MatchesUnlockCombo
  used GetAsyncKeyState, but swallowed key-downs never update Windows' key state, so held Ctrl/Alt
  read as "up" while locked. Fix: KeyboardHook tracks L/R Ctrl/Alt/Shift itself (TrackModifier,
  updated on every down AND up). **GOTCHA: never use GetAsyncKeyState for keys the hook swallows.**
- **Calmer locked screen** (commit a8f0916): locked window text is calm gray, no red/pink/⚠. The
  main-window red flash on blocked keys was removed entirely (MainForm.FlashBlockedKey is gone);
  the overlay badge still blinks red.
- **First-run welcome + settings cog** (commit a8f0916): `src/WelcomeForm.cs` shown once on first
  launch (flag `Settings.WelcomeShown`, deferred via BeginInvoke). MainForm settings button raises
  `SettingsRequested`.
- **Welcome re-access**: `scripts/reset-first-run.ps1` (clears WelcomeShown; `-All` deletes
  settings.json; refuses to run while the app is open) + a "Welcome tour…" button in SettingsForm.
- **Signed activation** (later deleted with licensing): machine-bound HMAC-SHA256 so editing
  settings.json alone wouldn't unlock. Gone now.
- **Chord hotkey mode**: opt-in "Multi-key chord (e.g. Alt + C + F)". Settings: `UseChordHotkey`,
  `ChordModifiers` (default Alt), `ChordKeys` (default [C,F]). When on, RegisterHotKey is retired and
  KeyboardHook detects the chord in both lock states. The completing keystroke is swallowed; earlier
  chord keys leak to the focused app while unlocked (documented, accepted).
  `SettingsForm.ActiveHotkeyParts(settings)` is the single source for badge/welcome display.
- **Overlay customization menu** (merged 2026-07-05): per-state overlay appearance
  (`Settings.OverlayNormal`/`OverlayFullscreen` = `OverlayStateSettings`: Visible, UseCustomIcon,
  CustomIconFile, Size 32–256, ShowBackground). `src/OverlaySettingsForm.cs` has two mirrored state
  editors + checkerboard live preview. Custom icons copied into `%APPDATA%\CatFoil\` on OK. Shared
  painting in `src/OverlayRenderer.cs`. **OverlayForm is a LAYERED window** (WS_EX_LAYERED +
  UpdateLayeredWindow, 32bpp ARGB) so custom icons keep transparency with no halo.
  **GOTCHA: countdown text needs GDI+ DrawString** (GDI TextRenderer doesn't write alpha on a
  layered surface). **GOTCHA: the overlay tooltip must be shown manually** (`_tip.Show(...)` on
  MouseHover) — automatic SetToolTip tracking instantly dismisses tips on never-activated windows.
- **Idle-hotkey watchdog** (on `main`): Windows silently drops the RegisterHotKey binding / the
  WH_KEYBOARD_LL hook after long idle or sleep. Fixed with a 60s watchdog + power-resume/session-
  unlock handlers in `TrayAppContext` that re-arm the hotkey and (while unlocked) reinstall the hook;
  reinstall installs-before-unhooking so a failed re-hook can't leave the app with no hook. (This is
  the mechanism the still-open #8 liveness fix concerns — it skips reinstalling while locked.)

### Pre-removal file-map snapshot (STALE — kept for reference only)

This described the codebase *before* the 2026-07-17 licensing removal; several entries (trial timer,
buy link, `src/Licensing/`, license fields) no longer exist. The accurate current map is the
committed `ARCHITECTURE.md`.

- `src/Program.cs` — entry; single-instance via named mutex + EventWaitHandle.
- `src/TrayAppContext.cs` — app shell; owned NotifyIcon, KeyboardHook, HotkeyManager, OverlayForm,
  (removed) trial timer, lazy SettingsForm. 400 ms toggle debounce.
- `src/KeyboardHook.cs` — WH_KEYBOARD_LL; unlock combo detected inside the hook; strong delegate
  ref kept (GC crash pitfall).
- `src/HotkeyManager.cs` — RegisterHotKey (MOD_NOREPEAT); used only while unlocked.
- `src/MainForm.cs` — lock UI (+ removed trial countdown text + buy LinkLabel).
- `src/OverlayForm.cs` — layered draggable badge; 1s poll hides over fullscreen apps.
- `src/Settings.cs` — JSON at `%APPDATA%\CatFoil\settings.json` (+ removed license fields).
- `src/SettingsForm.cs` — checkboxes, hotkey capture (+ removed license group).
- `src/Licensing/*` — DELETED.
- `assets/cat.ico` — programmatic placeholder (PNG-in-ICO, 16/32/48/256), embedded resource.

## Branch & release history

- **Only `main`** (local + `origin/main`). The overlay-customization feature was built on
  `feature/overlay-settings`, history split, overlay commits stayed on the branch, unrelated commits
  (Alt+G default, Apply button, idle watchdog, hook/chord/power/font fixes) cherry-picked onto `main`,
  then the feature branch merged back and deleted (verified to reproduce pre-split tree `ac36010`).
- **`0.2` pre-release**: tag `0.2` → commit `ac36010` (kept alive by the tag though off-branch).
  Asset `CatFoil.exe` (~68 MB self-contained), built from unmodified source — this pre-dates the
  licensing removal, so it still has real licensing / the 30-min cap.
- **`0.3` pre-release** (2026-07-08, target `main`): both `CatFoil-0.3.0-portable.exe` +
  `CatFoil-Setup-0.3.0.exe` attached. `0.1` left Draft (only the ancient 167 KB `KeyboardLocker.exe`).

## Installer / distribution history (2026-07-06)

- **Decision**: CatFoil becomes an installed app (kept portable as a second option). Inno Setup,
  per-user no-admin default. An Inno EXE installer IS Store-eligible via the MS Store MSI/EXE
  submission path (since June 2021 — no MSIX required for listing).
- **Files added**: `installer/CatFoil.iss` (Inno; `PrivilegesRequired=lowest`, DefaultDir
  `{autopf}\CatFoil`, `AppMutex=CatFoil-SingleInstance`, offline + `/VERYSILENT`, stable AppId GUID
  `89260DC4-...`), `scripts/build-installer.ps1`. csproj gained `<Version>0.3.0</Version>` +
  Company/Product/Copyright/FileVersion. `.gitignore` ignores `dist/`.
- **Verified end-to-end**: silent per-user install (no admin) → `%LOCALAPPDATA%\Programs\CatFoil`,
  Apps & Features entry + Start-menu shortcut; launches to tray; silent uninstall removes
  app/entry/shortcut and preserves `%APPDATA%\CatFoil`.
- **Env note**: Inno Setup 6.7.3 via `winget install JRSoftware.InnoSetup` → per-user at
  `%LOCALAPPDATA%\Programs\Inno Setup 6\ISCC.exe` (build scripts check that path too).
- Committed on `feature/installer` (831b2e7), merged to `main` `--no-ff` (b7a320c), pushed.
- **Store caveats for later**: code-sign setup+payload (Microsoft-Trusted-Root cert / Azure Trusted
  Signing); Store won't auto-update MSI/EXE apps.

### Install mode is the user's choice (2026-07-06, committed `3464238`)

`installer/CatFoil.iss` lets the user pick per-user vs all-users at install time:
- `PrivilegesRequiredOverridesAllowed=dialog` → Inno's "Select Install Mode" dialog. Kept
  `PrivilegesRequired=lowest`, so per-user is the no-prompt default and `/VERYSILENT` takes the
  per-user path with no UAC.
- Per-user → `%LOCALAPPDATA%\Programs\CatFoil`; all-users → `C:\Program Files\CatFoil` (UAC).
- `ArchitecturesAllowed`/`ArchitecturesInstallIn64BitMode=x64compatible` so the per-machine path
  lands in the real 64-bit Program Files (payload is win-x64).
- `[Run]` post-install launch gained `runasoriginaluser`.
- User-verified interactively: "Select Install Mode" dialog and install work "perfectly." Still NOT
  verified: cross-mode/same-AppId edge cases.

## Portable: removed then restored (the saga)

- **Portable removed — installer only (2026-07-06, committed `3464238`)**: dropped portable "for
  now." Docs rewrote installer as the sole path; `0.1`/`0.2` releases converted to Draft to hide
  the portable downloads. SUPERSEDED two days later.
- **Portable RESTORED — two formats per release (2026-07-08, committed `1c4fa71`)**: CatFoil ships
  BOTH a portable single-file EXE AND the installer every release, installer → Microsoft Store,
  portable → GitHub-Releases-only. Rationale: the installer is built *from* the portable EXE
  (publish → `dist\publish\CatFoil.exe`, Inno wraps that exact file), so the two are byte-for-byte
  identical and shipping both is nearly free.
  - Build scripts: `scripts/_common.ps1` (dot-sourced helpers `Get-CatFoilVersion`,
    `Assert-CatFoilNotRunning`, `Find-Iscc`, `Invoke-CatFoilPublish`, `New-CatFoilPortable`,
    `New-CatFoilInstaller`), `scripts/build-portable.ps1`, `scripts/build-release.ps1` (the
    per-release command — publishes once, emits both). `build-installer.ps1` refactored onto
    `_common.ps1` and gained the not-running guard.
  - Verified: `build-release.ps1` built both from one publish; the portable's SHA-256 equals the
    installer payload's (560392…, no drift).
  - Releases: un-drafted `0.2` (its portable asset back); created `0.3` with both assets.

## Feature-branch re-integration — DONE + pushed (2026-07-06)

Merged `main` (installer + auto-lock + timed-lock) into all four open feature branches; all build
clean (0/0) and pushed:
- `feature/fullscreen-overlay` (1d2b99a) — merged clean.
- `feature/block-more-shortcuts` (ba5cd64) — merged clean (still holds the HookLog diagnostic).
- `feature/lock-stats` (5774fb2) — tray menu = Open · Lock · Lock for… · Statistics… · Settings… · Exit.
- `feature/sound-feedback` (f2c54f5) — kept both features' Settings flags; SettingsForm layout was
  the real work (stacked auto-lock + Sounds, grew form to 512×752).
- **Cosmetic bug noted**: the auto-lock label "…no keyboard or mouse activity" was clipped at the
  right edge — a pre-existing bug (width 488, label at x=190), NOT from the merge. Likely resolved by
  the later `fc3b502` two-row auto-lock redesign; worth confirming.
- **Remaining per-branch review** (Steven will continue): sound-feedback low-throttle bug,
  fullscreen-overlay unverified layered render, lock-stats all-low. These reviews predate the
  re-integration and predate the licensing removal / perf fixes on `main`; re-run against current `main`.

## Game Bar (Win+G) — parked, NOT viable from user mode (2026-07-06)

- The LL hook **sees and swallows Win+G** (and Win+E/R/Tab, Alt+Tab, etc.) — confirmed with a
  diagnostic hook log (`src/HookLog.cs`, on `feature/block-more-shortcuts`): `DOWN LWin -> BLOCKED`,
  `DOWN G -> BLOCKED` — yet Game Bar still opens → it's dispatched **off the hook path**.
- Registry route tested and rejected: `VKMToggleGameBar` was already `0` yet Win+G worked; HKCU
  capture keys only govern recording; HKLM `AllowGameDVR=0` didn't block Win+G live. Only reliable
  kills are heavy/persistent (disable the XboxGamingOverlay app, or a keyboard-filter driver = Ent/IoT).
- Open options if revisited: reboot-test AllowGameDVR, the app-disable route, or just document Win+G
  as a known limitation (like Ctrl+Alt+Del / Win+L). **Takeaway: treat Win+G as unblockable.**

## Family (no-license) build — DELETED 2026-07-17 (obsolete)

Gone. `scripts/build-family.ps1`, `dist-family/`, and `LEMON-SQUEEZY-SETUP.md` were deleted when
licensing was removed — the script existed only to patch `IsLicensed => true`, and its regex would
no longer match anything. The public build is now the unlocked build, so family hand-off is just
"send them the normal portable EXE or installer." Historical detail (retained so the reasoning isn't lost):

- It temporarily patched `LemonSqueezyProvider.IsLicensed => true` in place, published the payload,
  ALWAYS restored the original source (try/finally) BEFORE compiling, then ran ISCC on the unchanged
  public `installer\CatFoil.iss`, overriding only output dir/name → `dist-family\...-family.exe`.
- **CAVEAT it carried**: shared the public installer's AppId (`89260DC4-...`), so it must NOT be run
  on the dev machine — it would replace the real install with the bypassed one. That hazard is gone
  now that the build is retired.
- Was install-verified end-to-end (2026-07-06): installed and ran fully unlocked; preserved
  `%APPDATA%\CatFoil` settings carried over.

## Feature-branch backlog cleared — all surviving branches merged (2026-07-19)

- `feature/fullscreen-overlay` was deleted **unmerged** 2026-07-18 (tip `1d2b99a` if it ever
  needs recovering).
- The three surviving branches were each reviewed against current `main`, merged with their
  review findings fixed, then deleted (local + origin). Each branch's point-in-time
  `CODE-REVIEW.md` was deliberately excluded from the merges:
  - **`feature/block-more-shortcuts`** — brought the hook diagnostic log. Steven's steering:
    NEVER default-on (pass-through lines log every key typed while unlocked — a keylogger);
    enabled only via `run-with-hook-log.ps1` in the repo root, which sets `CATFOIL_HOOK_LOG`
    for that one process. Logs to `%APPDATA%\CatFoil\hook-diagnostic.log`, rotates at ~1 MB.
  - **`feature/lock-stats`** (merge + fixes in `162b31a`) — sessions / locked time / blocked
    keys in settings.json, "Statistics…" tray dialog with live-ticking time, stats
    checkpointed by the 60s watchdog while locked. The same commit made `Settings.Save()`
    **atomic** (write temp + `File.Move(tmp, path, overwrite: true)`).
  - **`feature/sound-feedback`** (merge `f07b43e`, fixes `870abc5`) — opt-in, default-off
    lock/unlock + throttled blocked-key cues via Windows system sounds; "Sounds" group in
    Settings (form 548→636). Fixes: wraparound-safe TickCount throttle seed, tooltip
    explaining the cues follow the Windows sound scheme.
- `main` has been the only branch since.

## Hook-watchdog liveness fix — DONE (2026-07-19)

The watchdog previously skipped reinstalling the hook while locked ("hook is warm; a
reinstall could open a leak gap") — leaving the one state where a dropped hook leaks
keys unrepaired. Fixed in `2eb2b18` by reinstalling unconditionally.

- **Injected-input liveness probe was considered and rejected.** The sketched approach
  (SendInput a marked, inert key event; reinstall only if the hook doesn't see it) works
  mechanically, but injected input resets the system idle timer (GetLastInputInfo — the
  "mouse jiggler" effect), so probing every 60s would block display-off/sleep for as long
  as CatFoil stays locked — precisely the overnight-lock scenario. Any injection interval
  short enough to be useful blocks every idle timeout longer than itself.
- **Why unconditional reinstall is gap-free:** `Reinstall` installs the new hook before
  releasing the old, and LL-hook callbacks only run when the installing thread pumps
  messages — during `Reinstall`'s straight-line code the thread isn't pumping, so no
  event can be dispatched mid-swap; chain membership is evaluated at dispatch time.
- **Empirically verified** with the real `KeyboardHook` loaded in a sandbox process
  (never locked; inert vk=0xE8 key-up injections; observed via the HookLog diagnostic):
  an event injected immediately after `Reinstall` is received by the swapped hook.
- Power-resume and session-unlock reasserts funnel through the same `ReassertInput`,
  so they got the fix for free — those transitions can occur while locked and are the
  likeliest hook-drop moments.

## Uninstaller startup-registration cleanup — DONE (2026-07-24, commit `268f9b9`, pushed)

Closed the correctness hole where uninstalling left the runtime-created HKCU `Run` value and
the elevated scheduled task `CatFoil Startup (elevated)` firing at every logon against a
deleted EXE.

- **Mechanism:** `[UninstallRun]` in `installer/CatFoil.iss` runs the still-installed EXE with
  `--uninstall-cleanup` (first uninstall step, before file removal, waits for exit).
  `Program.Main` handles the flag before the single-instance mutex is created and exits;
  `Startup.UninstallCleanup()` does the work, reusing `DisableTask()`.
- **Path-guarded on purpose:** each registration is deleted only if it points at the invoking
  EXE (Run value compared quote-trimmed OrdinalIgnoreCase; task via `schtasks /Query /XML`,
  matching raw or XML-escaped path). A portable copy's registrations survive an install's
  uninstall. Query/compare failures err toward leaving the task in place.
- **Key discovery (probed live, unelevated):** the elevated task is writable/deletable by the
  same user *without* elevation — its author is the user's own account (`schtasks /Change
  /ENABLE` succeeded unelevated). So the per-user (unelevated) uninstaller needs no UAC.
- **Known limitation (documented in the .iss):** a per-machine uninstall run by a *different*
  admin can't reach the original user's HKCU/task.
- **New capture helper:** `RunSchtasksCapture` redirects stdout but drains with `ReadToEnd()`
  before `WaitForExit` — deadlock-free, unlike naive redirection (see `RunSchtasks` comment).
- **Verified live, non-destructively:** dev-EXE cleanup left the real task untouched
  (path-guard negative); a test Run value pointing at the dev EXE was deleted, one pointing
  elsewhere survived (re-run with `Start-Process -Wait` to rule out a GUI-exe race);
  machine state fully restored (Run value absent, task present). Build 0/0; `.iss` compiles
  (ISCC exit 0, output sent to scratchpad). Full install→uninstall E2E deferred to next
  release testing — installing a dev build would overwrite Steven's real install.
- Settings flags (`StartWithWindows`/`StartElevatedOnBoot`) deliberately untouched: uninstall
  keeps `%APPDATA%\CatFoil` state, and on reinstall the Run key self-restores via
  `ApplyStartupSettings()`; the elevated task needs one checkbox re-tick (creation requires
  elevation).

## Settings restructure step 1 — DONE (2026-07-24, commit `0e329c1`, branch `feature/settings-restructure`, not pushed)

Steven asked for a more divided settings menu ahead of two features that the old form couldn't
absorb: much richer icon customization **plus multiple overlay badges on screen at once**, and
**uploading your own sounds**. Proposal → he chose **immediate-apply** (no Save/Cancel) and
**MCI for MP3** (over WAV-only `SoundPlayer`), then "start with step 1".

The framing that mattered: *multiple icons is a data-model change, not a layout change.* The model
was two singletons (`OverlayNormal`/`OverlayFullscreen`) + one global `OverlayPosition`, and
`TrayAppContext` held exactly one `OverlayForm` field. Restructuring the menu without settling that
first would mean doing the menu twice — hence the 5-step order (see `AGENTS.md`).

What landed (step 1 only — a move, no new features):
- **`SettingsForm` is now a shell** (439 → ~190 lines): owner-drawn nav `ListBox` + page host,
  resizable 796×540 (min 700×480), replacing the fixed 512×636 dialog. Layout uses nested
  `TableLayoutPanel`s deliberately — raw `Dock` depends on control insertion order, which is a
  trap for whoever adds the next panel.
- **`src/Pages/`**: `SettingsPage` base (one auto-sizing column in an `AutoScroll` panel, with
  `AddSection`/`AddCheck`/`AddHint`/`AddRow` and **shared static fonts** — the window reopens
  repeatedly and WinForms never disposes a Font assigned to a control) + General, Locking,
  Overlays, Sounds, Advanced, About. Pages are parented **on first visit**, which is what defers
  Advanced's `schtasks.exe` query until the user goes there.
- **Moves**: elevation pair → Advanced (they gate each other, heavier than everyday settings);
  welcome tour → About. Every setting otherwise unchanged. `OverlaySettingsForm` untouched.
- **`SettingsSession`**: immediate-apply. `Apply()` mutates + raises `Changed` live + debounces the
  disk write 500ms; `Flush()` forces it on close and before the elevated relaunch hands off. This
  also ended a pre-existing lie — the elevated-startup checkbox and the overlay dialog already
  persisted regardless of Cancel. Escape still closes (the old dialog had it via CancelButton).
- **`HotkeyText`**: hotkey formatting off `SettingsForm` (which no longer owns hotkey UI); the
  main window, welcome tour and tray balloon all reached it through there.

**Bug introduced by immediate-apply, then fixed in the same commit:** the combo you just bound went
live while the capture box still had focus, so pressing it again to try another binding toggled the
lock instead of landing in the box. Form now raises `HotkeyCaptureChanged`; the tray suspends the
hotkey + chord while the box has focus. The guard sits **inside `ApplyHotkeySettings`**, so it also
covers the 60s watchdog rather than just the settings path.

**Verification (STA pwsh 7 probes, scratchpad — session-scoped, will vanish):**
- Render probe: all six pages captured correctly. **`Graphics.CopyFromScreen` was wrong** — it
  grabbed whatever window was in front; switched to **`PrintWindow` with `PW_RENDERFULLCONTENT`
  (flag 2)**, which captures the window's own pixels regardless of z-order. Use that next time.
  Under pwsh 7 on .NET 10, `Add-Type -TypeDefinition` for a Graphics helper fails on
  `System.Private.Windows.GdiPlus`; `Add-Type -MemberDefinition` for the bare P/Invoke + doing the
  Graphics work in PowerShell sidesteps it.
- Behavior probe, **zero disk writes**: edits reach `Settings`, `SettingsSaved` fires 1×/edit, a
  write is queued (`_savePending`), capture raises true→false on focus/blur. Deliberately never
  pumped 500ms and used `Dispose()` not `Close()` (Close flushes) so the real settings.json was
  never touched. **`Register-ObjectEvent` is useless for this** — it queues the handler for the
  PowerShell event loop, so it never runs without a pump; use `GetEvent(..).AddEventHandler` with a
  real `[Action]` delegate, which fires synchronously.
- Squeeze probe: page grows a scrollbar (143px viewport vs 271px content) — the layout contract
  steps 3–5 depend on.
- **`Environment.GetFolderPath(ApplicationData)` ignores the `APPDATA` env var** (uses the shell
  API), so a probe cannot be redirected away from the real `%APPDATA%\CatFoil` that way. This is why
  the debounce→`Settings.Save()` disk path is still unexercised — testing it means writing over
  Steven's live settings.json.

**Not verified:** the app was never launched (single-instance mutex + the never-lock-during-testing
rule), so the elevated relaunch, the scheduled-task path, and the real disk write are untested.

**Version bumped 0.3.0 → 0.4.0** in the same commit (`CatFoil.csproj` `<Version>` + `<FileVersion>`,
plus the `ARCHITECTURE.md` line naming it). Bumped early on purpose: the new About page reads the
assembly version, so a dev build reporting 0.3.0 while running the new shell would mislead testing.
`ARCHITECTURE.md` §2.2 rewritten for the shell/pages/immediate-apply.

---

## Settings restructure step 2 — DONE (2026-07-24, commit `001c264` on `feature/settings-restructure`)

The data-model half of the 0.4 plan: overlays become a list, so step 3 can build the Overlays
page against a shape that won't change under it. Steven confirmed step 1's settings window works
in the real app before this started ("I tried out the settings, looks good so far"), which
retires part of the step-1 testing debt.

### What landed

- **`OverlayItem { Id, Name, Enabled, Position, Normal, Fullscreen }`** + `List<OverlayItem>
  Settings.Overlays`. `Id` is a GUID that also names the item's image files, so it must never be
  reused after a delete.
- **`Settings.EnsureOverlays()`** — the single entry point. Idempotent, guarantees a non-empty
  list, folds the legacy singleton into one item, then nulls the legacy properties.
  `Settings.Load()` always calls it; any other caller that needs "the overlays" can too.
- **Legacy properties kept deserialize-only** via `[JsonIgnore(JsonIgnoreCondition.WhenWritingNull)]`
  + being nulled by `EnsureOverlays`. There is no "deserialize-only" attribute in
  System.Text.Json; this combination is the idiom. Migration is **one-way** — a 0.4 settings.json
  has no overlay for 0.3 to read. Acceptable while 0.4 is pre-release; worth a release note.
- **`src/IconStore.cs`** (new) owns the on-disk image layout. Deliberate call: **legacy icon files
  are not moved.** `CustomIconFile` was already stored relative to `Settings.Directory`, so
  `overlay-normal.png` keeps resolving with zero file I/O at migration time — the riskiest part
  of the original design simply disappeared. Only new imports go to
  `icons\{id}-{normal|fullscreen}.{ext}`. `CollectGarbage()` sweeps unreferenced files in
  `icons\` plus the two legacy names, and treats nothing else in `%APPDATA%\CatFoil` as a
  deletion candidate.
- **`TrayAppContext`**: `OverlayForm _overlay` → `List<OverlayForm> _overlayForms`, reconciled by
  `SyncOverlays()` (close gone, create new, re-apply the rest). It replaced the ad-hoc
  `ApplyAppearance` + conditional `SetActive` in the `SettingsSaved` handler, so it is now the
  single path an overlay edit takes to the screen — and add/remove already work, which is most of
  what step 3 needs from the tray. Activation is `locked && ShowOverlay && item.Enabled`. The
  failsafe `!_overlay.Visible` became `!_overlayForms.Any(f => f.Visible)`.
- **Cascade** lives in `OverlayForm.ApplySavedPosition(saved, cascadeIndex)` — 88 px steps down
  from the top-right. Putting it there rather than in a "create new overlay" factory means an
  item with a null `Position` is placed automatically forever (and adapts if the screen changes),
  so step 3's Add button has nothing to compute.
- **`OverlaySettingsForm`** retargeted from `Settings.Overlay*` to a single `OverlayItem`. Still
  OK/Cancel-shaped — it dies in step 3, so converting it to immediate-apply now would be wasted.

### Two robustness gaps caught in self-review, not by the compiler

1. `settings.json` is user-editable text, so `Overlays`, `item.Normal` and `item.Fullscreen` can
   all be `null` despite their non-nullable annotations. `EnsureOverlays` would have NRE'd at
   startup, before any UI exists to fix it.
2. **Duplicate `Id`s** would have been worse than a crash: forms are matched to items by id, so a
   second item sharing an id silently gets no badge and no error. `EnsureOverlays` now
   regenerates blank/duplicate ids.

### Also fixed in passing

- A failed image copy used to throw out of `OverlaySettingsForm.OnOk` unhandled (pre-existing).
  `IconStore.Import` still throws, but `OnOk` catches, reports, and **stays open** rather than
  closing on a half-applied change.
- The custom-image label showed the stored filename, which is now `{32-char guid}-normal.png`.
  It shows "(custom image)" instead; only a freshly browsed file has a name worth printing.

### Verification (2026-07-24)

`dotnet build` 0 warnings / 0 errors. Two new probes plus both step-1 probes re-run:

- `probe-overlay-model.ps1` — 26 checks, ALL PASS. Feeds JSON **strings** straight to
  `JsonSerializer` + `EnsureOverlays()`, which sidesteps the `GetFolderPath` trap entirely: no
  file is touched and legacy-shaped input can be handed in directly. Covers legacy migration
  (icon/size/position/fullscreen-hidden all preserved), legacy keys no longer serialized,
  round-trip stability, id stability, idempotence, fresh install, partial JSON, and the four
  corruption cases above. Also loads the **real** settings.json read-only: migrates to 1 overlay,
  size 181, position {377,225} preserved.
- `probe-multi-overlay.ps1` — 8 checks, ALL PASS. Two live `OverlayForm`s: distinct ids,
  independent sizes, cascade separates them by exactly 88 px, bounds don't intersect, a saved
  position beats the cascade, and hiding one leaves the other alone. Touches no settings file and
  never goes near the keyboard hook.
- `probe-settings.ps1` / `probe-behavior.ps1` (step 1) — both still pass; the behavior probe
  re-confirms it made no writes to settings.json.

**Probe gotcha found:** PowerShell auto-unwraps `Nullable<T>`, so asserting on `Point? Position`
via `.Value.X` yields `$null` and false-fails. Use `$item.Position.X`.

**Not tested:** the app was not launched with this change. `SyncOverlays` on the real settings, a
live drag writing `item.Position`, and `IconStore.CollectGarbage` against a real icons folder are
all unexercised. Nothing here can be tested by launching alone either — a second overlay can't be
created until step 3 adds the UI, so multi-overlay behavior on the real desktop stays probe-only
until then.

**Observed in Steven's live settings:** `OverlayNormal.UseCustomIcon` is `true` while
`CustomIconFile` is empty. Pre-existing and harmless (`LoadIcon` falls back to the default cat),
but it means the "Custom image" radio sits selected next to "(no file chosen)".

---

## Settings restructure step 3 — DONE (2026-07-25, commits `6f247df`…`fa9ee86`)

The Overlays page, in five commits. Planned in plan mode after Steven chose: gallery from a
Windows glyph font; one state editor on screen with a selector; blocked-key ring kept **and**
given its own opacity slider; Remove disabled at one overlay; orphan sweep deferred to window
close; default badge position ¾ across and ¾ up.

### The finding that reshaped the plan

A design review killed the obvious way to implement opacity. Painting each element at N% does
**not** compose to per-image alpha where elements overlap: at 20% the box lands at 20%, the icon
area at 36% and the countdown digits at 49% — a solid icon inside a ghostly frame, the opposite
of the request. Correct approach is **flatten-then-fade**: render opaque into a layer, fade the
layer once through an `ImageAttributes` `ColorMatrix`. `SourceConstantAlpha` went to 255.

This also fixed a standing inconsistency nobody had noticed: the settings preview is an ordinary
control, so the window's 235/255 never applied there — the preview showed 100% while the badge
showed 92%.

### 3b was run as a genuine checkpoint and it earned its keep

Captured a byte-level baseline of `Draw` across six configurations *before* touching the
renderer, then asserted the new pipeline reproduced it. Two things came out of it:

1. First run showed **alpha exact (delta 0)** but RGB deltas up to 12. That was the probe, not
   the product: the ColorMatrix blit round-trips through premultiplied space and loses low-order
   bits where alpha is small. Comparing **premultiplied** channels — what actually reaches the
   screen — brought it to ≤0.9/255.
2. The flash cases failed hard. Moving the ring outside the fade is a genuinely *different
   composite*, not just a brighter one (`ring over fade(badge)` ≠ `fade(ring over badge)`). So
   the ring stayed inside the fade for 3b and moved out in 3c, where `RingOpacity` motivates it.
   Deviating from the plan here was right: 3b's stated purpose was to change nothing.

### Bugs caught before they shipped

- **`OverlayStateSettings.Clone()` was a hand-written field list**, and `CommitTo` was a second
  one. With seven new fields arriving, a missed line would show the new value in settings while
  the badge rendered the old one — no crash, no clue. Now `MemberwiseClone()`, and the editor
  builds a new state object instead of copying field-by-field.
- **Migration ordering.** A per-state migration written into `EnsureOverlays`' existing loop
  would never see a 0.3 file's states — they only exist as `OverlayNormal`/`OverlayFullscreen`
  until the legacy fold *after* that loop. It would have silently dropped custom icons for
  exactly the users the legacy code protects. New loop, after the fold.
- **Migration idempotence.** Keyed strictly on `ShowBackground.HasValue` / `UseCustomIcon.HasValue`,
  never on "the enum looks default" — `EnsureOverlays` is called from several places, so a
  deliberately chosen `None` would be re-derived back to a box.
- **`JsonStringEnumConverter` throws on an unknown value**, `Settings.Load` catches everything
  and returns defaults → one mistyped word would wipe the hotkey, autostart and the
  unrecoverable lifetime counters. Added `LenientEnumConverter`.
- **Rebuilding a page from a control's own `Click`** disposes that control mid-event. Deferred
  via `BeginInvoke`.
- **Hand-counted panel height was 42px short** and clipped the colour row. The body now measures
  what was laid out. The probe check that caught it was added *because* the plan predicted it.
- **Icon imports reused one fixed name per state**, so choosing a different picture left the
  stored path unchanged — nothing downstream could tell it needed re-reading. Now unique names,
  which is what makes the "only reload when the path changed" optimisation safe.

### Verification

10 probe suites, ~150 checks, all passing; build 0/0 throughout. Notable:
- Opacity uniformity asserted directly (whole-image, two opacities) — the exact defect above.
- Ring alpha proven independent of blocked opacity; `RingOpacity 0` byte-identical to no ring.
- No halo along the bitmap edge (validates `SetWrapMode(TileFlipXY)`).
- All ten gallery glyphs: real ink, fitted, centred within 3px, mutually distinct.
- Gallery cache survives a caller disposing its copy (the one real crash risk).
- Editor: nothing clipped horizontally or vertically, preview fits at the **minimum** window size.

### Probe gotchas learned

- Reflection from PowerShell needs `.PSObject.BaseObject` on every reference-type argument; a
  plain cast into `object[]` still hands it a `PSObject`. And `$args` is a PS automatic — naming
  the array that silently breaks the call.
- `SendKeys` needs a genuinely foreground window and delivers nothing (silently) in a probe.
  Invoke `ProcessCmdKey` directly instead.
- Something in the probe set clears the `shots\` directory, so screenshots from an earlier probe
  don't survive a full-suite run. Re-run the individual probe to regenerate.

### Not verified

**The app was never launched.** No probe can reach a real second badge on the desktop, a drag
persisting per-overlay position, the blocked-key flash at real size, or `CollectGarbage` against
a real `icons\` folder. That is the first thing to do before step 4.

---

## Step 4 (Sounds), spacing fixes, probes committed — 2026-07-25 (`8c92e87`…`e2867c9`)

Steven ran 0.4 for the first time ("runs well"), reported spacing problems, then asked for
the rest to be done autonomously: push, fix spacing, commit+push, build Sounds, commit+push,
propose a Welcome redesign.

### The settings.json I destroyed

Worth recording plainly. `probe-3d` drives the overlay editor, applies edits, then pumps the
message loop for longer than the 500 ms debounce — so `SettingsSession` fired its debounced
`Settings.Save()` and wrote the probe's test data over Steven's real settings.json. It
happened silently during step 3 and I only noticed when I went to launch the app and found
"Desk cat / 128 px / Circle / 45%" in his config.

Unrecoverable: his lifetime `Stat*` counters — the exact data I'd added `LenientEnumConverter`
to protect. The only backup on disk was from 2026-07-04. Steven chose to leave it and
reconfigure by hand rather than take a reconstruction.

The fix is mechanical, not disciplinary: **every probe now snapshots settings.json at startup
and restores it byte-for-byte in a `finally`**, printing a NOTE if it had to. Verified by
hashing the file around a `probe-3d` run — the NOTE fires and the hash is unchanged. The
README's rule ("never pump past the debounce") was already there and was already being
broken, which is the whole argument for enforcing it in code.

### Spacing work (`2c78eb4`)

- **Back arrow** was a `"‹"` glyph at 15 pt: a text glyph gives no control over how much of
  its em box it fills, hence both faint and clipped. Now an owner-drawn `BackButton` — dark
  rounded square, white triangle, hover/pressed states, its own header column.
- **"Different opacity…" looked "cut off by white space"** — nothing was clipping it. At
  900×600 the scroll viewport happened to bisect it, so the page ended on a half-drawn row.
  Fixed at both ends: window is 900×720 (min 840×560), and every page carries deep bottom
  padding so a continuing page never ends mid-control.
- **Everything opened up.** Checkboxes grew via *padding* not margin, so the clickable area
  grows with the gap rather than just pushing neighbours away. Steven's call that more
  scrolling is fine if targets improve.
- `probe-3a` asserted card height as a literal `78`; now reads the constant.

### Sounds (`e2867c9`)

Three independent cues replacing two bools, each System-or-Custom with volume and a Test
button. MCI (`winmm`) over `SoundPlayer` — WAV-only, no volume — and over any decoder library
(zero-NuGet rule). Stable alias per cue so a retrigger restarts rather than layers. Anything
unplayable falls back to the Windows scheme sound, because silence reads as "broken".
`SoundStore` mirrors `IconStore` exactly. Legacy migration follows the same two rules as the
overlay ones: keyed on `HasValue`, idempotent; the old lock/unlock flag lights *both* halves.

`probe-sounds` generates a WAV by hand at run time — no sample checked in — and asserts MCI
opens and plays it, correctly *fails* on a missing file and on a non-audio file, and restarts
cleanly on the same alias.

### Welcome proposal (not built)

Proposed, with mockups, as an artifact. Shape: the welcome screen asks one question — a drawn
badge, one sentence, three reassurance chips (hotkey as keycaps / the mouse still works /
Ctrl+Alt+Del always works), and two buttons: "Show me how" and "I've got it". Then an opt-in
5-step tour in the same window whose **last step actually locks the keyboard for five seconds**
with a countdown, so the user finishes having used the product rather than read about it.
Guardrails: authoritative auto-unlock timer, mouse-clickable Unlock, unlock on navigate-away
and on close, skipped entirely if the hook failed to install, and inert unless a real user
clicks it so probes can walk every step.

Mostly assembly — `HotkeyBadge`, `OverlayRenderer`, `IconGallery`, `HotkeyText` all already
exist. New: the step shell (adapt the settings sub-page pattern), progress dots, and a
lock/unlock callback pair so `WelcomeForm` never holds a `TrayAppContext`.

**Bug found while capturing the current screen:** `WelcomeForm`'s title is
`"Welcome to CatFoil 🐱"` and GDI+ cannot render a colour-emoji codepoint in a `Label`, so it
draws a tofu box. Every user's first impression. Independent of the redesign.

## Branch code review — 8 findings, all fixed (2026-07-25, `db87ce2`)

`/code-review high` over `main…HEAD`. All eight were real; none were false positives. Notable:

- **Immediate-apply × sliders (HIGH).** The `SettingsSaved` handler re-registered the hotkey
  and rewrote the HKCU Run key on *every* `Changed` — so every tick of an opacity drag. With a
  hotkey already owned by another app that is a tray balloon per tick. Now gated on
  `_appliedHotkeyState` / `_appliedStartupState`. **The step-3 notes warned about per-tick cost
  and I fixed only the icon-reload path; this was the same class of bug one call away.**
- **`foreach` + `Dispose` over `Controls` skips half.** Verified empirically: 5 in, 2 survive.
  The `Clear()` that followed then unparented them undisposed → handle leak per state switch.
  `SettingsPage.ClearRows` had it right all along; the editor didn't.
- **`ChooseImage` wrote the legacy `UseCustomIcon`** instead of `IconSource` — missed when 3e
  converted the flag. Only worked because migration runs synchronously off the same event.
- **`Leave` doesn't fire on form deactivation**, so the hotkey capture hold survived Alt+Tab
  and left hotkey *and* chord unregistered, unrepairable by the watchdog (same guard).
- **Ring lost antialiasing** when 3c moved it outside the fade onto the caller's `Graphics`.
- **Placement used the default 64 px** because position was applied before appearance. Fixing
  it exposed that the fixed 88 px cascade only clears a badge ≤ its own height; the step now
  scales and still yields exactly 88 at the default size.

Two probe assertions were testing constants rather than intent and were rewritten (ring pixel
sampling, cascade spacing). New `probe-review-fixes.ps1` covers all eight so they can't
silently return. 12 suites green.

## Overlay state collapse — DONE (2026-07-26, `a0dde0b`)

Steven-requested follow-up to step 3 (not in the original 0.4 plan): the two per-state
appearance configs (`Normal`/`Fullscreen`, each with its own `Visible`) collapsed into one
`Appearance` + a three-way `ShowIn` dropdown (Except in fullscreen apps / Only in fullscreen
apps / Always). `OverlayStateSettings` renamed `OverlayAppearance`; legacy `Normal`/
`Fullscreen`/`Visible` read once by `CollapseStates()` and nulled. Four collapse rules in
`ARCHITECTURE.md` §5.1; the lossy one keeps the *fullscreen* look for fullscreen-only
overlays (that's what was on screen). One-way migration again — 0.4.0 reading a collapsed
file shows a default badge (matters: 0.4.0 installers are already out there).
Verified on Steven's real settings.json 2026-07-27 (during the E2E, incidentally): 3
overlays, "Desk cat" → `Always`, no legacy blocks — migration worked on the live file.

## Settings window gets its own taskbar button — DONE (2026-07-27, `0950154`, pushed)

`SettingsForm`: `ShowInTaskbar = true` + `MinimizeBox = true` (a taskbar button that can't
minimize its window is a dead button — the two must flip together) + `CenterScreen`. Both
windows group under one taskbar icon for free (same process ⇒ same AppUserModelID);
hovering shows both thumbnails. Probed: `WS_EX_APPWINDOW` + `WS_MINIMIZEBOX` confirmed in
`CreateParams`, so no other form setting cancels it.

**Part 2 deferred by Steven** ("only part one for now"): clicking the main window while
settings is open should bring settings forward. Analysis on record: do NOT use
`ShowDialog(_mainForm)` — it disables ALL thread windows including the overlay badges,
which are the documented unlock failsafe. Right shape is hand-rolled modality: set
`Owner = _mainForm` + on `_mainForm.Activated` → `_settingsForm.Activate()`; and
`ShowInTaskbar` must be set before handle creation. Build only if asked.

## Uninstall→reinstall E2E — DONE (2026-07-27, live machine, state fully restored)

The long-blocked real-world test of `--uninstall-cleanup` (Steven okayed settings risk).
Ran installed `unins000.exe /VERYSILENT` against the live 0.4.1 per-user install, verified
six ways, then reinstalled and restored byte-exact (settings.json hash identical
82A52D65BBDF4EDA…; Run value re-created; logged in `~/CHANGES.md`).

Passed: install dir, HKCU uninstall key, Start-menu shortcut, and the HKCU Run value all
removed; `%APPDATA%\CatFoil` untouched. The path-guard worked.

**Finding 1 — the elevated scheduled task SURVIVES uninstall.** The iss comment's claim
("deletable even unelevated because its author is the user") is false: a task registered by
an elevated process with `RunLevel=HighestAvailable` gets an SD requiring elevation to
delete. Reproduced by hand: unelevated `schtasks /Delete /TN "CatFoil Startup (elevated)"
/F` → `ERROR: Access is denied` (exit 1). The cleanup swallows it (best-effort by design)
→ orphaned task pointing at a deleted EXE. Fix candidates (Steven to choose): register
with a user-deletable SDDL via the Task Scheduler COM API (schtasks can't set an SD), or
elevate during interactive uninstall only. Release blocker for 0.4.

**Finding 2 — `/VERYSILENT` alone is not silent.** `PrivilegesRequiredOverridesAllowed=dialog`
still pops "Select Setup Install Mode" (reproduced: installer stalled on the dialog).
Truly silent = `/VERYSILENT /CURRENTUSER` (completed in seconds). README + iss comments
claim otherwise and need correcting; remember the arg for the Store submission path.

Incidental: Steven had already installed and launched 0.4.1 himself; his settings were
already migrated to the collapsed shape (see the state-collapse entry).

## Two live bugs fixed — DONE (2026-07-27, `3eebcb8`, pushed)

Reported by Steven the same day; both fixed test-first (probes failed pre-fix, passed
post-fix; full 14-probe suite green). `ARCHITECTURE.md` §2.5/§4 updated.

**Bug A — badge buried by fullscreen apps** (repro: MPC-HC via the K-Lite Start-menu
shortcut) even with ShowIn allowing fullscreen; unlock+re-lock brought it back (that path
calls `Show()`). Topmost is a band, not a place: `WS_EX_TOPMOST` was asserted once at
creation, and an app raising itself topmost later lands above the badge forever. Also
silently defeated the blocked-key failsafe (buried badge still counts `Visible`). Fix:
the 1 s visibility poll re-asserts `HWND_TOPMOST` (`SWP_NOMOVE|NOSIZE|NOACTIVATE`) each
tick. Probe `probe-topmost-reassert` reproduces with a later-raised topmost rival window
and z-order-walks (`GetTopWindow`/`GW_HWNDNEXT`) to assert the badge wins. Empirical note:
`SetWindowPos(HWND_TOPMOST)` on an already-topmost window DOES raise it within the band.

**Bug B — unlock hotkey jams after long locks** (blocking keeps working; window unlock
fine; next session fine). While locked the unlock combo is matched inside the hook against
self-tracked modifier flags, and `ModifierMatches` requires non-combo modifiers UP — one
stale "down" flag = permanent jam. Flags go stale when the hook misses a key-UP: secure
desktop (Ctrl+Alt+Del — which the badge tooltip recommends! — UAC, Win+L) or the dead
window before the watchdog re-installs a silently-dropped hook. Longer lock ⇒ more
chances. Fix: `KeyboardHook.ResyncModifiers()`, called from the 60 s watchdog
(`ReassertInput`), clears tracked modifiers/chord keys that `GetAsyncKeyState` reports
released. Safe in exactly one direction (GAKS can falsely say "up" for a swallowed held
key, never falsely "down"), so it only clears — and only after a 5 s tracked-event quiet
period (`_lastTrackedKeyTick`, refreshed by `TrackModifier`/chord paths), because a
genuinely held key auto-repeats through the hook and so refreshes the clock. Probe
`probe-hook-resync` drives the state by reflection and NEVER installs a hook. Self-heals
within ≤60 s rather than staying dead for the session.

Hand-test repros for Steven (also in the AGENTS.md open items): (a) lock + fullscreen
MPC-HC with an Always overlay → badge back on top in ~1 s; (b) lock, Ctrl+Alt+Del, Esc →
hotkey recovers within one watchdog tick instead of jamming permanently.

## Statistics folded into the settings shell — DONE (2026-07-30, `40f2165`, pushed)

Step 5's first half. `src/Pages/StatisticsPage.cs` replaces `StatsForm` (deleted, 114 lines);
the tray "Statistics…" item now opens the settings window and calls the new
`SettingsForm.SelectPage<T>()`. `SettingsForm` gained a two-arg ctor
(`Func<long>? inProgressLockSeconds`, `Action? onStatsReset`) with the old one-arg ctor
delegating, so probes that construct it bare still work. Seven nav entries now.

Non-obvious: the page is **constructed hidden** (`Visible = false` in the ctor). A
`UserControl` starts with its visible state already true, so the shell's first
`Visible = true` is a no-op and `VisibleChanged` never fires — the 1 s refresh timer would
never start. Found by a probe failing, not by reading. Also `ResetCounters()` deliberately
excludes the confirm and the `Settings.Save()` (the click handler owns those) so
`probe-stats-page` can exercise reset without writing the live settings.json.

15 probes green. Release artifacts rebuilt 2026-07-31 23:45 from one publish
(`dist\CatFoil-0.4.1-portable.exe`, `dist\CatFoil-Setup-0.4.1.exe`) — the 7/30 09:25
artifacts predated this commit. **No GitHub release**: 0.4 still has open blockers.

Steven confirmed the fullscreen-topmost fix works on the real desktop (2026-08-01),
closing hand-test (a) from the 7/27 bug-fix entry.

## Elevated task survives uninstall — FIX (a) CHOSEN, PLAN OF RECORD (2026-08-01)

Steven picked **fix (a): register the task with a user-deletable SDDL** over the UAC-at-
uninstall and accept-the-orphan options, because it is the only one that also works for
**silent/Store uninstalls**, where no UAC prompt can be shown.

**The bug, precisely.** UAC gives an admin account two tokens; unelevated processes carry
`BUILTIN\Administrators` as *deny-only*. Task Scheduler stamps a security descriptor at
registration reflecting the registering context, and a `RunLevel=HighestAvailable` task
(registration of which requires elevation) gets one where DELETE is held by Administrators
+ SYSTEM. A per-user install ⇒ unelevated uninstaller ⇒ unelevated
`--uninstall-cleanup` ⇒ `schtasks /Delete` returns `ERROR: Access is denied`, swallowed by
design ⇒ orphan task pointing at a deleted EXE. **Correction to the 7/24 note:** the claim
"deletable unelevated because its author is the user" over-generalized a successful
unelevated `schtasks /Change /ENABLE`; the descriptor is granular and DELETE was never
granted. Extra wrinkle beyond the logon-failure noise: the per-user install path is stable,
so a **reinstall re-arms** the orphan against a valid EXE and silently restores elevated
startup the user never re-chose.

**Plan (in order):**
1. **Probe first** — `scripts/probes/probe-task-sddl.ps1`: (a) the SDDL builder grants the
   current user SID read+delete and **nothing writable** (that assertion is the security
   guard — write on a `HighestAvailable` task is a real UAC-bypass primitive); (b) a COM
   round-trip against a *throwaway* `LeastPrivilege` task (registerable unelevated), then
   an unelevated `schtasks /Delete` on it must succeed. Deletes its own task in `finally`;
   never touches `CatFoil Startup (elevated)`.
2. **`Startup.cs`** — `BuildTaskSddl()`; `RegisterTaskViaCom(xml, sddl)` late-bound via
   `Schedule.Service` (keeps the zero-NuGet rule) reusing the **unchanged** `BuildTaskXml()`;
   `EnableTask()` tries COM and **falls back to `schtasks /Create`** on any failure — a
   working elevated-startup feature outranks a clean uninstall; `RepairTaskSecurity()`
   re-stamps an existing task's SD when elevated and the task points at this EXE.
   `DisableTask`/`TaskExists`/`UninstallCleanup` are untouched — the fix works by making the
   *existing* unelevated delete succeed.
3. **Call site** — run `RepairTaskSecurity()` off-thread at launch when elevated, so
   existing tasks (Steven's included) heal on the next elevated start with no user action.
4. **Docs** — `installer/CatFoil.iss:93` currently states the false claim; fix it and
   `ARCHITECTURE.md`. (The sibling blocker — `/VERYSILENT` alone is not silent, needs
   `/CURRENTUSER` — stays a separate task.)
5. **E2E with Steven** — elevated launch → self-repair; unelevated
   `schtasks /Delete /TN "CatFoil Startup (elevated)" /F` (the exact 7/27 access-denied
   command) must now succeed; re-tick the checkbox to create via the new COM path and
   delete unelevated again; restore his task afterward.

**Two unknowns the probe/E2E settle rather than assume:** whether `dynamic` COM binding
behaves on .NET 8 (fallback: `Type.InvokeMember`), and whether the service honors a delete
grant from a filtered token (the whole fix rests on this).

## Elevated-task delete grant — IMPLEMENTED 2026-08-01 (uncommitted; E2E pending)

Fix (a) built test-first. 16 probes green, build 0/0, ISCC exit 0. **Not committed** —
Steven has not been asked yet.

**What the descriptors actually say** (read live, and the reason the whole thing works
the way it does). The real task:

    O:BA G:<user> D:(A;ID;0x1f019f;;;BA)(A;ID;0x1f019f;;;SY)(A;ID;FA;;;BA)(A;;FR;;;<user>)

The user's one explicit ACE is `FR` — read, no DELETE. Owner is already `BA`. Compare a
task registered *unelevated*, where the third (inherited CREATOR OWNER) ACE instead reads
`(A;ID;FA;;;<user sid>)` — that is the difference in one line: created elevated, CREATOR
OWNER resolves to Administrators, and the user is left with read.

**Plan changed under contact, in three ways:**
1. **Create-then-stamp, not register-with-descriptor.** `RegisterTask` rejects an SDDL
   that would cost the caller write access — *after creating the task*. `EnableTask`
   therefore still uses `schtasks /Create` (untouched, proven) and then stamps via
   `IRegisteredTask::SetSecurityDescriptor`. `RegisterTaskViaCom` was written, then
   deleted.
2. **Owner clause dropped.** `O:BAG:BA` is a no-op in production (owner is already BA)
   and is the one part the service rejects (ERROR_INVALID_OWNER, 0x8007051B) when the
   caller isn't elevated. `BuildTaskSddl()` is now DACL-only:
   `D:(A;;FA;;;SY)(A;;FA;;;BA)(A;;GRSD;;;<sid>)`. The `DaclOnly()` fallback died with it.
3. **The probe cannot reproduce the symptom.** An unelevated task is deletable by default,
   and both ways to force the restrictive shape are booby-trapped (see gotchas). Proving
   the fix on the real shape is the E2E's job; the probe covers the builder, the
   delete-grant test, the COM round-trip, and that stamping doesn't *cost* deletability.

**Cost of learning that: three orphaned tasks on Steven's machine** (`CatFoil SDDL probe`,
`CatFoil Probe D5-3`, `CatFoil Probe D5-4`), inert but needing elevation to delete —
logged in `~/CHANGES.md` on Steven's main desktop, 2026-08-01, with the exact commands. Ironic and on the nose.

**Also verified:** the Task Scheduler COM object works from an **MTA thread-pool thread**
(checked with a C# helper, since a PowerShell script block has no runspace there) — which
matters because `TrayAppContext` fires `RepairTaskSecurity` through `Task.Run`. Had it been
STA-only, self-repair would have silently never run.

**Read-back detail worth keeping:** Windows re-renders `GRSD` as the hex mask `0x130089`
(`FILE_GENERIC_READ 0x120089 | DELETE 0x10000`). `RightsIncludeDelete` must parse hex or
`SddlGrantsDeleteTo` never recognises its own work and self-repair rewrites the descriptor
on every elevated launch.

**Docs corrected in the same pass:** the false "deletable even unelevated because its
author is the user" claim in `installer/CatFoil.iss` and `ARCHITECTURE.md` §5.3, plus the
sibling release blocker's claim that `/VERYSILENT` alone is silent (it needs
`/CURRENTUSER`) in `ARCHITECTURE.md`, `installer/CatFoil.iss`, and `README.md`.

## Unlock gesture fired the blocked-key cue — FIXED 2026-08-01 (uncommitted)

Reported by Steven: pressing Alt then G (nobody hits both in the same instant)
played the blocked-key sound on the Alt, because while locked every key-down
that isn't the COMPLETED combo raised `BlockedKeyPress` — cue + overlay flash +
blocked-keys stat, all punishing the unlock gesture itself.

Fix, test-first (`probe-unlock-cue`, 17 checks, failed 5 pre-fix):
`KeyboardHook.PartOfUnlockGesture(vk)` — the combo's required modifiers plus
the chord's keys/modifiers are swallowed WITHOUT raising the event. Everything
else (letters, G-without-Alt, modifiers the combo doesn't use) still cues.
Trade-off accepted: a cat parked exactly on Alt is silent; the cue guides the
human. Suppression covers sound, flash, and stat in one move since all three
hang off `BlockedKeyPress`. 17/17 probes green.

Same session: the mouse-device prototype moved to branch
`prototype/mouse-device-block` (`25ffc08`, off main, unpushed). Gotcha found
doing it: **CatFoil.csproj globs `prototypes/**` — a built prototype's
`obj/` generated .cs files break the main build** (9 duplicate-attribute
errors) even when the sources live on another branch, because bin/obj are
gitignored and survive the checkout. Deleted the leftover folder; a
`<Compile Remove="prototypes/**" />` in CatFoil.csproj would immunize
(needs Steven's OK, not done).

## Elevated-task delete grant — E2E PASSED 2026-08-02 (Steven, live machine)

Ran against the installed 0.5.0 (per-user install confirmed via HKCU uninstall key +
%LOCALAPPDATA% path before starting). Both halves passed:

1. **Repaired task:** installed 0.5.0 over 0.4.1, ran elevated (self-repair fired),
   then unelevated `schtasks /Delete /TN "CatFoil Startup (elevated)" /F` — the exact
   command denied on 2026-07-27 — SUCCEEDED.
2. **Freshly created task:** re-ticked the checkbox (task recreated via
   create-then-stamp), unelevated delete succeeded again.

Observation Steven raised, expected by design: after deleting the task and relaunching,
"Run as administrator" had to be re-toggled — the checkbox reflects the current
process's elevation (not a setting), and the deleted task was the only no-prompt
elevated-start mechanism.

**End-state check found the restore step incomplete:** the logon task was GONE after
the E2E (final delete ran after the last re-tick). Told Steven to re-tick once more.
The three inert orphan probe tasks from 2026-08-01 were also still present (commands
in ~/CHANGES.md). Release blocker (open item 6/7) is otherwise CLOSED.

## Chord option pulled + elevation relaunch restores the UI — DONE 2026-08-02 (uncommitted)

Two Steven-reported issues, both fixed test-first on main (post-0.5.0).

**1. Chord option removed from the UI** ("awkward to include it when it lets an
input through" — the leading chord keys leak to the focused app while unlocked).
Scope deliberately shallow: `LockingPage` loses the checkbox + capture code,
`ApplyHotkeySettings` loses the chord branch (`HotkeyState` shrinks to
`(Keys, bool)`), `HotkeyText.ActiveParts` is always classic. The **KeyboardHook
chord engine stays, dormant** (probe-covered by probe-hook-resync/probe-unlock-cue)
and the **three chord settings stay as unread legacy** so a re-add restores the
user's chord. Steven may re-add or delete for good later. `probe-no-chord` guards
the removal (and that the data survives).

**2. "Run as administrator" relaunch now re-opens what was on screen.** The
elevated instance used to follow StartMinimized — start-closed users watched the
app vanish mid-settings-visit. New `src/RestoreUi.cs` encodes the open-windows
state into the relaunch command line (`--restore-main`, `--restore-settings
<page title>`); `TryRelaunchElevated` gained an optional extra-args param;
`AdvancedPage` sends (settings page always — it hosts the toggle — plus main if
visible); `TrayAppContext` honors the flags over StartMinimized for that launch.
`SettingsForm` gained `SelectPage(string)` + `CurrentPageTitle` — which made
probe-stats-page's `GetMethod('SelectPage')` ambiguous (fixed: pick the generic
overload). `probe-restore-ui` covers encode/parse/select. 19/19 probes green.

Probe gotcha worth remembering: `+=` on an array inside a nested PowerShell
scriptblock writes a NEW LOCAL array — the outer stays empty and a "nothing
matches" assertion false-passes. Use a `List` and `.Add()` (mutation, no
assignment), plus a walked-count sanity check.

**Not done, planned for 2026-08-03:** settings inside the main window (one
window, grow-to-fit, persistent back button, close never persists the settings
view). Full shape in AGENTS.md open item 1.

---

## One window: settings inside the main CatFoil window — SHIPPED 2026-08-04 (0.6.0)

Executed per a plan written 2026-08-02 (`SINGLE-WINDOW-PLAN.local.md`, since folded in
here and deleted) with Steven's 8/3-8/4 additions folded in (no lock-time resize;
per-view sizes persisted; Escape-key-only leave; lock snaps to the main view; version
0.6.0 over 0.5.1 was Steven's call).

Steven's original ask, verbatim shape: settings opens **inside** the main window; a
button that is **always present** returns to the main view; **closing while in
settings never persists** — the next open always shows the main view. Alternatives
weighed at plan time and rejected: staying in settings when a lock lands (the lock
screen is the product surface, and two resize systems would fight); fixed sizes per
view (vs. remembered sizes); Escape at top level = hide to tray (the old close
behavior). Minimize is deliberately NOT close — the settings view survives a
minimize/restore. Two commits on main:

- **`5c14437` Step A — extract `SettingsShell`.** Pure move of nav/header/back/host/
  sub-page stack/session out of `SettingsForm` into a UserControl; the form became a
  thin host. New shell members for any host: `LeaveRequested`, `HandleEscape()`,
  `EndVisit()` (the old OnFormClosed body) with a probe-visible `EndVisitCount`.
  Pages reach the shell via a `SettingsPage.Shell` parent-walk (FindForm() casts had
  to go: under a bare probe host the form is not the settings UI). Nine probes
  re-seamed first (shell in a bare 900x720 form) and confirmed failing on the
  missing type before any code moved.
- **`0ef29bb` Step B — host in `MainForm`, delete `SettingsForm`, 0.6.0.** MainForm
  carries `_mainView` + `_settingsView` (return strip: shell BackButton + "CatFoil"
  label, hairline under). `EnterSettings(shell)` adopts the shell once (events wired
  in TrayAppContext at creation, LeaveRequested wired at adoption), raises the
  minimum BEFORE applying the stored size, shows the shell — its first Visible=true
  is a real transition, which the Statistics timer needs. `LeaveSettings()` runs
  EndVisit and restores the main view size; called from the return strip, Escape,
  `SetLockedUi(true)`, and BOTH close-path branches (hide-to-tray AND real close —
  the latter is what flushes a debounced edit made just before exit).
  Sizes: `Settings.MainWindowSize`/`SettingsWindowSize` (`Size?`, WhenWritingNull),
  recorded by `RecordViewSize()` into the ACTIVE view's slot; `OnResizeEnd` (fires
  after moves too) skips the disk write when the recorded size already matches.
  Clamped on use to the view minimum and the screen working area.

Probe notes (probe-single-window, 36 checks): `RecordViewSize` is deliberately
separate from `Save()` so the probe can assert persistence without EVER letting
`Settings.Save()` run — no simulated drags needed. One probe bug found live: a child
control's `Visible` getter reports effective visibility, so after the hide-to-tray
close the main view reads Visible=false even though the view flag is right — assert
`_inSettings` across a hide, then what re-Show displays.

Suite 20/20 green; ARCHITECTURE.md §2.1/§2.2 + tray/store/elevation paragraphs and
README file table updated in the same commits. NOT pushed yet at the time of this
entry (push needs Steven's go-ahead). Steven's hand-test list is in
`AGENTS.md` open item 1.
