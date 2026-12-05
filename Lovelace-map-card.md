# Lovelace map card

The BPS Lovelace card lets you place one or more floor cards on your dashboard and follow multiple tracked entities directly on your floor plan.

![Lovelace floor cards](https://raw.githubusercontent.com/Hogster/BPS/main/img/screenshots/lovelace-family-floorcards.png)

## Add the resource

In Home Assistant:

1. Go to **Settings -> Dashboards -> ⋮ -> Resources**
2. Add:
   - **URL**: `/bps/bps-map-card.js`
   - **Type**: `JavaScript module`

## Basic example

```yaml
type: custom:bps-map-card
floor: first
entities:
  - sensor.eriks_iphone_16
  - sensor.eriks_apple_watch
poll_interval: 3
```

## Card options

- `floor` (required): floor name from BPS coordinates. Case-insensitive. If you rename the floor in the panel, change it here too.
- `entities` (required): tracked base sensors, e.g. `sensor.eriks_iphone_16`.
- `poll_interval` (optional): update interval in seconds, default `3`.
- `map_file` (optional): explicit filename of a floor-plan image uploaded in the BPS panel (stored in `config/bps_maps`, served only to logged-in users). An old `image: /local/bps_maps/<file>` still works: the card maps it to the new location.
- `image` (optional): explicit image URL, overrides `map_file`.
- `show_labels` (optional): show text labels next to markers, default `false`.
- `scale_labels` (optional): label size in percent, default `100`.
- `scale_icon` (optional): icon size in percent, default `100`.
- `zone_label` (optional): show current zone instead of device name, default `false`.

## Floor behavior

Use the same `entities` list on multiple floor cards.  
Each card automatically filters by `sensor.<tracker>_bps_floor` and only shows trackers currently on that floor.

## Performance note

The Lovelace card uses polling (`/api/bps/cords`) to keep dashboard load predictable even with multiple cards/floors.  
Use the sidebar BPS panel if you want websocket realtime/debug view.

## Example: family and pets

A practical setup is one card per floor with custom tracker icons:

- family members with individual avatars/icons
- pets with their own icon

This makes it easy to see where everyone is at a glance.
