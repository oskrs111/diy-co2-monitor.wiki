## **Compile and run**
- Install [Visual Studio Code](https://code.visualstudio.com/Download).
- Install [platform.io plugin](https://platformio.org/install/ide?install=vscode).
- Clone (or download) this [repository](https://github.com/oskrs111/diy-co2-monitor/archive/main.zip).
- Open folder with Visual Studio Code.
- Wait to platform.io plugin to load.
- Click on Build button (platform.io lower toolbar V) and wait until **=== [SUCCESS] ===** banner appears.
![build gif](https://github.com/oskrs111/diy-co2-monitor/blob/main/img/platform-io-build.gif)

- Connect board to computer using a USB cable (in Windows 10, drivers will install automatically).
- Press and keep pressing tiny **Boot** button located on the rear side of the PCB.

![boot button](https://github.com/oskrs111/diy-co2-monitor/blob/main/img/wemos-lolin32-oled-board-buttons.png)

- Click on Upload button (platform.io lower toolbar ->).
- Keep pressing tiny **Boot** button until **Writing at 0x00001000... (100 %)** line appears, and then release it.

![boot release](https://github.com/oskrs111/diy-co2-monitor/blob/main/img//platform-io-upload.png)

- Wait until the firmware upload is finished, program will boot automatically.

![flash finish](https://github.com/oskrs111/diy-co2-monitor/blob/main/img//platform-io-upload-finished.png)