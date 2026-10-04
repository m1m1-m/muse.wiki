# MUSE Design System

## Design direction

MUSE should feel like a calm, personal wardrobe companion: warm, editorial, and easy to scan. Keep clothing and outfit decisions central, and keep supporting actions quiet.

## Color palette

| Token | Hex | Purpose |
| --- | --- | --- |
| Primary | `#8F4C33` | Button text, selected controls, checked boxes |
| Background | `#FFF8F6` | Screen background |
| Surface | `#FFF1EC` | Cards, tonal buttons, list items |
| Primary container | `#FFDBCF` | Avatars, floating buttons |
| On primary container | `#72361E` | Icons on avatars and floating buttons |
| Ink | `#231A16` | Primary text and headings |
| Muted | `#53433E` | Supporting text and helper labels |
| Outline | `#85736D` | Field and outlined button borders |
| Brand maroon | `#5A1213` | Logo background and launcher icon |

The palette is the Material 3 colour scheme generated from a brown seed colour in the Flutter app.

## Type and layout

- Use a clear hierarchy: large page title, medium section title, concise body copy, and small helper text.
- Prefer sentence case and plain language.
- Use a 4 px spacing base, with 8, 12, 16, 20, and 24 px as common increments.
- Use 12 dp card corners, 16 dp tonal buttons and 4 dp field corners (Material 3 defaults).
- Make primary touch actions at least 48 px high.
- Keep forms scrollable and ensure content remains usable on narrow phone screens.

## Components

- **Primary action:** tonal button (surface fill, primary text) with a verb phrase, such as “Save Item” or “Plan outfit.” Floating buttons use the primary container colour.
- **Secondary action:** outlined or tonal button for actions such as retry, clear filters, or changing a date.
- **Cards:** surface-colour fill, no border, generous spacing, and no heavy shadow.
- **Fields:** visible labels, helpful examples, inline validation, and clear focus/error borders.
- **Selection:** chips for multiple occasions; checkboxes for selecting wardrobe pieces or packing items.
- **Feedback:** short success/error messages; do not show raw API or Google Drive errors.
- **Empty states:** explain why the screen is empty and offer the next useful action.

## Accessibility

- Pair icons with text or tooltips where their meaning may be unclear.
- Keep text contrast readable and support system text scaling.
- Provide visible field labels and field-level validation.
- Keep touch controls comfortably sized and avoid using color as the only selection signal.
- Describe image controls for assistive technology and make image actions available by touch.
