# Qirsh (قرش) releases

Demo only. No real money moves in this app: the ledger is simulated.

This repository holds only the build workflow and the APK releases of Qirsh. The source code is private and is never stored here.

- Builds are optimized release builds (code and resource shrinking), one APK per CPU type. Most phones need `arm64-v8a`.
- They are signed with a stable Qirsh test key, so a newer build installs over an older one and keeps its data. This is not a Play Store key.
- Builds made before the key was introduced were signed with temporary keys and must be uninstalled once before installing a newer one.
- Check the download with `SHA256SUMS.txt` on each release.
