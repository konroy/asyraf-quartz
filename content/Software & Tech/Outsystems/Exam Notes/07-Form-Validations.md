# 07 – Form Validations  (first try: 100%, keep sharp)

## Built-in validations (automatic)
- Mandatory inputs must be filled.
- Value must match the data type of the bound variable.
- Triggered only if the Button/Link has **Built-in Validations = Yes**.

## Custom validations
- Done in the **Action flow** (not on the widget).
- For an invalid input: set `Input.Valid = False` and `Input.ValidationMessage = "…"`.
- Multiple validations: do each, then check **`Form.Valid`** *after the last custom validation*.
- If any input invalid → **Form is automatically invalid**. **`Form.Valid` cannot be set explicitly.**
- **Always check `Form.Valid`** (If) even with only built-in validations – the developer must use the result in logic so invalid data isn't saved. If invalid, end the flow.

## Rendering
- `Valid` checked when screen renders: True → normal widget; False → widget + error styling (red border) + message.
- Order: custom validations → If Form.Valid → save.
