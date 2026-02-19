# Adding Torrents

Torrents can be added to Transmission through the app using magnet links, torrent files, or by sharing content from other Android apps.

## From within the app

Tap the **+** button to open the Add Torrent screen.

### Magnet link

Paste a magnet link into the **Magnet Link** field. When a magnet link is entered, the torrent file picker is disabled.

### Torrent file

Tap the torrent file picker to browse for a `.torrent` file on your device. When a torrent file is selected, the magnet link field is disabled.

### Options

| Option | Description |
|---|---|
| **Download Path** | Choose where to save the downloaded files. Tap to select from your saved [[Download Directories]]. If no directory is selected, Transmission uses its default download location. |
| **Start Automatically** | When enabled, the torrent starts downloading immediately after being added. When disabled, the torrent is added in a stopped state. |

## From other apps (Android intents)

The app registers as a handler for magnet links and torrent files. This means you can:

- Tap a **magnet link** in a browser or other app and choose "Remote for Transmission" to open it
- Open a `.torrent` **file** from a file manager or browser download and choose "Remote for Transmission"

The Add Torrent screen will open with the magnet link or torrent file pre-filled. You can still select a download path and toggle auto-start before adding.

## From search results (Pro)

With [[Search]] configured, you can search for torrents and add results directly. See [[Search]] for details.
