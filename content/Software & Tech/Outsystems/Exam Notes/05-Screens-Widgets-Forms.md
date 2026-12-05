# 05 – Screens, Widgets, Forms, Buttons & Links  (Buttons/Links 50%, Widgets to Display 50%, Input Widgets 60%)

## Screen
- Main UI building block; starts from empty or a template. Web and Mobile screens.
- **Input Parameters** pass data in; **Local Variables** live in screen scope only.
- A destination screen **cannot access another screen's variables** – pass via input parameters.
- Screen Actions run client-side logic within the screen scope.

## Displaying data
- Data comes from: **Screen Aggregate** (DB) or **Data Action** (REST/external, custom logic, advanced SQL).
- Fetched when screen initializes: **async and in parallel**; screen re-renders automatically when data arrives. No guaranteed finish order.
- Binding:
  - Table / List / ListItem etc: **Source** property = a List (`GetEmployees.List`).
  - Single attribute: expression `GetEmployees.List.Current.Employee.Name` (inside the iterating widget, `Current`).
  - **If** widget: True / False branch to show content conditionally.
  - Table: **Sort Attribute** on header cells; `On Sort` event; List widget: `On Scroll Ending`.

## Input widgets
| Widget | Use |
|---|---|
| Input | text, numbers, dates |
| Text Area | multi-line text |
| Radio Group / Button Group | small number of options (single choice) |
| Checkbox / Switch | binary on/off |
| Dropdown | pick from a **List** of records (source list + value) |
| Form | groups inputs; used to **validate** |
| Label | describes input; link via *Input Widget* property; shows mandatory cue |
- Every input has a **Variable** property: value stored there. Input widgets bind to a variable of matching type.
- **OnChange** event fires when user types/selects (no search button needed).

## Links vs Buttons
- Both have **On Click** destination: **Screen**, **(Screen) Client Action**, **External URL**, **Event** (block events only, via Trigger Event).
- Differ only in UI/interaction inside forms (Button = default submit in a Form).
- Inside a Form they have the **Built-in Validations** property (Yes → validates before running action).
- Screen Action on click runs client-side; calls server actions as needed.

## Submit flow
Form → Button (Built-in Validations = Yes) → Screen Action → custom validation → check `Form.Valid` → Server Action (save) → navigate.
