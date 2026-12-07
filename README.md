# Choreography Android V1.0 — initial hybrid build
Upload all files including hidden .github to a private GitHub repository. Actions > Build Android APK > Run workflow. Download artifact and extract APK. Keep the same package and included personal-use signing keystore for updates; do not publish this key or use it for production. The app uses native folder selection, copies selected files into app-private WebView storage, and exports JSON backups through Android. It is not a native background music service. Choose a separate automatic backup folder in Settings. Import V1.4 JSON using the existing restore option and reconnect files using the same folder names. No PDFs included. Android build and device behaviour have not been tested locally. Do not uninstall the old app or delete its data until migration is verified.

V1.8: Master folder recursive scan, incremental updates on resume and every 15 minutes in foreground. Existing individual folder tools retained. Native background audio and rename remapping not implemented.

## V1.9 experimental Drive library
Enable Google Drive API in a Google Cloud project, configure OAuth consent (add your account as a test user if applicable), and create an Android OAuth client for `uk.choreography.studio` with the SHA-1 of the existing release keystore (`keytool -list -v -keystore choreography.keystore -alias choreography`). No web client secret is embedded. Settings > Google Drive & offline > Connect, then paste the Drive folder link. Read-only library access and app-data backup access are requested. Reconnect if authorization expires. Cloud files are fetched fully into memory on demand, not true streaming. Keep saves selected files in existing IndexedDB. Backup upload is manual; restore from Drive, two-way sync, background audio service, and automatic offline eviction are not implemented. Existing local library and data keys remain unchanged. Test with a small folder first. Android build and Google authorization have not been verified locally.

## V1.11 Google authorization diagnostics
Connect Google Drive now opens the Android Google account picker before requesting Drive consent via Google Play services. No web OAuth client or secret is needed. In https://console.cloud.google.com/ enable Google Drive API, configure consent and add your account as a test user if the app is in testing. Create an Android OAuth client with package uk.choreography.studio and SHA-1 6F:C6:F0:E8:BE:10:85:78:C3:B5:EA:4F:31:A7:9C:3F:D9:F3:09:DA (included release keystore). If already configured, verify the package and fingerprint match. Retry Connect; if it fails, record the displayed Google status. Tokens are still session-only; reconnect after expiration. No external browser flow or automatic token refresh implemented. Android compilation and live authorization remain untested.

## V1.12
Cloud > Browse Google Drive folders opens My Drive. Navigate folders, filter names, go up, or choose the current folder to scan. Paste link remains available. Shared drives and shortcuts are not browsed. Existing OAuth registration and signing key unchanged.

V1.13: retain Drive keys; use selected root folder name and unique same-folder PDF as release matching context for cloud tracks. Rescan after updating. Cloud scan reports music/PDF counts.

## V1.14
Phone Music / Notes / Split modes, persistent compact controls and adjustable split. Tablet layout unchanged. Existing signing and storage retained.

## V1.15 experimental native playback
Uses Media3 foreground playback with a staged native cache. The first play of a playlist prepares every track (including Drive downloads); allow time and free storage. The resizable Notes widget shows the current tagged PDF page and controls; Page cycles linked pages. Add from Android home screen Widgets. Native cache is temporary, not a replacement for Keep offline. This build is not device-tested. Separate widget variants, native practice loops, teaching delay and process-death resume are not implemented; verify stop-after-track and media controls on device before teaching.
