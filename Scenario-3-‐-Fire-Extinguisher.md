![scenario-3](https://github.com/pariya-tavangar/Cisco-Packet-Tracer-IOT-Examples/assets/89109558/c9901e46-8c0e-4ab8-ad92-43c2bb8b03d4)

# Scenario 3
## ▶ Fire Extinguisher

#### 🛠 Components: <br/> 
Home Gateway, six devices(siren-smoke detector-parking-window-fire sprinkler-fan), car, one smartphone

##### 📝 Procedure :
* 1- Connect Devices with fastethernet or wireless <br/>
* 2- Enable dhcp on every device | device> config> settings <br/>
* 3- Enable homegateway option | device> config> settings> Iot server <br/>
* 4- Connect a phone to home gateway with copying the SSID <br/>
* 5- Set conditions for smoke detector | phone> Iot monitor> conditions> add <br/>
condition1 : if smoke level > 0.1 then set fan level on low <br/>
condition2 : if smoke level > 0.15 then turn everything on and set on highest status <br/>
condition3 : if smoke level < 0.05 then turn everything off and set on lowest status <br/>

* 6- Check Connections (two ways) <br/>
First way | mobile> Iot monitor <br/>
Second way | mobile> web broswer <br/>

* 7- Test the smoke detector with the car | atl+click <br/>