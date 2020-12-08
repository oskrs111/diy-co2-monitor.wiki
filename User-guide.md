# **BLE Interface**
Basic setup can be performed throug BLE interface:
- SSID name.
- Wifi password.
- Reset device.
- MH-Z19 Zero point calibration (see dedicated entry on sidebar).

Currently there is not dedicated application, but these configurations can be easily performed by using 3rd party app like [BLE Scanner](https://play.google.com/store/apps/details?id=com.macdom.ble.blescanner&hl=en&gl=US). Following examples will use BLE Scanner, but it is 
possible to use any BLE application able to read and write to BLE CHARACTERISTICS.

### Scan for device
Open the BLE app on smartphone, place close to prototype, and scan for devices. Select **diy-co2-monitor** named device and click on **connect**:

![scan](https://github.com/oskrs111/diy-co2-monitor/blob/main/img/w_ug_1.jpg)

Click on **CUSTOM SERVICE** with id "7b7e359a-f9b9-4c67-9a21-000000000000"; three CUSTOM CHARACTERISTIC will appear (defined in [ble_module.h](https://github.com/oskrs111/diy-co2-monitor/blob/main/src/ble_module.h):
- "7b7e359a-f9b9-4c67-9a21-000000000001" => Reads or writes WiFi SSID name.
- "7b7e359a-f9b9-4c67-9a21-000000000002" => Reads or writes WiFi PASSWORD.
- "7b7e359a-f9b9-4c67-9a21-000000000003" => Performs a reset on device.
- "7b7e359a-f9b9-4c67-9a21-000000000004" => Performs a Zero point calibrartion on MH-Z19.
![characteristics](https://github.com/oskrs111/diy-co2-monitor/blob/main/img/w_ug_2.jpg)









