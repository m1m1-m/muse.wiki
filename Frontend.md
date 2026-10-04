# Frontend

Flutter (Dart) Android app in `muse-frontend/`. No server: the app talks to the Google Drive API directly.

## Stack

| Area | Technology |
|---|---|
| UI | Flutter |
| Sign in | `google_sign_in` (Google only) |
| Storage | Google Drive `appDataFolder` via REST (`http`) |
| Photos | `image_picker` |

## Structure

```text
muse-frontend/lib/
├── main.dart                  restore session, route to login/home
├── screens/                   login, home, wardrobe, add_wardrobe, outfits, add_outfit,
│                              planner, packing, packing_details, recommendations
└── services/
    ├── auth_service.dart      Google sign in/out, Drive scope, auth headers
    ├── drive_store.dart       Drive REST: find/create/update muse.json, upload photos
    ├── api_service.dart       data layer used by screens (wardrobe, outfits, planner, packing)
    └── logic.dart             recommendation + packing-list rules
```

## How data works

1. Sign in with Google, grant the `drive.appdata` scope.
2. `ApiService` loads `muse.json` from the user's hidden Drive app folder once, caches it in memory.
3. Every change rewrites `muse.json` in Drive. Photos are saved as separate files, their Drive file id is stored on the item.
4. Logout clears the cache.

`muse.json` shape:

```json
{ "wardrobe": [], "outfits": [], "planner": { "2026-10-01": {} }, "packingLists": [] }
```

Needs network. No offline mode.

## Features

- **Wardrobe**: add items (name, category, color, season, notes, photo). Delete an item and its photo; it is removed from outfits that use it, and outfits left empty are deleted.
- **Outfits**: combine wardrobe items. Delete an outfit; its planner entries go with it, clothes stay.
- **Recommendations**: rule-based top+bottom+shoes or dress+shoes, filter by occasion/season.
- **Planner**: assign an outfit to a date, change it, or remove it.
- **Packing lists**: generated from outfits and extra items, tick items as packed, delete lists.

## Run

```bash
cd muse-frontend
flutter pub get
flutter run
```

Sign-in only works if the build's signing SHA-1 is registered as an OAuth Android client. See [Deployment](Deployment.md).

## Test

```bash
flutter analyze
flutter test      # recommendation + packing logic
```

## Build

```bash
flutter build apk --release   # build/app/outputs/flutter-apk/
```

Releases are built by GitHub Actions on `v*` tags.
