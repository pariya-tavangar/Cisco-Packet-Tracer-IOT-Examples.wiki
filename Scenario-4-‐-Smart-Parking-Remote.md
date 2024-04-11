![scenario-4](https://github.com/pariya-tavangar/Cisco-Packet-Tracer-IOT-Examples/assets/89109558/588f9df1-da51-4ea1-9fdf-85d83b95ded3)

# Scenario 4

## ▶ Smart Parking Remote

### 🛠 Components
Home Gateway, garage door, motion detector, RFID card, RFID reader, one laptop

### 📝 Procedure

* 1- Connect Devices with fastethernet or wireless <br/>
* 2- Enable dhcp on every device | device> config> settings <br/>
* 3- Enable homegateway option on devices | device> config> settings> Iot server <br/>
* 4- Connect the laptop to home gateway with copying the SSID <br/>
* 5- Set conditions | phone> Iot monitor> conditions> add <br/>
condition1 : if card reader id == 1001 then set card reader valid <br/>
condition2 : if card reader status == valid then set garadge status true <br/>
condition3 : if motion detector on is true then set garage status false <br/>

* 6- Test RFID reader and motion detector | alt + click