# User Flows

## Account access

```mermaid
flowchart TD
  A[Open MUSE] --> B{Signed in?}
  B -->|Yes| E[Home]
  B -->|No| C[Continue with Google]
  C --> D[Grant Drive app-folder access]
  D --> E
```

## Add a wardrobe item

```mermaid
flowchart TD
  A[Home] --> B[My Wardrobe]
  B --> C[+ Add item]
  C --> D[Optional photo]
  D --> E[Name, category, colour, season, notes]
  E --> F[Save Item]
  F --> G[Wardrobe updated]
```

## Delete a wardrobe item or outfit

```mermaid
flowchart TD
  A[My Wardrobe or My Outfits] --> B[Tap trash icon]
  B --> C[Confirm dialog]
  C -->|Cancel| A
  C -->|Delete| D[Removed from Drive]
  D --> E[Outfits and planner entries that used it are updated]
```

## Create and plan an outfit

```mermaid
flowchart TD
  A[Home] --> B[Outfits]
  B --> C[+ Create outfit]
  C --> D[Name, optional occasion and season]
  D --> E[Select wardrobe items]
  E --> F[Save Outfit]
  F --> G[Planner]
  G --> H[Change date]
  H --> I[Plan outfit]
  I --> J[Pick a saved outfit]
```

## Prepare for a trip

```mermaid
flowchart TD
  A[Home] --> B[Packing]
  B --> C[+ Create packing list]
  C --> D[Trip name and dates]
  D --> E[Select outfits]
  E --> F[Create Packing List]
  F --> G[Packing Details]
  G --> H[Tick items as packed]
```

## Get an outfit idea

```mermaid
flowchart TD
  A[Home] --> B[Recommendations]
  B --> C[Optional occasion and season]
  C --> D[Review suggested pieces]
  D --> E[Clear filters or add more items]
```
