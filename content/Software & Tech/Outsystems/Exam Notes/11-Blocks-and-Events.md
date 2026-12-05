# 11 – Blocks & Block Events  (Block Events FLAGGED WEAK; Using Blocks 100%)

## Block
- **Reusable UI component** holding widgets, patterns and other blocks. Develop once, reuse across screens/blocks. Changes propagate to every instance.
- Designed like screens, **own isolated scope**: Input Parameters, Local Variables, Screen Actions, **Placeholders**, **Events**.
- **Blocks have NO output parameters** → communicate to parent via **Events**.

## Using blocks
- Placed inside Screens or other Blocks (**the parent**). **Recursion not allowed.**
- Parent can have **multiple instances** of a block.
- **Parent cannot access elements inside the block, and vice-versa** (different scopes).
- Input params pass data **down** (parent → block).

## Placeholder
- Reserves space for dynamic content, defined **when block is instantiated**; each instance can differ.
- **Only available inside Blocks.**

## Events (block → parent)
- Event = Block **notifies the parent** something happened (e.g. WeekDay block: user clicked Tuesday).
- **Created inside the Block**. Event has **Input Parameters** to send data to parent; can be **mandatory** (parent must handle).
- **Triggered** in block via **Trigger Event** (e.g. Button On Click destination = Event, or Trigger Event node in a block action).
- **Handled** in the parent: the *Event Handler* (a Screen Action created on the block instance). Handler can access event's input params **and the parent's scope**.
- Why: block and parent have different scopes; parent may have elements depending on what happened in the block.

### Execution flow
1. User action in block (e.g. click) → block screen action runs.
2. Block action **triggers event** (passing params).
3. Parent's **event handler** executes (with param values, parent scope).
4. Handler logic updates parent state (assign variable, refresh data...), screen re-renders.

## On Parameters Changed (a.k.a. OnParametersChanged)
- **Only in Blocks.** Triggered **automatically** whenever the **parent changes the block's Input Parameter value**.
- Changes to input parameters **inside the block do NOT trigger it**.
- Use: refresh block data when input changes (e.g. RefreshData on an aggregate that depends on input).

## Quick contrasts
| | Block | Screen |
|---|---|---|
| Output params | No | No (screens have inputs only) |
| Placeholders | Yes | No |
| Events | Yes (to parent) | No (Screen events = lifecycle) |
| On Parameters Changed | Yes | No |
