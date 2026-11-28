# Mochi Desktop Assistant --- Project Specification

**Document type:** Product and technical specification\
**Project name:** Mochi Desktop Assistant\
**Desktop platform:** macOS (initial target; Apple Silicon tested as the
current development machine)\
**Application framework:** Electron\
**Status:** Rebuild / fresh-session handoff\
**Last updated:** 28 November 2026

------------------------------------------------------------------------

## 1. Project overview

Mochi is a small desktop companion for macOS. Its main visual feature is
a cute cat character that appears as a floating desktop pet, rather than
as a conventional full-size application window. Mochi is also intended
to act as a reminder assistant.

The immediate project goal is to get a reliable Electron application
running, display the floating cat on the desktop, and then build
reminder functionality around it.

This document describes the intended product. It does **not** claim that
the features below are already implemented.

## 2. Product goals

1.  Show Mochi as a small, unobtrusive floating cat on the Mac desktop.
2.  Keep Mochi visible above ordinary application windows when
    appropriate.
3.  Let the user interact with the cat without opening a large
    application window.
4.  Provide a simple way to create, view, and dismiss reminders.
5.  Deliver desktop notifications for reminders, subject to macOS
    notification permissions.
6.  Start reliably with a clear development workflow and understandable
    error messages.

## 3. Target environment and known project context

Known from the previous development session:

-   Development computer: MacBook Air running macOS.
-   Hardware architecture: Apple Silicon (`arm64`).
-   Shell: `zsh`.
-   Node.js was installed through `nvm` because the account could not
    use `sudo` and Homebrew could not be installed into `/opt/homebrew`.
-   Node.js version observed: `v26.13.1`.
-   Project folder: `mochi-desktop-assistant 3`, located under
    `~/Documents/`.
-   Existing project files observed:
    -   `README.md`
    -   `package.json`
    -   `main.js`
    -   `preload.js`
    -   `src/`
-   Electron package version observed in `package.json` / npm output:
    `35.7.5`.

### Important installation issue from the previous session

Electron's npm package had been installed, but its application binary
was incomplete:

-   `node_modules/electron/path.txt` was missing.
-   `node_modules/electron/dist/version` contained `35.7.5`.
-   The file at
    `node_modules/electron/dist/Electron.app/Contents/MacOS/Electron`
    was reported as an arm64 Mach-O executable, but was only about 50
    KB.
-   `node_modules/electron/dist/Electron.app` occupied only about 308
    KB.
-   Running `node node_modules/electron/install.js` exited with code `0`
    but did not create `path.txt`.
-   `npm install-scripts ls` reported no packages with unreviewed
    install scripts.
-   `npm config get ignore-scripts` returned `false`.

This indicates an incomplete Electron download/extraction, not a
confirmed application-code bug. Do not treat the previous `Electron.app`
folder as a valid installation. Diagnose the install process and its
download/cache output before debugging the UI.

## 4. Functional requirements

### 4.1 Floating desktop cat

**Required:**

-   Display a compact cat character in a transparent, frameless window.
-   Keep the window above normal windows when the user enables that
    behavior.
-   Avoid showing a normal app frame, title bar, or taskbar/dock entry
    where practical and supported by macOS.
-   Keep the cat's visible area limited to the character and any small
    controls; transparent areas should not block desktop interaction.
-   Allow the user to reposition Mochi by dragging the character.
-   Provide a reliable way to hide, show, and quit the application.
-   Ensure the window is not accidentally invisible off-screen after
    display changes.

**Suggested initial window behavior:**

-   Small square window, approximately 250--320 px per side.
-   `frame: false`
-   `transparent: true`
-   `alwaysOnTop: true`
-   `resizable: false` initially
-   `skipTaskbar: true` where supported
-   Use an appropriate macOS window level / visibility strategy only
    after testing actual behavior on macOS.

Do not assume that `alwaysOnTop` alone guarantees the desired
desktop-layer behavior. macOS Spaces, full-screen apps, Mission Control,
and window levels can affect the result. Test on the target Mac.

### 4.2 Cat character and interaction

**Initial version:**

-   Show a friendly, cute cat character (working name: Mochi).
-   Include a simple idle animation or subtle motion if suitable assets
    are available.
-   Provide a visual response to user interaction, such as a small
    reaction or status bubble.
