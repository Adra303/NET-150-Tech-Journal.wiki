In this lab, we configured a network with three LANs. Things to remember: When connecting a PC to a router use dotted cable. When connecting a sniffer to a hub, use a dotted cable. In order to have enough ports on a router, start with an Empty Router. Turn the router off in the physical tab by going all the way to the right. Drag and drop PT-ROUTER-NM-1CFE into the right most open slots, and tuen it back on.

Easy default gateways:
192.168.3.1 (Change last number to assign IP addresses in that LAN)
192.168.2.1
192.168.1.1 (Ex. 192.168.1.40)

Don't forget to assign each default gateway as the IP address for that port in the router (not switch, you will not find it there)

A sniffer is found under End Devices. Place a sniffer in-between a switch and router to observe a ping. In the sniffer tab go to GUI and clear the information before you ping. A hub will only show ICMP information and a switch will show ARP, STP, DTP, and CDP information. 