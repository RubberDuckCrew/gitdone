# Verify a downloaded APK

You can check that an APK was signed by us and not changed since. You need `apksigner` from the [Android SDK Build Tools](https://developer.android.com/tools/apksigner).

```bash
apksigner verify --print-certs <DOWNLOADED_APK>.apk
```

The APK is authentic if the command reports this SHA-256 digest for the certificate of signer #1. Otherwise, don't install it.

```text
d331ca3706ba574eb665212665c9b9d43203202f348ed828ee4652f16a28a13d
```

This is the fingerprint of our [public signing certificate](../assets/keys/gitdone-certificate.pem). To calculate it yourself, run `keytool -printcert -file gitdone-certificate.pem`.
