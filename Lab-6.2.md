In this lab, I learned how to configure a network with a /27 configuration. For this lab, attach 2 PCs to a 2960 switch. Next, attach the switch to a 4331 router. Create three identical networks this way. Attach everything with the standard copper straight-through wire. The first network will be called Joyce, the second Foster, and the third Skiff. In the physical tab in each router, turn it off and drag a serial port into the rightmost opening. Turn it back on afterward. 

Things to note: When attaching the switch to the router, use Gigabit Ethernet instead of a fast ethernet port. 

IP address:

Assign each router, in its respective gigabit port, an IP address that is one number larger than the network address. Ex. Network address = 192.168.1.32, then assign the router 192.168.1.32. Assign the subnet mask 255.255.255.224 to make it /24. 

Foster:

Network address: 192.168.1.0

Router IP: 192.168.1.1 (Also default gateway. Assign this to each PC)

Host 1: 192.168.1.2

Last host: 192.168.1.30 (Two less than the next network)


Joyce:

Network address: 192.168.1.32

Router IP: 192.168.1.33 (Also default gateway. Assign this to each PC)

Host 1: 192.168.1.34

Last host: 192.168.1.62 (Two less than the next network)

Skiff:

Network address: 192.168.1.64

Router IP: 192.168.1.65 (Also default gateway. Assign this to each PC)

Host 1: 192.168.1.66

Last host: 192.168.1.94 (Two less than the next network)

Use a serial DCE wire to connect each router. Connect through serial ports. In that serial ports config tab, change the clock speed to 64000. The network address is going to be 192.168.1.128. Assign the first router 192.168.1.129/27 and the second 192.168.1.130/27. Under the RIP tab, add the network address 192.168.1.0 on each router. Check the connection by selecting the envelope icon in the top left corner. This is called a PDU. Select the first Joyce PC and the first skiff PC. 

Complete similar steps to attach the foster and skiff router. The network address is 192.168.1.96 making the first router 192.168.1.97 and the second 192.168.1.98. Don't forget to add 192.168.1.0 under the RIP tab and change the clock speed to 64000. 











