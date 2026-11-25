1. Install Bermuda
2. Make sure you have at least three bluetooth_proxy devices (see [Hardware](Hardware) for what to buy and where to put them)
3. Activate the entities "Distance to xxx". From BPS 0.3.0b2 you can skip this: install BPS, then press **Turn on** under *Settings → Bluetooth devices* in the BPS panel. To get your phone or watch into Bermuda first, see [Add a phone or watch](Add-a-phone-or-watch).
  - Click on the Bermuda integration
  - Click on devices ![Step 1](https://github.com/Hogster/BPS/blob/main/img/screenshots/step1.png)
  - Click on one of your devices (you have to do this for all devices you want to track. ![Step 2](https://github.com/Hogster/BPS/blob/main/img/screenshots/step2.png)
  - Scroll down and click on the "+XX inactive entities"
  - Click on "Distance to xxx"
  - Click the cog
  - Activate the device

2. Install BLE Positioning System (BPS) through the Marketplace (formerly HACS)

**Beta versions:** in the Marketplace, open BPS → ⋮ → *Include pre-releases*, then update, or use ⋮ → *Install another version*.

## Notes

- You need at least 3 active `*_distance_to_*` sensors for trilateration.
- BPS runs on every 64-bit Home Assistant install, including **Raspberry Pi 4/5, Home Assistant Green/Yellow** and x86-64 machines. Home Assistant now ships NumPy and SciPy itself, and Shapely installs as a prebuilt wheel, so nothing has to be compiled.
- Still seeing `meson-python: error: Could not find ninja` (old issue [#1](https://github.com/Hogster/BPS/issues/1))? Update Home Assistant and BPS to the latest versions and restart. 32-bit systems (ARMv7/i386) are not supported, as Home Assistant itself no longer supports them.