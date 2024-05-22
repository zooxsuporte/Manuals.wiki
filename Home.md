Teltonika RUT - Stand Alone Mode (SAM)
Objective
This tutorial aims to configure Teltonika equipment to work with the ZOOXWIFI hotspot.
Prerequisites
Firmware with updated version
The equipment must have full Internet access
Some adjustments may be necessary due the client's peculiar network settings. If this is the case, contact the Zoox Homologation Team.
1 . Installing Hotspot Package
1.1 go to Services>Package Manager> on the search field, type HOTSPOT and hit the plus button besides hotspot to install the hotspot package




















2 . Configuring Wireless Interface
2.1 On NETWORK>WIRELESS>INTERFACE CONFIGURATION,click on ADD button and follow the image below for configuration

Enable: ON
ESSID: Anyone
HIDE SSID: Disabled
Password: Blank








3 . Hotspot
3.1 Go to Services>Hotspot and select the SSID you created on step 2.2 and hit ADD button and fill the fields as bellow:
Configuration Profile: Default
Enable: ON
Hotspot network: Any ip you want
Ip address: Gateway for the above network
Authentication mode: Radius
Landing Page: external
Password encoding: OFF
Landing Page address: https://portal.zooxwifi.com/start (Or [https://yourcompany.portal.zooxwifi.com/start](https://yourcompany.zooxwifi.com/start) if you are a partner)



















3.2 still on General Settings scroll down and fill the fields with the following information:
UAM port: 3990
UAM secret: zoox@zoox**
Success page: Success page

* The UAM SECRET field in the image above, is available on some devices, if you do not see this field on your device, just ignore it.

















4. Radius 
4.1 On the same window, click on Radius and fill the fields as shown below:
Radius Server #1: Click on [Radius List](https://drive.google.com/file/d/1-XowoSZgpUxkf4xMgNyGzFIdX723Q6lY/view?usp=drive_link) to get the IP’s list
Radius Server #2: Click on [Radius List](https://drive.google.com/file/d/1-XowoSZgpUxkf4xMgNyGzFIdX723Q6lY/view?usp=drive_link) to get the IP’s list
Authentication port: 1812
Accounting port: 1813
NAS identifier: blank
Radius Secret Key: Click on [Radius List](https://drive.google.com/file/d/1-XowoSZgpUxkf4xMgNyGzFIdX723Q6lY/view?usp=drive_link) to get the secret
Swap octets: Disable
Location: Blank

4.3 Now go to Walled Garden filled with the list provided bellow:
[Click Here to see the Walled Garden List](https://drive.google.com/file/d/1-ciOLawwuZCmyE_E3QqQrCszY4Cdd57H/view?usp=drive_link)




4.4 Now go to URL Parameter, scroll down and select the SSID that you have created on Step 2.1. Do it on Custom 1 and 2 fields











5.  Authentication Protocol
Go to Services>Hotspot>Landing Pages>General Settings and, in Authentication Protocol, select PAP.



















Configuring ZOOX DASHBOARD
Adding Plans
go to Menu>Register>Plans>Add

Setting Parameters:
1- Set a name for your new plan, for example: “Visitors 10MB”
2- Set a time for your connection, this can be: “Min, Hours or Days”
3- The Download and Upload Speed option only works on Mikrotik routers. If you use a Router, Controller or Firewall for redirection to the captive portal other than Mikrotik, the QOS must be configured directly on it.





Adding Routers
Go to Menu>Register>Hotspot>Router>Add

Setting Parameters:
Give a Router name
Select the vendor of your router (In this case, you must select ZooxOS)
Add the Mac Address of your Router
Street Address (The Physical location of your device)






Adding Hotspot
Go to Menu>Register>Hotspot>Hotspot>Add

Setting Parameters:
1- The Name field should be ZooxWiFi (In case you got an “Hotspot not found” error, set this field with same name of your SSID’s network)
2- Router; Select the router that you created on previous steps
3- Select the plan that you created on previous steps

There it is! Your Teltonika is set up and ready to use with ZOOXWIFI!
If you have any questions or difficulties, please contact our support via email [suporte@zooxsmart.com](mailto:suporte@zooxsmart.com).