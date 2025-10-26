**Remote for Transmission** React Native application client to remotely control a [Transmission BitTorrent client](https://transmissionbt.com/) instance.

## Installation

### Google Play

The app can be downloaded from the [Google Play Store](https://play.google.com/store/apps/details?id=ar.jg.remote).

### Source

After installing all dependencies, a development app can be built from the source code.

```bash
npm run build:android:development
```

## Configuration

Once finished installing the app on a device and having configured a Transmission daemon instance, we can configure the app to connect to it.

Go to **Settings->Connection**. There we need to fill up the fields according to our instance.

For the RPC URL we need to specify the valid URL with the path provided by Transmission.
 
```
[protocol]://[ip or domain][:port]/[path to RPC]
```
e.g.

```
http://192.168.0.126:9091/transmission/rpc

or

https://remote.jg.ar/transmission/rpc
```

The next fields are for adding the username and password we specified.


### Support for User-Installed Root CAs (Android)

The application supports secure connections using certificates signed by a user-managed Certificate Authority (CA). To ensure compatibility, the following conditions must be met:

Requirements

- The Root CA must be installed on the Android device as a trusted CA certificate.
- The server certificate must be signed by the installed Root CA (not self-signed in isolation).
- The server certificate must include Subject Alternative Name (SAN) entries that match the exact hostname or IP address used by the application when connecting.

If these conditions are satisfied, the application will successfully establish a trusted HTTPS connection using the user-provided certificate infrastructure.