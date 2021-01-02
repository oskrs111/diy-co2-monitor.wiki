# **Chrome Extension**
This [extension](https://github.com/oskrs111/diy-co2-monitor-chrome-extension) enables the CO2 level monitoring while using a chrome based web browser.

To [install the extension](https://developer.chrome.com/docs/extensions/mv3/getstarted/#manifest):
- First [clone](https://github.com/oskrs111/diy-co2-monitor-chrome-extension.git) or [download](https://github.com/oskrs111/diy-co2-monitor-chrome-extension/archive/main.zip) the extension.
- On chrome based browser navigate to **[chrome://extensions](chrome://extensions)** and enable **developer mode** on the right upper corner.
- Click on **LOAD UNPACKED** toolbar button, and navigate to extension root folder (which contains *manifest.json* file).

Once installed, the extension needs to configure:

![settings](https://github.com/oskrs111/diy-co2-monitor-chrome-extension/blob/main/images/settings-detail.PNG)

- **Device IP Address:** The local network IP address of diy-co2-monitor device (check how to cofigure [here](https://github.com/oskrs111/diy-co2-monitor/wiki/BLE-Interface#wifi-setup))
- **Show Tab:** CO2 levels will show in active tab text.
- **Show Overlay:** CO2 levels will show in a floating overlay.
- **Overlay Left position:** Floating overlay left position in pixels.
- **Overlay Top position:** Floating overlay top position in pixels.

Then, if *Show Tab* is enabled, CO2 readings will show on tab title instead of page title. Also if *Show Overlay* is enabled a litle floating box will overlap the web page content at configured position. This floating box can be dragged to different position with mouse, and extension will save its new position automatically.

![detail](https://github.com/oskrs111/diy-co2-monitor-chrome-extension/blob/main/images/browser-detail.PNG)







