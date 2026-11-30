# Ridgeline

An animated mountain homepage. The sky, sun, moon, stars and fireflies follow the real time of day. It has a draggable clock and a Spotify remote widget. It's one file (`index.html`) with no build step.

## Run it locally

Spotify login won't work if you just double-click the file, so serve it instead:

```bash
cd ridgeline
python3 -m http.server 8080
```

Then open **http://127.0.0.1:8080/** and use that address, not `localhost`. Spotify rejects `localhost` redirect URIs.

## Put it on GitHub Pages

1. Create a repo (for example `ridgeline`) and push `index.html` and this README to the `main` branch.
2. In the repo, go to **Settings → Pages → Source: Deploy from a branch → `main` / root**.
3. After about a minute your page is at `https://<your-username>.github.io/ridgeline/`.

## Connect Spotify (Premium required)

1. Go to https://developer.spotify.com/dashboard and click **Create app**.
2. Under **Redirect URIs**, add the exact address of your page, including the trailing `/`. The page's Settings panel shows it with a Copy button. Examples:
   - `http://127.0.0.1:8080/`
   - `https://<your-username>.github.io/ridgeline/`

   You can add both.
3. Under the APIs, tick **Web API**, then save.
4. Copy the app's **Client ID**, paste it into Settings on the page, and click **Save & connect**.

Music plays from your Spotify app or any Spotify device. The widget shows what's playing and controls it, so opening new tabs never cuts the music. If nothing is playing, the widget lists your devices and playlists to start from.

The Client ID is not a secret, and there's no client secret anywhere. Login uses Spotify's PKCE flow, and tokens stay in your browser's localStorage.

## Make it your Safari homepage

Go to **Safari → Settings → General**:
- **Homepage:** your page's URL
- **New windows open with:** Homepage
- **New tabs open with:** Homepage

## Make it your Chrome homepage

Go to **Chrome → Settings** (or open `chrome://settings`):
- **On startup:** choose **Open a specific page or set of pages**, click **Add a new page**, and paste your page's URL.
- **Appearance → Show Home button:** turn it on and enter your page's URL.

Chrome can't open new tabs on a custom page by itself. To get that, install a new-tab redirect extension from the Chrome Web Store and set its URL to your page.

## Saving your settings

Your name, scene, clock options, Client ID and Spotify login are saved in your browser, so you only set them once. They're saved separately for each address, so always open the page at the same one. `http://127.0.0.1:8080/`, `http://localhost:8080/` and your GitHub Pages URL each have their own saved settings.

The browser may still clear them. That happens in private windows, when you clear browsing data, and in Safari if you go 7 days without opening the page. To keep your Client ID and name no matter what, put them in the `CONFIG` block at the top of the `<script>` in `index.html`:

```js
const CONFIG = {
  clientId: 'your-client-id',
  name: 'Your name',
};
```

The Client ID isn't a secret, so this is fine in a public repo. If the saved Spotify login is cleared, click **Connect Spotify** once. Spotify remembers that you approved the app, so you won't need to approve it again.

## Shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| ← / → | Previous / next track |
| T | Cycle scene (Auto, Dawn, Day, Sunset, Night) |
| F | Fullscreen |
| S | Settings |
| Double-click clock | Toggle 12/24-hour time |

Drag the clock anywhere and it remembers the spot.
