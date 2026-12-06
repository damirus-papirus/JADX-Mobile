# JADX Mobile

Android port experiment based on the JADX source archive.

## Source archive

Upload `jadx-mobile-project.zip` to the repository root. The GitHub Actions workflow then builds the Android debug APK automatically. The workflow can also be started manually from the Actions tab.

## Build output

The workflow publishes `JADX-Mobile-debug` as an Actions artifact. The app performs decompilation locally and exports the result as a ZIP archive.

**Status:** the source archive has not yet been committed, and the APK build has not been verified.
