---
name: computercraft-code-review
description: "Review and fix CC:Tweaked Lua turtle programs — anti-patterns, safety checks, fuel/inventory patterns, and systematic audit checklist."
---

# CC:Tweaked Lua Code Review

Systematic code review patterns for CC:Tweaked (CraftOS / Lua 5.1) turtle
programs. Use this when reviewing a mining script, debugging movement/fuel
issues, or auditing a new turtle program before deployment.

**Related skill**: `computercraft-docs` for API reference, GPS patterns,
snake-layer algorithms, and container interaction.

## Quick Audit Checklist

When reviewing a turtle mining script, check these first:

1. [ ] All navigation wrappers check return values (no silent failures)
2. [ ] No duplicate function definitions (shadowing in Lua 5.1)
3. [ ] No forward references to later `local function` definitions (resolves as global)
4. [ ] No duplicate identical functions with different names
5. [ ] No redundant `turtle.inspect()` before `try_dig()` / `try_forward()`
6. [ ] Fuel threshold is percentage-based, not hardcoded absolute
7. [ ] Inventory checked mid-layer (not just once per layer)
8. [ ] `resupply()` / `search_fuel_above()` return values are checked
9. [ ] Tri-state return pattern used for mid-operation resupply signals

## Common Anti-Patterns

### 1. Unchecked return values in navigation wrappers

The most frequent bug: a wrapper calls `nav_to()` or `return_to_base()`, ignores
the return value, and always returns `true`. The caller's guard is dead code.

```lua
-- BUG: always returns true
local function go_to_layer_start(y)
  nav_to(MIN_X, y, MIN_Z)   -- return value NOT checked
  gps_valid = false
  return true               -- caller's `if not go_to_layer_start(y)` is useless
end

-- FIX: propagate failure
local function go_to_layer_start(y)
  if not nav_to(MIN_X, y, MIN_Z) then
    print("  Error: cannot reach layer start at Y="..y)
    return false
  end
  gps_valid = false
  turn_to(DIR_E)
  return true
end
```

### 2. Duplicate function definitions (shadowed dead code)

Lua's `local function` creates an upvalue. Redefining shadows the first —
all callers resolve to the second. The first is dead code.

```lua
-- First is_ahead_base: DEAD — immediately overshadowed
local function is_ahead_base()
  return is_base_protected(tx, ty, tz)
end

-- Second is_ahead_base: LIVE — this is what callers see
local function is_ahead_base()
  return is_protected(tx, ty, tz)
end
```

**Fix**: remove the dead definition. If both contain different logic, merge.

### 3. Duplicate identical functions with different names

```lua
-- These are identical — unify
local function is_protected(x, y, z)      -- used by at_base(), is_ahead_base()
  ...
end
local function is_base_protected(x, y, z) -- used by should_protect_up/down()
  ...
end
```

**Fix**: keep one, rename ALL call sites. Search for the old name to verify
zero references remain before declaring done.

### 4. Redundant `turtle.inspect()` before dig/move

When `try_dig()` already calls `should_skip()` (which does its own `inspect()`),
and `try_forward()` has its own internal dig fallback, pre-checking with
`turtle.inspect()` is pure overhead:

```lua
-- BEFORE: inspect is redundant
local ok, block = turtle.inspect()
if ok then try_dig() end
if not try_forward() then ...

-- AFTER: lean
if not try_forward() then
  try_dig()
  if not try_forward() then
    print("Error: cannot advance")
    return false
  end
end
```

### 5. Forward reference to `local function` (Lua 5.1 scope trap)

In Lua 5.1, `local function f()` expands to `local f; f = function()...` — the
`local f` declaration is NOT visible to code compiled before it. If `fuel_low()`
calls `get_fuel()` but `get_fuel` is defined 200 lines later, the compiler
resolves it as a **global** variable — not the later `local get_fuel`. These are
two different variables.

```lua
-- BUG: fuel_low references global get_fuel (nil at runtime)
local function fuel_low()
  return get_fuel() < math.floor(limit * FUEL_PCT / 100)   -- 💥 global nil
end

-- ... 200 lines later ...
local function get_fuel()    -- DIFFERENT variable (local), never seen by fuel_low
  ...
end
```

**Wrong fix — forward `local` declaration conflicts with later `local function`:**

```lua
-- WRONG: both expand to `local get_fuel` in the same scope → duplicate declaration
local get_fuel                -- line 26: local get_fuel

local function fuel_low()
  return get_fuel() < ...     -- now captures the upvalue ✓ but...
end

-- ... later ...
local function get_fuel()     -- expands to `local get_fuel; get_fuel = function()...`
                              -- 💥 duplicate local declaration
```

