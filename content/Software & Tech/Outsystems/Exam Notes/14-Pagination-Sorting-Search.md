# 14 – Pagination, Sorting, Search, Infinite Scroll  (first try: Pagination & Sorting 100%)

## Pagination (web Table)
- **Pagination widget** props: `StartIndex`, `MaxRecords`, `TotalCount` (= `Aggregate.Count`), `Handler` (Client Action on page change).
- Local vars: `StartIndex = 0`, `MaxRecords = 5`.
- Handler `PaginationOnNavigate(NewStartIndex)`: Assign `StartIndex = NewStartIndex` → **Refresh Data** aggregate.
- Aggregate properties: **Start Index = StartIndex**, **Max. Records = MaxRecords**.
- `Count` ignores Max Records → right for TotalCount.

## Sorting
- Header Cell **Sort Attribute** = e.g. `Movie.Title`.
- Table **On Sort** event → Client Action `OnSort(SortBy)`; pass `ClickedColumn` as input.
- Action: Assign `TableSort = SortBy`, `StartIndex = 0` (reset to page 1) → Refresh Data.
- Aggregate: **Add Dynamic Sort** with expression `TableSort` (static *Add Sort* can't change at runtime).
- Toggle asc/desc: sort expression with `"Attr"` / `"Attr DESC"`; keep last column to flip.

## Infinite scrolling (mobile List)
- List widget **On Scroll Ending** → Client Action.
- Local `MaxRecords = 7`; action local `IncrementRecords = 5`.
- Flow: If `Agg.IsDataFetched` (else End) → If `Agg.List.Length >= MaxRecords - IncrementRecords` (else End; no more records) → Assign `MaxRecords = MaxRecords + IncrementRecords` → Refresh Data.
- Aggregate Max Records bound to `MaxRecords`. Keeps old records, fetches more.

## Search filters
- Inputs bound to **Client Variables** (persist across screens).
- Filters: `like "%" + kw + "%"`; `GenreId = NullIdentifier() or … = Client.GenreId`.
- **OnChange** event on inputs → Client Action with Refresh Data (no button needed).
