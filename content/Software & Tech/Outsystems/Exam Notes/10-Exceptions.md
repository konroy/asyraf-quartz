# 10 – Exceptions  (Exception Handling 50% – review)

## Basics
- Exception = operation **fails unexpectedly at runtime**. Interrupts the flow; execution moves to an **Exception Handler flow** and **does NOT return** to the original flow.
- Raised **automatically** (e.g. Database exception) or **explicitly** (Raise Exception node).

## Handler types (built-in exceptions)
- Database, Security, Communication, **Custom User Exceptions** (you define & raise), plus **All Exceptions** (catch-all).
- An action can have several handlers. Execution goes to the **most specific** handler for the exception thrown.

## Bubbling
- No handler in current context → runtime **bubbles up** to outer contexts until a match.
- **Global Exception Handler** (module-level): in **Common UI Flow** by default; **at most one per app**; highest level to bubble to; **should handle All Exceptions** (so user never sees raw errors).

## Practical
- Server Action: check role → `Raise Exception` (custom/Security) → handler shows message (Feedback Message) to user.
- Security exceptions: raised when unauthorized access (e.g. screen without role).
- Handler flow ends with its own End / Destination; it does **not** resume.
