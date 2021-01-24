## **Hardware description**
Current hardware setup, includes support for (total cost about 22€):
- Wemos Lolin32 OLED Board and clones (ESP-WROOM-32).
- MH-Z19B CO2 Sensor (0-5000ppm +/-50ppm range).
- KY-012 Buzzer module (needs an additional 2N7000 N-MOSFET or similar to activate).

![prototype picture](https://github.com/oskrs111/diy-co2-monitor/blob/main/img/prototype_picture.jpg)

## **Sensor wiring**
As the ESP module is able to run supplied from standard USB Smartphone charger, it is only need to wire 4 cables between ESP module and MH-Z19B Sensor:

![prototype picture](https://github.com/oskrs111/diy-co2-monitor/blob/main/img/diy-co2-monitor-wiring_ky-12.png)

ESP module | MH-Z19B Sensor
-----------|----------------
5V         | Vin
GND        | GND
PIN 25     | Tx
PIN 26     | Rx

## **Buzzer wiring**
Buzzer is connected through a 2N7000 N-Channel MOSFET (or similar) in order to provide +5V voltage for activation.

ESP module | KY-012 + N-MOSFET
-----------|----------------
5V         | S
GND        | GND - SOURCE
PIN 16     | Buzzer Control - GATE


>Note that this is an optional feature that can be disabled removing **-DBUZZER_MODULE=1** on **build_flags** section from [platformio.ini](https://github.com/oskrs111/diy-co2-monitor/blob/main/platformio.ini) file.


## **Where to get parts** (I have not any relation nor benefit with these shops)

### Wemos Lolin32 OLED Board (clone):
- Aliexpress searching for [ESP32 ESP-WROOM-32 OLED](https://es.aliexpress.com/item/33010287082.html?spm=a2g0o.productlist.0.0.740167a6NWIN4W).

### MH-Z19B CO2 NDIR Sensor:
- Aliexpress searching for [MH-Z19B](https://es.aliexpress.com/item/4000212024923.html?spm=a2g0o.productlist.0.0.5527330bYB0f9I)

### KY-012 Buzzer module:
- Aliexpress searching for [KY-012](https://es.aliexpress.com/item/4001027419648.html?spm=a2g0o.productlist.0.0.a7693511AA7wHe)