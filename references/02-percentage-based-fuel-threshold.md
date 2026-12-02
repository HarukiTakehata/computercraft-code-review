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
