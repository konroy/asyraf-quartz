# 15 – Quick Self-Test & Exam Traps

## Rapid-fire (answers below)
1. Which aggregate output ignores Max Records? 
2. Join that returns all left rows even without match?
3. Can a Server Action call a Client Action?
4. Can a Client Action set as Function call a Server Action?
5. Can a Block have an output parameter? How does it talk to the parent?
6. Which event fires when the parent changes a Block's input?
7. Order: On Initialize / On Ready / On Render / On After Fetch?
8. Delete rule that blocks deleting a parent with children?
9. How to model many-to-many?
10. Can an Entity have a composite key?
11. Can Static Entities be changed at runtime? Which entity action do they have?
12. Where do you set `Valid`/`ValidationMessage`, and can you set `Form.Valid`?
13. Is Switch's Otherwise branch mandatory?
14. Where are Client Variables stored? What happens at logout?
15. How to change a Setting without redeploying?
16. How many Global Exception Handlers per app?
17. To debug a producer app from a consumer, what must be configured?
18. Do aggregate Test Values affect runtime?
19. Can a logic-flow Aggregate be used directly in a Client Action?
20. Do Hidden columns in an aggregate change its output?

## Answers
1. `Count` (total matching).  2. With or Without (left join).  3. No – Server Actions only call Server Actions.  4. No.  5. No; via **Events** (parent handles).  6. **On Parameters Changed**.  7. Initialize → (fetch starts) → Ready → Render; After Fetch per query then Render again.  8. **Protect**.  9. **Junction entity** with 2 reference attributes.  10. No – simple PK only.  11. No; only `Get`.  12. In the action flow, on inputs; no, Form.Valid is read-only.  13. Yes.  14. Browser; reset to default.  15. ODC Portal.  16. At most one.  17. Select consumer as **entry app** in the producer.  18. No.  19. No – only Server Actions (client uses Screen Aggregate/Data Action + Refresh Data).  20. No.

## Top traps (from first-attempt weak areas)
- **Aggregates**: Count vs Length; joins semantic; calculated attributes only inside same aggregate; grouped query only returns grouped/aggregated columns.
- **Logic flows**: For Each cycle must loop back; no infinite-loop detection; Switch evaluates in order; one Start only; ≤1 server call from client action; Client-as-function can't call server.
- **Block events**: events trigger *up*, input params flow *down*; handler has parent scope; no outputs; OnParametersChanged only when parent changes the input.
- **Troubleshooting**: breakpoints, step over/into/out, watch; producer debugging via entry app; Portal logs for deployed apps.
- **Relationships**: delete rule semantic; extension entity's Id = base entity identifier; no composite keys.
- **Buttons/Links**: On Click destinations are Screen / Client Action / External URL / Event; built-in validations property.
- **Exceptions**: most specific handler first; no return to original flow; one global handler, catches All.
- **Widgets to display**: Source = list; `.Current` inside iterators; If widget for conditions.

## Study tip
Open ODC Studio on a personal environment and rebuild: Movie/Person model, list + detail screens, a block with an event, role check, pagination. Hands-on beats rereading.
