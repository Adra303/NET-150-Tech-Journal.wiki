For this lab, we were given three networks and had to complete successful pings from a text machine. To start, complete the table for each network:
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-52b70f19-7fff-a03c-d70b-067ea531531a"><div dir="ltr" style="margin-left:-56.25pt;" align="left">

Name | Network Address | Subnet Mask | Lowest Useable IP | Highest Useable IP | Broadcast Address | IP for Default Router
-- | -- | -- | -- | -- | -- | --
Network 3 | 192.168.3.0 | 255.255.255.0 | 3.1 | 3.254 | 3.255 | 3.1
Network 2 | 192.168.2.0 | 255.255.255.0 | 2.1 | 2.254 | 2.255 | 2.1
Network 1 | 192.168.1.0 | 255.255.255.0 | 1.1 | 1.254 | 1.255 | 1.1
Net 0 | 192.168.0.0 | 255.255.255.0 | 0.1 | 0.254 | 0.255 | 0.1
R1R2 | 192.168.10.0 | 255.255.255.252 | 10.1 | 10.2 | 10.3 | 10.1
R2R3 | 192.168.10.4 | 255.255.255.252 | 10.5 | 10.6 | 10.7 | 10.5

</div></b>

In packet tracer, assign each PC and Router an IP address (and default gateway). In order for the pings to be successful, we must complete a static route chart for each network. Starting in the network 3 router, we must add the network address and subnet mask of networks 2 and 0. For "next hop" add the IP address connected to the serial port of the next router (192.168.10.2). Complete the same steps for the remaining two routers. 

