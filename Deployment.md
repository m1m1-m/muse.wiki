# Deployment

MUSE has no server. Data lives in each user's own Google Drive (hidden app folder, `drive.appdata` scope). The developer cannot read it. The only release artifact is the Android APK.

## 1. Google Cloud OAuth setup (one time, free)

Account: any Google account at <https://console.cloud.google.com>.

1. Create project (e.g. `muse`).
2. **APIs & Services → Library** → enable **Google Drive API**.
3. **OAuth consent screen** → External → fill app name + support email. Add scope `.../auth/drive.appdata`. Add your own Gmail under **Test users** while app is in Testing mode (limit 100 users). Publish to remove the limit; `drive.appdata` is a non-sensitive scope, no review needed.
4. **Credentials → Create credentials → OAuth client ID → Android**:
   - Package name: `com.example.muse_frontend`
   - SHA-1: fingerprint of the key that signs the APK (see below).

No `google-services.json` and no Firebase needed.

### SHA-1 fingerprints

Register one OAuth Android client per signing key you use.

```bash
# release key
keytool -list -v -keystore release.jks -alias muse | grep SHA1
# local debug key
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android | grep SHA1
```

Sign-in fails with `ApiException: 10` when the APK's SHA-1 is not registered.

## 2. Release APK and IPA (GitHub Actions)

Workflow: [`release.yml`](https://github.com/m1m1-m/muse/blob/main/.github/workflows/release.yml). Runs on tag `v*`, builds a signed APK and an unsigned iOS IPA, and attaches both to the GitHub Release.

Create keystore, add secrets (repo → Settings → Secrets and variables → Actions):

```bash
keytool -genkey -v -keystore release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias muse
base64 -i release.jks | pbcopy
```

| Secret | Value |
|--------|-------|
| `KEYSTORE_BASE64` | base64 of `release.jks` |
| `KEYSTORE_PASSWORD` | keystore password |
| `KEY_ALIAS` | `muse` |
| `KEY_PASSWORD` | key password |

Without them the APK is signed with the debug key. Keep `release.jks` out of git.

Release:

```bash
git tag v1.0.0
git push origin v1.0.0
```

APK appears under **Releases** as `muse-v1.0.0.apk`.

### iOS (unsigned IPA)

The workflow builds `muse-<tag>-unsigned.ipa` on a macOS runner. It is **not signed**, so it cannot be installed as is. Apple only installs signed apps. Without a paid Apple Developer account, re-sign it for your own iPhone with a free Apple ID:

- Use [AltStore](https://altstore.io) or [Sideloadly](https://sideloadly.io) with your Apple ID. The app works for 7 days, then you re-sign it. Limit: 3 apps per Apple ID.

Google sign-in on iOS needs one more OAuth client:

1. Google Cloud → Google Auth Platform → Clients → Create client → **iOS**.
2. Bundle ID: `com.example.museFrontend` (the iOS bundle ID, different from Android's `com.example.muse_frontend`).
3. Copy the client ID, e.g. `123-abc.apps.googleusercontent.com`.
4. GitHub → Settings → Secrets and variables → Actions → **Variables** → add `IOS_CLIENT_ID` with that value.

Without `IOS_CLIENT_ID` the IPA still builds but sign-in fails. Sideloading tools may change the bundle ID when re-signing. If they do, create the iOS OAuth client with the new one.

A properly signed IPA (ad-hoc, TestFlight) needs the paid Apple Developer Program ($99 a year).

## Local run

```bash
cd muse-frontend
flutter run
```
