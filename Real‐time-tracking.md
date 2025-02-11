The front-end tracking updated once per second. However, there is an option to update on every registered update from a bluetooth_proxy device.

Instructions:
1. Create a long-lived token
  - Go to your [profile](https://my.home-assistant.io/redirect/profile/security) page 
  - Scroll to the bottom of the page and click "create token"
  - Copy the token
2. Open the file script.js located here "/config/custom_components/bps/frontend"
3. At the top of the file update line 7 with your hass-token and line 11 with your hassURL.