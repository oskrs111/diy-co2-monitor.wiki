## **Hardware description**
Current hardware setup, includes support for (total cost about 22€):
- Wemos Lolin32 OLED Board and clones (ESP-WROOM-32).
- MH-Z19B CO2 Sensor (0-5000ppm +/-50ppm range).

![prototype picture](https://github.com/oskrs111/diy-co2-monitor/blob/main/img/prototype_picture.jpg)

## **Sensor wiring**
As the ESP module is able to run supplied from standard USB Smartphone charger, it is only need to wire 4 cables between ESP module and MH-Z19B Sensor:

![prototype picture](https://github.com/oskrs111/diy-co2-monitor/blob/main/img/diy-co2-monitor-wiring.png)

ESP module | MH-Z19B Sensor
-----------|----------------
5V         | Vin
GND        | GND
PIN 25     | Tx
PIN 26     | Rx


## **Compile and run**
- Install [Visual Studio Code](https://code.visualstudio.com/Download).
- Install [platform.io plugin](https://platformio.org/install/ide?install=vscode).
- Clone (or download) this [repository](https://github.com/oskrs111/diy-co2-monitor/archive/main.zip).
- Open folder with Visual Studio Code.
- Wait to platform.io plugin to load.
- Click on Build button (platform.io lower toolbar V) and wait until **=== [SUCCESS] ===** banner appears.
![build gif](./img/platform-io-build.gif)

- Connect board to computer using a USB cable (in Windows 10, drivers will install automatically).
- Press and keep pressing tiny **Boot** button located on the rear side of the PCB.

![boot button](./img/wemos-lolin32-oled-board-buttons.png)

- Click on Upload button (platform.io lower toolbar ->).
- Keep pressing tiny **Boot** button until **Writing at 0x00001000... (100 %)** line appears, and then release it.

![boot release](https://github.com/oskrs111/diy-co2-monitor/blob/main/img//platform-io-upload.png)

- Wait until the firmware upload is finished, program will boot automatically.

![flash finish](https://github.com/oskrs111/diy-co2-monitor/blob/main/img//platform-io-upload-finished.png)
