Welcome to the BPS wiki!

## Quick links

- [Installation](Installation)
- [Initial set-up](Initial-set‐up)
- [Tracking](Tracking)
- [Real-time tracking](Real‐time-tracking)
- [Lovelace map card](Lovelace-map-card)
- [Persons](Persons)
- [Zone links](Zone-links)
- [Follow me](Follow-me)
- [Suggestions and the Learned tab](Suggestions)
- [Receiver placement](Receiver-placement)
- [Settings and access](Settings)

## What's new (v0.3.0)

BPS goes from *where is everyone* to a home that reacts to it:

- **Persons.** Several trackers per person, the best usable one wins, giving `sensor.bps_person_<person>_zone`.
- **Zone links.** Each zone gets its HA area, speakers and room sensors (cameras, mmWave) for people without trackers.
- **Follow me.** Music follows you from room to room, always opt-in.
- **Suggestions.** `bps.suggest` asks the people in a room before doing something, and learns per person (3 yes and it just happens, with Undo).
- **Learned tab.** History of questions, answers and follow-me sessions, with progress towards learned routines.
- **Receiver placement.** A heat map of expected precision, and where one more receiver helps most.
- **Access control.** Only administrators can change BPS by default.
- **Swedish and English** throughout.

## What's new (v0.1.5)

- New native Lovelace card: `custom:bps-map-card`.
- Floor-aware rendering: each floor card only shows trackers currently on that floor.
- Polling-only card updates for better dashboard performance across multiple cards/floors.
- Per-tracker custom icons + scale controls make it easy to track the whole family (and pets) at a glance.
