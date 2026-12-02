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


## 参考文件（按需加载，详情见 references/）
- `references/00-common-anti-patterns.md` — Common Anti-Patterns
- `references/01-mid-layer-inventory-resupply.md` — Mid-Layer Inventory Resupply
- `references/02-percentage-based-fuel-threshold.md` — Percentage-Based Fuel Threshold