-   Keep interactions simple and avoid blocking the desktop.

**Asset guidance:**

-   Keep character assets in a clearly named directory under `src/` (for
    example, `src/assets/`).
-   Use original, licensed, or user-provided artwork.
-   Keep animation lightweight; do not require a large game engine.

### 4.3 Reminders

The reminder feature is an intended core capability. Build it in small,
testable steps.

**Minimum viable reminder behavior:**

-   Create a reminder with a title/message and date/time.
-   Display a list of pending reminders.
-   Allow a reminder to be marked complete or dismissed.
-   Notify the user when a reminder becomes due.
-   Handle invalid or past dates clearly.
-   Avoid duplicate notifications for the same reminder.
-   Persist reminders across application restarts.

**Later enhancements (optional):**

-   Recurring reminders.
-   Snooze.
-   Categories or priorities.
-   Quick reminder entry from the cat.
-   A small reminder panel or popover.
-   Launch at login, only with clear user consent and an obvious
    setting.

### 4.4 Notifications

-   Use Electron's supported notification API or an appropriate macOS
    integration.
-   Request or explain notification permission where required.
-   Do not claim a notification was delivered if macOS suppresses it.
-   Provide an in-app fallback (for example, a visible Mochi status
    bubble) where possible.

### 4.5 Persistence

-   Store reminders and user preferences locally.
-   Use a small, transparent storage approach appropriate to the app's
    scale.
-   Validate data when loading it.
-   Handle missing, malformed, or older data safely.
-   Do not store sensitive information unnecessarily.

## 5. User experience and visual direction

-   Personality: cute, friendly, calm, and unobtrusive.
-   Main focus: the cat, not a dashboard.
-   Interaction should be discoverable without clutter.
-   Text should be short and readable.
-   Provide clear states: idle, reminder due, reminder completed, and
    error.
-   The cat should not cover important controls or make the desktop
    difficult to use.

## 6. Suggested technical architecture

Use Electron with a clear separation between the main process, preload
bridge, and renderer UI.

``` text
mochi-desktop-assistant/
├── README.md
├── SPEC.md
├── package.json
├── package-lock.json
├── main.js                 # Electron main process and window lifecycle
├── preload.js              # Narrow, safe API exposed to renderer
└── src/
    ├── index.html          # Renderer entry point (if using plain HTML)
    ├── renderer.js         # Renderer UI logic (suggested)
    ├── styles.css          # Renderer styles (suggested)
    └── assets/             # Cat artwork, icons, animations (suggested)
```

This is a suggested target structure, not a claim that all these files
already exist. Inspect the current `src/` directory before creating or
renaming files.

### Main process (`main.js`)

Responsibilities:

-   Create and manage the transparent floating `BrowserWindow`.
-   Load the renderer entry point.
-   Control window visibility, positioning, and lifecycle.
-   Schedule and trigger reminder notifications.
-   Read/write persisted reminder data.
-   Handle safe IPC requests from the renderer.
-   Log startup and runtime errors in a useful way.

### Preload (`preload.js`)

Responsibilities:

-   Expose a small, explicit API through `contextBridge`.
-   Provide only the IPC methods the renderer needs.
-   Validate arguments where practical.
-   Never expose unrestricted Node.js APIs or the raw `ipcRenderer`
    object.

### Renderer (`src/`)

Responsibilities:

-   Render Mochi and its interactions.
-   Display reminder UI and status.
-   Call the narrow preload API.
-   Avoid direct filesystem access and Node.js integration.

### Electron security defaults

Use secure defaults unless there is a documented, tested reason not to:

``` js
webPreferences: {
  preload: path.join(__dirname, "preload.js"),
  contextIsolation: true,
  nodeIntegration: false,
  sandbox: true
}
```

Confirm compatibility with the chosen preload implementation and
Electron version. Do not enable `nodeIntegration` merely to make an
example work.

## 7. Suggested implementation milestones

### Milestone 1 --- Reliable app launch

-   Confirm Node.js and npm work in the current shell.
-   Install project dependencies.
-   Install a complete Electron binary for macOS arm64.
-   Confirm `npm start` launches a basic Electron window.
-   Confirm the renderer file path is correct.
-   Add clear startup error logging.

**Acceptance criteria:** `npm start` launches the app without
`electron: command not found`, missing `path.txt`, or binary-load
errors.

