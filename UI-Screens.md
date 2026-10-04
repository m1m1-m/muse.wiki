# UI Screens

Screens as built in the Flutter app. Vector source: [design-screen.svg](https://raw.githubusercontent.com/wiki/m1m1-m/muse/images/design-screen.svg).

![MUSE screens](https://raw.githubusercontent.com/wiki/m1m1-m/muse/images/design-screen.png)

## 1. Login

The MUSE logo, a short promise (your wardrobe is stored in your own Google Drive, we never see it) and one action: **Continue with Google**. No email or password. A short message appears if sign-in or Drive access is declined.

## 2. Home

Greets the user by name, then shows five tiles: My Wardrobe, Outfits, Planner, Packing, Recommendations. Logout is in the app bar.

## 3. My Wardrobe

One card per item with name, category and season (plus colour if set) and a delete button. The empty state invites adding a first item. A floating **+** button adds an item.

## 4. Add Wardrobe Item

Optional photo from the gallery, then name, category, colour, season and notes. **Save Item** stores the item and uploads the photo to Drive.

## 5. My Outfits

One card per outfit with name and occasion, and a delete button. A floating **+** button creates an outfit.

## 6. Create Outfit

Name, optional occasion and season, and a checklist of wardrobe items to include.

## 7. Recommendations

Optional occasion and season filters with **Clear Filters**. Each suggestion lists the pieces it combines, for example `White_Tee + Blue_Jeans + Sneakers`.

## 8. Planner

The selected date is shown at the top with a **Change** button. A date with a plan shows the outfit and a remove button; the floating button reads **Plan outfit** or **Change outfit**.

## 9. Packing

The list screen shows trips with their dates. Details show the trip, the items to pack with quantities and a checkbox for each, and a delete button for the whole list.
