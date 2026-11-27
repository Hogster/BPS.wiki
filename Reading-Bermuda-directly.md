BPS gets its distances from [Bermuda](https://github.com/agittins/bermuda). Until now the only way was Bermuda's *Distance to …* sensors: one per device **and** receiver. Two phones and 19 receivers make 38 sensors, each writing to the recorder and sending updates to every open dashboard, about once a second.

A read API for other integrations is proposed for Bermuda ([agittins/bermuda#834](https://github.com/agittins/bermuda/pull/834), by David Coulson). **When your Bermuda has it**, BPS 0.4.0b1 and later read the distances straight from Bermuda's memory. Same numbers, no sensors needed.

## What BPS does by itself
With *Settings → Bluetooth devices → **Manage distance sensors automatically*** on (the default):

| Situation | What BPS does |
|---|---|
| Bermuda has no API | Reads the distance sensors, as before. Turns on sensors for new receivers. |
| The API has worked for **10 minutes** | Turns the distance sensors off. *Settings → Bluetooth devices* says so. |
| The API is gone or hasn't answered for **2 minutes** (a Bermuda update, a restart, a downgrade) | Turns the sensors back on and reads them. You lose a couple of minutes of positions at most. |

Only the sensors BPS turned off are turned back on; sensors you turned off yourself stay off. With the setting off, BPS still reads the API when it can but never turns sensors off. Sensors it had already turned off are still turned back on if the API stops working.

## Good to know
- **Names don't change.** BPS uses the same device and receiver names as the sensors had, also when the sensors are off. Your map, persons and zones stay as they are.
- **New devices** that Bermuda tracks show up in BPS within about 30 seconds, without any sensors.
- **Need a sensor anyway** (a graph, an automation)? Turn the setting off, then turn that sensor on in Bermuda.
- **Is it on?** *Settings → Bluetooth devices* says *BPS reads the distances straight from Bermuda…*, and whether it has turned the sensors off yet.

Thanks to David Coulson, whose [Sextant](https://github.com/davidcoulson/sextant) has read Bermuda this way since September.
