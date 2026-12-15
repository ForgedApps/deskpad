# Deskpad — notes for AI agents and contributors

Deskpad is a Windows 11 sidebar built with **Tauri 2** (Rust backend, vanilla
TypeScript + Vite frontend). It docks to the right screen edge as a Win32
AppBar, shows today's Google Calendar events (with tomorrow's early ones), keeps a
Workflowy-style outline of notes and tasks, captures notes from anywhere with
Ctrl+Space, and throws a full-screen alert two minutes before a meeting.

Deskpad's definition of done includes [merging verified GitHub pull
requests](#github-pull-requests) and, for desktop app changes, a verified
[local Windows update](#local-windows-delivery).

## Layout

| Path | What |
| --- | --- |
| `src-tauri/src/lib.rs` | Tauri commands, window setup, tray, global shortcut, alert window |
| `src-tauri/src/appbar.rs` | Win32 `SHAppBarMessage` docking and native hide/show |
| `src-tauri/src/store.rs` | `Item`/`Settings` persistence, task-marker parsing, archive, atomic writes, backups, `set_from_frontend` merge |
| `src-tauri/src/rank.rs` | Sibling order for syncing: `between`, `repair` (run on every save), `sort_siblings` |
| `src-tauri/src/sync.rs` | Cloud sync engine: diff against `sync_state.json`, push/pull, images, the background loop |
| `src-tauri/src/calendar.rs` | The shared `Meeting` type (ICS support was removed; Google only) |
| `src-tauri/src/google.rs` | Google OAuth (PKCE + loopback), Calendar read, event creation |
| `src-tauri/nsis/installer.nsi` | Custom NSIS installer template (see below) |
| `src/main.ts` | Sidebar: clock, meetings, add-event form, alert scheduler, settings |
| `src/outline.ts` | Notes/tasks outliner (any nesting depth, pre-order list) |
| `src/paste.ts` | Clipboard HTML/plain text → rows with nesting and Markdown markers |
| `src/images.ts` | Pasted images: `save_image` upload, `image_dir` + asset-protocol URLs for `renderInline` |
| `src/journal.ts`, `journal.html` | Journal window: timeline of days, one day's events/notes/completed/scheduled, search, restore/delete of archived rows |
| `src/text.ts` | `renderInline` (Markdown subset + links), `stripInline`, `dayKey` and other helpers shared by all windows |
| `src/quotes.ts` | The day's quote in the sidebar footer: a bundled list, picked by local date (`quoteFor`), no network. Add only quotes with a traceable source |
| `src/weather.ts` | Today's weather under the clock: city lookup, Open-Meteo with MET Norway as fallback, localStorage cache |
| `src/schedule.ts` | Natural-language date/time parser (`parseSchedule`) and the shared marker parser |
| `src/capture.ts`, `src/tab.ts`, `src/alert.ts` | Capture popup, collapsed edge tab, alert overlay |
| `index.html`, `capture.html`, `tab.html`, `alert.html` | One page per window (Vite multi-page) |
| `src/cloud.ts` | Settings → Cloud sync: sign in (browser, loopback + PKCE), status, "sync now" |
| `cloud/` | The Worker: `src/index.ts` (routes, who is calling), `src/auth.ts` (Better Auth on D1, tenants), `src/tenant-do.ts` (one Durable Object per tenant), `src/vault.ts` (the notes as Markdown files in R2 under `t/<tenant>/md/`, rebuilt by the object's alarm after a sync; `buildVault` is pure, and `VAULT_VERSION` in `tenant-do.ts` must be bumped when its output changes; `[[Topic]]` and `#tag` are matched there and in `renderInline`, keep the two patterns the same), `src/mcp.ts` (`POST /mcp`: read-only tools over the vault for AI clients; OAuth comes from Better Auth's `mcp` plugin in `auth.ts`, sign-in and approval happen on `web/public/connect.html`), tests. Security rules to keep: `/api/auth/*` serves only the routes in `AUTH_ROUTES` (`index.ts`), so a new Better Auth route must be added there on purpose; `/mcp` accepts only tokens issued for it and those tokens open nothing else; no tool or route takes a tenant from the request. Pages under `web/public` run under the CSP in `_headers`, which allows no inline script: page code lives in its own `.js` file. `public/` is build output |
| `web/` | The mobile web app: `index.html`, `src/main.ts` (page, sign-in, toolbar), `src/store.ts` (IndexedDB + sync), `src/core.ts` (pure merge code, twin of the Rust), `src/shim/` (stand-ins for the Tauri imports), `public/` (sign-in page `device.html`, service worker, manifest) |
| `vite.web.config.ts` | Builds `web/` into `cloud/public` with the Tauri imports aliased to the shims |
| `shared/protocol.ts` | Wire types shared by the Worker and (later) the web app; `sync.rs` mirrors them |
| `.codeden/` | CodeDen: `project.json` (setup, dev server, checks) and `VISION.md` (goals, protected areas); see "Working under CodeDen" |
| `docs/sync-architecture.md` | Design for cloud sync, backup and multi-tenancy on Cloudflare; §12 says what is built |

Windows are declared in `src-tauri/tauri.conf.json`; every window label must
also be listed in `src-tauri/capabilities/default.json`.

## Working on it

- This is a **Windows** project in a PowerShell terminal. Give commands as
  `cd D:\deskpad; npm run tauri dev`, not Unix paths. Rust lives at
  `~/.cargo/bin`; in Git Bash export that onto `PATH` first.
- `npm run tauri dev` serves the frontend on port 1420 and rebuilds the Rust
  side on change. **Only one Deskpad can run at a time**: a second instance
  fights the first for the right edge and the Ctrl+Space shortcut. Quit the
  installed app from its tray icon before running dev, and vice versa.
- Checks: `cargo test` in `src-tauri` (marker parsing, store safety, archive, ranks, sync merge), `npx tsc --noEmit -p .` and `npx vite build` at the root. `npm run test:web` (the web app's merge code in Node) and `npm run build:web`. In `cloud/`: `npx tsc --noEmit`, `npm test` (Worker against `wrangler dev`: sync, accounts, device flow, isolation) and `npm run test:desktop` (the Rust engine against `wrangler dev`). `npm run deploy` there builds the web app and deploys. Both start and stop their own server on ports 8799/8798; if a run is killed midway, stop leftover `workerd.exe` processes before the next one or it will talk to the old server.
- UI changes can be exercised without the native app by opening
  `http://localhost:1420/` in a browser and installing a mock
  `window.__TAURI_INTERNALS__` whose `invoke` implements the commands the page
  calls. `alert.html` exposes `window.__alertShow(meeting)` for the same reason.
- Never send synthetic keyboard input to test the app; it lands in whatever
  window has focus. Synthetic mouse clicks on Deskpad's own window are fine.
- **Never start Deskpad, `npm run tauri dev`, or the installer from a shell
  that runs inside a packaged (MSIX) app**, such as the terminal embedded in
  the Claude desktop app. See "Packaged-app sandboxes" below. To launch from
  such a shell anyway, hand the exe to Explorer, which starts it outside the
  sandbox: `explorer.exe "D:\path\to\Deskpad_x.y.z_x64-setup.exe"`. Both
  the app and the installer refuse to run when they detect the sandbox.

## Working under CodeDen (agent sessions and the factory)

The repo is set up for [CodeDen](https://github.com/leonvanzyl/codeden), which
runs each agent session in its own git worktree under `~/.codeden/wt/` on its
own branch. `.codeden/project.json` lists the setup commands, the dev server
and the checks; `.codeden/VISION.md` holds the goals and protected areas the
factory works against. `.github/workflows/ci.yml` runs the same checks on every
pull request (Windows runner).

- **Routine agent work stays isolated.** Test UI on the Vite dev server with
  a mocked `__TAURI_INTERNALS__` (see "Working on it"). Only one Deskpad can
  own the screen edge and Ctrl+Space, and every native build uses the same
  `%APPDATA%\com.jgentes.deskpad\` on that Windows account. Once desktop
  changes pass their checks, use the local Windows delivery procedure below.
- The Vite dev server uses port 1420 with `strictPort`, so only one session at
  a time can run it. If it is taken, say so; don't change the port.
- `cloud`'s `npm test` and `npm run test:desktop` use fixed ports 8799/8798,
  so they are not in the checks. Run them only when the Worker changed, and
  only one at a time.
- Never deploy (`npm run deploy`, `wrangler deploy`), never touch production D1
  or R2, and never publish a release; those are the user's. Secrets
  (`cloud/.dev.vars`, `cloud/.admin-key.txt`, `cloud.json`) are gitignored and
  absent from worktrees on purpose.
- Every `cargo test` in a fresh worktree builds Tauri from scratch, which takes
  minutes and a few GB under `src-tauri/target`; that is expected.
- Credentials are set up through real sign-in flows (browser + loopback,
  OAuth), never by asking the user to paste a token or key.

### GitHub pull requests

Merge verified Deskpad pull requests into `main` as part of delivery. In
Mira's Deskpad workspace, the founder authorizes these merges without a
separate approval. Review the full diff, confirm the PR is ready and in
scope, and verify the relevant checks against its current head commit.

Wait for in-progress checks. Follow GitHub's branch rules and required reviews.
Resolve in-scope failures or conflicts and verify the updated head before
merging. Use the checked head SHA (`gh pr merge --match-head-commit <sha>`),
then confirm GitHub marks the PR as merged. Report the PR and merge commit,
or the specific blocker if it cannot be merged.

## Packaged-app sandboxes (why data once "reverted")

A process that runs inside an MSIX-packaged app's process tree inherits that
package's identity, and Windows then redirects its `%APPDATA%`,
`%LOCALAPPDATA%` and Start Menu writes into
`%LOCALAPPDATA%\Packages\<package>\LocalCache\{Roaming,Local}`. Reads fall
through to the real folders until a file has been written there, after which
the private copy wins. Deskpad is not packaged, so this only happens when it
is launched from such a shell. The effects, all seen on 2026-10-31/11-01 after
the installer was run from the Claude desktop app's terminal:

- the installer put `deskpad.exe` and its uninstaller under
  `...\LocalCache\Local\Deskpad\` while the real `%LOCALAPPDATA%\Deskpad`
  stayed empty, and the Start Menu shortcut went to the redirected Start Menu;
- the relaunched app read and wrote `...\LocalCache\Roaming\com.jgentes.deskpad\`,
  a private fork of `tasks.json`, `archive.json` and `settings.json`;
- its autostart code wrote the *real* HKCU Run entry (that key is not
  redirected) pointing at the hidden exe, so the next sign-in launched that
  exe outside the sandbox, which read the real, now stale, data folder: the
  outline "reverted" to before the archive, and settings to older values.

Guards, keep them: `refuse_if_sandboxed` in `lib.rs` runs before anything is
loaded and exits with a message box, and the NSIS template's `.onInit` does
the same check and aborts. Both detect the sandbox behaviourally (write a
probe file, look for it under `Packages\*\LocalCache`), because a process in
this state reports no package identity (`GetCurrentPackageFullName` returns
APPMODEL_ERROR_NO_PACKAGE) even though its writes are redirected. If
you ever need to inspect the real folders from a sandboxed shell, a UNC path
(`\\localhost\C$\Users\<user>\AppData\...`) bypasses the redirection, and
`Invoke-CimMethod -ClassName StdRegProv` reads the real registry.

## Data safety rules (keep these intact)

User data lives in `%APPDATA%\com.jgentes.deskpad\` (`tasks.json`,
`archive.json`, `day_events.json`, `settings.json`, `google_tokens.json`,
`backups\`, `images\`, and for sync `cloud.json` (server address and this
PC's session token; a secret, never echo or commit it) and `sync_state.json`). The
installed app and the dev build share it.

1. **Register state before windows exist.** `Store` and `Google` are loaded in
   `run()` before `tauri::Builder` runs, because config windows are created
   before the `setup` hook and the webview can call commands in that gap.
2. **The frontend never saves before a successful load.** `outline.ts` sets
   `loaded` only after `list_items` succeeds; `flushSave` is a no-op before
   that. Startup loads retry instead of falling back to defaults.
3. **Writes are atomic** (`write_atomic`: temp file + rename), the outline gets
   a daily backup (`backup_daily`, newest 30 kept), and a file that fails to
   parse is moved aside as `*.corrupt-<timestamp>` rather than overwritten.
4. **Debug builds never touch autostart.** `apply_autostart` returns early
   under `cfg!(debug_assertions)`; otherwise the Run key ends up pointing at
   `target\debug\deskpad.exe`, which needs the Vite server. On every launch
   `sync_autostart_on_launch` makes the release build re-assert its Run entry
   when autostart is on, and makes a debug build delete a Run entry that
   points at a `target\debug` path (left behind by builds older than the
   guard). Keep both halves.

5. **The sidebar's whole-list save is merged, not trusted.** `set_items` goes
   through `Store::set_from_frontend`, which compares the incoming list with
   what the sidebar last loaded (`Store.seen`) and only takes rows the user
   touched, added or removed. Without it a save racing a pull (or the capture
   popup) would delete or revert rows the sidebar had not seen yet.
6. **Sync never deletes in bulk unasked.** A cycle that finds more than half
   of the synced rows gone locally stops with an error (`CycleError::MassDelete`)
   until the user confirms in Settings. A lost or reset `tasks.json` must not
   empty the cloud copy.

If you add a new persisted file, use `load_json` and `write_atomic`.

## Installer: one click, no prompts

`npm run tauri build` produces a single NSIS installer,
`src-tauri/target/release/bundle/nsis/Deskpad_<version>_x64-setup.exe`
(`bundle.targets` is `["nsis"]`; the MSI target was dropped on purpose).

Double-clicking it must install **without any interaction**: no wizard pages,
no "create desktop shortcut" or "launch app" checkboxes, no "app is running"
dialog. It closes a running Deskpad, copies the new build, and relaunches it.

### Local Windows delivery

Every task that changes the Deskpad desktop app includes local delivery on the
founder's Windows PC by default. This applies to Mira tasks in this workspace
and its worktrees. Follow any explicit instruction to defer installation. For
documentation-only, cloud-only, and web-only changes, run the relevant checks.

1. Build on an authorized Windows host from the exact checked local commit.
   Start from the latest delivered source so the update keeps earlier local
   fixes. Check the installed version and increment `src-tauri/tauri.conf.json`
   for the new build. Run `npm ci` and `npm run tauri build` from a clean
   checkout of the commit. For a WSL worktree, an isolated Windows staging
   directory containing an archive of the commit also works. Keep WSL
   automount and interop settings as configured.
2. Keep the NSIS installer and its SHA-256 with the delivery record under
   `%LOCALAPPDATA%\Deskpad-delivery\<version>\`. Launch that exact installer
   through Explorer on the founder's Windows account, outside any packaged-app
   sandbox. Use the ordinary current-user update. Let the installer close and
   relaunch Deskpad, keeping the existing app data in place.
3. Verify that one relaunched Deskpad process is running from
   `%LOCALAPPDATA%\Deskpad\deskpad.exe` at the expected version. Extract
   `deskpad.exe` from the exact installer and compare its SHA-256 with the
   installed executable. Tauri sets an NSIS bundle marker in the installer
   payload, so the loose release executable can have a different hash. Record
   and report the source commit, running version, installer path and hash,
   and verification results.
4. Keep the delivered source in the primary local Deskpad checkout so future
   Mira tasks inherit the code and these instructions. When the primary branch
   is an ancestor of the delivery commit and its checkout is clean, advance
   it with a fast-forward. Preserve other work if integration is needed.

If installation or verification is blocked, report local delivery as pending
and provide the built installer if available. Release publication, manual CI
dispatch, deployment and production changes require separate authorization.

### Installer implementation

This is done with `bundle.windows.nsis.template = "nsis/installer.nsi"`, a
copy of Tauri's stock template with four changes, all marked `; Deskpad:`:

- `.onInit` first probes for app-data redirection and aborts with a message
  box when the installer runs inside a packaged app's sandbox (see
  "Packaged-app sandboxes" above).

- `.onInit` unconditionally sets `$PassiveMode 1` (the stock template only
  does this for the `/P` flag). Passive mode skips every page via
  `SkipIfPassive`, and the `CheckIfAppIsRunning` macro kills the running app
  instead of prompting.
- `.onInit` also unconditionally sets `$UpdateMode 1`. Otherwise installing
  the same version takes the reinstall page's "uninstall first" branch (the
  page is skipped, so its choice variable is never set) and the previous
  uninstaller deletes the HKCU Run autostart entry. Update mode overwrites in
  place and preserves it.
- `.onInstSuccess` always relaunches the app with `nsis_tauri_utils::RunAsUser`
  (the stock template requires `/R`).

`installMode` is `currentUser`, so no UAC prompt either.

The relaunch races the shell: the old Deskpad is killed and the new one starts
at once, while Explorer still holds the dead window's AppBar strip, so the new
window gets docked one sidebar-width inboard. `appbar.rs` handles this: the
AppBar registers a callback message and the window is subclassed, so on
`ABN_POSCHANGED`, `WM_SETTINGCHANGE` or `WM_DISPLAYCHANGE` it re-docks whenever
it is not flush with the monitor's right edge (`needs_redock`), and
`schedule_redock_checks` in `lib.rs` sweeps a few times after launch in case the
shell drops the stale strip silently. Keep both when touching docking.

Waking from sleep displaces the window the same way: the display comes back in
steps and the shell moves AppBars after the first notification was answered
(and a second notification inside the 500 ms echo guard is ignored). So the
subclass also listens for `WM_POWERBROADCAST` resume and `WM_DPICHANGED`, and
every notification that is not an echo of our own dock starts a one-second
`SWEEP_TIMER` that re-checks for 12 ticks; a `SLOW_TIMER` re-checks every 20 s
as a last resort. Both skip while `STUCK` says a re-dock could not reach the
edge (another AppBar owns it). `redock_if_displaced` re-registers the AppBar
only when the strip is gone; while the shell still holds it, the window is
just moved back with `SetWindowPos`. A full re-registration in that state
makes the shell bounce the window inboard again within ~60 ms, and combined
with a sweep restarted by the echo that produced a sidebar flashing once a
second (seen 2026-11-04 after a wake).

**When bumping `@tauri-apps/cli`**, re-copy the template from the matching tag
(`crates/tauri-bundler/src/bundle/windows/nsis/installer.nsi` at
`tauri-cli-v<version>`), re-apply the four marked changes, and keep the header
comment current. Then build and run the installer against a running Deskpad
and confirm: it exits within a few seconds, the only window is the progress
page, the old process is gone, a new one is running, and the `Deskpad` value
under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` still points at
the installed exe.

Bump `version` in `src-tauri/tauri.conf.json` for each release.

## Conventions

- Theme: `src/styles.css` defines every color as a token on `:root` (dark) and
  overrides them under `@media (prefers-color-scheme: light)`; WebView2 maps
  that query to the Windows app theme, and no window pins a `theme` in
  `tauri.conf.json`. Use the tokens (`--border`, `--hover`, `--shadow`, …);
  never write a literal color in a rule.
- Commands return `Result<_, String>` with user-readable messages; the
  frontend shows them verbatim.
- Frontend code relays `console.error` and uncaught errors to the backend via
  `log_js`, which prints `[js:<label>]` in the dev terminal. Check there first
  when something looks inert.
- Google: read scope `calendar.readonly` plus write scope `calendar.events`.
  Calendar access normally comes with the Deskpad account: signing in is
  "Continue with Google" on the Worker, whose consent includes both scopes,
  and `use_account_calendar` in `lib.rs` (called at the top of every command
  that talks to Google) keeps a short-lived token from
  `GET /api/v1/google-token` in `Google.account`. The older direct connection
  (this PC's own Desktop OAuth client and `google_tokens.json`) still works
  and is used only when no account token is present; in Settings it sits
  under "Connect a calendar without an account". `google_status` means "a
  calendar is available either way", `google_direct` means the direct
  connection exists. `can_write()` gates event creation.
- Weather (`weather.ts`) is frontend-only and keyless: `setWeather(city, unit)` is called at startup and after every settings save, does nothing for an empty city, geocodes the city once (cached), and asks Open-Meteo for current conditions plus the day's high, low and rain chance. If that fails or stalls for 8 s it falls back to MET Norway, which has no rain chance. Both answers are reduced to one `Kind` so the icon and wording don't depend on the provider. Open-Meteo's free tier is for non-commercial use; revisit before a public launch.
- Alert timing lives in `main.ts` (`ALERT_LEAD` = 120 s, `ALERT_GRACE` = 300 s).
- Calendar windows are chosen by the frontend: `get_meetings(from, to)` takes
  unix seconds, and `main.ts` always keeps today + tomorrow loaded (`meetings`,
  which drives alerts) plus the browsed day (`dayMeetings`) when it is another
  one. `tomorrow_until_hour` replaced the old rolling look-ahead.
- Rows move by dragging their bullet or checkbox (`watchDrag` and friends in
  `outline.ts`, pointer events, mouse and pen only). The pointer's height picks
  a gap between the visible rows that are not part of the dragged block, and its
  x position picks the nesting level there (`computeDrop`: from the next row's
  depth up to the previous row's depth plus one). `moveBlock` splices the row
  and its descendants out and back in as `(parent, after)`, so nothing but
  `items` changes and saving, ranks and syncing need no special case. A click
  that ends a drag is swallowed (`justDragged`), a drag that would land where
  the row already is draws no line and does nothing, and a drop into a folded
  row opens it. Touch is not handled: a finger scrolls the list.
- Fold state (which parents are collapsed) is a view preference kept in
  `localStorage` (`deskpad.collapsed`), never in `tasks.json`.
- Rows nest to any depth through `parent`, and `tasks.json` is kept in
  pre-order (every row directly followed by its descendants). `normalize`
  (in both `outline.ts` and `store.rs`) re-establishes that after a load or a
  restore and makes orphans and cycle members top-level; `archive_items`
  takes all descendants. Nesting is drawn with the `--depth` custom property
  on `.row`, in the sidebar and the journal alike.
- Row text is plain with a Markdown subset (`**`, `*`/`_`, `~~`, backticks,
  `[label](url)`), rendered by `renderInline` while a row isn't being edited
  and shown raw while it is (`showLinked` keeps the raw text in `data-raw`,
  `plainText` restores it on focus). `parseClipboard` in `paste.ts` turns
  pasted HTML (lists → nesting, `li[role=checkbox]` → tasks, inline styles
  from Google Docs/Word → markers) or plain lines into rows; a one-line paste
  without markers is left to the browser. `strip_inline` in `store.rs` keeps
  markers out of calendar event titles.
- Pasted images are files, not data URLs: `onPaste` sends the clipboard file's
  bytes as the raw IPC body to `save_image` (extension in the `x-ext` header),
  which writes `images\<sha256 prefix>.<ext>` once (same bytes → same file)
  and returns the name; the row text gets `![](img:<name>)`. `pasteImage`
  commits the row at once (blur), shows a `.pic-wait` spinner in it while
  `pendingPics` holds the row, then splices the marker in at the old caret
  and refreshes, so the picture appears rendered without a focus change.
  `renderInline`
  turns that into `<img class="pic">` whose `src` comes from the resolver
  `initImages` installs (`convertFileSrc` on `image_dir` + name, served by
  Tauri's asset protocol, enabled in `tauri.conf.json` with scope
  `$APPDATA/images/**` and the `protocol-asset` cargo feature). One file per
  image: `.row .txt img.pic { max-width: 100% }` scales it to the column, so
  no thumbnails exist. Nothing deletes image files when rows go; they are
  small and deduplicated. `strip_inline`/`stripInline` drop the marker.
- Sync (`sync.rs`, design in `docs/sync-architecture.md`): local files stay
  the working copy. No command is hooked; a cycle diffs the store (outline +
  archive as wire rows, day events) against `SyncState.base`, the per-row copy
  last agreed with the server, stamps what differs (`pending`, a hybrid clock)
  and pushes it with tombstones for vanished rows. `apply_rows` folds the
  answer in unless the row changed locally since the copy sent or agreed.
  `plan_rows`/`apply_rows`/`plan_days`/`apply_days` are pure and tested with
  two simulated devices; keep them pure. The loop (`run`) pushes two seconds
  after `Store.version` stops moving and pulls every minute; it idles until
  the PC is signed in. Signing in (`sync::sign_in`, command
  `cloud_sign_in`) is a loopback redirect with PKCE: the app listens on
  127.0.0.1 at a random port and opens `/device?challenge&port&state`; after
  Google and a click on Connect, `POST /api/v1/link/approve` (browser session
  only) stores a one-time code and sends the browser to
  `http://127.0.0.1:<port>/callback`, and the app trades code + verifier at
  `POST /api/v1/link/token` for a Better Auth session token. The code can only
  reach the machine whose browser approved, so an approval link someone sends
  you gets them nothing. Do not bring back the device-code flow (RFC 8628): it
  let anyone start a sign-in and phish the approval. Nothing is typed into
  the app. The browser step is Google only:
  sign-in and sign-up are one button, by design. Do not add a second way in
  or a separate registration path. A 401 drops the dead token so
  Settings offers Sign in again. `Item.rank` orders siblings across devices: the list
  order is the truth locally (`rank::repair` in `save_items` re-ranks only
  moved or new rows), and after a pull siblings are sorted by rank. The
  frontend never sets `rank`. New row ids on both sides are the clock in
  microseconds with a random last three digits (`new_id`, `newItem`).
- The web app (`web/`) reuses the outline by aliasing, not by a fork: keep
  `src/outline.ts`, `text.ts`, `paste.ts`, `schedule.ts`, `images.ts` free of
  anything but the three Tauri imports the shims cover (`invoke`,
  `convertFileSrc`, `listen`, `openUrl`) and the element ids `#outline`,
  `#task-count`, `#btn-clear-done`. A new backend command the outline calls
  needs a case in `web/src/shim/core.ts`. `web/src/core.ts` must change with
  `rank.rs`, `set_from_frontend` and `plan_rows`/`apply_rows`; the two rank
  implementations must keep producing the same strings.
- Settings save themselves: every control in the dialog writes the whole form
  on `change` (`saveSettings` in `main.ts`, serialized through `saveChain`).
  There is no Save or Cancel; add new controls inside `#settings-form` and
  they are picked up.
- Days are the record, the outline is the workspace. A row's day is derived
  from `created_at` (local), `done_at` is set/cleared by the frontend when a
  task is toggled, and `schedule.start` places it on a day. The journal
  (`list_journal`) sees live and archived rows together; archiving only
  removes a row from the outline. The sidebar calls `record_day_events(day,
  meetings)` after every calendar load so `day_events.json` holds each day's
  events as last seen; the journal prefers a live `get_meetings` and falls
  back to that file (labelled "as recorded"). The journal window is created
  hidden and only ever hidden on close (`open_journal` shows it); `show_item`
  brings the sidebar back and focuses a row (`focus-item` event).
- Scheduling: only the frontend parses language (`src/schedule.ts`,
  `parseSchedule(text, now)`; it is pure, so test it with
  `node --experimental-strip-types` and a fixed `now`). The outline runs it
  when a row is committed (Enter, blur) and the capture popup on submit; the
  backend's `schedule_item(id, start, end, all_day)` creates or patches the
  Google event and stores `Item.schedule { start, end, all_day, event_id }`,
  `unschedule_item(id)` deletes the event and clears it. Both emit
  `items-changed` and `calendar-changed` (the sidebar reloads meetings on the
  latter). A failed create keeps the schedule locally with `event_id: null` so
  the typed time isn't lost; the badge shows it is off the calendar. Archiving
  or completing a scheduled task leaves its event alone.
