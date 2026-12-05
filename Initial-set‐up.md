A picture (or video) says more than a thousand words...

![Tracking](https://github.com/Hogster/BPS/blob/main/img/screenshots/bps_setup.gif)

- Click on the BPS side panel
- Start by giving your floor a name
- Upload an image containing the floor plan (jpg or png)


***


**Place receivers**
  - Click "Place Receiver" button
  - Click on the floor plan image where the bluetooth_proxy device is located
  - Enter the name of the receiver. Name the receiver based on the devices you track with Bermuda. For example, if you have a sensor called "sensor.eriks_apple_watch_distance_to_nsp_kitchen" the receiver name to add is "nsp_kitchen"
  - Click "Save Receiver"


***


**Draw zones**
  - Click "Draw Zone" button
  - Click on the floor plan image roughly in the center where the zone will be
  - Use the corners (red circles) and click-and-hold to scale the zone
  - Enter the name of the zone. If you have defined areas it could be good idea to name them according to these.
  - Zones may share the same name (for example multiple `Garden` rectangles). BPS handles these internally with unique zone IDs.
  - Click "Save Zone"


***


**Set Scale**
  - Click "Set Scale" button
  - Look for an area or object (such as a wall) where you know the actual distance in metres (m)
  - Click on the floor plan image where the area or object starts (a red circle will appear)
  - Click on the floor plan image where the area or object ends (a red line will appear)
  - Enter the actual distance in metres (m)
  - Click "Save Scale"


***


**Tracker icons (optional)**
  - In the tracking row, choose a tracker in the device dropdown.
  - Select an icon from the icon dropdown, or upload your own icon file.
  - Click "Save Floor Plan" to persist the tracker-to-icon mapping.


***


- When you have added everything you would like to add, please click the "Save Floor Plan" button.
You can always, remove or add receivers, zones and entire floor plans as well as edit the scale at a later stage.

**Renaming a floor:** select the floor, then click **Rename…** next to *Floor name*. Zones, receivers, calibration and accuracy marks are kept. A [map card](Lovelace-map-card) or an automation that uses the old name must be updated by hand.