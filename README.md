# nu-activity-feed for Planets.nu

A tool to log in with your Planets.nu account and view the forum threads you started or replied to, including full thread context and full-text search.
Forked from [player-affinity-tool](https://github.com/derblondehans/player-affinity-tool) by derblondehans.
Thx to Tim Wissemann, who had the idea for this game.
Thx to Joshua, who made it a browser game.
Thx to all supporters of VGA Planets!

---

## Tools

### `my_planets_feed.html` – My Threads (v1.0)
A tool that logs in with your Planets.nu credentials and shows the forum threads you're involved in.

**Features:**
- Log in with your Planets.nu username and password
- Fetches your API key via the official login endpoint
- Loads your activity feed (paginated) and shows only the 20 most recent threads you started or replied to at least once
- Loads the full thread (including replies from other players) for each of your threads
- Replies are collapsed by default and can be expanded per thread
- Each post shows its activity ID, linked to `https://planets.nu/#/activity/<id>`
- Full-text search across all loaded threads and activity
- Non-message activity (e.g. turn events) is listed separately, limited to the 20 most recent

---

## Requirements

- [Node.js](https://nodejs.org) (for the local proxy)
- A modern browser (Chrome, Firefox, Edge)

---

## Setup

### 1. Start the proxy

The Planets.nu API does not support CORS, so a local proxy is required. It runs on `localhost:8765` and forwards requests to `api.planets.nu` via HTTPS.

```bash
node proxy.js
```

You should see:

```
  ✦ VGA Planets CORS-Proxy v1.0.0 läuft
  → http://localhost:8765
```

Keep this terminal window open while using the tools.

### 2. Open the tool

Open  `my_planets_feed.html` directly in your browser (double-click or `File → Open`).

> **Note for Bitdefender / antivirus users:** The proxy runs entirely on your local machine. No data is sent to any external proxy service. If your antivirus blocks `localhost:8765`, add it as an exception.

---

## How it works

```
Browser → localhost:8765 (proxy.js) → https://api.planets.nu
```

The proxy:
- Accepts requests from the browser on `http://localhost:8765`
- Forwards them to `https://api.planets.nu` (tries HTTPS first, falls back to HTTP)
- Handles GZIP decompression
- Adds CORS headers so the browser accepts the response

---

## API Endpoints Used

| Endpoint | Auth required | Description |
|---|---|---|
| `/account/login` | No (credentials in request) | Logs in and returns the account's API key |
| `/account/activity` | Yes (apikey) | Paginated activity feed for the logged-in account |
| `/account/thread` | Yes (apikey) | Loads the full thread (root post + replies) for a given `activityid` |

All endpoints are part of the official [Planets.nu API](https://help.planets.nu/API).

---

## Licenses

### This project
Developed with [Claude](https://claude.ai) (Anthropic). Free to use and modify.

### React 18
MIT License – Copyright (c) Meta Platforms, Inc. and affiliates.
https://github.com/facebook/react/blob/main/LICENSE

### Babel Standalone
MIT License – Copyright (c) 2014-present Sebastian McKenzie and other contributors.
https://github.com/babel/babel/blob/main/LICENSE

### Node.js
MIT License – Copyright Node.js contributors.
https://github.com/nodejs/node/blob/main/LICENSE

### Planets.nu API
Usage in accordance with the official API documentation.
Please respect the [Planets.nu Terms of Service](https://planets.nu/terms).

---

## Screenshots

> *Add screenshots here after first deployment.*

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## Support

Do you enjoy the nu-activity-feed? I build and maintain it in my spare time,
for the fun of the game and for the Planets.nu community.

If it saves you time or makes your turns a little easier, I would be really
happy about your support on
[GitHub Sponsors](https://github.com/sponsors/derblondehans) ❤️

Every contribution, big or small, helps keep the project alive. And if you
cannot or do not want to give money, a star on GitHub or a few words of
feedback are just as welcome.
