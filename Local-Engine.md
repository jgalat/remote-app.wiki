# Local Engine (Pro, Beta)

The **Local Engine** is an embedded BitTorrent client that runs **inside the app itself**, using [libtorrent4j](https://github.com/aldenml/libtorrent4j) (Java bindings for [libtorrent](https://www.libtorrent.org/)). With it enabled, the phone *is* the torrent server — no remote Transmission or qBittorrent instance required.

This is a [[Pro]] feature and is currently in **beta**.

> **Beta warning** — the engine is new and the API surface around it (settings, permissions, background behavior) may change between releases. Use it for casual downloads first; do not rely on it as your only seedbox.

## What it is

When you add a "Local" server, the app spins up an in-process libtorrent4j session and exposes it through the same `TorrentClient` interface used for [[Transmission]] and [[qBittorrent|Multi-Server]] adapters. From the rest of the app's perspective (torrent list, [[Torrent Details]], [[Server Configuration]], notifications, [[Search]]), the local engine looks like just another server.

Key properties:

- **No network setup** — there is no host, port, path, or authentication to configure. The engine runs on the phone.
- **One local server per device** — the type picker only offers "Local (libtorrent4j) — beta" when no local server exists yet (or when you are editing the existing one).
- **Foreground service** — while the engine is running, Android shows a persistent notification (with a **Resume all** action) so the system does not kill the process when the app is backgrounded.
- **App-scoped storage** — downloads land in app-managed storage and are exposed read-only through Android's document provider. Completed files can be opened or shared directly, or copied into public Downloads.

## Enabling the Local Engine

1. Make sure you have [[Pro]].
2. Open **Settings**, tap **Add Server**.
3. In the **Client Type** picker, choose **Local (libtorrent4j) — beta**.
   - This entry only appears in builds that include the native engine and when you do not already have a local server configured.
4. (Optional) Give it a name. The default is `remote`.
5. Tap **Save**.

The app will:

- Request notification permission, so the foreground service can post its status bar entry.
- Start the engine and register the local server in your server list.

After that, switch to it from the server selector at the top of the app, the same way you switch between Transmission/qBittorrent servers.

## Engine controls

When you open the local server's **Connection** screen, the usual host/port/path/auth fields are replaced by engine-specific controls:

| Control | Description |
|---|---|
| **Service state** | Shows `running`, `starting`, `stopping`, `stopped`, or `error`. |
| **Start / Restart local service** | Boots the engine (or restarts it to apply low-level changes). |
| **Stop local service** | Stops the engine and tears down the foreground service. |

The familiar **Save** / **Test Connection** buttons do not apply here — there is nothing to authenticate against.

### Permissions

The local engine surfaces one optional permission toggle:

| Permission | Why it matters |
|---|---|
| **Ignore battery optimization** | Asks the system to exempt the app from Doze. Without it, Android may throttle peer activity when the screen is off. The engine still runs as a foreground service, but DHT/peer churn can suffer under aggressive vendor power management. |

## Configuring the engine

Most knobs are exposed through the standard [[Server Configuration]] screen (so the same screen works for Transmission, qBittorrent, and the local engine). When the active server is local, a few rows are hidden because libtorrent4j does not implement them:

- **Alternative speed limits** ("Turtle Mode") — not available.
- **Stop seeding if idle (minutes)** — not available.
- **Peer Exchange** runtime toggle — fixed at engine startup, not toggleable per-session.

Everything else — global download/upload limits, seed ratio limit, queue sizes, DHT, LPD — works the same as for a remote server.

## Adding torrents

[[Adding Torrents|Adding torrents]] works the same way: paste a magnet link, pick a `.torrent` file, or use Android intents from a browser or file manager.

Differences when the active server is local:

- The **Download path** field is hidden. The engine writes to its own scoped Downloads directory; there is no path to pick.
- The torrent file picker / magnet field still behave as documented.

## Torrent actions

Most actions in [[Torrent Details]] and the multi-select sheet behave identically. The local-specific differences:

| Action | Behavior on Local |
|---|---|
| **Move** | Hidden — the engine writes to a fixed scoped directory; there is no other destination to choose. |
| **Open** | Opens one completed local file with a compatible Android app without exporting it first. |
| **Share** | Shares one completed local file through Android's system share sheet. |
| **Export to Downloads** | **Local only.** Available on Android 10+ for a single torrent that is 100% complete. Copies every file in the torrent into the public `MediaStore.Downloads` collection (your phone's **Downloads** folder), preserving the folder structure. |
| **Resume all** | Quick action in the foreground-service notification — resumes every paused torrent in one tap. |

## Background notifications

When [[Settings#background-notifications|Background Notifications]] is on, completed-torrent notifications fire for the local server too. Because the engine runs in-process, this works without polling a remote RPC endpoint.

## Limitations

- **Beta.** Expect rough edges around permissions, settings persistence, and recovery from engine crashes.
- **One local server per device.**
- **Android only.** The native engine ships only in the Pro build for Android.
- **No alt-speed scheduling, no idle-seeding cutoff, no runtime PEX toggle** (see "Configuring the engine" above).
- **Scoped storage.** Use **Open** or **Share** for individual files and **Export to Downloads** when another app needs a normal public copy.
- **Battery and thermals.** Long-running peer-to-peer activity on a phone burns more battery than a desktop client. Granting "Ignore battery optimization" helps consistency but not consumption.

## Removing the local server

Deleting the local server from the server list also stops the engine and removes the foreground service notification. There is no separate "uninstall the engine" step — it lives inside the app and is gated entirely by whether a local server exists.

## See also

- [[Pro]] — Pro features overview and purchasing
- [[Adding Torrents]] — How torrents are added (paths, intents, share)
- [[Server Configuration]] — Speed limits, queue sizes, peer discovery
- [[Multi-Server]] — Switching between local and remote servers
