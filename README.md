# MixCargoController

A Dyson Sphere Program mod that limits the maximum quantity of each cargo type on a conveyor belt path. When an item reaches its configured limit on a belt, sorters will no longer place more of that item onto the belt even if empty space remains.

## Features & How To Use

- Click any conveyor belt to configure mixed-cargo limits for the entire belt path.
- **Fill path** button:
  - **Empty list:** Scans the current belt and automatically populates the list with all item types currently on the belt along with their current cargo counts.
  - **Existing list:** Scales all cargo limits proportionally to fill the full belt path capacity (`cargoCapacity / 10`). If all configured limits are `0`, splits the belt capacity evenly across all items.
  - **Empty belt and list:** Displays a realtime notification (`No items on belt or in list`).
- **Copy/Paste & Blueprints:** Mix-cargo configurations can be copied/pasted using the in-game shortcuts (`,` / `.`) and are saved in blueprints.
  - *Note:* Belt-to-belt confluence inside blueprints is not recommended due to unpredictable belt construction order; use sorters between separate belt paths instead.
- **Direct I/O Ports:** Limits only track items inserted/removed by sorters or belt-to-belt merging. Avoid connecting controlled belts directly to logistics stations, storage tanks, splitters, or other direct I/O ports.
- Belts with no item configuration behave identically to vanilla belts.

## Changelog

### 1.0.4
- Improved **Fill path** button: automatically populates items and counts from the belt when the list is empty, splits capacity evenly when all limits are `0`, and shows a tip when both belt and list are empty.
- Fixed UI overlap when `BlueprintSearch` (or similar mods) adds extra elements to `Blueprint Browser/view-group`.
- Updated `Fill path` tooltip localization.
