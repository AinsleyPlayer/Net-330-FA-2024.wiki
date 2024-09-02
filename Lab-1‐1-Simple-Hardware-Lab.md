Welcome to the Simple Hardware Lab Page! This Lab was completed with the rest of Group 2.

Overview:
For this Lab, we had to use two switches, a router, and three computers to configure the switches and router, and then ping from Skiff to Foster.

Connections:
Power cords - Plugged in and turned on for both the 2960 Switches and the 1841Router
Light blue Serial Console cord - USB port plugged into computer (1), and into the light blue Console port on the Router
Grey Ethernet Cord - Plugged into 2960 Switch (1) and FE 0/0
Black Ethernet Cord - Plugged into 2960 Switch (2) and FE 0/1


(COM3)

Router > enable (elevates permission)
Router# configure terminal conf t
Router(config)# show running-config
				Sh run
Router(config)# interface fast ethe….
router(config-if)# 


![image](https://github.com/user-attachments/assets/e5928e5e-7023-4434-ad28-8cec659dcd4f)


Booting Classroom NUCS to Kali Linux:


![image](https://github.com/user-attachments/assets/328c1cbe-3973-4cc5-ac6f-46872123691e)


Kali - Successfully booted a computer into Kali

Successful Pings:


![image](https://github.com/user-attachments/assets/c7a1947d-7c7a-4b82-8e00-f37ee39ebdb6)


![image](https://github.com/user-attachments/assets/3743e996-4bc4-4d6b-b785-a0828cc0a96f)


![image](https://github.com/user-attachments/assets/21caf22d-d9f4-40d9-b93f-ef1656620575)


Configured IPV4 address on Kali: 192.168.3.2
Netmask: 255.255.255.0
Gateway: 192.168.3.1

Ping 192.168.3.1 (GATEWAY)
Method: Manual (on networkconnections)
Sudo systemctl restart networking

