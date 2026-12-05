# 16 – Mobile vs Web UI, Exercise Patterns, Final Project

## Mobile vs Web (same concepts, different widgets)
- Same logic model: entities, aggregates, actions, blocks, roles, exceptions all identical.
- Web list data: **Table** (+ Pagination widget, On Sort). Mobile: **List / ListItem** (+ **On Scroll Ending** infinite scroll).
- Mobile apps: offline capable, device hardware; Phone app creation: Create → App → Phone App.
- Screens live in **UI Flows** (MainFlow, Common). **Accessible by** = Everyone / Authenticated (+ roles).

## Studio basics
- Tabs: **Interface** (screens, blocks, UI flows), **Logic** (client/server actions, roles, exceptions), **Data** (entities, static entities, client vars, settings).
- **Widget Tree** helps select nested widgets precisely. **TrueChange** shows errors. Publish to run.
- Screen creation accelerators: **List** and **Detail** screen templates; "New OnSort/OnChange Client Action" shortcuts.

## Typical exercise patterns (good to recognise)
- **List screen**: Aggregate + Table/List with Source = `Agg.List`. Link to detail passing Id as input param.
- **Detail screen**: input param `MovieId`; Aggregate `GetMovieById` (filter `Movie.Id = MovieId`); Form + inputs bound to a local record variable; Save button → Screen Action → validate `Form.Valid` → Server Action `CreateOrUpdateMovie` → navigate (Destination) to list.
- **Master-Detail**: detail entity has reference attr; screen shows master data + list of details; join via multi-source aggregate (With or Without).
- **Bookings final project**: Room, Booking, Status (static: Booked, CheckedIn, CheckedOut, Canceled); roles Hotel Manager / Clerk; list+detail screens, check-in/out actions, homepage with today's bookings, amenities (many-to-many via junction), role checks on screens/widgets.
