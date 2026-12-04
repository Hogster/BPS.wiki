Welcome to the BPS wiki!

![The BPS panel: Map & Setup tab with floor plan, zones and receivers](https://raw.githubusercontent.com/Hogster/BPS/main/img/screenshots/overview-map-setup.png)
*The BPS panel (sidebar → BPS). Tabs: **Map & Setup** (floor plans, zones, receivers), **Receiver Calibration** (calibration and receiver placement), **Debugging**, **Settings** (features, persons, access) and **Learned** (suggestions and history).*

## Quick links

- [Hardware: what to buy and where to put it](Hardware)
- [Installation](Installation)
- [Add a phone or watch](Add-a-phone-or-watch)
- [Initial set-up](Initial-set‐up)
- [Tracking](Tracking)
- [Real-time tracking](Real‐time-tracking)
- [Lovelace map card](Lovelace-map-card)
- [Persons](Persons)
- [Zone links](Zone-links)
- [Follow me](Follow-me)
- [Suggestions and the Learned tab](Suggestions)
- [Receiver placement](Receiver-placement)
- [Accuracy: truth marks and fingerprint positioning](Accuracy)
- [Reading Bermuda directly](Reading-Bermuda-directly)
- [Settings and access](Settings)

## What's new (v0.4.0)

- **Add a phone, watch or tag.** A guide in *Settings → Bluetooth devices* finds your device among everything Bermuda sees (hold it against a receiver), adds it to Bermuda and turns on its sensors. See [Add a phone or watch](Add-a-phone-or-watch).
- **Reads Bermuda directly.** With Bermuda's proposed read API, BPS needs no distance sensors and turns them off by itself, and back on if the API stops working. See [Reading Bermuda directly](Reading-Bermuda-directly).
- **Truth marks and fingerprint positioning.** Show BPS where a device really is and see how many metres off it was; optionally mix in a second, fingerprint-based position. See [Accuracy](Accuracy).
- **Floor plans behind login.** Images live in `config/bps_maps` and are only shown to logged-in users; existing images are moved automatically. Direct `/local/bps_maps/...` links stop working. See [Lovelace map card](Lovelace-map-card).

## What's new (v0.3.0)

BPS goes from *where is everyone* to a home that reacts to it:

- **Persons.** Several trackers per person, the best usable one wins, giving `sensor.bps_person_<person>_zone`.
- **Zone links.** Each zone gets its HA area, speakers, room sensors (cameras, mmWave) for people without trackers, and lights.
- **Follow me.** Music follows you from room to room, always opt-in.
- **Suggestions.** `bps.suggest` asks the people in a room before changing that room's lights, lists exactly what happens, and learns per person (3 yes and it just happens, with Undo). Everyone can add their own extras.
- **Learned tab.** History of questions, answers and follow-me sessions, with how much history BPS has collected for learned routines (planned for a later version).
- **Receiver placement.** A heat map of expected precision, and where one more receiver helps most.
- **Access control.** Only administrators can change BPS by default.
- **Swedish and English** throughout.

## What's new (v0.1.5)

- New native Lovelace card: `custom:bps-map-card`.
- Floor-aware rendering: each floor card only shows trackers currently on that floor.
- Polling-only card updates for better dashboard performance across multiple cards/floors.
- Per-tracker custom icons + scale controls make it easy to track the whole family (and pets) at a glance.
