# 050 — Context Menu

**Approved:** 20 Dec 2026 by Augustin (Work ✅ 088: X1 default, X2 dense; X3 bottom sheet later). **Code only** (no Figma component), contract `components/context-menu/` (`figma: none`, PR #66).

## What
- Our Menu (019) opened on an item by **right-click, long press, Shift+F10 or the Menu key**, at the pointer (keyboard: at the item). A behaviour, not a new look.
- **Medium rows by default, Small in dense views** (the menu takes the size of the item it opens on).
- Flips to stay 8 from the screen edges. Focus: first item on open; back to the item on Escape.
- **Every action is also reachable without right-click** (the item's More Menu or a toolbar), same items, same order.
- Later: on touch, long press → Bottom Sheet (X3).