### Milestone 2 --- Floating Mochi

-   Create a transparent, frameless window.
-   Render a placeholder cat image or simple character.
-   Verify it appears on the desktop.
-   Test always-on-top behavior, dragging, hiding, showing, and
    quitting.
-   Test on multiple Spaces and with ordinary windows.

**Acceptance criteria:** Mochi is visible, can be moved, and can be
hidden or quit reliably.

### Milestone 3 --- Basic interaction

-   Add click/tap reactions.
-   Add a compact reminder panel or interaction menu.
-   Add basic status feedback.

**Acceptance criteria:** The user can interact with Mochi without
opening developer tools or editing files.

### Milestone 4 --- Reminders

-   Create and list reminders.
-   Persist them.
-   Trigger due notifications.
-   Complete or dismiss reminders.
-   Prevent duplicate alerts.

**Acceptance criteria:** A test reminder survives an app restart and
triggers at the expected time while the app is running.

### Milestone 5 --- Polish and reliability

-   Improve artwork and animation.
-   Add settings and notification guidance.
-   Handle app restarts and errors gracefully.
-   Consider launch-at-login only as an opt-in feature.
-   Package the app for local use after development is stable.

## 8. Development and installation guidance

### Node.js

The previous session installed `nvm` under `~/.nvm`, avoiding the need
for Homebrew or administrator access.

For a new terminal session, load nvm if needed:

``` bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Check versions:

``` bash
node -v
npm -v
```

The previous session used Node.js `v26.13.1`. For a fresh setup, prefer
a supported LTS Node.js release unless the project specifically requires
another version.

### Electron installation

From the project root:

``` bash
npm install
```

If Electron is not listed as a development dependency:

``` bash
npm install --save-dev electron
```

Then verify:

``` bash
npm list electron
```

If Electron fails to install correctly:

1.  Read the complete npm output, including the `postinstall` script
    output.
2.  Check whether the package manager has blocked install scripts.
3.  Check Electron's download/cache errors and network access.
4.  Check whether the Electron archive was fully downloaded and
    extracted.
5.  Check that `node_modules/electron/path.txt` exists and points to the
    correct executable.
6.  Re-run the installation only after identifying the cause.

Do not manually create `path.txt` to disguise an incomplete binary. Do
not assume a tiny `Electron.app` folder is a valid installation. Do not
use `npm audit fix --force` as an installation repair step.

### Start the app

The `package.json` should contain a start script similar to:

``` json
{
  "scripts": {
    "start": "electron ."
  }
}
```

Then run:

``` bash
npm start
```

## 9. Safety, privacy, and reliability

-   Keep renderer access restricted.
-   Validate IPC input.
-   Do not execute arbitrary shell commands from renderer content.
-   Do not load untrusted remote webpages into the application.
-   Keep reminders and preferences local unless the user explicitly
    chooses a sync feature.
-   Do not collect analytics or personal data by default.
-   Make quit and hide controls easy to find.
-   Ensure reminders do not create an endless notification loop.

## 10. Definition of done for the first usable version

The first usable version is complete when:

1.  The app starts reliably with `npm start`.
2.  Mochi appears as a small transparent floating cat on macOS.
3.  The user can move, hide, show, and quit Mochi.
4.  A user can create a reminder.
5.  A due reminder produces a notification or a clear in-app alert.
6.  Reminders persist after restarting the application.
7.  The app does not require administrator privileges for normal
    development or use.

## 11. Open questions for the fresh implementation session

Confirm these with the user before making major design decisions:

-   What should Mochi's exact appearance be? Is there an existing image
    or animation to reuse?
-   Should Mochi stay above all windows, or should it behave more like a
    desktop widget?
-   Should clicking the cat open a reminder panel, a menu, or a
    chat-like interface?
-   Should reminders support recurring schedules and snooze in the first
    version?
-   Should the app launch automatically when the Mac starts?
-   Is the app intended only for this Mac, or should it eventually be
    packaged for other users?

------------------------------------------------------------------------

**Handoff note:** Start by inspecting the existing `package.json`,
`main.js`, `preload.js`, and all files inside `src/`. Preserve useful
existing work. First achieve a clean Electron launch, then implement the
floating cat, and only then add reminder functionality.
