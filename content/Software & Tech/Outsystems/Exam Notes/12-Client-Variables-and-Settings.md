# 12 – Client Variables & Settings  (first try: Client Variables 100%)

| | **Client Variable** | **Setting** |
|---|---|---|
| Purpose | long-lived, **user-specific** config | **application-wide**, global config |
| Stored | **in the browser** (client) | server side |
| Types | Basic data types + Entity Identifiers; **no Binary Data** | same |
| Change at runtime | by app logic (assign) | via **ODC Portal**, no development; avoid recurrent changes |
| Lifetime | **kept on login**, **reset to default on logout** | persistent |
| Stage-specific | – | **Yes** (different values Dev vs Prod) |
| Use for | cache frequently used values: username, search keyword, items per page, selected layout (grid/table) | values that rarely change: email address, API keys, enable/disable features |
| Warning | **don't store sensitive/confidential data** | – |

- Client vars used in widgets like local variables (`Client.MovieSearchText`).
- Client vars persist across screen navigation → search filters survive leaving/returning to screen.
- Settings are read-only from app logic perspective (changed in Portal).
