![scenario-4](https://github.com/pariya-tavangar/Cisco-Packet-Tracer-IOT-Examples/assets/89109558/588f9df1-da51-4ea1-9fdf-85d83b95ded3)

# Scenario 4

## ▶ Smart Parking Remote

#### 🛠 Components: Home Gateway, garage door, motion detector, RFID card, RFID reader, one laptop

##### 📝 Procedure :

1- Connect Devices with fastethernet or wireless
2- Enable dhcp on every device | device> config> settings
3- Enable homegateway option on devices | device> config> settings> Iot server
4- Connect the laptop to home gateway with copying the SSID
5- Set conditions | phone> Iot monitor> conditions> add
condition1 : if card reader id == 1001 then set card reader valid
condition2 : if card reader status == valid then set garadge status true
condition3 : if motion detector on is true then set garage status false

6- Test RFID reader and motion detector | alt + click