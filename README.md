# Mochi Desktop Assistant 🐈

A macOS desktop companion featuring **Mochi**, a cute floating cat that
can help the user manage reminders.

> **Project status:** Rebuild / fresh-session handoff. The project
> structure exists, but the previous development session did not
> successfully launch Electron. Features described here are goals, not
> confirmed completed functionality.

## What is Mochi?

Mochi is intended to live on the Mac desktop as a small, transparent,
frameless floating cat. The user should be able to see and interact with
Mochi without opening a conventional application window.

The planned reminder assistant will let the user create reminders, see
upcoming tasks, and receive an alert when a reminder is due.

## Main goals

-   Display a cute floating cat on the macOS desktop.
-   Keep the cat above ordinary windows when appropriate.
-   Allow the user to drag, hide, show, and quit Mochi.
-   Provide a simple reminder interface.
-   Save reminders locally so they survive app restarts.
-   Show desktop notifications or an in-app alert when reminders are
    due.

See [`SPEC.md`](SPEC.md) for the detailed product requirements,
technical architecture, milestones, and acceptance criteria.

## Technology

-   **Electron** --- desktop application framework.
-   **Node.js and npm** --- runtime and package management.
-   **HTML, CSS, and JavaScript** --- suggested renderer implementation.
-   **Electron preload + contextBridge** --- narrow, secure
    communication between the renderer and main process.

## Project structure

The following files were present in the previous development session:

``` text
mochi-desktop-assistant/
├── README.md
├── package.json
├── main.js
├── preload.js
└── src/
```

Suggested target structure as the project develops:

``` text
mochi-desktop-assistant/
├── README.md
├── SPEC.md
├── package.json
├── package-lock.json
├── main.js
├── preload.js
└── src/
    ├── index.html
    ├── renderer.js
    ├── styles.css
    └── assets/
```

Inspect the existing `src/` directory before creating files or changing
paths.

## Development setup on macOS

### 1. Open Terminal and enter the project folder

Use the actual path to your project. In the previous session, it was:

``` bash
cd "$HOME/Documents/mochi-desktop-assistant 3"
```

If your folder has a different name or location, adjust the command
accordingly.

### 2. Load nvm

The previous setup installed Node Version Manager (`nvm`) in the user's
home directory because the Mac account did not have `sudo` privileges.

For a new Terminal session, run:

``` bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Check that Node.js and npm are available:

``` bash
node -v
npm -v
```

For a fresh setup, use a supported Node.js LTS release unless the
project requires a different version.

### 3. Install dependencies

From the project root:

``` bash
npm install
```

Electron should be declared in `devDependencies`. If it is not, install
it with:

``` bash
npm install --save-dev electron
```

### 4. Start the app

The `package.json` should include a start script similar to:

``` json
{
  "scripts": {
    "start": "electron ."
  }
}
```

Run:

``` bash
npm start
```

## Previous installation issue

The previous session installed the npm package `electron@35.7.5`, but
Electron did not install completely.

Observed symptoms:

-   `npm start` failed with `Electron failed to install correctly`.
-   `node_modules/electron/path.txt` was missing.
-   `node_modules/electron/dist/version` contained `35.7.5`.
-   The supposed Electron executable was only about 50 KB.
-   `node_modules/electron/dist/Electron.app` occupied only about 308
    KB.
-   Running `node node_modules/electron/install.js` returned exit code
    `0` but did not create `path.txt`.
-   `npm install-scripts ls` reported no packages with unreviewed
    install scripts.
-   `npm config get ignore-scripts` returned `false`.
-   The Mac architecture was identified as Apple Silicon (`arm64`).

This is evidence of an incomplete Electron binary download or
extraction. It is **not** evidence that `main.js` or the renderer code
is broken.

### Troubleshooting priorities

1.  Inspect the complete output of `npm install` and Electron's
    `postinstall` process.
2.  Check the Electron download cache and any network/proxy/download
    errors.
3.  Confirm the Electron archive is complete and extracted.
4.  Confirm the installed binary is a real, complete Electron
    application.
5.  Confirm `node_modules/electron/path.txt` exists after a successful
    installation.
6.  Only then run `npm start` and debug application code.

Do not manually create `path.txt` to hide an incomplete installation. Do
not run `npm audit fix --force` as a way to repair Electron.

## Development order

1.  **Make Electron launch reliably.**
2.  **Display the floating cat** in a transparent, frameless window.
3.  Add dragging, hide/show, and quit behavior.
4.  Add basic cat interactions.
5.  Build reminder creation and listing.
6.  Add local persistence and due notifications.
7.  Polish the artwork, animation, and settings.

## Security principles

-   Use `contextIsolation: true`.
-   Use `nodeIntegration: false`.
-   Expose only the required methods through `preload.js` and
    `contextBridge`.
-   Validate data passed through IPC.
-   Keep reminder data local by default.
-   Do not load untrusted remote content into the app.

## First task in a fresh development session

Inspect these files before changing the project:

``` bash
cat package.json
cat main.js
cat preload.js
ls -la src
```

Then repair and verify Electron installation. Preserve existing project
files and implement the floating cat before adding more complex reminder
features.

------------------------------------------------------------------------

**Detailed requirements:** [`SPEC.md`](SPEC.md)
