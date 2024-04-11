![scenario-2](https://github.com/pariya-tavangar/Cisco-Packet-Tracer-IOT-Examples/assets/89109558/2934378e-ac9b-4dfe-89f2-9c3c62104e2b)

# Scenario 2
## ▶ Control Devices with server+switch+accesspoint

#### 🛠 Components: Server, switch, accesspoint, four devices, one pc


##### 📝 Procedure :
* 1- (FastEthernet) connect devices to the switch with cable <br/>
* 2- (Wireless) copy accesspoint SSID and paste on other wireless evices <br/>
* 3-  Set Ip for server | server> config> fastethernet | e.g. 192.168.1.1  <br/>
* 4- Turn on DHCP server | server> services> dhcp <br/>
e.g. Gateway:192.168.1.1 & start Ipaddress: 10 & Maximum no users: 20 <br/>

* 5- Turn on IOT on server | server> config> Iot <br/>
* 6- Add user In iot service | server> desktop> Iot monitor | e.g. user:admin pass:123 <br/>
* 7- Enable dhcp on devices | device> config> fastethernet <br/>
* 8- Enable remote server on devices | devices> config> settings <br/>
* 9- Check Connections (two ways) <br/>
First way | server or pc> iot monitor <br/>
Second way | server or pc> web broswer