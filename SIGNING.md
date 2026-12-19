# Signing

This APK is signed with a private keystore that is **not** in this repo.
Keystore: `obaida.keystore`, alias `obaida` (PKCS12). The passphrase lives in the owner's private vault, never here.

Rebuild: `build.sh <version> <versionCode>` from the android project, output `OBAIDA-<version>.apk`.
Package `com.hussam.obaida`, minSdk 24, targetSdk 34.
