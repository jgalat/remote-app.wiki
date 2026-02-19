# Torrent Details

Tap any torrent in the list to view its details. The details screen has several tabs.

## Tabs

### Info

General information about the torrent: name, status, progress, size, download/upload speeds, ratio, ETA, dates added/completed, and hash.

### Settings

Per-torrent settings that override global server configuration:

- **Priority** - Low, Normal, or High
- **Download limit** - Per-torrent download speed limit in KB/s
- **Upload limit** - Per-torrent upload speed limit in KB/s
- **Seed ratio limit** - Stop seeding this torrent when the ratio reaches this value
- **Seed idle limit** - Stop seeding this torrent after it has been idle for this many minutes

### Files

Browse the torrent's file tree. For multi-file torrents, files are organized in their directory structure. You can set the download priority for individual files or skip files you do not want to download.

### Trackers

List of trackers the torrent is using, with announce/scrape URLs and peer counts from each tracker.

### Peers

Currently connected peers with their IP address, client name, download/upload speeds, and progress.

### Pieces

Visual representation of which pieces of the torrent have been downloaded.

## Actions

Actions are available from the torrent details screen or from the torrent list. Long-press a torrent in the list to select it. Multiple torrents can be selected for batch actions.

| Action | Description |
|---|---|
| **Start** | Start downloading or seeding the torrent |
| **Start now** | Start immediately, bypassing the download queue |
| **Stop** | Pause the torrent |
| **Verify** | Re-check the torrent's data integrity against the piece hashes |
| **Reannounce** | Re-announce to trackers to find more peers |
| **Move** | Move the torrent's data to a different directory on the server |
| **Share** | Share the torrent's magnet link |
| **Remove** | Remove the torrent from Transmission. You can choose to also delete the downloaded data. |
