# Jackett

[Jackett](https://github.com/Jackett/Jackett) is an indexer proxy that translates queries from applications into tracker-specific requests. It acts as a middleman between the app's [[Search]] feature and your configured indexers.

## Installation

### Docker (recommended)

```yaml
services:
  jackett:
    image: lscr.io/linuxserver/jackett:latest
    container_name: jackett
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
    volumes:
      - /path/to/config:/config
    ports:
      - 9117:9117
    restart: unless-stopped
```

The web interface will be available at `http://your-host:9117`.

### Other methods

See the [Jackett GitHub repository](https://github.com/Jackett/Jackett#installation) for installation options on various platforms.

## Getting the API key

1. Open the Jackett web interface at `http://your-host:9117`
2. The **API Key** is displayed at the top of the page
3. Copy this key for use in the app's [[Search]] configuration

## Configuring indexers

1. In the Jackett web interface, click **Add Indexer**
2. Search for and select the indexers you want to use
3. Follow the prompts to configure each indexer (some require accounts or additional settings)
4. Test each indexer to verify it works

All configured indexers will be queried when searching from the app.

## App configuration

In the app, go to **Settings > Search** and configure:

| Field | Value |
|---|---|
| **Service** | Jackett |
| **HOST** | Hostname or IP where Jackett is running |
| **PORT** | `9117` (default) |
| **PATH** | `/api/v2.0/indexers/all/results/torznab` (default) |
| **API KEY** | The API key from the Jackett web interface |

Tap **Test Connection** to verify. See [[Troubleshooting]] if the connection fails.
