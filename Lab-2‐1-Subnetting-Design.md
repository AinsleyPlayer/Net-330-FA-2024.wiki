Welcome to the Subnetting Design Lab!

![image](https://github.com/user-attachments/assets/38d93567-e95d-412b-a031-bd59f6f55a69)

For this lab we will be using a starter file for Packet Tracer. 

We will be configuring it to the specifications given (some of the instructions are directly from the professor's list).

1. Edge Configuration - use the following guidelines:
*Configure Edge Switches
* Add vlans to the vlan database
* * 100 and 110 to all
* * 130 (Lab1) in East-02 switch only
* * 140 (Lab2) in West-02 switch only
* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
* All edge switches assigned VLAN 110 (Student) on ports 13-20
* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24


![image](https://github.com/user-attachments/assets/3c586041-4833-4621-ac0a-568290be075e)


Configure End User Devices
* * Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
* * Assign Student PC's IP's from VLAN 110
* * Assign Lab PC's appropriate IP's

![image](https://github.com/user-attachments/assets/2d459c20-4bf8-4d89-9c62-e9ab8857a362)


### Commands to navigate different modes on a Cisco Switch/Router/ create VLAN - 
* `enable` Allows the user to change from exec mode into the exec mode with privileged access (you will see a '#' symbol)
* `vlan` Allows the user to create a VLAN and enter the VLAN config mode for further editing and changed
* `config-t or configure terminal` Logs the user into the Global Configuration mode, either the shorthand or long form will work

https://www.netwrix.com/cisco_commands_cheat_sheet.html 


We will then connect the devices to the EDge Switch with copper, and ports as defined in earlier instructions, then use trunk ports for Core Switches. 

(Add vlans to the vlan database on the switches, and trunk FE 0/1 and 0/2)

Then connect the switches to the Cores with cross-over copper cables. 

![image](https://github.com/user-attachments/assets/fb26675b-34ec-44e7-9051-47b658e6beb9)


### Configuring interfaces in "ranges" - 
To configure a range of FastEthernets, you can use the following commands. The first command allows you to enter in the range, while the second command allows you to set all of them to a specific VLAN.

`(config)interface range FastEthernet 0/x-y`

`(config-if-range)switchport access vlan x`

You can also manually go into the switches, and navigate to VLAN Database, and manually enter in the VLAN number and VLAN name.


![image](https://github.com/user-attachments/assets/4fb9af79-47ba-46fd-9e42-64a3b26a94ab)



### Setting access and trunk ports on switches (manually) - 
This is fairly easy, once you are inside a switch, you can click into whatever Ethernet port you are using, or plan on using, and change the port type to trunk (if you want many ports to be accessed) or access (for ones that are only using specific VLANs or are being used to connect to other specific VLASNs that are the same).