**Correct fix — physically reorder definitions:**

```lua
-- Move get_fuel (and its dependencies) BEFORE fuel_low
local HUGE_FUEL = 999999999

local function get_fuel()     -- defined first
  local lv = turtle.getFuelLevel()
  if lv == "unlimited" then return HUGE_FUEL end
  return lv or 0
end

local function fuel_low()     -- now sees get_fuel as a local ✓
  return get_fuel() < math.floor(limit * FUEL_PCT / 100)
end
```

**Detection**: search for `local function` calls to names declared as `local function`
later in the file. In Lua 5.1, they resolve as globals — runtime `attempt to call nil`.

### 6. Duplicated resupply logic

Fuel-low and inventory-full branches often contain 30+ identical lines.
Extract a helper:

```lua
local function resupply_and_return(y0, y)
  if not return_to_base() then return false end
  dump_to_below()
  resupply()
  if y > y0 then
    if not go_to_work_area() then ... return false end
    if not go_to_layer_start(y) then ... return false end
  end
  return true
end

-- Callers collapse to 2 lines each
if fuel_low() then
  if not resupply_and_return(y0, y) then break end
elseif slots < INV_FREE_SLOTS_MIN then
  if not resupply_and_return(y0, y) then break end
end
```

## Mid-Layer Inventory Resupply

Per-layer-only inventory checks fail on large areas where inventory fills
mid-layer. Add periodic checks (e.g. every 12 actual digs) inside the loop.

### Closure-based dig tracking + tri-state return

```lua
local function mine_layer(y)
  local dig_since_check = 0

  -- Returns: true=OK, false=error, "resupply"=already at base, need supplies
  local function dig_and_check()
    local before = DIGGED
    try_dig()
    if DIGGED > before then
      dig_since_check = dig_since_check + 1
      if dig_since_check >= 12 and free_slots() == 0 then
        print("  [Inv full @ "..dig_since_check.." digs] Returning to base...")
        if return_to_base() then return "resupply" else return false end
      end
    end
    return true
  end

  for row = 1, sz do
    for col = 1, sx do
      local d = dig_and_check()
      if d ~= true then return d end   -- bubble up
      -- ... move forward ...
    end
  end
  return true  -- layer complete
end
```

### Caller: tri-state dispatch

```lua
local layer_result = mine_layer(y)
if layer_result == false then
  print("  Layer aborted due to movement error")
  break
elseif layer_result == "resupply" then
  -- Turtle already at base (dig_and_check called return_to_base)
  dump_to_below()
  resupply()
  if not go_to_work_area() then break end
  if not go_to_layer_start(y) then break end
  -- Re-mine (air blocks skip instantly)
  if not mine_layer(y) then break end
end
```

**Design notes:**
- Count only actual excavations (compare `DIGGED` before/after), not `try_dig()` calls
- Check period ~12 digs — frequent enough to catch full inventory, infrequent enough to avoid overhead
- Re-mine from layer start: already-dug blocks are air → `try_dig()` returns instantly
- Second resupply trigger on retry → abort (prevents infinite loop)

## Percentage-Based Fuel Threshold

Hardcoded `FUEL_THRESHOLD = 500` doesn't scale:

| Turtle | Max Fuel | 500 as % | Issue |
|--------|----------|----------|-------|
| Basic | 20,000 | 2.5% | Triggers too late |
| Advanced | 100,000 | 0.5% | Almost never triggers |

Use `turtle.getFuelLimit()` percentage:

```lua
local FUEL_PCT = 25   -- Resupply when below 25% of max capacity

local function fuel_low()
  local limit = turtle.getFuelLimit()
  if limit == "unlimited" then return false end
  return get_fuel() < math.floor(limit * FUEL_PCT / 100)
end

-- Usage
if fuel_low() then
  print(string.format("  Low fuel (%d/%d, <%d%%), returning to base",
    get_fuel(), turtle.getFuelLimit(), FUEL_PCT))
  -- trigger resupply...
end
```

Replace ALL `fuel < FUEL_THRESHOLD` checks with `fuel_low()`.

> **⚠️ Definition ordering**: `get_fuel()` must be defined BEFORE `fuel_low()` in
> the source file (see Anti-Pattern #5). Lua 5.1 does not forward-resolve
> `local function` declarations — a call from an earlier function resolves as
> a global.
