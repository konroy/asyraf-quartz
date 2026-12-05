# 04 – Aggregates  (FLAGGED WEAK on first attempt)

## What
Visual query that fetches data from Entities (sources, filters, sorting). No SQL needed; SQL generated per the DBMS (SQL-dialect agnostic). Excel-like preview of real data.

## Parts
- **Sources** – one or more Entities.
- **Filters** – conditions; operators `=`, `<>`, `and`, `or`; built-ins `CurrDateTime()`, `If(cond, t, f)`. Multiple filters are ANDed.
- **Sorting** – attribute + asc/desc; **order of multiple sorts matters**. *Static sort* = fixed attribute; *Dynamic sort* = expression (e.g. `TableSort`) for user-driven sorting.
- **Test Values** – values for external variables used in filter/sort, only to preview in Studio. **No influence at runtime.**

## Output
| Output | Meaning |
|---|---|
| `List` | records returned (a **List** of the entity/structure type) |
| `List.Current` / `CurrentRowNumber` | iterator; Current points to first row by default |
| `List.Length` | number of records **returned** (limited by Max Records) |
| `List.Empty` | True if none returned |
| `Count` | **total** records matching the filters – **NOT affected by Max Records** |
| `IsDataFetched` | True when data is available |

- **Max Records** property limits output; Count stays total. **Start Index** + Max Records = pagination.
- Lists: basic or compound types; usable in input/output params, local variables; iterate with For Each / `Current`.

## Advanced
- **Multiple sources**: joins auto-created when entities are related.

![[Pasted image 20261206003621.png]]

| Join in ODC         | Join in SQL     | Result                                                               |
| ------------------- | --------------- | -------------------------------------------------------------------- |
| **Only With**       | Inner Join      | only rows with match in both                                         |
| **With or Without** | Left Join       | all rows from left even if no match right (right attrs null/default) |
| **With**            | Full Outer Join | all rows from both                                                   |
- **Hide columns**: preview only; **does not affect output**. Attributes actually used outside the aggregate decide which columns are fetched.
- **Calculated attributes**: expression from attributes in the same aggregate, built-ins (`CurrDate()`, `DiffDays()`), variables; become part of output.
- **Aggregating (Group By)**: group rows, apply Sum / Average / Min / Max / Count. **Only grouped and aggregated columns are in the output.**

## Where used
- **Screen Aggregate**: runs async at screen start (Fetch At Start) or on demand.
- **Logic-flow Aggregate**: usable **directly only in Server Actions**; runs **synchronously** in flow order. (In Client Actions use a Data Action or Screen Aggregate + Refresh Data.)
- Filter trick: `Client.GenreId = NullIdentifier() or Movie.GenreId = Client.GenreId` → "no genre selected = show all".
- Text search: `Movie.Title like "%" + keyword + "%"`.
