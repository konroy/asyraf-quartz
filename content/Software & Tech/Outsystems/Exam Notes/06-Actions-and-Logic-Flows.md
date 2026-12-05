# 06 – Actions & Logic Flows  (Logic Flows 33%, Client/Server Actions 50% – HIGH PRIORITY)

## Action types
| | Defined in | Runs | Scope / notes |
|---|---|---|---|
| **Screen Action** | Interface tab (in screen/block) | client | **Only that screen/block.** Not reusable elsewhere. Only action type that can end with **Destination** or **Download**. |
| **Client Action** | Logic tab | client (device) | reusable across screens in the app |
| **Server Action** | Logic tab | server | each call = **new network request** |

## Who can call whom
- **Screen Action** → can call Client Actions and Server Actions (client-side logic in screen scope).
- **Client Action** → Client + Server Actions. **Recommended: ≤ 1 Server Action call** per client flow (each = network roundtrip).
- **Server Action** → **only other Server Actions** (never Client/Screen).
- Actions can call themselves (recursion) – Client & Server.

## Functions
- Client Action or Server Action can be set as **Function**: **exactly one Output Parameter**, usable in **expressions**.
- **Client Action as Function cannot call Server Actions.**

## Action flow rules
- **One Start node**, but **multiple End nodes**. Left-to-right layout.
- End types: End; **Destination** (screen action only); **Download** (screen action only).

## Flow elements
| Element | Behavior |
|---|---|
| **Assign** | sets variables/params; multiple assignments in one node, **top to bottom, immediate** |
| **If** | two branches (True/False) |
| **Switch** | multiple conditions evaluated **first→last**; **first True** executes; **Otherwise branch is mandatory** |
| **For Each** | iterate a Record List; Cycle branch **must return to the For Each**; after-loop branch continues; `List.Current` = current record |
| **Ad-hoc loop** | `If` with cyclic branch returning to the If. **Infinite loop risk – platform can't detect; waits for timeout** |
| **Aggregate in flow** | directly only in **Server Actions**; **synchronous**, in flow order |
| **Refresh Data** | re-run a screen aggregate/data action (client/screen action) – runs async |
| **Run Server/Client Action** | call another action |
| **Raise Exception / Exception handler** | see 10 |

## Scope reminder
- Local variables live in the action only. Parameters in/out in action; Screen locals not visible inside Client Action unless passed as params (Screen Actions *can* see screen locals).
