# Server Configuration

The app can control Transmission's server-side settings remotely. Open the **Server Configuration** screen from the app menu.

## Speed limits

| Setting | Description |
|---|---|
| **Download limit** | Toggle to enable a global download speed limit. Set the value in KB/s. |
| **Upload limit** | Toggle to enable a global upload speed limit. Set the value in KB/s. |

## Alternative speed limits

Alternative speed limits (sometimes called "Turtle Mode") provide a second set of speed limits that can be toggled on and off quickly.

| Setting | Description |
|---|---|
| **Enable** | Toggle alternative speed limits on or off |
| **Download** | Alternative download speed limit in KB/s |
| **Upload** | Alternative upload speed limit in KB/s |

## Seeding

| Setting | Description |
|---|---|
| **Stop seeding at ratio** | Automatically stop seeding when the upload/download ratio reaches this value |
| **Stop seeding if idle** | Automatically stop seeding after the torrent has been idle for this many minutes |

## Queue

| Setting | Description |
|---|---|
| **Download queue size** | Maximum number of torrents downloading simultaneously |
| **Seed queue size** | Maximum number of torrents seeding simultaneously |

## Peer discovery

These toggles control how Transmission discovers peers:

| Setting | Description |
|---|---|
| **DHT** | Distributed Hash Table. Enables decentralized peer discovery without relying on trackers. |
| **LPD** | Local Peer Discovery. Finds peers on your local network. |
| **PEX** | Peer Exchange. Allows peers to share information about other peers they know. |

All three are generally recommended to be left enabled for best performance.
