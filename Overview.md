# Overview

MUSE is a smart wardrobe app. Users digitize their clothes, build outfits, plan what to wear, and generate packing lists for trips.

**Privacy by design:** sign in is Google only, and all data is stored in the user's own Google Drive (hidden app folder). MUSE has no server or database and the developers never see user data.

## Features

- **Wardrobe**: items with category, color, season, notes and photo.
- **Outfits**: combine wardrobe items.
- **Recommendations**: rule-based suggestions (top+bottom+shoes, dress+shoes) filtered by occasion and season.
- **Planner**: assign an outfit to a calendar date.
- **Packing lists**: built from chosen outfits and extra items, with a packed checklist.

## Architecture

```text
Flutter app (Android)
   |-- Google Sign-In
   '-- Google Drive REST API  ->  user's Drive / appDataFolder / muse.json + photos
```

See [Frontend](Frontend.md) for details.

## Team

| Member | Role |
|---|---|
| Akshara Sree | UI/UX Design |
| Akshaya Kanagala | Frontend Development |
| Mamatha S | Backend Development (earlier Firebase design) |
| Sam MG Harish | Deployment and Testing |

## Future ideas

- AI-based outfit recommendations
- Weather-based suggestions
- Clothing recognition
- Offline mode with Drive sync

## License

Developed as part of the MUSE academic project.
