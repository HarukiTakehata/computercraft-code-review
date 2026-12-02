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
