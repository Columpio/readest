# Columpio's Readest F-Droid repository

This branch publishes the self-hosted repository at:

- Repository URL: `https://columpio.github.io/readest/repo`
- Fingerprint: `8E7FEEF42CA59362E53463BB7D89DF8F1814B91E83E274946F2773502A43FF6C`

It contains the co-installable `com.bilingify.readest.fdroid` ARM64 variant, not the Google Play package. Only APKs matching `Readest*F-Droid*.apk` are downloaded from published GitHub Releases whose tags start with `fdroid-v`; they are not committed to this branch. The workflow itself lives in the default `main` branch so release events and manual dispatch work.

## Publish an update

1. Build and sign the variant from the `fdroid` source branch with the same Android signing key.
2. Create a non-prerelease GitHub Release with a new `fdroid-v*` tag and attach the ARM64 APK. The fork's upstream release workflow skips this tag prefix. Publishing the release automatically updates the F-Droid repository.

To rebuild the index without a new release, run **Actions → Publish F-Droid repository → Run workflow** on `main`.

The workflow checks the APK package name and signing certificate, signs the repository index with `FDROID_REPO_KEYSTORE_*` Actions secrets, and deploys it to GitHub Pages. Keep offline backups of both the APK signing key and the separate repository signing key. Changing either key later requires users to reinstall the app or add the repository again.
