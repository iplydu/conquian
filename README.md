# Conquian Scorecard

A phone-friendly score keeper for Conquian. It works offline and can be added to a home screen like an app.
Games and history are stored on each phone (browser storage). Nothing is sent anywhere.

## Put it online with GitHub Pages (free, ~10 minutes)

1. Create a free account at https://github.com (use a personal email, not a work one).
2. Click **+** (top right) → **New repository**. Name it `conquian`, set it to **Public**, tick **Add a README**, then **Create repository**.
3. In the new repository click **Add file → Upload files**. Drag in everything from this folder
   (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the whole `icons` folder), then **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment* set Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)**, then **Save**.
5. Wait a minute or two and refresh that page. Your link appears at the top, e.g. `https://YOUR-USERNAME.github.io/conquian/`.

Share that link with the group.

## Add it to a phone's home screen

- **iPhone (Safari):** open the link → tap **Share** → **Add to Home Screen**.
- **Android (Chrome):** open the link → tap **Install** on the banner, or the **⋮** menu → **Add to Home screen / Install app**.

After the first visit it works with no signal.

## Updating later

Upload the new `index.html` over the old one. Then open `sw.js`, change `conquian-v1` to `conquian-v2` (v3, v4…), and commit.
Phones pick up the new version the next time the app is opened twice (first open downloads it, second open shows it).
Scores and history are kept through updates.

## Good to know

- History lives on the phone that kept score. Clearing Safari/Chrome website data, or deleting the home-screen app on iPhone, removes it.
- iPhone: the home-screen app and the Safari tab keep separate history, so pick one and stick with it.
