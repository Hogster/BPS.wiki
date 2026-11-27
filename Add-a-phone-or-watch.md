BPS can only place what [Bermuda](https://github.com/agittins/bermuda) can recognise. Most phones and watches change their Bluetooth address every few minutes for privacy, so each one needs a small setup step first. Pick your device:

| Device | What to do | Time |
|---|---|---|
| **Android phone** | Turn on the Companion app's BLE transmitter | 2 min |
| **iPhone, iPad, Apple Watch** | Get the device's IRK key and add it to *Private BLE Device* | 10–15 min, once |
| **Beacon tag** (key ring, collar) | Nothing; it has a fixed address | 1 min |
| **Other watches and bands** | Most broadcast a fixed address; some need the IRK like an iPhone | varies |

## The quick way: the guide in BPS (0.4.0b1 and later)
*Settings → Bluetooth devices → **+ Add a phone, watch or tag*** walks you through everything on this page in five steps:

1. **What do you want to add?** Android phone, iPhone or iPad, Apple Watch, or a tag.
2. **Make it recognisable.** Android: BPS lists the phones that have the Companion app's *BLE transmitter*, and tells you where to turn it on if yours isn't there. Apple: BPS lists what is already in *Private BLE Device*, and links here for getting the IRK ([see below](#iphone-ipad-and-apple-watch)).
3. **Find your device.** Keep it at least an arm's length from your receivers and press **Start**, then hold it right against one of them for about 30 seconds (unlock a phone now and then, so it keeps sending). BPS shows the devices that suddenly came close, like *0.3 m from Kitchen (was 6.1 m)*. Press **This is mine**.
4. **Add it to Bermuda.** If Bermuda doesn't track it yet, BPS adds it to Bermuda's *Configure → Select devices* on your click, exactly as if you did it there. Bermuda restarts itself.
5. **Distance sensors and person.** BPS turns on the device's distance sensors (not needed when [BPS reads Bermuda directly](Reading-Bermuda-directly)) and lets you link it to a person.

The rest of this page is the same thing by hand, and the background for each step.

By hand, for every device: [let Bermuda track it](#2-let-bermuda-track-it) and [turn on its distance sensors](#3-turn-on-the-distance-sensors).

## 1. Make the device recognisable

### Android phone
In the Home Assistant Companion app: *Settings → Companion app → Manage sensors → BLE transmitter*, turn it on. The phone now sends an iBeacon that Bermuda recognises, also when the phone is locked in a pocket.

### iPhone, iPad and Apple Watch
Apple devices can't send a beacon in the background, but they can be recognised with their **IRK** (Identity Resolving Key). Home Assistant's built-in [Private BLE Device](https://www.home-assistant.io/integrations/private_ble_device/) integration uses the IRK to follow the device through its changing addresses, and Bermuda picks it up from there.

The IRK is only shared with devices the iPhone pairs with. The easiest way to get it:

**With a spare ESP32 (recommended, no Mac needed):** [IRK Capture](https://github.com/DerekSeaman/irk-capture) by Derek Seaman is a ready-made ESPHome package.
1. Flash it to an ESP32 board (a cheap one is fine; it can't be a BPS receiver at the same time).
2. Choose the **Heart Sensor** profile for Apple devices.
3. On the iPhone: *Settings → Bluetooth*, pair with the board. For an Apple Watch, connect from the watch.
4. Copy the IRK from the board's ESPHome page.
5. Unpair the board again if you like; the IRK stays valid.

**With a Mac signed in to the same Apple ID:** the IRK is in *Keychain Access*. See Bermuda's guide: [How to get the IRK](https://github.com/agittins/bermuda/wiki/How-to-get-the-IRK-(Identity-Resolving-Keys)-for-iOS,-Android-etc).

Then in Home Assistant: *Settings → Devices & services → Add integration → Private BLE Device*, paste the IRK and give it a name (for example *Anna iPhone*).

> **"The provided IRK does not match any BLE devices"**: Home Assistant checks that the device is nearby. Make sure the phone is on, unlocked, and close to a receiver, and try again.

One IRK per device: an iPhone and an Apple Watch each need their own. A new phone means a new IRK.

## 2. Let Bermuda track it
Devices added through Private BLE Device are picked up by Bermuda automatically. For an Android beacon or a tag: *Settings → Devices & services → Bermuda → Configure → Select devices*, and pick it from the list.

**Which one is mine?** Hold the device right next to one receiver for a minute; it is the one that suddenly shows a very short distance to that receiver.

## 3. Turn on the distance sensors
Bermuda creates one *Distance to …* sensor per receiver for the device, and creates them **turned off**. BPS needs them on.

**In BPS (0.3.0b2 and later):** *Settings → Bluetooth devices* lists every device Bermuda tracks, with how many sensors are on. Press **Turn on** next to the device. Home Assistant reloads Bermuda about 30 seconds later, and the device then shows up under *Map & Setup → Tracking*.

With *Turn on new receivers automatically* (on by default), receivers you add later get their sensors turned on too, for every device that already has some on. Sensors you turned off yourself stay off.

**By hand (older versions):** Bermuda → the device → *+ N entities not shown* → each *Distance to …* → cog → *Enabled*. See [Installation](Installation).

## 4. Link it to a person
*Settings → Persons* in BPS: add the tracker to its person. A person can have several (watch first, then phone); BPS uses the best one at the moment. See [Persons](Persons).

## Tips
- **A watch follows the person best.** A phone on the kitchen table is not the person; BPS skips a tracker that is charging or lying still while another one moves.
- **iPhones can be slow to show up when they sleep.** Add an Apple Watch as a second tracker if you have one.
- Hardware and how many receivers you need: [Hardware](Hardware).
