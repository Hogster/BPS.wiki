Front-end tracking can run in two modes:

- Non-realtime polling mode
- Realtime websocket mode (updates on state changes)

## Realtime tracking (current behavior)

No manual token setup is required anymore.

- BPS uses the active Home Assistant frontend session/auth context.
- You do **not** need to edit `script.js` for `hass_token` or `hassUrl`.
- To enable realtime: check **Real time track** and click **Start tracking**.

## Troubleshooting

- If tracking does not start, confirm at least 3 receiver distance sensors are active for the selected tracker.
- If browser cache serves older frontend files, do a hard refresh after updates.