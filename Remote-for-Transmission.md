# Remote for Transmission

## Installation

### Google Play

The app is available on the [Google Play Store](https://play.google.com/store/apps/details?id=ar.jg.remote).

### Building from source

Clone the repository and build a development version:

```bash
git clone https://github.com/jgalat/remote-app.git
cd remote-app
npm install
npm run build:android:development
```

## Connecting to your server

After installing the app, you need to configure a connection to your Transmission instance. Go to **Settings** and tap **Add Server**.

### Connection fields

| Field | Description | Default |
|---|---|---|
| **NAME** | A display name for this server (max 16 characters) | _(required)_ |
| **HOST / IP ADDRESS** | Hostname, domain, or IP address of the machine running Transmission | _(required)_ |
| **PORT** | RPC port | `9091` |
| **PATH** | Path to the RPC endpoint | `/transmission/rpc` |
| **USE SSL/HTTPS** | Enable for HTTPS connections. When toggled on, the port field is cleared (use 443 or your custom HTTPS port) | Off |
| **AUTHENTICATION** | Enable if your Transmission instance requires a username and password | Off |
| **USERNAME** | RPC username | _(visible when authentication is enabled)_ |
| **PASSWORD** | RPC password | _(visible when authentication is enabled)_ |

### Testing the connection

Tap **Test Connection** to verify your settings before saving. The test will report one of:

- **Connected** - The app successfully connected to Transmission
- **HTTP Error** - The server returned an error status (check host, port, and path)
- **Unexpected response** - The server responded but it does not appear to be a Transmission RPC endpoint (check the path)
- **Transmission Error** - Connected to Transmission but it returned an error (check authentication credentials)
- **Error** - Could not reach the server (check network connectivity, hostname, and port)

See [[Troubleshooting]] for help resolving connection issues.

### SSL with user-installed certificates

The app supports HTTPS connections using certificates signed by a user-installed Certificate Authority (CA). Requirements:

- The root CA must be installed on the Android device as a trusted CA certificate
- The server certificate must be signed by the installed root CA (not self-signed in isolation)
- The server certificate must include Subject Alternative Name (SAN) entries matching the hostname or IP address used to connect

## Next steps

- [[Adding Torrents]] - Learn how to add torrents
- [[Server Configuration]] - Configure Transmission settings from the app
- [[Pro]] - Unlock multi-server support and torrent search
