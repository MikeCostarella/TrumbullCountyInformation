# TrumbullCountyInformation: agent instructions

Read this before changing anything in this repo. It applies to every coding agent and every
machine (lvp-01, lvp-02).

## What this is

A searchable directory of government, education, health, business, community and news links for
Trumbull County, Ohio, with a strip of the other fleet apps for the county. The links are kept by hand
in this repo; the app list comes from the OhioCounties hub.

- Live: https://mikecostarella.github.io/TrumbullCountyInformation/
- Category (Statehouse manifest): county-information
- One of 88 `<County>CountyInformation` apps that share their code. Plain JavaScript (no TypeScript).

## Fleet standards

This app is held to `C:\projects\FleetStandards\STANDARDS.md`. Before handing work back, run:

```powershell
cd C:\projects\FleetStandards; python tools\fleet_check.py TrumbullCountyInformation
cd C:\projects\TrumbullCountyInformation\react-app; npm run build
```

Both run in **PowerShell**. There is no type check here: the app has no tsconfig. A required check
that fails is a blocker, not a note.

## How Mike works (do these by default)

- Every command gets its `cd` and says whether it runs in **PowerShell** or **cmd**. He uses
  Windows PowerShell 5, so chain commands with `;`, never `&&`.
- Put changes straight into `C:\projects\TrumbullCountyInformation`. No zip deliveries.
- Hand back commit instructions **per repo**: which repo to select in Statehouse UI, the files changed
  and why, then a summary and a description, each in its own fenced code block.
- Leave Statehouse UI clean: 0 dirty, 0 flagged. Resolve stray changes and drop a Discard's stash.

## Fleet rules learned the hard way

From `C:\projects\Statehouse\design\how-this-fleet-goes-wrong.md`:

- **Values copied from another repo** (county name, base path, og:url) compile and deploy green
  while describing the wrong place. After any copy, grep for the source county's name.
- **Report before apply.** Sweeps print what they would change and only write when told to.
- **Suspect the counter before believing the count.** Add the columns up and spot-check one repo per bucket.
- Scripts are pure ASCII. Write files UTF-8 without a BOM.
- Use `git --no-optional-locks status` from the device bridge.

## This repo's specifics

**This is the reference repo for all 88 County Information apps.** A change to the shared files here
reaches every other county the next time the sweeps run, so check it here first (desktop and phone
widths, and a county with many apps) and sweep only when Mike says so.

- This county's own: `react-app/src/data/links.js`, and the search hint and vendor label in
  `react-app/src/config/county.js`.
- Shared, copied FROM here by `Statehouse\scripts\sweep-county-information.py`: `src/App.jsx`,
  `src/index.css`, `src/data/countyApps.js`, `src/components/*.jsx`.
- Copied FROM here by `Statehouse\scripts\sweep-county-information-pwa.py`: `src/main.jsx`,
  `package-lock.json`, `public/favicon.png`, `public/icons/`. That script also holds the templates for
  the other counties' `index.html` tags and `vite.config.js`; if you change either file here, change
  the template there to match.
- The sweeps skip their reference. To refresh this repo's own `config/county.js` (fallback app list),
  name it: `cd C:\projects\Statehouse; python scripts\sweep-county-information.py Trumbull` (PowerShell).
- A new app kind in the hub needs an icon in `src/data/countyApps.js`, or its button shows a link icon.
- The phone-only rules sit at the END of `index.css` on purpose; a media query placed above a base
  rule loses to it.
- `public/og-image.png` is drawn by `Statehouse\scripts\make-voters-og-images.py --kind Information`.
- This file is written by `Statehouse\scripts\write-county-information-claude-md.py`.
