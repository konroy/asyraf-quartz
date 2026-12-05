# 08 – Debugging / Application Troubleshooting  (FLAGGED WEAK)

## Concepts
- Errors: some caught by **TrueChange** (static analysis, design time); others only at **runtime**.
- **Debugging** = troubleshooting technique to find errors in code.

## 4 steps
1. **Add breakpoints** (Server & Client Actions; logic flows). Listed in the **Debug panel**; can be disabled/removed.
2. **Start debugger** (app opens in browser).
3. **Run the app** – execution suspends at breakpoints.
4. **Debug code** – focus returns to ODC Studio.

## Debug operations
- **Step Over** (run line, skip into calls), **Step Into** (enter called action), **Step Out** (finish current action, return to caller).
- **Continue**, **Stop**, **Suspend**, **Abort** (abort = stop the running request; useful, can roll back changes of the request).
- **Break on All Exceptions**: suspends when any exception occurs.

## Inspecting variables
- Panels: **In Use** (current statement), **Locals** (scope), **Screen widgets**, **Client variables**, **Globals/Settings**, **Watch** (developer-selected, always shown).

## Debugging a producer app
- Breakpoints stop **requests made directly to that app** (e.g. `…/ProductManager/` stops in ProductManager).
- To stop in another (producer) app, e.g. **ProductBase**, **ProductManager must be selected as the entry app in ProductBase** (breakpoints in producer hit when called through the consumer).

## Other troubleshooting tools (beyond bootcamp, likely in exam)
- ODC Portal: **logs / traces / monitoring** (error logs, app logs, traces) to investigate runtime issues in deployed environments.
- Use the **Debugger** only on dev/personal environment; **Portal logs** for stage/prod.
- Typical "your app throws an error in production, how to find it?" → ODC Portal Monitoring/Logs, not the debugger.
