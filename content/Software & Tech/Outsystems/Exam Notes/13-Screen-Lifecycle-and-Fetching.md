# 13 – Screen Lifecycle & Fetching Data  (Screen Lifecycle 66%; Fetching 100%) — "This topic is in the exam"

## Order when opening a screen
1. Screen request → **On Initialize** (runs first, before data/DOM).
2. **Aggregates / Data Actions** (Fetch At Start) start, async + parallel.
3. When DOM is created → **On Ready**.
4. **On Render** – first render, and **every time data changes** that affects the screen.
5. Each aggregate / data action finishes → **On After Fetch** (per query) → screen **re-renders** (On Render again).
6. Navigating away → **On Destroy**.
- Server is only needed for DB queries / server code.
- Aggregates finish in no guaranteed order.

## Events & use cases
| Event | When | Typical use |
|---|---|---|
| **On Initialize** | screen init, before fetch | set defaults for screen variables; **redirect** to another screen on a condition |
| **On Ready** | first render done (DOM ready) | add JS listeners to DOM element; set focus on input |
| **On Render** | after initial render **and each re-render** (data change) | act upon a change in data |
| **On Destroy** | leaving screen | remove JS listeners; clean DOM |
| **On After Fetch** | per aggregate / data action completion | trigger **dependent queries**; validate query results |
- Blocks have the same events plus **On Parameters Changed**.

## Fetch property of screen aggregates
- **At Start** (default): run automatically when screen initializes.
- **Only on demand**: does **not** run on init; trigger it with **Refresh Data** node in an action flow (runs async; On After Fetch still applies).
- Scenario: dependent query (B needs A's result) → set B Only on demand, Refresh it in A's **On After Fetch**.
- `Refresh Data` after changing filters/variables (search, pagination, sort).
