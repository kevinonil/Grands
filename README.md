# GRANDS — World Strategy

A browser-based, real-time grand-strategy sandbox. This repository currently contains the first playable foundation, not the full feature list of a commercial-scale grand strategy title.

## Run locally

No build step or package manager is required.

1. Clone or download this repository.
2. Serve the folder over HTTP (service workers do not work reliably from `file://`).
3. Open the local address in a modern browser.

Example with Python:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and `/(root)`, then Save.
4. Wait for the Pages deployment and open the published URL.

The app is static, so GitHub Pages is sufficient. No server or account login is required.

## Controls

- Pause / resume the simulation.
- Simulation speeds: ×1, ×2, ×5, ×10 and ×25.
- Select provinces, inspect their data and switch map overlays.
- Manage taxes, national investment, public services, research and diplomatic relations.
- Save and load the world locally in the current browser.
- The app shell is cached by a service worker for subsequent offline visits.

One simulation tick represents one month. All nations receive economic, demographic, stability and technology updates; AI countries also adjust their broad strategic indicators.

## Architecture

- `index.html`: application shell and semantic UI regions.
- `style.css`: responsive dark strategy-game interface.
- `app.js`: world data, simulation state, UI rendering, AI event generation, local saves and controls.
- `sw.js`: offline application-shell cache.
- `manifest.webmanifest`: installable PWA metadata.

## Current playable scope

- Fictional world with 9 nations and 36 selectable provinces.
- Political, economic, military, population and resource map modes.
- Monthly real-time simulation with pause and speed controls.
- Simplified economic, population, stability, research and diplomacy systems.
- AI-driven national progression and world events.
- Province development, investment, tax policy, welfare and research actions.
- Local save/load and service-worker caching.

## Not implemented yet

This foundation does **not** yet include a geographically accurate world atlas, historical country data, detailed army/navy/air force unit simulation, full trade/production chains, elections/parties/ministers, treaties and negotiation trees, custom scenario editor, multiple named save slots, cloud multiplayer, or a complete combat/occupation/peace system. UI or roadmap mentions must not be mistaken for completed systems. These require additional data, systems and testing.

## Offline and storage notes

The service worker caches the app shell after its first successful online load. Save data uses browser local storage. Browser storage can be cleared by the user or browser, so export/import and IndexedDB-backed multi-slot saves are recommended next steps. A first visit still requires access to the hosted files.

## Development principles

Keep simulation rules in the game-state layer, render UI from state, and avoid coupling game logic to DOM event handlers as the project grows. Add automated tests for simulation determinism, save migrations, province ownership and economic invariants before expanding the world model.
