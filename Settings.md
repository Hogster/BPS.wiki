**Settings tab** (administrators only, unless *Full access* is on).

### Features
![Settings: Features card with Follow me, Suggestions and History switches](https://raw.githubusercontent.com/Hogster/BPS/main/img/screenshots/settings-features.png)

All features start off, except History.
- **Follow me**: see [Follow me](Follow-me).
- **Suggestions**: see [Suggestions](Suggestions).
- **History**: a local log of zone changes and manual changes to lights, players, covers and climate (who, where, when), plus questions, answers and follow-me sessions. It feeds the Learned tab, and learned routines in a later version. It is stored in `<config>/bps_data/events-YYYY-MM.jsonl` on your Home Assistant only, for 3 months. Turn it off to stop collecting; follow me and suggestions keep working.

### Bluetooth devices
Every device Bermuda tracks, with its distance sensors. **+ Add a phone, watch or tag** opens the guide ([Add a phone or watch](Add-a-phone-or-watch)). **Manage distance sensors automatically** turns on sensors for new receivers, or turns them all off when BPS can [read Bermuda directly](Reading-Bermuda-directly).

### Notifications
Choose which page the Home Assistant app opens when someone taps a BPS notification. Put the suggestion card there (YAML in the same section).

### Persons
![Settings: Persons card with trackers in priority order and the notify service](https://raw.githubusercontent.com/Hogster/BPS/main/img/screenshots/settings-persons.png)

See [Persons](Persons).

### Access
![Settings: Access card with the Full access for all users switch](https://raw.githubusercontent.com/Hogster/BPS/main/img/screenshots/settings-access.png)

Everyone in Home Assistant can open the BPS panel. By default, **only administrators** can change floor plans, zones, calibration and settings. Other users only see the **Learned** tab, with their own data. *Full access for all users* lets every user configure BPS, as before 0.3.0. Learned patterns stay private either way.

### Language
The panel, notifications and the services in Home Assistant follow each user's language. Swedish and English are included; other languages fall back to English.
