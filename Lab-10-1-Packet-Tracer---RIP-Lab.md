For this lab we learned how to configure a router using RIP 2. To set rip v2, open the config tab. Type router rip, version 2, network .... input each network directly connected to the router (including router to router connections). The command show ip route shows the routers ip table. Here is what the rip table looks like for router 2:
![image](https://user-images.githubusercontent.com/112430467/229157831-15567100-5ec9-45ca-846f-2c7a2f37767f.png)
This router was connected to a switch (hence 192.168.30.0) and was connected to a router (10.10.20.0)(overall network for connections). When typing 10.10.20.0 it automatically changed to 10.0.0.0 but still worked. 

When switching into simulation mode, you can view the rip packets. It will be labeled as rip v1, but is actually rip v2. 