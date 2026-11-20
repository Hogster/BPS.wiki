1. Install Bermuda
2. Make sure you have at least three bluetooth_proxy devices
3. Activate the entities "Distance to xxx"
  - Click on the Bermuda integration
  - Click on devices ![Step 1](https://github.com/Hogster/BPS/blob/main/img/screenshots/step1.png)
  - Click on one of your devices (you have to do this for all devices you want to track. ![Step 2](https://github.com/Hogster/BPS/blob/main/img/screenshots/step2.png)
  - Scroll down and click on the "+XX inactive entities"
  - Click on "Distance to xxx"
  - Click the cog
  - Activate the device

2. Install BLE Positioning System (BPS) through HACS

## Notes

- You need at least 3 active `*_distance_to_*` sensors for trilateration.
- BPS runs on every 64-bit Home Assistant install, including **Raspberry Pi 4/5, Home Assistant Green/Yellow** and x86-64 machines. Since v0.2.2 BPS requires SciPy 1.16+, which ships prebuilt wheels for Home Assistant OS on ARM, so nothing has to be compiled.
- Still seeing `meson-python: error: Could not find ninja` (old issue [#1](https://github.com/Hogster/BPS/issues/1))? Update Home Assistant and BPS to the latest versions and restart. 32-bit systems (ARMv7/i386) are not supported, as Home Assistant itself no longer supports them.