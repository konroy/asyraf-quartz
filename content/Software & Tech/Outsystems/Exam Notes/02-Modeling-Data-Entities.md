# 02 – Modeling Data: Entities, Static Entities, Bootstrap  (first try: Entities & Static 66%)

## Entity ↔ DB mapping
| OutSystems | Database |
|---|---|
| Entity | Table |
| Attribute | Column |
| Record | Row |
| Id attribute | Primary key |
| Reference attribute | Foreign key |
| Index | Index |

## Entity
- Persists business concepts. Has attributes + Entity Actions.
- **Id** attribute: auto-created, mandatory, uniquely identifies record, auto-number (Long Integer) by default. Id types: Text, Integer, Long Integer, another Entity Identifier.
- Attributes need a **basic data type**; Date/DateTime/Time default to null-equivalent values (no real nulls).
- **Data type inference**: Studio guesses type from attribute name (Email→Email, Year→Integer). **Always double-check.**
- `Length` property = max chars of Text. `Label` = UI display name; `Label (plural)` set in Entity Editor.

## Entity Actions (auto-created, **cannot be modified**)
- Create: `CreateCustomer`, `CreateOrUpdateCustomer`, `CreateOrUpdateAllCustomers` (slides: `...SomeCustomers`)
- Retrieve: `GetCustomer`
- Update: `UpdateCustomer`
- Delete: `DeleteCustomer`, `DeleteAllCustomers`
- `CreateOrUpdate…`: creates if Id is null, updates if Id is valid.
- Usable directly in logic flows (server side).

## Static Entity
- Predefined list of values, like an **enum** (Status, Priority). Defined at design time; **cannot change at runtime**.
- Only **one** Entity Action: `Get`.
- 4 default attributes: **Id, Label, Order, Is_Active** (can rename Label → Priority; can add more).
- Each record has an **Identifier** (e.g. `Priority.High`) usable instead of Id – readable.
- A Static Entity can reference **only other Static Entities**.

## Bootstrap data from Excel
- Right-click Entity → Advanced → **Create Action to Bootstrap Data from Excel**.
- Excel column **names and types must match** the attributes, else Cancel and fix.
- Runs **on publish** (data created when app published). Preview only visible after publish.
- Creates a Server Action in the app (bootstrap action).
