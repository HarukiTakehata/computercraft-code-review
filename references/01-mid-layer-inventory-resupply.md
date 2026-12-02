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
