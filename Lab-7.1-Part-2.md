For this lab we created the network demonstrated in lab 7.1 in packet tracer. In my previous page I explain how all of the subnet and IPs were configured. I used that chart to create the network. 
The North American Router must be a PT-Empty Router. To have the correct connection ports, in the physical tab turn the router off. From the right, add three PT-Router-NM-1CFE attachments. Add one PT-Router-NM-1s. Turn the router back on. The Mumbai router can stay as a ISR4331 router. Next, add all of the IPs as listed in the table. **Do not forget to add the default gateway to each system**. Attach the routers with a red wire, change the clock speed to 64000. Add the network address 172.16.0.0 to the RIP on each router. Note: This must be a rip v2. Go to the rip tab under router config. Move to the CLI tab. Type : router rip *enter. Next type "version 2" and press enter. Go back to the config tab and add your network address. When sending PDUs the first one will most likely fail, but the second should succeed. 




