# Ski Patrol Emergency Locator (prototype)

A web page that reads the phone's GPS and opens a pre-filled text message to the patrol duty phone. It can be installed to the home screen and opens with no data connection. GPS and SMS don't need data.

## Files

| File | Purpose |
|---|---|
| `index.html` | The app. Set `PATROL_PHONE` near the top of the script. |
| `manifest.json` | Makes it installable ("Add to Home Screen"). |
| `sw.js` | Service worker: caches the app for offline use. |
| `icons/` | Home-screen icons. |
| `.nojekyll` | Tells GitHub Pages to serve files as-is. |

## Deploy to GitHub Pages (browser only, ~5 minutes)

1. Sign in at github.com → **+** (top right) → **New repository**.
2. Name it, e.g. `ski-patrol-locator`. Set it to **Public** (free Pages requires public). Click **Create repository**.
3. On the new repo page click **uploading an existing file**. Drag in **the contents** of this folder (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, and the `icons` folder). Click **Commit changes**.
   - `.nojekyll` is a hidden file. If your computer hides it, skip it; the site works without it.
4. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**. Click **Save**.
5. Wait 1–2 minutes and refresh. The URL appears at the top of that page:
   `https://<your-username>.github.io/ski-patrol-locator/`

## Test on your phone

1. Open the URL in Safari (iPhone) or Chrome (Android). Tap **Allow** when asked for location.
2. Tap **SEND LOCATION VIA SMS**. Your Messages app should open with the text filled in. Send it to yourself first by temporarily changing `PATROL_PHONE`.
3. Install it: iPhone: Share → **Add to Home Screen**. Android: ⋮ menu → **Install app** / **Add to Home screen**.
4. Offline test: open it once online, then turn on Airplane Mode (leave Location on), reopen from the home screen. The page should load and get a GPS fix.

## Updating

Edit files in GitHub (pencil icon) or re-upload. **Also bump `CACHE_VERSION` in `sw.js`** (e.g. `v1` → `v2`) so installed phones pick up the change. Phones fetch updates the next time they open the app with data.

## Notes

- The repo is public, so the patrol phone number in `index.html` is visible to anyone.
- Location only works over `https://`. GitHub Pages provides that automatically.
- If the location permission was denied once, it must be re-enabled in the phone's settings for that site (iPhone: Settings → Safari → Location / Settings → Privacy → Location Services → Safari Websites).
