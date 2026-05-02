# Fishing

This project is a visual guide for fishing in the game called Genshin Impact.

## Tech stack

- Laravel 13
- FilamentPHP v5 (the admin panel for content management)
- Livewire v4 + TailwindCSS (user-facing frontend)

## Backend

The application works in both guest and authenticated modes:
- Guest: User data (fishing spot completion, selected server) is in the session.
- Authenticated: User data is in the database.

Upon registering (first login), the user data in the session is transferred to the database ("rescued").
Laravel's DI container is used with an interface for storing progress and 2 implementations (one session and one database), then dependency inject and use the interface whenever interacting with user data.

Models:

- Fish
- FishingBait
- FishingSpot
- Map
- Server
- Region

Servers (such as America, Europe, Asia) have their own daily server reset times given in CEST timezone, Europe is 05:00 (5am) CEST for example.

Users can change their server anytime.

Each fish has an ingame hour range when it appears (such as 06:00 to 18:00), multiple fishing spots where it can be found, and a certain bait that's necessary to catch it.

Each fishing spot has a map where it's located (such as Teyvat, Enkanomiya, etc), the exact location (coordinate) on the map, a region for theming and grouping, and a guide written using Filament's WYSIWYG editor with images and such.

Each region has a simple single theme color and an icon/logo in svg/png/jpg/webp.

Each fishing spot can be marked as completed by the user, which then triggers a cooldown for 3 days (server reset time). Store the completion time, and calculate the cooldown based on the user's selected server's reset time.

Use slugs as primary keys on the models listed above for easier seeding and export/import.

Unsure about image handling, where and how to store them (they are small, and usually one thumbnail image per data entry is needed), it'd be nice if I can upload them in the FilamentPHP resources, and also easily seed them.

## User facing frontend - Interactive map

Single page.
The route itself takes the map slug as a parameter and displays that map.
Keep the UI clean and compact.
Supports both dark and light mode.

The page has 3 distinct elements:
- Top bar: Region select, login, user info, logout, theme switch.
- Sidebar: Fishing spot list in current map, and when an item is focused, information about that spot. This is collapsible.
- Map: The Google Maps style interactive map itself, taking up all the remaining space.

The layout is responsive, one for desktop and one for mobile, trying to keep the map in a square aspect ratio by moving the sidebar.

### Top bar

- Left side: A single row grid of clickable rounded square icon buttons, where each button is a map.
- Right side: When unauthenticated, a login button. When authenticated, the user's name, and a logout button. Dark/light mode toggle.

When a map icon button is hovered, display the map's name in a simple tooltip below the button.

If possible, the map icon button seamlessly changes the map using Livewire without reloading the page, but also changes the browser URL.

The right side is always visible, its width is based on its content.
The left side icon button grid takes up the rest of the space, and becomes horizontally scrollable when there are too many items in the grid.

The login button opens a popup with a simple form:
- Email input
- Password input
- Remember checkbox

Registration will be invite-only later, but I'll figure this out. For now don't display register as an option/form anywhere.

### Sidebar

This entire sidebar is collapsible.
Clicking a marker on the map automatically reopens it.

It has 2 parts, very distinctly separated from each other:
- Primary: Fishing spot list.
- Secondary: Information about a fishing spot. Only visible when one is focused in the primary sidebar / map.

Responsive design:
- Desktop: Primary and secondary sidebars are next to each other. More verbose vertical fishing spot list in primary sidebar.
- Mobile: Primary and secondary sidebars are below each other. More compact horizontal fishing spot list in primary sidebar.

The fishing spot list is grouped by their region, split into 2 parts, spots that are yet to be completed first, then completed ones at the end.

Completed spots are slightly dimmed, and have a reset countdown.

When a fishing spot in the list is clicked, it focuses and highlights itself and its marker on the map, and opens the secondary sidebar with the fishing spot information.

The secondary sidebar contains a responsive grid of fish cards in the selected fishing spot.
Each fish card contains the fish's thumbnail image (rounded square), name, active time range and required bait image (rounded square, the bait name is visible as a tooltip when the image hovered).

The secondary sidebar can be closed, which then undoes the focus and highlight for both the main sidebar and the map marker.

### Map

Takes up the rest of the space, displays fishing spots as clickable markers.

Examples:
- https://act.hoyolab.com/ys/app/interactive-map/index.html?lang=en-us#/map/2
- https://genshin-impact-map.appsample.com/
- Google Maps

When a marker on the map is clicked, it highlights itself, and focuses the fishing spot in the primary sidebar and opens the secondary sidebar for the spot with the details.

Clicking the marker while its focused undoes the highlighting and focus in the sidebar and on the marker as well, same as closing the secondary sidebar.

The markers of completed spots are slightly dimmed, and have a countdown below the marker when the map is slightly zoomed in.

## Coding guidelines

- Don't use variable abbreviations like `$mq` or `$q`, ALWAYS use full names such as `$query`, `$fishingSpotQuery`, `$subQuery`.
- Always add types to function arguments.
- Prioritize Laravel features instead of raw php ones, like Collection, Str, Carbon, Storage, etc.
- Keep backend code documentation simple and even omit it if the function is simple and its name is descriptive enough.
- Always add a php doc block above the Model class and document database columns with @property, and accessors/relationships with @property-get for good auto completion.
- Column and relationship names must follow modern Laravel conventions.
- Code formatting is PhpStorm's default.
- Always generate factories for models, and use them instead of ::create([...]) and such. A factory shouldn't contain fake generation, only real defaults in definition if necessary (could be left empty), and other helper states if necessary.
